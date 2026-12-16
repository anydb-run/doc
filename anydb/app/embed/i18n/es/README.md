# anydb

`anydb` es el crate de motor integrado para anydb: ensambla "un núcleo Infra/CDC/GC + N núcleos de trabajadores SQL" en el proceso, llamando directamente al catálogo, el executor y el cliente TiKV, omitiendo la codificación/decodificación de PostgreSQL Wire.

Aborda dos categorías de problemas:

- Las aplicaciones o pruebas necesitan ejecutar un motor SQL real multi-org en el mismo proceso sin incurrir en sobrecarga de red o protocolo;
- El demonio `anydbd` necesita un sustrato de tiempo de ejecución reutilizable: la selección de núcleos, el enlazado, la difusión de invalidación entre núcleos, la agregación de facturación y el apagado ordenado se centralizan todos aquí.

## Inicio rápido

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // añade 1 núcleo Infra, 3 núcleos en total
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` tiene un solo hueco de instancia por hilo. La creación duplicada devuelve `Error::DuplicateInstance`; la instancia puede recrearse después de que la primera se descarte.

## Tipos de núcleo

- `AnyDbInstance`: posee el núcleo Infra y `worker_core_cnt` núcleos de trabajadores; es responsable de la selección de núcleos, la difusión de invalidación CDC ordenada, la facturación y las colas de control.
- `SessionHandle`: un manejador SQL integrado `!Send` vinculado al reactor actual. Las sentencias se ejecutan mediante `anydb_parser -> anydb_plan -> anydb_exec`; las tablas virtuales son sintetizadas por `anydb_sysview` y `EXPLAIN` es renderizado por `anydb_gen`. Soporta JOIN multi-tabla, `WHERE`, agregación, funciones de ventana, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transacciones explícitas y parámetros de protocolo extendidos.
- `PgOrgAuth`: resolución de inicio de sesión y admisión de conexiones basada en `OrgPlane`, enrutamiento en el orden de TLS SNI, parámetro `org`, `user@org` y org de predeterminado, y aplicación de límites de conexión en los niveles org/base de datos/rol mediante `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementa `SqlSessionSpi`, permitiendo que `pg/server` lo impulse directamente sobre conexiones PG Wire.
- `EmbedReplBackend`: implementa `ReplBackend` de `pg/repl`; los slots y los marcadores de agua de instantánea usan transacciones Percolator optimistas para comparación y colocación atómicas, con el flujo de cambios proveniente del CDC del mismo espacio de claves.
- `UsageFlushMsg`: un fragmento de facturación `Copy` enviado desde los núcleos de trabajadores al núcleo Infra mediante `hio::chan`.

## Puertas de funcionalidad

La función `pg` habilita la cadena completa de ejecución de SQL, el nivel 2, la búsqueda de texto completo y las capacidades de particionamiento, e incorpora dependencias como `sql/*`, `anydb_fts` y `anydb_partition`; `mariadb`, `oracle` y `valkey` actualmente solo registran sus respectivos descriptores `EngineModuleSpi` sin incorporar el conjunto de SQL.

Cuando solo se necesita un motor que no sea de PostgreSQL, use `--no-default-features --features valkey` (o `mariadb`, `oracle`): la capa integrada entonces solo expone configuración, descriptores de módulo, métricas de tiempo de ejecución y fragmentos de facturación, mientras que los tipos de SQL como `AnyDbInstance` y `EmbedSqlSession` se excluyen de la compilación.

## Configuración

`AnyDbConfig` cubre el espacio de claves, la selección de núcleo, work_mem, el ajuste de TiKV 9, la compresión de gRPC, la caché de AutoID, TLS, el volcado de facturación y los marcadores de nivel frío. Cuando `pd_endpoint_li` está vacío, se utiliza un clúster simulado determinista dentro del proceso; cuando no está vacío, se conecta a PD, resuelve o crea el espacio de claves, descubre almacenes y establece un cliente real de TiKV.

`tls_mode_explicit` registra si el modo fue especificado explícitamente por el operador: solo un modo inferido se promueve a `allow` cuando hay certificados disponibles, mientras que un `disabled` explícito permanece sin cambios. `auto_create_keyspace` controla si se debe crear el espacio de claves cuando este no existe.

Restricciones clave:

- `default_org_timeout` es solo una plantilla en el momento de la creación para `CREATE ORG`; el valor predeterminado `0` significa sin límite. No existe un tope duro global de tiempo de espera en tiempo de ejecución.
- El tiempo de espera de la sesión se determina tomando el mínimo no nulo a través de los niveles de organización, base de datos, rol y sesión; `SET ... = 0` o un valor excesivo no puede anular un tope no nulo de un nivel superior.
- Valores predeterminados de `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` tiene como valor predeterminado `None`.

## Semántica de ejecución de sentencias

- Una `SimpleQuery` puede contener múltiples sentencias: `execute_simple` las ejecuta una por una en los límites proporcionados por el analizador, devuelve la salida de cada sentencia y se detiene en el primer fallo. Un fallo dentro de una transacción explícita revierte la transacción actual y entra en el estado `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` mantienen la profundidad de los puntos de guardado dentro de la transacción actual; su uso fuera de una transacción devuelve `25P01`. `BEGIN ISOLATION LEVEL ...` inicia una transacción en el nivel de aislamiento solicitado; el write-skew en transacciones serializables se rechaza en el momento del commit mediante la validación de predicados y devuelve `40001`.
- Un Portal pendiente materializa y almacena en caché todas las filas en la primera llamada a `Execute`; las llamadas posteriores a `Execute` solo segmentan por desplazamiento y no repiten DML. Los tiempos de espera se verifican antes del enlace.
- Los CTE de modificación de datos ejecutan primero `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializan las filas devueltas en una relación `VALUES` y luego ejecutan la sentencia principal; los CTE de modificación sin `RETURNING` no son compatibles. En transacciones implícitas, la sentencia completa se confirma dentro de la misma transacción.
- Los cursores SQL se materializan dentro de una transacción mediante `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` admiten `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` y `BACKWARD`. `CLOSE` cierra un cursor individual o todos los cursores. Los cursores no mantenidos se cierran al confirmar o revertir. `WITH HOLD` devuelve `0A000`.
- Las marcas de tiempo de sentencia como `now()` y `current_timestamp` se mantienen consistentes en todas las filas y expresiones dentro de la misma sentencia.
- El DML sin `RETURNING` genera igualmente `INSERT 0 N`, `UPDATE N` y `DELETE N` según el número real de filas afectadas.
- `ON CONFLICT DO UPDATE` solo sobrescribe las columnas de `SET` de la fila en conflicto. Tanto las columnas de `EXCLUDED` como las de la tabla de destino pueden participar en expresiones. Cuando `anydb.on_conflict_defer_autoid` está habilitado, los conflictos de clave primaria e índice único se detectan antes de asignar el AutoID. Un fallo de escritura revierte la última asignación de AutoID. Un segundo conflicto con el mismo destino de conflicto dentro del mismo comando devuelve `21000`. `DO UPDATE`, `DO SELECT` y `MERGE` llevan cada uno su propio mensaje de error nativo de PostgreSQL.

## Capacidades de nivel 2

`SessionHandle` procesa un conjunto de sentencias de extensión antes del planificador:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` y `SELECT func()` sin parámetros son compilados y ejecutados por `anydb_plpgsql`. El host actual solo ejecuta el flujo de control, las asignaciones, `RAISE` y las expresiones. El SQL incrustado en el cuerpo de una función devuelve `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registra descriptores para `anydb_trigger`. Antes y después de `INSERT`/`UPDATE`/`DELETE`, los disparadores `BEFORE`/`AFTER` a nivel de sentencia se activan una vez por evento. Los protocolos de consulta simple y extendido comparten la misma ruta de disparadores. Los disparadores a nivel de fila y de tabla de transición todavía requieren el pipeline de filas del ejecutor.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` crea un directorio `anydb_partition`. `partition_for(table, key)` devuelve la partición física correspondiente.
- `to_tsvector(...) @@ to_tsquery(...)` se evalúa directamente mediante `anydb_fts`. Los parámetros se dividen en las comas de nivel superior. Las comas dentro de cadenas no se dividen. `LISTEN`/`UNLISTEN`/`NOTIFY` se despachan a través de la tabla de escucha de sesiones del motor. `take_notification_li()` recupera y entrega las notificaciones. `NOTIFY` solo se entrega al confirmar la transacción. Los elementos pendientes se descartan en caso de reversión o fallo de la sentencia. `rls_visible(table, cmd, ...)` determina la visibilidad de las filas utilizando `RlsPolicy`/`RlsPlan`.

## Topología y apagado

`new()` selecciona un núcleo mediante `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Cuando `pin_cpu_li` no está vacío, se utiliza `Placement::PinList`. Si la vinculación a la CPU se rechaza en un contenedor restringido, se conserva el núcleo seleccionado y se registra una única advertencia explícita.

`run_topology()` utiliza `hio::run_each` para lanzar los `N + 1` hilos vinculados correspondientes. Cada hilo llama internamente a `pin_verify`. El núcleo de Infra recopila `CoreState` de todos los núcleos de trabajo, entrega los extremos de recepción divididos de `ChangeWatcher` a los núcleos de trabajo correspondientes, finaliza las rebanadas de facturación y avanza los puntos seguros de GC en el clúster real. Cada núcleo de trabajo construye su propio motor y ejecuta el bucle de trabajo proporcionado por el llamador.

El núcleo de Infra posee de forma exclusiva el pipeline ordenado de CDC del catálogo, la coordinación de GC y la finalización de facturación. Los núcleos de trabajador no comparten estado de negocio escribible. `CdcPipeline` proyecta los cambios confirmados en entradas compactas de `InvalidationKey`. `ChangeWatcher` las entrega en orden de confirmación a los manejadores de invalidación de catálogo, org, AutoID y partición de cada núcleo de trabajador. Cuando la cola circular de un núcleo de trabajador está llena, las actualizaciones se combinan en una invalidación completa única y se entregan tras la recuperación, sin pérdida silenciosa. El ensamblaje de un solo hilo integrado y `run_topology` comparten los mismos puntos de extremo de `ChangeWatcher`.

El slot de singleton es una bandera atómica a nivel de proceso. Una segunda instancia en el mismo proceso devuelve `Error::DuplicateInstance`. La bandera se libera una vez que se descarta la primera instancia. `shutdown()` deja de aceptar trabajo y libera la bandera. No se generan manejadores residuales.
