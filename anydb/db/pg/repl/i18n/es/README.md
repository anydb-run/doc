# anydb_pg_repl

Replicación lógica bidireccional entre PostgreSQL 19 estándar y TiKV.

La dirección saliente convierte el CDC de TiKV en `pgoutput` v1–v4; una réplica de PostgreSQL 19 sin modificaciones puede ejecutar `CREATE SUBSCRIPTION` directamente contra `anydb`.

La dirección entrante consume un primario estándar, preserva las columnas TOAST sin cambios y marca cada escritura para evitar que el CDC saliente devuelva las escrituras al primario.

## Saliente

`LsnTsoCodec` mapea un sello de tiempo de confirmación de TiKV a tres posiciones de PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

El mapeo forma un orden total sobre los 59 bits de menor orden del TSO. En el inicio, `assert_commit_ts` rechaza los sellos de tiempo fuera de la ventana.

`PrimaryKeepalive.wal_end` no supera `(min_unflushed_commit_ts - 1) << 1`; los latidos nunca confirman transacciones que aún no se han entregado a la réplica.

`ReplHandlerSpi` maneja `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` y `START_REPLICATION ... LOGICAL`. `systemid` se establece como `hash64(pd_cluster_id, keyspace_id)`, sin exponer la identidad de PD.

Las opciones `streaming`, `two_phase` y `messages` en `START_REPLICATION` se transmiten tal cual a `StreamSetup` y al stream de publicación. `streaming` requiere `proto_version` ≥ 2; `two_phase` requiere ≥ 3 y que `two_phase` se haya habilitado en la creación del slot, de lo contrario se devuelve un error de protocolo.

El estado del slot se escribe en `SYS_REPL_SLOT`; el epoch del arrendamiento aumenta monótonamente. La adquisición, el acuse de recibo y la liberación son todas escrituras de comparación y puesta contra la fila previamente leída, de modo que dos trabajadores nunca pueden ganar el mismo epoch simultáneamente; un trabajador obsoleto recibe `LeaseFenced` y no sobrescribirá una posición ya confirmada. Cada `StandbyStatusUpdate` llama a `SetGCBarrier` de PD con `confirmed_commit_ts - 1` para instalar una barrera de GC, identificada por `anydb_ks{id}_slot_{id}` con prefijo de keyspace.

`SYS_REPL_SNAPSHOT` almacena registros a nivel de clúster de `SNAPSHOT 'export' | 'use' | 'nothing'`, de modo que el trabajador `tablesync` en cualquier núcleo pueda leer el mismo `snapshot_ts`. Al exportar un instantáneo, también se registra un punto seguro del servicio de PD para evitar que la `COPY` inicial sea recuperada por GC antes de completarse.

## Marco

`ResolvedHeap` fusiona los streams de datos con los eventos de `SYS_META_OBJ` / `SYS_DDL_JOB` en una única secuencia ordenada por `(commit_ts, start_ts)`.

- El `TRUNCATE` del modo A emite `Truncate ('T')` en su propio timestamp de commit, llevando los bits de opción `CASCADE` y `RESTART IDENTITY` de la instrucción, registra los antiguos alcances retirados y suprime la clave de eliminación diferida para `old_scope_id`.
- Los tipos de extensión (`i8..u128`, `vector`) envían `Type ('Y')` antes del primer `Relation ('R')` que los referencia.
- `Relation` solo establece el flag de clave primaria `0x01`; `NOT NULL` y los valores predeterminados los proporciona el catálogo de la réplica.
- Un `OldValue` con fallo en frío se busca en `commit_ts - 1`; si aún no se encuentra, se genera un error: las actualizaciones nunca se tratan como inserciones.
- Los registros de aborto v4 llevan 24 bytes de `abort_lsn` / `abort_time`.
- Las transacciones se emiten fila por fila; la cola de envío se vacía entre filas y un solo flujo almacena en búfer como máximo 64 MiB (`ReplConfig::max_buffer_len`).

## De entrada

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

`SslMode` acepta `disable`, `allow`, `prefer`, `require`, `verify-ca` y `verify-full`.

`PgReplSubscriber` ejecuta secuencialmente `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, la copia inicial `COPY` y `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` indica la última posición de compromiso persistida, que el llamador puede persistir y pasar a `resume_from` tras reconectar.

`InboundState` aplica los mensajes recibidos a `InboundSink`. `Origin` registra la posición más reciente de la fuente upstream y se consume; `Message` se consume sin alterar el estado; `BeginPrepare` abre una transacción de dos fases y `Prepare` delega en `InboundSink::prepare`. Cuando se encuentra una columna `'u'`, primero se lee la fila actual de TiKV y se escribe de nuevo el valor original; nunca se escribe como `NULL`.

El gancho de persistencia también recibe `session_replication_role = replica`; el motor marca cada transacción con `REPL_INBOUND_SOURCE = 1`, lo cual, combinado con el `filter_loop` de salida, forma un bucle de retroalimentación cero bidireccional.

## Frontera del backend

`ReplBackend` es el único contrato de almacenamiento. La capa de despliegue lo implementa con un cliente de keyspace, una caché de catálogo y un cliente de PD; `pg/repl` está bajo `pg/server` y depende únicamente de `pg/spi`.

`PgReplService` implementa `ReplHandlerSpi`. La conexión permanece en el lado del servidor, que mezcla y enruta comandos SQL y de replicación según los requisitos de `tablesync` de PostgreSQL 19.

## Limitaciones

- Se rechazan los comandos de replicación física (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- Se rechazan las operaciones `DELETE` en tablas con `REPLICA IDENTITY NOTHING`: `pgoutput` no puede proporcionar la tupla de clave.
- `prefer` intenta primero TLS y recurre al texto plano solo cuando el servidor rechaza la actualización; `allow` intenta primero el texto plano y reintenta con TLS cuando el servidor rechaza el texto plano. No se reintentan los fallos de autenticación.
- El motor está desacoplado del backend; las pruebas de extremo a extremo del adaptador TiKV con un contenedor de PostgreSQL 19 corresponden a la capa de despliegue e integración.
