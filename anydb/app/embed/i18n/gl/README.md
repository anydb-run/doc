# anydb

`anydb` é a crate do motor embebido de anydb: monta dentro do proceso "un núcleo Infra/CDC/GC + N núcleos de traballo SQL", chama directamente o directorio, o executor e o cliente TiKV, e omite a codificación/descodificación de PostgreSQL Wire.

Resolve dúas categorías de problemas:

- A aplicación ou as probas precisan executar no mesmo proceso un motor SQL real multinquilino, sen asumir a sobrecarga da rede nin do protocolo;
- O demonio `anydbd` precisa unha base de tempo de execución reutilizable: a selección de núcleos, a vinculación, a difusión de fallos entre núcleos, a agregación da facturación e o apagado elegante concéntranse nela.

## Inicio rápido

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // engade 1 núcleo Infra, para un total de 3 núcleos
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` dispón dun único espazo para instancias por fío. As creacións duplicadas devolverán `Error::DuplicateInstance`; só se poderá crear de novo despois de que se libere a primeira instancia.

## Tipos de núcleo

- `AnyDbInstance`: posúe un núcleo Infra e `worker_core_cnt` núcleos de traballo; encárgase da selección de núcleos, da difusión ordenada de fallos de CDC, da facturación e da cola de control.
- `SessionHandle`: manexo SQL embebido `!Send` vinculado ao Reactor actual. As instrucións execútanse mediante `anydb_parser -> anydb_plan -> anydb_exec`; as táboas virtuais síntese con `anydb_sysview` e `EXPLAIN` renderízase con `anydb_gen`. Admite JOIN entre varias táboas, `WHERE`, agregación, funcións de xanela, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transaccións explícitas e parámetros de protocolo estendidos.
- `PgOrgAuth`: análise de inicio de sesión e autorización de conexión baseada en `OrgPlane`. Enruta segundo a orde TLS SNI, parámetro `org`, `user@org` e inquilino predeterminado, e impón mediante `SYS_CONN_LEASE` restricións de conexión a nivel de inquilino, base de datos e rol.
- `EmbedSqlSession`: implementa `SqlSessionSpi` para que `pg/server` poida conectarse directamente ao controlador mediante PG Wire.
- `EmbedReplBackend`: implementa `ReplBackend` en `pg/repl`; os espazos e os puntos de control das instantáneas empregan transaccións Percolator optimistas para realizar comparacións e substitucións atómicas (CAS), e o fluxo de cambios procede do CDC do mesmo espazo de claves.
- `UsageFlushMsg`: fragmento de facturación de `Copy` que os núcleos de traballo envían ao núcleo Infra mediante `hio::chan`.

## Interruptores de funcionalidade

A funcionalidade `pg` pode activar a cadea completa de execución SQL, Tier-2, busca de texto completo e partición, e introduce dependencias como `sql/*`, `anydb_fts` e `anydb_partition`; pola contra, `mariadb`, `oracle` e `valkey` actualmente só rexistran os seus respectivos descritores `EngineModuleSpi` e non introducen a pila SQL.

Cando só se precise un motor distinto de PostgreSQL, empregue `--no-default-features --features valkey` (ou `mariadb` ou `oracle`): nese caso, a capa embebida só expón a configuración, os descritores de módulo, as métricas de tempo de execución e os fragmentos de facturación, mentres que os tipos SQL como `AnyDbInstance` e `EmbedSqlSession` non se compilan.

## Configuración

`AnyDbConfig` abrangue o espazo de claves, a selección de núcleos, a memoria de traballo, o axuste de TiKV 9, a compresión gRPC, a caché de AutoID, TLS, a descarga da facturación e os marcadores de posición de almacenamento en frío. Cando `pd_endpoint_li` está baleiro, emprégase unha simulación determinista do clúster dentro do proceso; cando non o está, conéctase a PD, analiza ou crea o espazo de claves, descobre os nodos de almacenamento e establece un cliente TiKV real.

`tls_mode_explicit` serve para rexistrar se o operador especificou explicitamente este modo: cando hai certificados dispoñibles, só o modo deducido ascende a `allow`, mentres que o `disabled` especificado explicitamente permanece sen cambios. `auto_create_keyspace` controla se se crea automaticamente o espazo de claves cando falta.

Restricións das claves:

- `default_org_timeout` só serve como modelo durante a creación con `CREATE ORG`; o valor predeterminado `0` indica que non hai límite. No tempo de execución non existe un límite máximo global e estrito de tempo de espera.
- O tempo de espera das sesións determínase polo valor non nulo máis pequeno entre os niveis de organización, base de datos, rol e sesión; `SET ... = 0` ou un valor excesivamente grande non poden substituír un límite non nulo dun nivel superior.
- Valores predeterminados de `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768` e `max_step_i32 = 4096`.
- `cold_store` é `None` por defecto.

## Semántica de execución de sentenzas

- `SimpleQuery` pode incluír varias instrucións: `execute_simple` execútaas unha a unha segundo os límites proporcionados polo analizador, devolve a saída de cada instrución e detense ante o primeiro fallo. Un fallo dentro dunha transacción explícita revoca a transacción corrente e entra no estado `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` manteñen a profundidade dos puntos de gardado dentro da transacción corrente; usalos fóra dunha transacción devolve `25P01`. `BEGIN ISOLATION LEVEL ...` inicia unha transacción co nivel de illamento solicitado; as desviacións de escritura nas transaccións serializables rexeítanse na confirmación mediante comprobacións de predicado e devolven `40001`.
- Os Portais pendentes materialízanse e almacénanse en caché todas as filas durante o primeiro `Execute`; as chamadas posteriores a `Execute` só recortan os resultados segundo o desprazamento, sen volver executar DML. Os tempos de espera compróbanse antes da vinculación.
- Os CTE que modifican datos executan primeiro `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` e materializan as filas devoltas como unha relación `VALUES`; despois executan a instrución principal. Non se admiten CTE modificadores sen `RETURNING`. Nunha transacción implícita, toda a instrución confírmase na mesma transacción.
- Os cursores SQL materialízanse dentro dunha transacción mediante `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` admiten `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` e `BACKWARD`. `CLOSE` pecha un cursor individual ou todos os cursores. Os cursores que non estean en posesión péchanse ao confirmar ou reverter a transacción. `WITH HOLD` retorna `0A000`.
- As marcas temporais das sentenzas (como `now()` e `current_timestamp`) permanecen consistentes entre todas as filas e expresións da mesma sentenza.
- As sentenzas DML sen `RETURNING` seguen xerando `INSERT 0 N`, `UPDATE N` e `DELETE N` segundo o número real de filas afectadas.
- `ON CONFLICT DO UPDATE` só sobreescribe as columnas da cláusula `SET` cos valores das filas en conflito. Tanto as columnas de `EXCLUDED` como as da táboa de destino poden participar no cálculo das expresións. Cando está activada `anydb.on_conflict_defer_autoid`, primeiro compróbanse os conflitos de claves primarias e índices únicos e, despois, asígnase o AutoID. Se a escritura falla, revértese a última asignación de AutoID. O segundo acerto sobre o mesmo obxectivo de conflito dentro do mesmo comando retorna `21000`. `DO UPDATE`, `DO SELECT` e `MERGE` inclúen, respectivamente, as mensaxes de erro nativas de PostgreSQL.

## Capacidades secundarias

`SessionHandle` procesa un conxunto de sentenzas estendidas antes do planificador:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` e `SELECT func()` sen parámetros son compilados e executados por `anydb_plpgsql`. O anfitrión actual só executa o fluxo de control, as asignacións, `RAISE` e as expresións. O SQL incrustado no corpo dunha función retorna `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` rexistra descritores para `anydb_trigger`. Antes e despois de `INSERT`/`UPDATE`/`DELETE`, os disparadores `BEFORE`/`AFTER` a nivel de sentenza actívanse unha vez por cada evento. O protocolo de consultas sinxelas e o protocolo de consultas estendidas comparten a mesma ruta de disparadores. Os disparadores a nivel de fila e os disparadores de táboas de transición aínda requiren o soporte de canalización de filas do executor.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` crea un directorio `anydb_partition`. `partition_for(table, key)` retorna a partición física correspondente.
- `to_tsvector(...) @@ to_tsquery(...)` evalúase directamente mediante `anydb_fts`. Os parámetros sepáranse por comas a nivel superior; as comas dentro das cadeas non se consideran separadores. `LISTEN`/`UNLISTEN`/`NOTIFY` distribúense mediante a táboa de escucha de sesións do motor. `take_notification_li()` recupera e entrega as notificacións. `NOTIFY` só se entrega ao confirmar a transacción. Os elementos pendentes descártanse se se reverter a transacción ou se a sentenza falla. `rls_visible(table, cmd, ...)` determina a visibilidade das filas mediante `RlsPolicy`/`RlsPlan`.

## Topoloxía e peche

`new()` selecciona un núcleo mediante `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Se `pin_cpu_li` non está baleiro, utilízase `Placement::PinList`. Se a vinculación de CPU rexeitase nun contenedor restrinxido, consérvase o núcleo seleccionado e rexístrase unha mensaxe de advertencia explícita.

`run_topology()` inicia os `N + 1` núcleos vinculados reais mediante `hio::run_each`. Dentro de cada núcleo chámase a `pin_verify`. O núcleo de infraestrutura recolle `CoreState` de todos os núcleos de traballo, entrega os puntos finais de recepción derivados de `ChangeWatcher` aos núcleos de traballo correspondentes, completa as fatias de facturación e avanza os puntos seguros de GC no clúster real. Cada núcleo de traballo constrúe o seu propio motor e executa o bucle de traballo proporcionado polo chamador.

O núcleo de infraestrutura xestea de forma exclusiva as canalizacións CDC de directorios ordenados, a coordinación de GC e a liquidación de facturas. Os núcleos de traballo non comparten estados de negocio nos que se poida escribir. `CdcPipeline` proxecta os cambios confirmados como entradas compactas de `InvalidationKey`. `ChangeWatcher` distribúe esas entradas, por orde de confirmación, aos procesadores de invalidez de directorios, organizacións, AutoID e particións de cada núcleo de traballo. Cando a cola circular dun núcleo de traballo se enche, as actualizacións combínanse nunha única notificación de invalidez completa e entreganse tras a recuperación, sen perderse silenciosamente. O ensamblador monofío incrustado comparte o mesmo punto final de `ChangeWatcher` con `run_topology`.

O espazo de inserción singleton é un indicador atómico a nivel de proceso. Se se crea unha segunda instancia no mesmo proceso, devólvese `Error::DuplicateInstance`. Cando se libera a primeira instancia, tamén se elimina este indicador. `shutdown()` deixa de recibir tarefas e libera o indicador, sen deixar ningún manexo residual.
