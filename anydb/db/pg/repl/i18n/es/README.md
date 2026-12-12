# anydb_pg_repl

Replicación lógica bidireccional entre PostgreSQL 19 estándar y TiKV.

En la dirección de salida, el CDC de TiKV se convierte a `pgoutput` v1–v4. Las réplicas de PostgreSQL 19 sin modificaciones pueden ejecutar directamente `CREATE SUBSCRIPTION` sobre `anydb`.

En la dirección de entrada, se consume la base de datos maestra estándar, se conservan las columnas TOAST sin cambios y se etiqueta cada escritura para evitar que el CDC de salida devuelva las escrituras a la base de datos maestra.

## Dirección de salida

`LsnTsoCodec` mapea una marca de tiempo de confirmación de TiKV a tres posiciones de PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Este mapeo establece un orden total en los 59 bits menos significativos del TSO. Durante el arranque, `assert_commit_ts` rechaza las marcas de tiempo que excedan la ventana.

`PrimaryKeepalive.wal_end` no supera `(min_unflushed_commit_ts - 1) << 1`; los latidos no confirman transacciones que aún no se han entregado a la réplica.

`ReplHandlerSpi` gestiona `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` y `START_REPLICATION ... LOGICAL`. El `systemid` toma `hash64(pd_cluster_id, keyspace_id)` y no expone el identificador de PD.

Las opciones `streaming`, `two_phase` y `messages` de `START_REPLICATION` se pasan sin cambios a `StreamSetup` y al flujo de publicación. `streaming` requiere que `proto_version` sea al menos 2; `two_phase` requiere al menos 3 y que `two_phase` estuviera habilitado al crear el slot. De lo contrario, se devuelve un error de protocolo.

El estado del slot se escribe en `SYS_REPL_SLOT` y la época del arrendamiento aumenta de forma monótona. La obtención, confirmación y liberación son escrituras compare-and-put sobre filas ya leídas; dos workers no pueden ganar simultáneamente la misma época. El worker antiguo recibe `LeaseFenced` y no sobrescribe la posición ya confirmada. Cada `StandbyStatusUpdate` llama a `SetGCBarrier` de PD con `confirmed_commit_ts - 1` para instalar una barrera de GC, identificada como `anydb_ks{id}_slot_{id}` con el prefijo del keyspace.

`SYS_REPL_SNAPSHOT` guarda a nivel de clúster registros de `SNAPSHOT 'export' | 'use' | 'nothing'`. Cualquier worker de `tablesync` en cualquier núcleo puede leer el mismo `snapshot_ts`. Al exportar una instantánea, también se registra un punto seguro del servicio PD para evitar que la GC la elimine antes de que finalice el `COPY` inicial.

## Tramas

`ResolvedHeap` fusiona el flujo de datos y los eventos de `SYS_META_OBJ` / `SYS_DDL_JOB` en una única secuencia ordenada por `(commit_ts, start_ts)`.

- En el modo A, un `TRUNCATE` emite `Truncate ('T')` con su propia marca de tiempo de confirmación, incluye los bits de las opciones `CASCADE` y `RESTART IDENTITY` de la instrucción, registra los ámbitos antiguos retirados y bloquea las claves de eliminación diferida de `old_scope_id`.
- Los tipos extendidos (`i8..u128`, `vector`) envían `Type ('Y')` antes de que se utilice la primera `Relation ('R')` que los referencie.
- `Relation` solo establece el bit de clave primaria `0x01`; `NOT NULL` y los valores predeterminados los proporciona el catálogo de la réplica.
- Los `OldValue` que falten durante una recuperación en frío se buscan en `commit_ts - 1`; si siguen sin encontrarse, se genera un error. Nunca se trata una actualización como una inserción.
- Los registros de aborto de v4 incluyen 24 bytes para `abort_lsn` / `abort_time`.
- Las transacciones se generan fila por fila; entre cada fila se vacía la cola de envío, y un único flujo puede almacenar en búfer como máximo 64 MiB (`ReplConfig::max_buffer_len`).

## Dirección de entrada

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

`PgReplSubscriber` ejecuta sucesivamente `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, el `COPY` inicial y `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` indica la última posición de confirmación registrada en disco; el llamador puede persistirla y transmitirla a `resume_from` tras reconectarse.

`InboundState` aplica los mensajes recibidos a `InboundSink`. `Origin` registra la última posición de origen del upstream y la consume; `Message` se consume sin modificar el estado; `BeginPrepare` inicia una transacción de dos fases, y `Prepare` la delega a `InboundSink::prepare`. Al encontrarse con una columna `'u'`, primero se lee la fila actual de TiKV y luego se escribe de nuevo su valor original; nunca se escribe `NULL`.

El gancho de escritura en disco también recibe `session_replication_role = replica`. El motor etiqueta cada transacción con `REPL_INBOUND_SOURCE = 1` y, junto con el `filter_loop` de salida, forma un bucle bidireccional sin retroalimentación.

## Frontera del backend

`ReplBackend` es el único contrato de almacenamiento. La capa de despliegue lo implementa mediante clientes de keyspace, cachés de catálogos y clientes de PD; `pg/repl` se encuentra debajo de `pg/server` y solo depende de `pg/spi`.

`PgReplService` implementa `ReplHandlerSpi`. La conexión sigue siendo gestionada por el servidor, que mezcla y enruta las instrucciones SQL y de replicación según los requisitos de `tablesync` de PostgreSQL 19.

## Limitaciones

- Se rechazan las instrucciones de copia física (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- Los `DELETE` en tablas con `REPLICA IDENTITY NOTHING` serán rechazados: `pgoutput` no puede proporcionar la tupla de clave.
- `prefer` intenta primero TLS y solo retrocede a texto plano si el servidor rechaza la actualización; `allow` intenta primero texto plano y, si el servidor lo rechaza, reintenta usando TLS. Los fallos de autenticación no se reintentan.
- El motor y el backend están desacoplados; las pruebas de extremo a extremo del adaptador TiKV con el contenedor de PostgreSQL 19 pertenecen a la capa de despliegue e integración.
