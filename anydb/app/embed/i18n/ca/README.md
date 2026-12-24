# anydb

`anydb` és el crate del motor integrat d'anydb: ensambla dins del procés «un nucli Infra/CDC/GC + N nuclis de treball SQL», crida directament el directori, l'executor i el client de TiKV, i evita la codificació/descodificació de PostgreSQL Wire.

Aborda dues categories de problemes:

- L'aplicació o les proves necessiten executar dins del mateix procés un motor SQL real multinquilí, sense assumir la sobrecàrrega de xarxa ni del protocol;
- El dimoni `anydbd` necessita una base d'execució reutilitzable: l'elecció dels nuclis, l'associació, la difusió de fallades entre nuclis, l'agregació de la facturació i l'apagada elegant es concentren aquí.

## Inici ràpid

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Afegeix 1 nucli Infra, per un total de 3 nuclis
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` només disposa d'una ranura d'instància per fil. Les creacions duplicades retornaran `Error::DuplicateInstance`; només es podrà tornar a crear després que s'alliberi la primera instància.

## Tipus de nucli

- `AnyDbInstance`: disposa d'un nucli Infra i de `worker_core_cnt` nuclis de treball; és responsable de l'elecció dels nuclis, de la difusió ordenada de fallades CDC, de la facturació i de la cua de control.
- `SessionHandle`: un mànec SQL integrat `!Send` associat al Reactor actual. Les instruccions s'executen mitjançant `anydb_parser -> anydb_plan -> anydb_exec`; les taules virtuals són sintetitzades per `anydb_sysview`, i `EXPLAIN` és renderitzat per `anydb_gen`. Admet JOIN de múltiples taules, `WHERE`, agregació, funcions de finestra, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transaccions explícites i paràmetres de protocol extens.
- `PgOrgAuth`: anàlisi d'inici de sessió i admissió de connexions basada en `OrgPlane`; enruta segons l'ordre TLS SNI, el paràmetre `org`, `user@org` i el tenant predeterminat, i imposa restriccions de connexió a nivell de tenant, base de dades i rol mitjançant `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementa `SqlSessionSpi` perquè `pg/server` es pugui connectar directament al controlador mitjançant PG Wire.
- `EmbedReplBackend`: implementa `ReplBackend` dins de `pg/repl`; les ranures i els punts de control de les instantànies utilitzen transaccions Percolator optimistes per realitzar una comparació i intercanvi atòmics (CAS), i el flux de canvis prové del CDC del mateix espai de claus.
- `UsageFlushMsg`: un fragment de facturació de `Copy` que els nuclis de treball envien al nucli Infra mitjançant `hio::chan`.

## Interruptors de funcions

La funció `pg` pot activar la cadena completa d'execució SQL, Tier-2, la cerca de text complet i el particionament, i introdueix dependències com `sql/*`, `anydb_fts` i `anydb_partition`; en canvi, `mariadb`, `oracle` i `valkey` actualment només registren els seus respectius descriptors `EngineModuleSpi` i no introdueixen la pila SQL.

Quan només calgui un motor que no sigui PostgreSQL, utilitzeu `--no-default-features --features valkey` (o `mariadb`, `oracle`): en aquest cas, la capa integrada només exposa la configuració, els descriptors de mòdul, les mètriques d'execució i els fragments de facturació, mentre que els tipus SQL com `AnyDbInstance` i `EmbedSqlSession` no es compilen.

## Configuració

`AnyDbConfig` abasta l'espai de claus, l'elecció de nuclis, la memòria de treball, l'ajust de TiKV 9, la compressió gRPC, l'emmagatzematge en memòria cau d'AutoID, TLS, la descàrrega de la facturació i els marcadors d'emmagatzematge en fred. Quan `pd_endpoint_li` és buit, s'utilitza un clúster simulat determinista dins del procés; quan no ho és, es connecta a PD, s'analitza o es crea l'espai de claus, es descobreixen els nodes d'emmagatzematge i s'estableix un client TiKV real.

`tls_mode_explicit` serveix per registrar si aquest mode ha estat especificat explícitament per l'operador: quan hi ha certificats disponibles, només el mode inferit s'eleva a `allow`, mentre que el `disabled` especificat explícitament es manté. `auto_create_keyspace` controla si es crea automàticament l'espai de claus quan falta.

Restriccions de claus:

- `default_org_timeout` només serveix de plantilla durant la creació amb `CREATE ORG`; el valor predeterminat `0` indica que no hi ha límit. En temps d'execució no existeix cap límit màxim global de temps d'espera.
- El temps d'espera de la sessió es determina a partir del valor no nul més petit entre els nivells d'organització, base de dades, rol i sessió; `SET ... = 0` o un valor excessivament gran no pot substituir els límits no nuls dels nivells superiors.
- Valors predeterminats d'`autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` és `None` per defecte.

## Semàntica de l'execució d'instruccions

- `SimpleQuery` pot incloure diverses instruccions: `execute_simple` les executa una per una segons els delimitadors proporcionats pel parser, retorna la sortida de cada instrucció i s'atura davant del primer error. Un error dins d'una transacció explícita revertirà la transacció actual i entrarà en estat `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` mantenen la profunditat dels punts de guardat dins de la transacció actual; utilitzar-los fora d'una transacció retornarà `25P01`. `BEGIN ISOLATION LEVEL ...` inicia una transacció amb el nivell d'aïllament sol·licitat; les desviacions d'escriptura en transaccions serialitzables es rebutgen en el commit mitjançant una comprovació de predicat i retornen `40001`.
- Els portals pendents es materialitzen i s'emmagatzemen en memòria cau totes les files durant el primer `Execute`; les crides posteriors a `Execute` només extreuen resultats segons el desplaçament, sense tornar a reproduir DML. Els temps d'espera es comproven abans de l'associació.
- Els CTE que modifiquen dades executen primer `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materialitzen les files retornades com una relació `VALUES` i després executen l'instrucció principal. Els CTE modificadors sense `RETURNING` no són compatibles. En una transacció implícita, tota l'instrucció es confirma dins de la mateixa transacció.
- Els cursor SQL es materialitzen dins d'una transacció mitjançant `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` admeten `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` i `BACKWARD`. `CLOSE` tanca un cursor individual o tots els cursor. Els cursor que no es mantenen oberts es tanquen en confirmar o revertir la transacció. `WITH HOLD` retorna `0A000`.
- Les marques temporals de les instruccions (com ara `now()` i `current_timestamp`) es mantenen coherents entre totes les files i expressions d'una mateixa instrucció.
- Les instruccions DML que no inclouen `RETURNING` continuen generant `INSERT 0 N`, `UPDATE N` i `DELETE N` segons el nombre real de files afectades.
- `ON CONFLICT DO UPDATE` només substitueix les columnes de la clàusula `SET` pels valors de les files en conflicte. Tant `EXCLUDED` com les columnes de la taula de destinació poden participar en el càlcul d'expressions. Quan s'activa `anydb.on_conflict_defer_autoid`, primer es detecten els conflictes de clau primària i d'índexs únics i, després, s'assigna l'AutoID. Si l'escriptura falla, es revoca l'última assignació d'AutoID. La segona coincidència amb el mateix objecte en conflicte dins d'una mateixa comanda retorna `21000`. `DO UPDATE`, `DO SELECT` i `MERGE` incorporen cadascun els seus propis missatges d'error natius de PostgreSQL.

## Capacitats secundàries

`SessionHandle` processa un conjunt d'instruccions esteses abans que ho faci el planificador:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` i `SELECT func()` sense paràmetres són compilats i executats per `anydb_plpgsql`. L'host actual només executa el flux de control, les assignacions, `RAISE` i les expressions. El SQL incorporat en el cos d'una funció retorna `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registren descriptors per a `anydb_trigger`. Abans i després d'`INSERT`/`UPDATE`/`DELETE`, els desencadenadors `BEFORE`/`AFTER` a nivell d'instrucció s'activen una vegada per cada esdeveniment. El protocol de consulta simple i el protocol de consulta estesa comparteixen la mateixa ruta de desencadenadors. Els desencadenadors a nivell de fila i els de taula de transició encara necessiten el suport de canalització de files de l'executor.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` crea un directori `anydb_partition`. `partition_for(table, key)` retorna la partició física corresponent.
- `to_tsvector(...) @@ to_tsquery(...)` s'avalua directament mitjançant `anydb_fts`. Els paràmetres es separen per comes al nivell superior, però les comes incloses en cadenes no es consideren separadors. `LISTEN`/`UNLISTEN`/`NOTIFY` es distribueixen a través de la taula d'escolta de sessions del motor. `take_notification_li()` recupera i lliura les notificacions. `NOTIFY` només es lliura quan es confirma la transacció. Els elements pendents es descarten en revertir la transacció o fallar la instrucció. `rls_visible(table, cmd, ...)` determina la visibilitat de les files mitjançant `RlsPolicy`/`RlsPlan`.

## Topologia i tancament

`new()` selecciona un nucli mitjançant `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Si `pin_cpu_li` no és buit, s'utilitza `Placement::PinList`. Si el lligam a CPU es rebutja en un contenidor restringit, es conserva el nucli seleccionat i es registra un avís explícit.

`run_topology()` utilitza `hio::run_each` per iniciar els `N + 1` fils vinculats corresponents. Cada fil invoca internament `pin_verify`. El nucli d'infraestructura recopila `CoreState` de tots els nuclis de treball, lliura els extrems de recepció derivats de `ChangeWatcher` als nuclis de treball corresponents, completa les fatxes de facturació i avança els punts segurs de GC en el clúster real. Cada nucli de treball construeix el seu propi motor i executa el bucle de treball proporcionat pel cridant.

El nucli d'infraestructura gestiona de manera exclusiva les canonades CDC de directori ordenat, la coordinació de GC i la liquidació de factures. Els nuclis de treball no comparteixen cap estat de negoci que es pugui escriure. `CdcPipeline` projecta els canvis confirmats com a entrades compactes d'`InvalidationKey`. `ChangeWatcher` distribueix aquestes entrades, seguint l'ordre de confirmació, als processadors d'invalidació de directori, organització, AutoID i particions de cada nucli de treball. Quan la cua circular d'un nucli de treball s'omple, les actualitzacions es combinen en una única notificació d'invalidació completa i es lliuren després de la recuperació, sense perdre-les silenciosament. L'assemblador monofil integrat comparteix el mateix extrem de `ChangeWatcher` que `run_topology`.

La ranura d'instància única actua com un indicador atòmic a nivell de procés. Si es crea una segona instància dins del mateix procés, es retorna `Error::DuplicateInstance`. Quan s'allibera la primera instància, aquest indicador es desactiva. `shutdown()` deixa de rebre tasques i allibera l'indicador sense deixar cap descritor residual.
