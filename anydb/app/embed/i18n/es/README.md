# anydb

`anydb` es un crate de motor embebido de anydb: ensambla dentro del proceso «un núcleo Infra/CDC/GC + N núcleos de trabajo SQL», invoca directamente el catálogo, el ejecutor y el cliente de TiKV, y omite la codificación/descodificación de PostgreSQL Wire.

Resuelve dos tipos de problemas:

- las aplicaciones o las pruebas necesitan ejecutar en el mismo proceso un motor SQL multitenante real, sin introducir la sobrecarga de red ni de protocolo;
- el demonio `anydbd` necesita una base de tiempo de ejecución reutilizable: la selección de núcleos, la vinculación, la difusión de invalidaciones entre núcleos, la agregación de métricas de uso y el apagado ordenado se centralizan aquí.

## Inicio rápido

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Añade 1 núcleo Infra más, para un total de 3 núcleos
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` solo dispone de una ranura de instancia en el hilo actual. Un nuevo intento de creación devuelve `Error::DuplicateInstance`; una vez destruida la primera instancia, se puede volver a crear.

## Tipos principales

- `AnyDbInstance`: posee un núcleo Infra y `worker_core_cnt` núcleos de trabajo; se encarga de seleccionar núcleos, difundir de forma ordenada las invalidaciones de CDC y gestionar las métricas de uso y las colas de control.
- `SessionHandle`: manejador SQL embebido `!Send` vinculado al reactor actual. Las sentencias se ejecutan a través de `anydb_parser -> anydb_plan -> anydb_exec`; las tablas virtuales las sintetiza `anydb_sysview` y `EXPLAIN` lo renderiza `anydb_gen`. Admite JOIN entre varias tablas, `WHERE`, agregaciones, funciones de ventana, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transacciones explícitas y parámetros de protocolo extendido.
- `PgTenantAuth`: análisis de inicio de sesión y admisión de conexiones basados en `TenantPlane`. Enruta según el orden: TLS SNI, parámetro `tenant`, `user@tenant`, inquilino predeterminado; y aplica los límites de número de conexiones a los tres niveles —inquilino, base de datos y rol— mediante `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementa `SqlSessionSpi`, para que `pg/server` pueda controlarla directamente a través de una conexión PG Wire.
- `EmbedReplBackend`: implementa `ReplBackend` de `pg/repl`; los slots y el nivel de agua de la instantánea se gestionan mediante transacciones optimistas de Percolator con compare-and-put atómico, y el flujo de cambios proviene del CDC del mismo keyspace.
- `UsageFlushMsg`: fragmento de facturación de `Copy`, enviado desde el núcleo de trabajo al núcleo de Infra a través de `hio::chan`.

## Control de características

La característica `pg` habilita la cadena completa de ejecución SQL, Tier-2, búsqueda de texto completo y particionamiento, e incluye dependencias como `sql/*`, `anydb_fts`, `anydb_partition`; `mariadb`, `oracle` y `valkey` actualmente solo registran sus descriptores `EngineModuleSpi` respectivos, sin introducir la pila SQL.

Si solo se necesitan motores no PostgreSQL, puede usarse `--no-default-features --features valkey` (o `mariadb`, `oracle`): la capa embebida solo expone configuración, descriptores de módulo, métricas en tiempo de ejecución y fragmentos de facturación; los tipos SQL como `AnyDbInstance`, `EmbedSqlSession` no participan en la compilación.

## Configuración

`AnyDbConfig` cubre keyspace, selección de núcleos, work_mem, 9 ajustes de TiKV, compresión gRPC, caché de AutoID, TLS, volcado de facturación y marcador de posición de la capa fría. Si `pd_endpoint_li` está vacío, se usa un clúster mock determinista dentro del proceso; si no está vacío, se conecta a PD, analiza o crea el keyspace, descubre los stores y establece un cliente TiKV real.

`tls_mode_explicit` registra si el modo fue dado explícitamente por el operador: solo el modo inferido se eleva a `allow` cuando los certificados están completos; `disabled` explícito permanece sin cambios. `auto_create_keyspace` controla si se crea el keyspace cuando falta.

Restricciones clave:

- `default_tenant_timeout` es solo una plantilla del período de creación para `CREATE TENANT`; el valor predeterminado `0` significa sin límite; en tiempo de ejecución no existe ningún límite superior global de timeout.
- El timeout de sesión toma el mínimo no nulo entre las cuatro capas: inquilino, base de datos, rol y sesión; `SET ... = 0` o un valor excesivo no pueden superar el límite no nulo de la capa superior.
- `autoid` por defecto: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` por defecto: `None`.

## Semántica de ejecución de sentencias

- Una `SimpleQuery` puede contener varias sentencias: `execute_simple` las ejecuta una a una según los límites de sentencia indicados por el analizador, devuelve la salida de cada una y se detiene en el primer fallo. Un fallo dentro de una transacción explícita revierte la transacción actual y la lleva al estado `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` mantienen la profundidad de los puntos de guardado dentro de la transacción actual; su uso fuera de transacción devuelve `25P01`; `BEGIN ISOLATION LEVEL ...` inicia la transacción con el nivel de aislamiento solicitado; el write skew en transacciones serializadas se rechaza al commit mediante verificación de predicados y devuelve `40001`.
- Un Portal pendiente materializa todas las filas y las almacena en caché en el primer `Execute`; los `Execute` posteriores solo rebanan por desplazamiento, sin reejecutar DML. El timeout se verifica antes del bind.
- Un CTE que modifica datos ejecuta primero `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializa las filas devueltas como relación `VALUES` y luego ejecuta la sentencia principal; no se admiten CTE modificadores sin `RETURNING`. Bajo una transacción implícita, la sentencia completa se confirma dentro de la misma transacción.
- Los cursores SQL se materializan dentro de una transacción mediante `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` admiten `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` y `BACKWARD`; `CLOSE` cierra uno o todos los cursores. Al confirmar o revertir, se cierran los cursores que no estén en posesión de ninguna transacción; `WITH HOLD` devuelve `0A000`.
- El tiempo de sentencia de `now()`, `current_timestamp` y similares se mantiene coherente entre todas las filas y expresiones de la misma sentencia.
- Las operaciones DML sin `RETURNING` siguen generando `INSERT 0 N`, `UPDATE N` y `DELETE N` según el número real de filas afectadas.
- `ON CONFLICT DO UPDATE` parte de la fila conflictiva y solo sobrescribe las columnas de `SET`; `EXCLUDED` y las columnas de la tabla de destino pueden participar simultáneamente en expresiones. Al activar `anydb.on_conflict_defer_autoid`, primero se detectan los conflictos de clave primaria e índices únicos y luego se asigna el AutoID; si la escritura falla, se revierte la última asignación. Si dentro del mismo comando se alcanza un segundo hit sobre el mismo objetivo de conflicto, se devuelve `21000`. `DO UPDATE`, `DO SELECT` y `MERGE` incluyen, respectivamente, los mensajes originales de PostgreSQL.

## Capacidades de nivel 2

`SessionHandle` procesa un conjunto de sentencias extendidas antes del planificador:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` y `SELECT func()` sin parámetros se compilan y ejecutan mediante `anydb_plpgsql`. El host actual solo ejecuta el flujo de control, las asignaciones, `RAISE` y las expresiones; cualquier SQL incrustado en el cuerpo de una función devuelve `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` registra los descriptores de `anydb_trigger`. Antes y después de `INSERT`/`UPDATE`/`DELETE`, se activan una vez los disparadores a nivel de sentencia `BEFORE`/`AFTER` según el evento. Las consultas simples y las consultas extendidas siguen la misma ruta de activación; los disparadores a nivel de fila y las tablas de transición siguen requiriendo el procesamiento por tuberías de filas del ejecutor.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` crea un directorio `anydb_partition`, y `partition_for(table, key)` devuelve la partición física correspondiente.
- `to_tsvector(...) @@ to_tsquery(...)` se evalúa directamente mediante `anydb_fts`. Los parámetros se dividen según las comas del nivel superior; las comas dentro de cadenas no se separan. `LISTEN`/`UNLISTEN`/`NOTIFY` se distribuyen a través de la tabla de escucha de sesiones del motor, y `take_notification_li()` los extrae y entrega. `NOTIFY` solo se entrega al confirmar la transacción; los elementos pendientes se descartan si se revierte la transacción o si la sentencia falla. `rls_visible(table, cmd, ...)` determina la visibilidad de las filas mediante `RlsPolicy`/`RlsPlan`.

## Topología y apagado

`new()` selecciona un núcleo mediante `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Si `pin_cpu_li` no es nulo, se utiliza `Placement::PinList`. Si un contenedor con restricciones rechaza la vinculación a CPU, se conserva el núcleo seleccionado y se registra una advertencia explícita.

`run_topology()` utiliza `hio::run_each` para iniciar `N + 1` hilos vinculados reales. Dentro de cada hilo se llama a `pin_verify`; el núcleo de Infra recopila los `CoreState` de todos los núcleos de trabajo, asigna los puntos finales de recepción derivados de `ChangeWatcher` a los núcleos de trabajo correspondientes, consolida las rebanadas de facturación y avanza los puntos seguros de GC en el clúster real. Cada núcleo de trabajo crea su propio motor y ejecuta el bucle de trabajo proporcionado por el llamador.

El núcleo de Infra gestiona de forma exclusiva la tubería ordenada de CDC del catálogo, la coordinación de GC y la consolidación de la facturación; los núcleos de trabajo no comparten estado de negocio escribible. `CdcPipeline` proyecta los cambios confirmados como `InvalidationKey` compactos, y `ChangeWatcher` los entrega en el orden de confirmación a los procesadores de invalidación del catálogo, los inquilinos, el AutoID y las particiones de cada núcleo de trabajo. Cuando se llena la cola circular de un núcleo de trabajo, los mensajes se fusionan en una única invalidación completa y se vuelven a entregar tras la recuperación, sin suprimir paquetes. El ensamblaje monohilo embebido y `run_topology` utilizan el mismo conjunto de puntos finales de `ChangeWatcher`.

El espacio de instancia única es un marcador atómico a nivel de proceso: una segunda instancia del mismo proceso devuelve `Error::DuplicateInstance`, y el marcador se libera tras la destrucción de la primera instancia. `shutdown()` detiene la recepción de trabajo y libera dicho marcador, sin dejar manejadores residuales.
