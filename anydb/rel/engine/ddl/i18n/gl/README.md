# anydb_ddl

Capa de DDL en liña e actualización de vistas materializadas de anydb.

`DdlJob` distribúese segundo `hash64(org_id)` entre múltiples fragmentos de `SYS_DDL_JOB`; os `CREATE`, `ALTER` e `DROP` de distintas organizacións seguen claves independentes, sen bloqueos globais nin filas de acceso frecuente.

`TRUNCATE` e `DROP TABLE` só intercambian, dentro dunha única transacción de catálogo, o número físico da táboa ou o ámbito, eliminan a descrición da táboa e engaden os intervalos de filas e de índices antigos á cola de GC. A eliminación dos intervalos é impulsada polo `GcCoordinator` de cada Keyspace: só se chama a `unsafe_destroy_range` despois de que tanto o punto de seguridade de GC da API v2 de PD como o punto de seguridade do servizo superen `drop_ts`; por iso, o tempo de execución visible para o usuario non depende do tamaño da táboa.

`CREATE INDEX` avanza en catro fases: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`. En `WriteOnly` comezan a manterse os índices nas novas escrituras; durante `WriteReorg`, reintrodúcense as filas existentes mediante transaccións delimitadas; só en `Public` quedan visibles para o optimizador. O progreso de cada fase escríbese en `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <constante>` só actualiza `ColumnMeta::default_val` e incrementa `table_version`; os lectores completan a columna co valor predeterminado sen necesidade de escaneo. Os valores predeterminados variables, como `random()` ou as secuencias, pásanse a reintroducir en lotes delimitados.

`ALTER TABLE` só reescribe a descrición do catálogo e o mapeo de OID; está prohibido cambiar o número físico da táboa ou o ámbito. Para cambiar a identidade física débese empregar `TRUNCATE`.

As táboas do Modo A que comparten Region usan `StaleRead(target_ts)` e a reescritura das diferenzas transaccionais sen conxelar a Region; só se invoca o flashback a nivel de Region cando a táboa ocupa exclusivamente un físico, o administrador outorga autorización e `target_ts >= gc_safe_point`.

As vistas materializadas admiten a actualización completa mediante o intercambio atómico de táboas, así como a actualización concurrente baseada en claves únicas e unións externas. A actualización concurrente lê por páxinas as instantáneas de ambos os lados segundo a clave única e envía as diferenzas mínimas mediante transaccións delimitadas, sen cargar ningunha instantánea completa na memoria. O mantemento incremental mediante CDC só acepta consultas alxebricamente mantibles e emprega a concesión de escritura única de `SYS_IVM_LEASE` para delimitar as actualizacións entre varios nodos.

Todas as escrituras do catálogo envíanse na mesma transacción ca o seu `commit_ts`; os cambios estruturais e os DML observados por CDC ordénanse estritamente segundo a orde de envío.

## Uso

```rust
use anydb_catalog::TableMeta;
use anydb_ddl::{DdlExecutor, DdlQueue, Error};
use anydb_kv::MockCluster;

async fn demo(
  cluster: MockCluster,
  queue: DdlQueue<MockCluster>,
  meta: &TableMeta,
) -> Result<(), Error> {
  let mut executor = DdlExecutor::new(cluster, 1, 1)?;
  let shard = queue.shard_of(meta.org_id.get());
  // Os DDL da mesma organización execútanse en serie; os demais fragmentos non se ven afectados.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Interfaz

### Colas de fragmentos

- `DdlQueue::new`, `shard_of`: distribúen segundo a organización entre fragmentos fixos.
- `DdlQueue::submit`, `next`, `pending`, `complete`: escriben, leen e eliminan tarefas dentro dun fragmento.
- `DdlQueue::try_lease`: arrenda un único fragmento; poden arrendarse simultaneamente fragmentos diferentes.

### Reconstrución e recuperación de táboas

- `DdlExecutor::truncate_table`: no Modo B asigna un novo número físico á táboa; no Modo A avanza o ámbito e devolve as tarefas de GC correspondentes aos intervalos antigos.
- `DdlExecutor::drop_table`: elimina a descrición da táboa e o mapeo de OID, e rexistra todos os intervalos.
- `DdlExecutor::alter_table`: incrementa a versión da táboa e reescribe atomicamente a descrición e o mapeo de OID; rexeita os cambios na identidade física.
- `DdlExecutor::create_index`: crea índices en liña e devolve a descrición final, o número de filas reintroducidas, o `job_id` e o fragmento; en caso de fallo, marca a tarefa como `Failed`, o que permite continuar desde as fases xa enviadas.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: ao enviarse, `DROP` e `TRUNCATE` poñen a cero o contador de bytes lóxicos da táboa correspondente, de modo que o sistema de facturación non precisa agardar pola conciliación por desvío.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: eliminan os intervalos só despois de que o punto de seguridade supere `drop_ts`.
- `GcQueue::acquire_lease`: obtén ou renova a concesión mediante escrituras comparativas nas filas do catálogo; en caso de contenda concurrente, só un núcleo ten éxito, e as concesións caducadas delítanse mediante unha `lease_epoch` superior.
- `prefix_next`, `table_range`: límite superior dos intervalos sen desbordamento; cando é `i64::MAX`, remata en `b'u'`.

### Columnas e recuperación

- `DdlExecutor::add_column`: os valores predeterminados constantes escríbense directamente no catálogo; os valores predeterminados variables devolven un `BackfillJob`.
- `DdlExecutor::run_backfill`: divide as tarefas de escaneo segundo a caché local da Region e reescribe as filas existentes por lotes; as solicitudes inclúen `not_fill_cache` e a fonte `internal_ddl`. En caso de conflito de escrituras, redúcese o tamaño do lote e inténtase de novo; entre ciclos, cédese o control do axendador, e todo o proceso está suxeito a `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: escanea mediante `StaleRead` e reintroduce as diferenzas; as filas e todos os índices secundarios restáuranse na mesma transacción, sen conxelar a Region.
- `DdlExecutor::flashback_isolated`: comprueba a autorización do administrador e o punto de seguridade, e despois chama a `RegionFlashbackHook`.
- `load_table`: lê a descrición máis recente da táboa segundo a clave do obxecto do catálogo.

### Vistas materializadas e mantemento incremental

- `MatView`: identificador da vista, nome, táboa física visible, alxebra de actualización monótona, indicador de se xa está preenchida e lista de índices únicos candidatos; `MatView::new` crea unha vista preenchida, mentres que `MatView::new_without_data` crea unha sen precheo.
- `UniqueIndex`, `UniqueIndexSpec`: descrición do índice único necesario para a actualización concurrente; só se poden empregar para a correspondencia de diferenzas índices únicos sinxelos, válidos, non parciais, non diferidos e non expresivos.
- `validate_concurrent`: rexeita as actualizacións concurrentes de vistas sen precheo ou que carezan dun índice único axeitado, e devolve `55000`.
- `refresh_full`: intercambia atomicamente `phys_table_id`, entrega os intervalos da táboa antiga a `DestroyHost` para a súa recuperación diferida e avanza a alxebra de actualización.
- `refresh_concurrently`: lê as instantáneas nova e antiga por páxinas segundo a clave única e envía as diferenzas mínimas mediante transaccións acoutadas; `begin_refresh` ocupa primeiro a barreira de actualización da vista, e a segunda actualización concurrente recibe directamente `RefreshEpochChanged`; se falla a medio camiño, libera a barreira e marca a vista como requirente dunha recarga completa, para evitar que a táboa visible quede nun estado semieactualizado sen marca.
- `MatViewHost`: o anfitrión que xestiona a substitución de táboas, o carimbo de tempo de lectura compartido, o escaneo por páxinas de instantáneas, a aplicación de diferenzas nunha única transacción, a ocupación da barreira de actualización e a súa liberación en caso de fallo; a aplicación das diferenzas debe validar `expected_phys_table_id` e `expected_refresh_epoch`.
- `ViewShape`, `action_for`: determinan se unha consulta pode manterse de forma incremental; a filtración e proxección sobre unha única táboa, as unións internas acoutadas de clave primaria e clave estranxeira, así como `COUNT`/`SUM`/`AVG` xeran un `Delta`; nos demais casos, regrésase a unha actualización completa.
- `ivm_lease_key`: o arrendamento de mantemento incremental está en `SYS_IVM_LEASE`, e a clave compónse da organización, a base de datos e a vista.
- `acquire`, `renew`, `mark_applied`, `release`: mantemento do arrendamento mediante comparación e escritura; `acquire` rexeita centinelas con cero propietarios (devolve `22023`), un arrendamento caducado é asumido por un epoch superior, e o escritor anterior queda bloqueado pola barreira na seguinte escritura.
