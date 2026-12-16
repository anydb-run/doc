# anydb

`anydb` é a caixa de ferramentas do motor integrado para anydb: monta "un núcleo Infra/CDC/GC + N núcleos de traballadores SQL" dentro do mesmo proceso, chamando directamente ao catálogo, ao executor e ao cliente de TiKV, evitando a codificación/descodificación de PostgreSQL Wire.

Resolve dúas categorías de problemas:

- As aplicacións ou as probas necesitan executar un motor SQL real multiorg no mesmo proceso sen incurrir en sobrecarga de rede ou de protocolo;
- O demonio `anydbd` necesita unha subestrutura de tempo de execución reutilizable: a selección de núcleos, a vinculación, a difusión de invalidacións entre núcleos, a agregación de facturación e o peche graza están centralizados aquí.

## Inicio rápido

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // engade 1 núcleo Infra, 3 núcleos en total
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` dispón dun único espazo para instancias por fío. A creación duplicada devolve `Error::DuplicateInstance`; a instancia pode recrearse despois de que se elimine a primeira.

## Tipos de núcleo

- `AnyDbInstance`: posúe o núcleo Infra e `worker_core_cnt` núcleos de traballadores; encárgase da selección de núcleos, da difusión ordenada de invalidacións CDC, da facturación e das colas de control.
- `SessionHandle`: un manexo SQL integrado `!Send` vinculado ao reactor actual. As instrucións execútanse mediante `anydb_parser -> anydb_plan -> anydb_exec`; as táboas virtuais son sintetizadas por `anydb_sysview` e `EXPLAIN` é renderizado por `anydb_gen`. Admite JOINs entre varias táboas, `WHERE`, agregación, funcións de xanela, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transaccións explícitas e parámetros estendidos do protocolo.
- `PgOrgAuth`: resolución de inicios de sesión e admisión de conexións baseada en `OrgPlane`, con enrutamento segundo a orde de TLS SNI, o parámetro `org`, `user@org` e a org por defecto, e aplicando límites de conexión a nivel de org/base de datos/rol mediante `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementa `SqlSessionSpi`, permitindo que `pg/server` o controle directamente a través de conexións PG Wire.
- `EmbedReplBackend`: implementa `ReplBackend` de `pg/repl`; as ranuras e as marcas de auga das instantáneas empregan transaccións Percolator optimistas para operacións atómicas de comparación e inserción, co fluxo de cambios procedente do CDC do mesmo espazo de claves.
- `UsageFlushMsg`: unha fatia de facturación `Copy` enviada desde os núcleos de traballadores ao núcleo Infra mediante `hio::chan`.

## Portas de características

A característica `pg` activa a cadea completa de execución SQL, Tier-2, a busca de texto completo e as capacidades de particionamento, incorporando dependencias como `sql/*`, `anydb_fts` e `anydb_partition`; `mariadb`, `oracle` e `valkey` actualmente só rexistran os seus respectivos descritores `EngineModuleSpi` sen incorporar a pila SQL.

Cando só se precise un motor distinto de PostgreSQL, utilice `--no-default-features --features valkey` (ou `mariadb`, `oracle`): a capa integrada expón entón unicamente a configuración, os descritores de módulos, as métricas de tempo de execución e as fatias de facturación, mentres que os tipos SQL como `AnyDbInstance` e `EmbedSqlSession` quedan excluídos da compilación.

## Configuración

`AnyDbConfig` abrangue o espazo de claves, a selección do núcleo, `work_mem`, o axuste de TiKV 9, a compresión gRPC, a memoria caché de AutoID, TLS, o vaciado de facturación e os marcadores de posición do nivel frío. Cando `pd_endpoint_li` está baleiro, utilízase un clúster simulado determinista dentro do proceso; cando non está baleiro, conéctase a PD, resólvese ou créase o espazo de claves, descrébanse os almacéns e establécese un cliente TiKV real.

`tls_mode_explicit` rexistra se o modo foi especificado explicitamente polo operador: só un modo inferido se promove a `allow` cando hai certificados dispoñibles, mentres que un `disabled` explícito permanece sen cambios. `auto_create_keyspace` controla se se debe crear o espazo de claves cando este non exista.

Restricións das claves:

- `default_org_timeout` é unicamente unha plantilla no momento da creación para `CREATE ORG`; o valor predeterminado `0` significa que non hai límite. Non existe un límite máximo global de tempo de espera durante o tempo de execución.
- O tempo de espera da sesión determínase tomando o mínimo distinto de cero entre os niveis de organización, base de datos, rol e sesión; `SET ... = 0` ou un valor excesivo non poden substituír un límite superior distinto de cero dun nivel superior.
- Valores predeterminados de `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` ten por defecto `None`.

## Semántica de execución de sentenzas

- Unha `SimpleQuery` pode conter varias instrucións: `execute_simple` execútaas unha por unha nos límites que proporciona o analizador sintáctico, devolve a saída de cada instrución e detense no primeiro fallo. Un fallo dentro dunha transacción explícita revoca a transacción actual e entra no estado `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` manteñen a profundidade do punto de garda dentro da transacción actual; usalos fóra dunha transacción devolve `25P01`. `BEGIN ISOLATION LEVEL ...` inicia unha transacción no nivel de illamento solicitado; o write-skew nas transaccións serializables rexeítase no momento da confirmación mediante a validación de predicados e devolve `40001`.
- Un Portal pendente materialízase e almacena en caché todas as filas na primeira `Execute`; as chamadas seguintes a `Execute` simplemente cortan polo desprazamento e non reproducen o DML. Os tempos de espera compróbanse antes da vinculación.
- As CTE que modifican datos executan primeiro `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializan as filas devoltas nunha relación `VALUES` e despois executan a instrución principal; as CTE modificadoras sen `RETURNING` non se admiten. En transaccións implícitas, a instrución enteira confírmase dentro da mesma transacción.
- Os cursores SQL materialízanse dentro dunha transacción mediante `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` admiten `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` e `BACKWARD`. `CLOSE` pecha un único cursor ou todos os cursores. Os cursores non mantidos péchanse ao confirmar ou revocar. `WITH HOLD` devolve `0A000`.
- As marcas temporais da instrución, como `now()` e `current_timestamp`, manteñense coherentes entre todas as filas e expresións dentro da mesma instrución.
- O DML sen `RETURNING` segue xerando `INSERT 0 N`, `UPDATE N` e `DELETE N` baseado no número real de filas afectadas.
- `ON CONFLICT DO UPDATE` substitúe unicamente as columnas `SET` da fila conflictiva. Tanto as columnas de `EXCLUDED` como as da táboa de destino poden participar nas expresións. Cando está activado `anydb.on_conflict_defer_autoid`, os conflitos de clave primaria e de índice único détectanse antes de que se asigne o AutoID. Un fallo de escritura revoca a última asignación de AutoID. Un segundo impacto no mesmo obxectivo de conflito dentro do mesmo comando devolve `21000`. `DO UPDATE`, `DO SELECT` e `MERGE` inclúen cada un a súa propia mensaxe de erro nativa de PostgreSQL.

## Capacidades de nivel 2

`SessionHandle` procesa un conxunto de instrucións de extensión antes do planificador:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` e `SELECT func()` sen parámetros son compilados e executados por `anydb_plpgsql`. O host actual executa só o fluxo de control, as asignacións, `RAISE` e as expresións. O SQL incorporado nun corpo de función devolve `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` rexistra descritores para `anydb_trigger`. Antes e despois de `INSERT`/`UPDATE`/`DELETE`, os disparadores a nivel de instrución `BEFORE`/`AFTER` actúan unha vez por evento. Os protocolos de consulta sinxela e estendida comparten a mesma ruta de disparadores. Os disparadores a nivel de fila e de táboas de transición seguen a requerir a canalización de filas do executor.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` crea un directorio `anydb_partition`. `partition_for(table, key)` devolve a partición física correspondente.
- `to_tsvector(...) @@ to_tsquery(...)` é avaliado directamente por `anydb_fts`. Os parámetros divídense segundo as comas de nivel superior. As comas dentro de cadenas non se dividen. `LISTEN`/`UNLISTEN`/`NOTIFY` despáchanse a través da táboa de escoita de sesións do motor. `take_notification_li()` obtén e entrega as notificacións. `NOTIFY` só se entrega na confirmación da transacción. Os elementos pendentes descártanse nunha reversión ou nun fallo de instrución. `rls_visible(table, cmd, ...)` determina a visibilidade das filas mediante `RlsPolicy`/`RlsPlan`.

## Topoloxía e peche

`new()` selecciona un núcleo mediante `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Cando `pin_cpu_li` non está baleiro, úsase `Placement::PinList`. Se a vinculación á CPU se rexeita nun contenedor restrinxido, consérvase o núcleo seleccionado e rexístrase un único aviso explícito.

`run_topology()` utiliza `hio::run_each` para lanzar os `N + 1` fíos vinculados reais. Cada fío chama internamente a `pin_verify`. O núcleo Infra recolle `CoreState` de todos os núcleos de traballo, entrega os extremos de recepción separados de `ChangeWatcher` aos núcleos de traballo correspondentes, finaliza as fatias de facturación e avanza os puntos seguros de GC no clúster real. Cada núcleo de traballo constrúe o seu propio motor e executa o bucle de traballo proporcionado polo chamador.

O núcleo Infra posúe en exclusiva a canalización CDC do catálogo ordenado, a coordinación de GC e a finalización da facturación. Os núcleos traballadores non comparten estado empresarial gravable. `CdcPipeline` proxecta os cambios confirmados en entradas compactas de `InvalidationKey`. `ChangeWatcher` entrégaos por orde de confirmación ao catálogo, á organización, ao AutoID e aos xestores de invalidación de partición de cada núcleo traballador. Cando a cola circular dun núcleo traballador está chea, as actualizacións combínanse nunha única invalidación completa e entréganse tras a recuperación, sen perdas silenciosas. O ensamblaxe incorporado de un único fío e `run_topology` comparten os mesmos puntos finais de `ChangeWatcher`.

O espazo singleton é unha bandeira atómica a nivel de proceso. Unha segunda instancia no mesmo proceso devolve `Error::DuplicateInstance`. A bandeira libérase tras destruír a primeira instancia. `shutdown()` deixa de aceptar traballo e libera a bandeira. Non se xeran manexadores residuais.
