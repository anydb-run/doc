# anydb

`anydb` es el crate del motor embebido de anydb: ensambla dentro del proceso «un núcleo de Infra/CDC/GC + N núcleos de trabajo SQL», llama directamente al directorio, al ejecutor y al cliente de TiKV, y omite la codificación/decodificación de PostgreSQL Wire.

Aborda dos categorías de problemas:

- Las aplicaciones o las pruebas necesitan ejecutar en el mismo proceso un motor SQL multinquilino real, sin incurrir en sobrecarga de red ni de protocolo;
- El demonio `anydbd` necesita una base de tiempo de ejecución reutilizable: la selección de núcleos, la vinculación, la difusión de invalidez entre núcleos, la agregación de facturación y el apagado ordenado se centralizan aquí.

## Inicio rápido

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Añade 1 núcleo de Infra, para un total de 3 núcleos
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` solo admite una ranura de instancia por hilo. Creaciones duplicadas devolverán `Error::DuplicateInstance`; solo se podrá volver a crear tras liberar la primera instancia.

## Tipos de núcleo

- `AnyDbInstance`: dispone de un núcleo de Infra y de `worker_core_cnt` núcleos de trabajo; se encarga de la selección de núcleos, de la difusión ordenada de invalidez de CDC, de la facturación y de la cola de control.
- `SessionHandle`: un manejador SQL embebido `!Send` vinculado al Reactor actual. Las sentencias se ejecutan a través de `anydb_parser -> anydb_plan -> anydb_exec`; las tablas virtuales se sintetizan mediante `anydb_sysview` y `EXPLAIN` se renderiza con `anydb_gen`. Admite JOIN entre varias tablas, `WHERE`, agregaciones, funciones de ventana, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transacciones explícitas y parámetros de protocolo extendido.
- `PgOrgAuth`: análisis de inicio de sesión y admisión de conexiones basado en `OrgPlane`. Enruta según el orden TLS SNI, parámetro `org`, `user@org` e inquilino predeterminado, y aplica mediante `SYS_CONN_LEASE` límites de conexión a nivel de inquilino, base de datos y rol.
- `EmbedSqlSession`: implementa `SqlSessionSpi` para que `pg/server` pueda conectarse y controlarse directamente a través de PG Wire.
- `EmbedReplBackend`: implementa `ReplBackend` en `pg/repl`; las ranuras y los puntos de control de instantánea emplean transacciones optimistas de Percolator para realizar comparaciones y actualizaciones atómicas (CAS), y el flujo de cambios procede del CDC del mismo espacio de claves.
- `UsageFlushMsg`: fragmentos de facturación de `Copy` que los núcleos de trabajo envían al núcleo de Infra a través de `hio::chan`.

## Opciones de funcionalidad

La funcionalidad `pg` activa la cadena completa de ejecución SQL, Tier-2, la búsqueda de texto completo y las particiones, e introduce dependencias como `sql/*`, `anydb_fts` y `anydb_partition`; en cambio, `mariadb`, `oracle` y `valkey` actualmente solo registran sus respectivos descriptores `EngineModuleSpi` y no introducen la pila SQL.

Cuando solo se necesite un motor que no sea PostgreSQL, utilice `--no-default-features --features valkey` (o `mariadb`, `oracle`): en ese caso, la capa embebida solo expondrá la configuración, los descriptores de módulo, las métricas de tiempo de ejecución y los fragmentos de facturación, mientras que los tipos SQL como `AnyDbInstance` y `EmbedSqlSession` no se compilarán.

## Configuración

`AnyDbConfig` abarca el espacio de claves, la selección de núcleos, la memoria de trabajo, el ajuste de TiKV 9, la compresión gRPC, la caché de AutoID, TLS, el vaciado de facturación y los marcadores de posición de almacenamiento en frío. Cuando `pd_endpoint_li` está vacío, se utilizará un clúster simulado determinista dentro del proceso; si no está vacío, se conectará a PD, se analizará o creará el espacio de claves, se descubrirán los nodos de almacenamiento y se establecerá un cliente TiKV real.

`tls_mode_explicit` sirve para registrar si este modo lo ha especificado explícitamente el operador: cuando los certificados están disponibles, solo el modo inferido se elevará a `allow`, mientras que el `disabled` especificado explícitamente permanecerá sin cambios. `auto_create_keyspace` controla si se debe crear automáticamente el espacio de claves cuando falta.

Restricciones de las claves:

- `default_org_timeout` solo sirve como plantilla durante la creación con `CREATE ORG`; el valor predeterminado `0` indica que no hay límite. En tiempo de ejecución no existe un límite máximo global estricto para los tiempos de espera.
- El tiempo de espera de la sesión se determina a partir del valor distinto de cero más bajo entre los niveles de organización, base de datos, rol y sesión; `SET ... = 0` o un valor excesivamente grande no pueden anular un límite superior distinto de cero de un nivel superior.
- Valores predeterminados de `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768` y `max_step_i32 = 4096`.
- `cold_store` es `None` por defecto.

## Semántica de ejecución de sentencias

- `SimpleQuery` puede contener varias sentencias: `execute_simple` las ejecuta una a una según los delimitadores proporcionados por el analizador, devuelve la salida de cada sentencia y se detiene ante el primer fallo. Un fallo dentro de una transacción explícita revierte la transacción actual y pasa al estado `Failed`. `SAVEPOINT`, `RELEASE SAVEPOINT` y `ROLLBACK TO SAVEPOINT` mantienen la profundidad de los puntos de guardado dentro de la transacción actual; su uso fuera de una transacción devuelve `25P01`. `BEGIN ISOLATION LEVEL ...` inicia una transacción con el nivel de aislamiento solicitado; las desviaciones de escritura en transacciones serializables se rechazan en el commit mediante comprobaciones de predicado y devuelven `40001`.
- Los portales pendientes se materializan y almacenan en caché todas sus filas durante el primer `Execute`; las llamadas posteriores a `Execute` solo recortan los resultados según el desplazamiento, sin volver a ejecutar DML. Los tiempos de espera se comprueban antes de la vinculación.
- Los CTE que modifican datos ejecutan primero `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializan las filas devueltas como una relación `VALUES` y, a continuación, ejecutan la sentencia principal; no se admiten CTE modificadores sin `RETURNING`. En una transacción implícita, toda la sentencia se confirma dentro de la misma transacción.
- Los cursores SQL se materializan dentro de una transacción mediante `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` admiten `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` y `BACKWARD`. `CLOSE` cierra un cursor individual o todos los cursores. Los cursores no retenidos se cierran al confirmar o revertir la transacción. `WITH HOLD` devuelve `0A000`.
- Las marcas de tiempo de sentencia (como `now()` y `current_timestamp`) se mantienen coherentes entre todas las filas y expresiones dentro de la misma sentencia.
- Las sentencias DML sin `RETURNING` siguen generando `INSERT 0 N`, `UPDATE N` y `DELETE N` según el número real de filas afectadas.
- `ON CONFLICT DO UPDATE` solo sobrescribe las columnas del clausulado `SET` con los valores de la fila conflictiva. Tanto `EXCLUDED` como las columnas de la tabla de destino pueden participar en la evaluación de expresiones. Cuando se habilita `anydb.on_conflict_defer_autoid`, primero se detectan los conflictos de claves primarias e índices únicos y, a continuación, se asigna el AutoID. Si la escritura falla, se revierte la última asignación de AutoID. El segundo conflicto contra el mismo objetivo dentro del mismo comando devuelve `21000`. `DO UPDATE`, `DO SELECT` y `MERGE` incluyen cada uno los mensajes de error nativos de PostgreSQL.

## Capacidades secundarias

`SessionHandle` procesa un conjunto de sentencias extendidas antes del planificador:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` y `SELECT func()` sin parámetros son compilados y ejecutados por `anydb_plpgsql`. El host actual solo ejecuta flujo de control, asignaciones, `RAISE` y expresiones. El SQL incrustado en el cuerpo de una función devuelve `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registra descriptores para `anydb_trigger`. Antes y después de `INSERT`/`UPDATE`/`DELETE`, los disparadores `BEFORE`/`AFTER` a nivel de sentencia se activan una vez por evento. El protocolo de consulta simple y el protocolo de consulta extendida comparten la misma ruta de disparadores. Los disparadores a nivel de fila y los disparadores de tablas de transición siguen requiriendo el soporte de canalización de filas del executor.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` crea un directorio `anydb_partition`. `partition_for(table, key)` devuelve la partición física correspondiente.
- `to_tsvector(...) @@ to_tsquery(...)` se evalúa directamente mediante `anydb_fts`. Los parámetros se separan por comas a nivel superior; las comas dentro de cadenas no se tratan como separadores. `LISTEN`/`UNLISTEN`/`NOTIFY` se distribuyen a través de la tabla de escucha de sesión del motor. `take_notification_li()` recupera y entrega notificaciones. `NOTIFY` solo se entrega al confirmar la transacción. Los elementos pendientes se descartan ante una reversión o el fallo de la sentencia. `rls_visible(table, cmd, ...)` utiliza `RlsPolicy`/`RlsPlan` para determinar la visibilidad de filas.

## Topología y cierre

`new()` selecciona un núcleo mediante `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Cuando `pin_cpu_li` no es nulo, se utiliza `Placement::PinList`. Si el anclaje de CPU es denegado en un contenedor restringido, se conserva el núcleo seleccionado y se registra un aviso explícito en el registro.

`run_topology()` utiliza `hio::run_each` para iniciar los `N + 1` hilos anclados reales. Cada hilo llama internamente a `pin_verify`. El núcleo de infraestructura recopila `CoreState` de todos los núcleos de trabajo, entrega los extremos receptores extraídos de `ChangeWatcher` a los núcleos de trabajo correspondientes, completa las rebanadas de facturación y avanza los puntos seguros de GC en el clúster real. Cada núcleo de trabajo construye su propio motor y ejecuta el bucle de trabajo proporcionado por el llamador.

El núcleo de infraestructura gestiona de forma exclusiva el canal CDC de catálogo ordenado, la coordinación de GC y la liquidación de facturas. Los núcleos de trabajo no comparten estado de negocio escribible. `CdcPipeline` proyecta los cambios confirmados como entradas compactas de `InvalidationKey`. `ChangeWatcher` distribuye las entradas, en orden de confirmación, a los procesadores de invalidación de catálogo, organización, AutoID y partición de cada núcleo de trabajo. Cuando la cola circular de un núcleo de trabajo se llena, las actualizaciones se fusionan en una única notificación de invalidación completa y se entregan tras la recuperación, sin pérdida silenciosa. El ensamblador embebido de un solo hilo comparte los mismos extremos de `ChangeWatcher` que `run_topology`.

La ranura de instancia única es un indicador atómico a nivel de proceso. Si se crea una segunda instancia en el mismo proceso, se devuelve `Error::DuplicateInstance`. Una vez liberada la primera instancia, el indicador se despeja. `shutdown()` detiene la recepción de tareas y libera dicho indicador, sin dejar ningún manejador residual.
