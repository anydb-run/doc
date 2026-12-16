# anydb

`anydb` és el crate del motor integrat per a anydb: combina «un nucli Infra/CDC/GC + N nuclis treballador SQL» dins del mateix procés, cridant directament el catàleg, l'executor i el client de TiKV, i evitant la codificació/descodificació de PostgreSQL Wire.

Aborda dues categories de problemes:

- Les aplicacions o les proves necessiten executar un motor SQL real multiorganització dins del mateix procés, sense càrregues de xarxa ni de protocol;
- El dimoni `anydbd` necessita una base d'execució reutilitzable: la selecció de nuclis, l'enllaç, la difusió d'invalidació entre nuclis, l'agregació de facturació i l'apagada controlada queden centralitzades aquí.

## Inici ràpid

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // afegeix 1 nucli Infra, 3 nuclis en total
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` disposa d'un únic espai d'instància per fil. La creació duplicada retorna `Error::DuplicateInstance`; l'instància es pot tornar a crear després que la primera s'elimini.

## Tipus de nucli

- `AnyDbInstance`: gestiona el nucli Infra i `worker_core_cnt` nuclis treballador; és responsable de la selecció de nuclis, de la difusió ordenada d'invalidació CDC, de la facturació i de les cues de control.
- `SessionHandle`: un manipulador SQL integrat `!Send` vinculat al reactor actual. Les instruccions s'executen mitjançant `anydb_parser -> anydb_plan -> anydb_exec`; les taules virtuals les sintetitza `anydb_sysview` i `EXPLAIN` el renderitza `anydb_gen`. Admet JOIN de múltiples taules, `WHERE`, agregació, funcions de finestra, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transaccions explícites i paràmetres de protocol estesos.
- `PgOrgAuth`: resol l'autenticació d'inici de sessió i admet les connexions segons `OrgPlane`; enruta seguint l'ordre TLS SNI, el paràmetre `org`, `user@org` i l'organització predeterminada, i aplica els límits de connexió a nivell d'organització, base de dades i rol mitjançant `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementa `SqlSessionSpi`, cosa que permet que `pg/server` el controli directament a través de connexions PG Wire.
- `EmbedReplBackend`: implementa `ReplBackend` de `pg/repl`; les ranures i els marcs d'aigua de les instantànies utilitzen transaccions Percolator optimistes per a operacions atòmiques de comparació i inserció, i el flux de canvis s'obté del CDC del mateix espai de claus.
- `UsageFlushMsg`: una porció de facturació `Copy` enviada des dels nuclis treballadors al nucli Infra mitjançant `hio::chan`.

## Portes de funcionalitats

La funció `pg` habilita la cadena d'execució SQL completa, Tier-2, la cerca de text complet i les capacitats de particionament, incorporant dependències com `sql/*`, `anydb_fts` i `anydb_partition`; `mariadb`, `oracle` i `valkey` actualment només registren els seus respectius descriptors `EngineModuleSpi` sense incorporar la pila SQL.

Quan només cal un motor no-PostgreSQL, utilitzeu `--no-default-features --features valkey` (o bé `mariadb`, `oracle`): en aquest cas, la capa integrada només exposa la configuració, els descriptors de mòdul, les mètriques d'execució i les rebanades de facturació, mentre que els tipus SQL com `AnyDbInstance` i `EmbedSqlSession` queden exclosos de la compilació.

## Configuració

`AnyDbConfig` inclou la keyspace, la selecció de nuclis, work_mem, l'ajust de TiKV 9, la compressió gRPC, la memòria cau d'AutoID, TLS, el buidat de facturació i els llocs reservats per a la capa freda. Quan `pd_endpoint_li` és buida, s'utilitza un clúster simulat determinista dins del procés; quan no és buida, es connecta a PD, resol o crea la keyspace, descobreix els emmagatzemaments i estableix un client real de TiKV.

`tls_mode_explicit` registra si el mode va ser especificat explícitament per l'operador: només un mode inferit es promociona a `allow` quan hi ha certificats disponibles, mentre que un `disabled` explícit es manté inalterat. `auto_create_keyspace` controla si cal crear la keyspace quan aquesta no existeix.

Restricions clau:

- `default_org_timeout` és només una plantilla en el moment de la creació per a `CREATE ORG`; el valor per defecte `0` significa sense límit. No hi ha cap límit dur global de temps d'espera en temps d'execució.
- El temps d'espera de la sessió es determina prenent el mínim no nul entre els nivells d'organització, base de dades, rol i sessió; `SET ... = 0` o un valor excessivament gran no pot anul·lar un límit no nul d'un nivell superior.
- Valors per defecte d'`autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` té com a valor per defecte `None`.

## Semàntica de l'execució d'instruccions

- Una `SimpleQuery` pot contenir múltiples instruccions: `execute_simple` les executa una per una en els límits proporcionats pel parser, retorna la sortida de cada instrucció i s'atura davant del primer error. Un error dins d'una transacció explícita reverteix la transacció actual i entra en l'estat `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` mantenen la profunditat dels punts de guardat dins de la transacció actual; utilitzar-los fora d'una transacció retorna `25P01`. `BEGIN ISOLATION LEVEL ...` inicia una transacció amb el nivell d'aïllament sol·licitat; el write-skew en transaccions serialitzables es rebutja en el moment de la confirmació mitjançant la validació de predicats i retorna `40001`.
- Un Portal pendent materialitza i emmagatzema a la memòria cau totes les files al primer `Execute`; les crides posteriors a `Execute` només fan un tall per desplaçament i no reproduceixen el DML. Els temps d'espera s'comproven abans de l'enllaçament.
- Les CTE que modifiquen dades executen primer `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materialitzen les files retornades en una relació `VALUES` i, a continuació, executen la instrucció principal; no són admeses CTE modificadores sense `RETURNING`. Sota transaccions implícites, tota la instrucció es confirma dins de la mateixa transacció.
- Els cursor SQL es materialitzen dins d'una transacció mitjançant `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` admeten `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` i `BACKWARD`. `CLOSE` tanca un únic cursor o tots els cursors. Els cursors no retinguts es tanquen en confirmar o revertir la transacció. `WITH HOLD` retorna `0A000`.
- Els marcadors temporals de la instrucció, com ara `now()` i `current_timestamp`, es mantenen coherents en totes les files i expressions dins de la mateixa instrucció.
- El DML sense `RETURNING` continua generant `INSERT 0 N`, `UPDATE N` i `DELETE N` basat en el nombre real de files afectades.
- `ON CONFLICT DO UPDATE` només substitueix les columnes `SET` de la fila en conflicte. Tant `EXCLUDED` com les columnes de la taula objectiu poden participar en expressions. Quan `anydb.on_conflict_defer_autoid` està habilitat, els conflictes de clau primària i d'índex únic es detecten primer, abans d'assignar l'AutoID. Un error d'escriptura reverteix l'última assignació d'AutoID. Un segon conflicte sobre el mateix objectiu de conflicte dins del mateix comandament retorna `21000`. `DO UPDATE`, `DO SELECT` i `MERGE` incorporen cadascun el seu propi missatge d'error natiu de PostgreSQL.

## Capacitats de nivell 2

`SessionHandle` processa un conjunt d'instruccions d'extensió abans que el planificador:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` i `SELECT func()` sense paràmetres es compilen i s'executen mitjançant `anydb_plpgsql`. L'host actual només executa flux de control, assignacions, `RAISE` i expressions. L'SQL incrustat al cos d'una funció retorna `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registra descriptors per a `anydb_trigger`. Abans i després d'`INSERT`/`UPDATE`/`DELETE`, els triggers `BEFORE`/`AFTER` a nivell d'instrucció s'activen una vegada per esdeveniment. Els protocols de consulta simple i estès comparteixen el mateix camí dels triggers. Els triggers a nivell de fila i de taula de transició encara requereixen el pipeline de files de l'executor.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` crea un directori `anydb_partition`. `partition_for(table, key)` retorna la partició física corresponent.
- `to_tsvector(...) @@ to_tsquery(...)` s'avalua directament mitjançant `anydb_fts`. Els paràmetres es divideixen per les comes de nivell superior. Les comes dins de cadenes no es divideixen. `LISTEN`/`UNLISTEN`/`NOTIFY` es distribueixen a través de la taula d'escolta de sessió del motor. `take_notification_li()` recupera i lliura les notificacions. `NOTIFY` es lliura només en el commit de la transacció. Els elements pendents es descarten en cas de rollback o d'error d'una instrucció. `rls_visible(table, cmd, ...)` determina la visibilitat de les files mitjançant `RlsPolicy`/`RlsPlan`.

## Topologia i aturada

`new()` selecciona un nucli mitjançant `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Quan `pin_cpu_li` no és buit, s'utilitza `Placement::PinList`. Si la vinculació de CPU es rebutja en un contenidor restringit, es manté el nucli seleccionat i es registra un únic avís explícit.

`run_topology()` utilitza `hio::run_each` per llançar els `N + 1` fils vinculats reals. Cada fil crida internament `pin_verify`. El nucli d'Infra recull `CoreState` de tots els nuclis de treball, lliura els punts de recepció dividits de `ChangeWatcher` als nuclis de treball corresponents, finalitza les porcions de facturació i avança els punts segurs de GC al clúster real. Cada nucli de treball construeix el seu propi motor i executa el bucle de treball proporcionat pel cridador.

El nucli d'Infra és l'únic propietari exclusiu del pipeline CDC del catàleg ordenat, de la coordinació de GC i de la finalització de la facturació. Els nuclis treballadors no comparteixen cap estat empresarial escriptible. `CdcPipeline` projecta els canvis confirmats en entrades compactes de `InvalidationKey`. `ChangeWatcher` els lliura, segons l'ordre de confirmació, als gestors d'invalidació de catàleg, organització, AutoID i particions de cada nucli treballador. Quan la cua circular d'un nucli treballador és plena, les actualitzacions es combinen en una invalidació completa única i es lliuren després de la recuperació, sense pèrdues silencioses. El muntatge integrat d'un sol fil i `run_topology` comparteixen els mateixos punts d'extrem de `ChangeWatcher`.

L'espai singleton és una bandera atòmica a nivell de procés. Una segona instància al mateix procés retorna `Error::DuplicateInstance`. La bandera s'allibera un cop es destrueix la primera instància. `shutdown()` deixa d'acceptar feina i allibera la bandera. No es generen cap manejador residual.
