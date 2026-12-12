# anydb

`anydb` és el crate de motor integrat d'anydb: ensambla dins del procés «un nucli Infra/CDC/GC + N nuclis de treball SQL», crida directament el catàleg, l'executor i el client de TiKV, i omet la codificació/descodificació de PostgreSQL Wire.

Resol dos tipus de problemes:

- les aplicacions o les proves necessiten executar dins del mateix procés un motor SQL real multinquilí, sense introduir càrregues de xarxa ni de protocol;
- El procés de fons `anydbd` necessita una base d'execució reutilitzable: l'elecció de nuclis, l'assignació, la difusió de caigudes entre nuclis, l'agregació de la facturació i l'apagada elegant queden centralitzades aquí.

## Inici ràpid

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Afegeix un nucli Infra més, per un total de 3 nuclis
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` només disposa d'una ranura d'instància al fil actual. Les creacions posteriors retornen `Error::DuplicateInstance`; un cop es destrueixi la primera instància, se'n pot crear una altra.

## Tipus principals

- `AnyDbInstance`: disposa d'un nucli Infra i de `worker_core_cnt` nuclis de treball; s'encarrega d'escollir nuclis, difondre de manera ordenada les caigudes de CDC, gestionar la facturació i les cues de control.
- `SessionHandle`: manipulador SQL integrat `!Send` vinculat al reactor actual. Les instruccions s'executen mitjançant `anydb_parser -> anydb_plan -> anydb_exec`; les taules virtuals són sintetitzades per `anydb_sysview`, i `EXPLAIN` és renderitzat per `anydb_gen`. Admet JOIN de diverses taules, `WHERE`, agregacions, funcions de finestra, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transaccions explícites i paràmetres de protocol extens.
- `PgTenantAuth`: anàlisi d'inici de sessió i control d'accés basats en `TenantPlane`. Redirigeix segons l'ordre del SNI de TLS, el paràmetre `tenant`, `user@tenant` i el lloguer predeterminat, i aplica els límits màxims de connexions a tres nivells —lloguer, base de dades i rol— mitjançant `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementa `SqlSessionSpi` perquè `pg/server` el pugui utilitzar directament en connexions PG Wire.
- `EmbedReplBackend`: implementa `ReplBackend` de `pg/repl`; les ranures i els nivells de punt de control dels instantanis es gestionen amb operacions atòmiques compare-and-put mitjançant transaccions Percolator optimistes, i el flux de canvis prové del CDC del mateix keyspace.
- `UsageFlushMsg`: un fragment de facturació de `Copy` que s'envia des dels nuclis de treball al nucli Infra mitjançant `hio::chan`.

## Control de funcionalitats

La funcionalitat `pg` activa tota la cadena d'execució SQL, Tier-2, la cerca de text complet i les capacitats de particionament, i inclou dependències com `sql/*`, `anydb_fts` i `anydb_partition`; `mariadb`, `oracle` i `valkey` actualment només registren els seus respectius descriptors `EngineModuleSpi`, sense introduir la pila SQL.

Si només cal un motor que no sigui PostgreSQL, es pot utilitzar `--no-default-features --features valkey` (o `mariadb`, `oracle`): la capa d'integració només exposa la configuració, els descriptors de mòdul, les mètriques d'execució i els fragments de facturació; els tipus SQL com `AnyDbInstance` i `EmbedSqlSession` no s'incorporen a la compilació.

## Configuració

`AnyDbConfig` permet configurar el keyspace, l'elecció de nuclis, work_mem, els ajustos de TiKV 9, la compressió gRPC, l'emmagatzematge en memòria cau d'AutoID, TLS, la periodicitat d'escriptura de la facturació i els marcadors de posició de la capa freda. Si `pd_endpoint_li` és buit, s'utilitza un clúster mock determinista dins del procés; si no ho és, es connecta a PD, analitza o crea el keyspace, descobreix els emmagatzematges i estableix un client TiKV real.

`tls_mode_explicit` registra si el mode ha estat especificat explícitament per l'operador: només el mode inferit es pot elevar a `allow` quan els certificats estan complets; un `disabled` especificat explícitament es manté inalterat. `auto_create_keyspace` controla si es crea el keyspace quan falta.

Restriccions clau:

- `default_tenant_timeout` només serveix com a plantilla per al període de creació de `CREATE TENANT`; el valor predeterminat `0` indica que no hi ha límit. En temps d'execució no existeix cap límit global estricte de temps d'espera.
- El temps d'espera de la sessió pren el valor mínim no nul entre els quatre nivells —lloguer, base de dades, rol i sessió—. Ni `SET ... = 0` ni valors excessivament grans poden superar el límit no nul del nivell superior.
- Per defecte, `autoid` té `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768` i `max_step_i32 = 4096`.
- `cold_store` és `None` per defecte.

## Semàntica d'execució d'instruccions

- Una `SimpleQuery` pot incloure diverses instruccions: `execute_simple` les executa una per una segons els límits d'instruccions proporcionats pel parser, retorna la sortida de cadascuna i s'atura quan falla la primera. Una fallada dins d'una transacció explícita desfa aquesta transacció i entra en estat `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` mantenen la profunditat dels punts de guardat dins de la transacció actual; fora d'una transacció retornen `25P01`. `BEGIN ISOLATION LEVEL ...` inicia una transacció amb el nivell d'aïllament sol·licitat; la desviació d'escriptura de les transaccions serialitzables es rebutja en el commit mitjançant una comprovació de predicat i retorna `40001`.
- Un Portal penjat materialitza i emmagatzema en memòria cau totes les files en el primer `Execute`; els `Execute` posteriors només en seleccionen fragments segons el desplaçament i no reexecuten DML. El temps d'espera es comprova abans de la vinculació.
- Els CTE que modifiquen dades executen primer `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` i materialitzen les files retornades com una relació `VALUES` abans d'executar l'instrucció principal; no admeten CTE modificadors sense `RETURNING`. En una transacció implícita, tota l'instrucció es commeta dins de la mateixa transacció.
- Els cursor SQL es materialitzen dins d'una transacció mitjançant `DECLARE ... CURSOR FOR`; `FETCH`/`MOVE` admeten `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` i `BACKWARD`; `CLOSE` tanca un o tots els cursor; a la validació o a l'anul·lació es tanquen els cursor no retenguts, i `WITH HOLD` retorna `0A000`.
- El temps d'instrucció de `now()`, `current_timestamp` i altres s'ha de mantenir coherent entre totes les files i expressions d'una mateixa instrucció.
- Les operacions DML sense `RETURNING` generen `INSERT 0 N`, `UPDATE N` o `DELETE N` segons el nombre real de files afectades.
- `ON CONFLICT DO UPDATE` parteix de la línia conflicte i només escriu les columnes de `SET`; `EXCLUDED` i les columnes de la taula destí poden participar simultàniament a l'expressió. Quan s'activa `anydb.on_conflict_defer_autoid`, primer es detecten els conflictes de clau primària i d'índex únic, i després s'assigna l'AutoID; si l'escriptura falla, es reverteix l'última assignació. Si dins d'una mateixa ordre es repeteix el mateix objectiu de conflicte per segona vegada, es retorna `21000`; `DO UPDATE`, `DO SELECT` i `MERGE` porten cadascú el seu missatge original de PostgreSQL.

## Capacitats de nivell 2

`SessionHandle` processa un conjunt d'instruccions esteses abans del planificador:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` i `SELECT func()` sense paràmetres es compilen i s'executen amb `anydb_plpgsql`. L'amfitrió actual només executa el flux de control, les assignacions, `RAISE` i les expressions; el SQL incrustat al cos de la funció retorna `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` registra el descriptor de `anydb_trigger`; abans i després de `INSERT`/`UPDATE`/`DELETE` es dispara un cop per esdeveniment un disparador d'instrucció `BEFORE`/`AFTER`. Els protocols de consulta senzilla i estesa segueixen el mateix camí de disparació; els disparaments al nivell de línia i amb taula de transició encara requereixen el circuit de files de l'executor.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` crea un directori `anydb_partition`, i `partition_for(table, key)` retorna la partició física corresponent.
- `to_tsvector(...) @@ to_tsquery(...)` s'avalua directament per `anydb_fts`; els paràmetres es separen segons la coma del nivell superior, i les comes dins les cadenes no se separen. `LISTEN`/`UNLISTEN`/`NOTIFY` es distribueixen a través de la taula d'escolta de sessions dins el motor, i `take_notification_li()` les extreu i les lliura. `NOTIFY` només s'entrega en validar la transacció; en anul·lar o si l'instrucció falla, es descarten els elements temporals. `rls_visible(table, cmd, ...)` determina la visibilitat de les files mitjançant `RlsPolicy`/`RlsPlan`.

## Topologia i tancament

`new()` selecciona el nucli mitjançant `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; si `pin_cpu_li` no és buit, s'utilitza `Placement::PinList`. Si un contenidor restringit rebutja l'unió al CPU, es manté el nucli seleccionat i s'registra un avís explícit.

`run_topology()` utilitza `hio::run_each` per llançar `N + 1` fils reals lligats: dins de cada fil s'invoca `pin_verify`; el nucli Infra recull l'estat `CoreState` de cada nucli de treball, passa els punts finals de rebuda extrets de `ChangeWatcher` al nucli de treball corresponent, consolida les taques de facturació i fa avançar el punt segur de GC en el clúster real. Cada nucli de treball crea el seu propi motor i executa el bucle de treball proporcionat per l'invocant.

El nucli Infra té el monopoli del circuit CDC ordenat del catàleg, de la coordinació de GC i de la consolidació de la facturació; els nuclis de treball no comparteixen cap estat de negoci escriptible. `CdcPipeline` projecta les modificacions validades en claus `InvalidationKey` compactes; `ChangeWatcher` les lliura, en ordre de validació, als maneggadors d'invalidació de catàleg, inquilí, AutoID i particions de cada nucli de treball. Quan la cua circular d'un nucli de treball està plena, s'uneixen en una invalidació completa; es lliuren de nou després de recuperar-se, sense cap pèrdua silenciosa de paquets. El muntatge monocircuit integrat i `run_topology` utilitzen el mateix conjunt de punts finals de `ChangeWatcher`.

El lloc de monoinstància és un marcador atòmic al nivell de procés: una segona instància del mateix procés retorna `Error::DuplicateInstance`, i el marcador es allibera en destruir la primera instància. `shutdown()` atura la recepció de treball i allibera el marcador; no genera cap manipulador residual.
