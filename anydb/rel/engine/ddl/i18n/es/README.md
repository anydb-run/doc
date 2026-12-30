# anydb_ddl

Capa de DDL en línea y actualización de vistas materializadas de anydb.

`DdlJob` se distribuye en múltiples particiones de `SYS_DDL_JOB` mediante `hash64(org_id)`; las operaciones `CREATE`, `ALTER` y `DROP` de cada organización utilizan su propia clave, sin bloqueos globales ni filas calientes.

`TRUNCATE` y `DROP TABLE` solo intercambian el número de tabla física o el alcance dentro de una transacción de catálogos, eliminan la descripción de la tabla y escriben los rangos de filas antiguos y todos los rangos de índices en la cola de GC. La destrucción de rangos la dirige el `GcCoordinator` de cada Keyspace: solo cuando el punto seguro de GC de PD API v2 y el punto seguro del servicio superen ambos a `drop_ts` se invoca `unsafe_destroy_range`; por lo tanto, el tiempo en primer plano es independiente del tamaño de la tabla.

`CREATE INDEX` avanza en cuatro etapas: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`: desde `WriteOnly` las nuevas escrituras mantienen el índice, durante `WriteReorg` se rellenan las filas existentes en transacciones acotadas, solo `Public` es visible para el optimizador, y el progreso de cada etapa se registra en `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <constante>` solo actualiza `ColumnMeta::default_val` e incrementa `table_version`; el lado de lectura completa la columna con el valor predeterminado, sin necesidad de escaneo. Los valores predeterminados volátiles como `random()`, secuencias, etc., se cambian a relleno por lotes acotados.

`ALTER TABLE` solo reescribe la descripción del catálogo y el mapeo de OID; se prohíbe cambiar el número de tabla física o el alcance; para cambiar la identidad física debe usarse `TRUNCATE`.

Las tablas Mode A en Region compartida usan `StaleRead(target_ts)` con escritura de deltas transaccional, sin congelar la Region; solo las tablas físicas exclusivas invocan flashback a nivel de Region cuando hay autorización de administrador y `target_ts >= gc_safe_point`.

Las vistas materializadas admiten actualización completa con intercambio atómico de tablas y actualización concurrente basada en uniones externas por clave única. La actualización concurrente lee las dos instantáneas paginadas por clave única, commit de los mínimos deltas en transacciones acotadas, sin cargar ninguna instantánea completa en memoria. El mantenimiento incremental por CDC solo acepta consultas algebraicamente mantenibles, y usa el permiso de escritura única de `SYS_IVM_LEASE` para aislar la actualización multinodo.

Todas las escrituras de catálogo y su `commit_ts` se comiten en la misma transacción; los cambios estructurales y el DML observados por CDC se ordenan estrictamente por orden de commit.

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
  // El DDL de la misma organización se ejecuta en serie; las demás particiones no se ven afectadas.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Interfaz

### Cola de particiones

- `DdlQueue::new`, `shard_of`: dispersa por organización a particiones fijas mediante hash.
- `DdlQueue::submit`, `next`, `pending`, `complete`: escribe, lee y elimina tareas dentro de una partición.
- `DdlQueue::try_lease`: alquila una sola partición; distintas particiones pueden estar alquiladas simultáneamente.

### Reconstrucción y liberación de tablas

- `DdlExecutor::truncate_table`: Mode B asigna un nuevo número de tabla física, Mode A avanza el alcance y devuelve la tarea de GC correspondiente al rango antiguo.
- `DdlExecutor::drop_table`: elimina la descripción de la tabla y el mapeo de OID, y registra todos los rangos.
- `DdlExecutor::alter_table`: incrementa la versión de la tabla y reescribe de forma atómica la descripción y el mapeo de OID; los cambios de identidad física se rechazan.
- `DdlExecutor::create_index`: creación de índice en línea; devuelve la descripción final, el número de filas rellenadas, `job_id` y la partición. En caso de fallo, marca la tarea como `Failed`; las etapas ya commitadas pueden reanudarse a partir de ahí.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP` y `TRUNCATE` ponen a cero el contador de bytes lógicos de la tabla correspondiente al momento del commit; el lado de facturación no necesita esperar la conciliación de deriva.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: solo elimina rangos después de que el punto seguro haya superado `drop_ts`.
- `GcQueue::acquire_lease`: adquiere o renueva mediante comparación y escritura sobre filas de catálogo; bajo contención concurrente solo un núcleo tiene éxito, y los permisos expirados se aíslan con un `lease_epoch` superior.
- `prefix_next`, `table_range`: extremos superiores de rangos sin desbordamiento; con `i64::MAX` termina en `b'u'`.

### Columnas y recuperación

- `DdlExecutor::add_column`: los valores predeterminados constantes se escriben directamente en el catálogo; los valores predeterminados volátiles devuelven un `BackfillJob`.
- `DdlExecutor::run_backfill`: particiona las tareas de escaneo a lo largo de la caché local de Region y reescribe las filas existentes por lotes; las peticiones llevan el origen `not_fill_cache` y `internal_ddl`, ante conflictos de escritura se reduce el lote y se reintenta, entre iteraciones se cede de forma cooperativa la programación, todo sujeto a `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: escaneo por `StaleRead` con escritura de deltas; filas y todos los índices secundarios se recuperan en la misma transacción, sin congelar la Region.
- `DdlExecutor::flashback_isolated`: tras validar la autorización de administrador y el punto seguro, invoca `RegionFlashbackHook`.
- `load_table`: lee la descripción más reciente de la tabla por clave de objeto de catálogo.

### Vistas materializadas y mantenimiento incremental

- `MatView`: identificador de vista, nombre, tabla física visible, generación de actualización monótona, si está poblada y lista de índices únicos candidatos; `MatView::new` crea una vista poblada, `MatView::new_without_data` crea una vista sin datos.
- `UniqueIndex`, `UniqueIndexSpec`: descripciones de índices únicos necesarios para la actualización concurrente; solo los índices únicos de columna simple, válidos, no parciales, no diferidos y no definidos por expresión, pueden usarse para el emparejamiento de deltas.
- `validate_concurrent`: rechaza la actualización concurrente de vistas sin poblar o que carecen de un índice único adecuado; devuelve `55000`.
- `refresh_full`: intercambia `phys_table_id` de forma atómica, entrega el rango de la tabla antigua a `DestroyHost` para liberación diferida y avanza la generación de actualización.
- `refresh_concurrently`: lee las instantáneas antigua y nueva por páginas según la clave única y aplica la mínima diferencia mediante una transacción acotada; `begin_refresh` primero ocupa la valla de refresco por vista, y un segundo refresco concurrente recibe directamente `RefreshEpochChanged`. Si falla a mitad de camino, se libera la valla y se marca la vista como requerente de recarga completa, evitando que la tabla visible quede en un estado de medio refresco sin marcar.
- `MatViewHost`: actor anfitrión de intercambio de tablas, timestamp de lectura compartida, escaneo de instantáneas por páginas, aplicación de diferencias en una sola transacción, ocupación y liberación de la valla de refresco ante fallo; la aplicación de diferencias debe validar `expected_phys_table_id` y `expected_refresh_epoch`.
- `ViewShape`, `action_for`: determina si la consulta es mantenible de forma incremental; una proyección con filtro sobre una sola tabla, uniones internas con claves primarias/foráneas acotadas y `COUNT`/`SUM`/`AVG` generan un `Delta`; en los demás casos se recurre al refresco completo.
- `ivm_lease_key`: el alquiler de mantenimiento incremental se almacena en `SYS_IVM_LEASE`; la clave está compuesta por organización, base de datos y vista.
- `acquire`, `renew`, `mark_applied`, `release`: mantienen el alquiler mediante comparación y escritura; `acquire` rechaza el centinela de propietario cero (devuelve `22023`), un alquiler caducado es tomado por un epoch superior y el escritor anterior queda vallado en su próxima escritura.
