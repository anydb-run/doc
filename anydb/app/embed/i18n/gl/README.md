# anydb

`anydb` é o crate de motor embebido de anydb: monta dentro do proceso «un núcleo Infra/CDC/GC + N núcleos de traballo SQL», chama directamente ao catálogo, ao executor e ao cliente de TiKV e omite a codificación e descodificación de PostgreSQL Wire.

Resolve dous tipos de problemas:

- As aplicacións ou as probas necesitan executar no mesmo proceso un motor SQL real multinquilino, sen introducir sobrecargas de rede nin de protocolo;
- O proceso de fondo `anydbd` necesita unha base de tempo de execución reutilizable: a selección de núcleos, a vinculación, a difusión de obsolescencia entre núcleos, a agregación de facturación e o peche elegante concéntranse todos aquí.

## Comezo rápido

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // engade 1 núcleo Infra máis, para un total de 3 núcleos
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` dispón dun único espazo para instancias no hilo actual. Unha nova creación devolve `Error::DuplicateInstance`; unha vez destruída a primeira instancia, pódese crear outra.

## Tipos principais

- `AnyDbInstance`: posúe un núcleo Infra e `worker_core_cnt` núcleos de traballo; encárgase da selección de núcleos, da difusión ordenada de obsolescencia de CDC, da facturación e das colas de control.
- `SessionHandle`: manexo SQL embebido `!Send` vinculado ao reactor actual. As instrucións execútanse mediante `anydb_parser -> anydb_plan -> anydb_exec`, as táboas virtuais sínteseanse con `anydb_sysview` e `EXPLAIN` renderízase con `anydb_gen`; admite JOIN de varias táboas, `WHERE`, agregacións, funcións de xanela, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transaccións explícitas e parámetros de protocolo estendido.
- `PgTenantAuth`: análise de inicio de sesión e autorización de conexión baseada en `TenantPlane`. Enruta segundo a orde do SNI de TLS, o parámetro `tenant`, `user@tenant` e o inquilino predeterminado, e aplica os límites de conexión nos tres niveis de inquilino, base de datos e rol mediante `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementa `SqlSessionSpi` para que `pg/server` o poida conducir directamente sobre unha conexión PG Wire.
- `EmbedReplBackend`: implementa `ReplBackend` de `pg/repl`; a posición dos slots e o nivel de auga das instantáneas fánse mediante transaccións optimistas de Percolator como compare-and-put atómico, e o fluxo de cambios procede do CDC do mesmo keyspace.
- `UsageFlushMsg`: fragmento de facturación de `Copy`, enviado do núcleo de traballo ao núcleo Infra a través de `hio::chan`.

## Control de características

A característica `pg` activa a cadea completa de execución SQL, Tier-2, busca de texto completo e capacidade de partición, e arrastra dependencias como `sql/*`, `anydb_fts`, `anydb_partition`; `mariadb`, `oracle` e `valkey` actualmente só rexistran os seus respectivos descritores `EngineModuleSpi`, sen introducir a pila SQL.

Cando só se precisen motores non PostgreSQL, pódese usar `--no-default-features --features valkey` (ou `mariadb`, `oracle`): a capa de inserción só expón configuración, descritores de módulo, métricas en tempo de execución e fragmentos de facturación; os tipos SQL como `AnyDbInstance` e `EmbedSqlSession` non participan na compilación.

## Configuración

`AnyDbConfig` abrangue keyspace, selección de núcleos, work_mem, axuste de TiKV 9, compresión gRPC, caché de AutoID, TLS, escritura de facturación e marcador de posición da capa fría. Se `pd_endpoint_li` está baleiro, úsase un clúster mock determinista dentro do proceso; se non está baleiro, conéctase a PD, resólvese ou créase o keyspace, descúbrense os store e establécese un cliente TiKV real.

`tls_mode_explicit` rexistra se o modo foi dado explicitamente polo operador: só o modo inferido se eleva a `allow` cando os certificados estean completos; `disabled` explícito mantense sen cambios. `auto_create_keyspace` controla se se crea o keyspace cando este non existe.

Restricións clave:

- `default_tenant_timeout` é só un modelo do período de creación de `CREATE TENANT`; o valor por defecto `0` indica sen límite; en tempo de execución non hai ningún límite global ríxido de tempo de espera.
- O tempo de espera da sesión calcúlase tomando o mínimo non nulo entre as catro capas: inquilino, base de datos, rol e sesión; nin `SET ... = 0` nin valores extremadamente grandes poden superar o límite non nulo dunha capa superior.
- `autoid` ten por defecto `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` ten por defecto `None`.

## Semántica de execución de sentenzas

- Unha `SimpleQuery` pode contener varias sentenzas: `execute_simple` execútaa unha a unha segundo os límites de sentenza fornecidos polo analizador, devolve a saída de cada sentenza e detense no primeiro fallo. Un fallo dentro dunha transacción explícita revoga a transacción actual e pasa ao estado `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` manteñen a profundidade dos puntos de garda dentro da transacción actual; o seu uso fóra dunha transacción devolve `25P01`; `BEGIN ISOLATION LEVEL ...` abre a transacción co nivel de illamento solicitado; a sesgo de escritura en transaccións serializadas rexeitase no momento do commit mediante validación de predicado e devolve `40001`.
- Un Portal pendente materializa todas as filas na primeira `Execute` e gardaas en caché; as `Execute` posteriores só fan un corte segundo o desprazamento, sen reprozar DML. O tempo de espera compróbase antes da vinculación.
- Os CTE que modifican datos executan primeiro `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializan as filas devoltas como unha relación `VALUES` antes de executar a sentenza principal; non se admiten CTE modificadores sen `RETURNING`. Nunha transacción implícita, a sentenza enteira comítase na mesma transacción.
- Os cursores SQL materialízanse dentro dunha transacción mediante `DECLARE ... CURSOR FOR`; `FETCH`/`MOVE` admiten `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` e `BACKWARD`; `CLOSE` pecha un ou todos os cursores; ao confirmar ou reverter, péchanse os cursores que non se manteñan, e `WITH HOLD` retorna `0A000`.
- `now()`, `current_timestamp` e outras instrucións de tempo manteñen coherencia entre todas as filas e expresións dunha mesma instrución.
- As instrucións DML sen `RETURNING` seguen xerando `INSERT 0 N`, `UPDATE N`, `DELETE N` segundo o número real de filas afectadas.
- `ON CONFLICT DO UPDATE` parte da fila conflictiva e só sobreescribe as columnas de `SET`; tanto `EXCLUDED` como as columnas da táboa de destino poden participar simultaneamente nas expresións. Cando está activada `anydb.on_conflict_defer_autoid`, primeiro detéctanse os conflitos de clave primaria e índices únicos e despois asignase o AutoID; se a escritura falla, revértese a última asignación. Se dentro da mesma instrución se volve alcanzar o mesmo obxectivo conflictivo, devólvese `21000`; `DO UPDATE`, `DO SELECT` e `MERGE` inclúen cada un a mensaxe orixinal de PostgreSQL.

## Capacidades de nivel 2

`SessionHandle` procesa un conxunto de instrucións estendidas antes do planificador:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` e `SELECT func()` sen parámetros compílanse e execútanse mediante `anydb_plpgsql`. O anfitrión actual só executa fluxo de control, asignacións, `RAISE` e expresións; o SQL incrustado no corpo dunha función retorna `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` rexistra os descritores de `anydb_trigger`; antes e despois de `INSERT`/`UPDATE`/`DELETE`, actívase unha vez por evento un desencadeante a nivel de instrución `BEFORE`/`AFTER`. As consultas sinxelas e as consultas estendidas seguen a mesma ruta de desencadeantes; os desencadeantes a nivel de fila e as táboas de transición seguen precisando o encadeamento de filas do executor.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` crea o directorio `anydb_partition`, e `partition_for(table, key)` retorna a partición física correspondente.
- `to_tsvector(...) @@ to_tsquery(...)` evalúase directamente mediante `anydb_fts`; os parámetros divídense segundo as comas do nivel superior, pero as comas dentro das cadeas non se separan. `LISTEN`/`UNLISTEN`/`NOTIFY` distribúense a través da táboa de escucha de sesións do motor, e `take_notification_li()` recólleos e entrégalos. `NOTIFY` só se entrega ao confirmar a transacción; se se reverte ou falla a instrución, descártanse os elementos pendentes. `rls_visible(table, cmd, ...)` determina a visibilidade das filas mediante `RlsPolicy`/`RlsPlan`.

## Topoloxía e apagado

`new()` selecciona un núcleo mediante `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; se `pin_cpu_li` non está baleiro, utilízase `Placement::PinList`. Nos contedores con restricións, se se rexeita vincular unha CPU, mantense o núcleo seleccionado e rexístrase unha advertencia explícita.

`run_topology()` inicia mediante `hio::run_each` os `N + 1` procesos vinculados reais: dentro de cada proceso chámase a `pin_verify`; o núcleo Infra recolle o `CoreState` de cada núcleo de traballo, entrega os puntos finais de recepción separados por `ChangeWatcher` aos núcleos de traballo correspondentes, consolida as fatias de facturación e avanza os puntos seguros de GC no clúster real. Cada núcleo de traballo crea o seu propio motor e executa o bucle de traballo proporcionado polo chamador.

O núcleo Infra xestiona de forma exclusiva o encadeamento ordenado de CDC do catálogo, a coordinación de GC e a consolidación da facturación; os núcleos de traballo non comparten estado operativo escribible. `CdcPipeline` proxecta os cambios confirmados como `InvalidationKey` compactos, e `ChangeWatcher` entrégalos por orde de confirmación aos procesadores de invalidación do catálogo, dos inquilinos, do AutoID e das particións de cada núcleo de traballo. Cando se enche a cola circular dun núcleo de traballo, combínase todo nunha única invalidación completa e, tras a recuperación, volven entregarse os elementos sen perda silenciosa de paquetes. A montaxe embebida de folla única e `run_topology` utilizan o mesmo conxunto de puntos finais de `ChangeWatcher`.

O espazo de instancia única é un marcador atómico a nivel de proceso: unha segunda instancia do mesmo proceso retorna `Error::DuplicateInstance`, e a primeira instancia libérao ao destruírse. `shutdown()` deixa de recibir traballo e libera este marcador, sen deixar manillares residuais.
