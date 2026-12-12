# anydb

`anydb` estas la enkonstrua motor-krate de anydb: ĝi kunmetas en-procese «unuan Infra/CDC/GC-koron + N SQL-laborajn korojn», rekte alvokas la katalogon, la plenumilon kaj la TiKV-klienton, kaj preterlasas la kodadon/malkodadon de PostgreSQL Wire.

Ĝi solvas du specojn da problemoj:

- Aplikaĵo aŭ testo devas ruli veran multutenantan SQL-motoron en la sama procezo, sen enportado de retaj kaj protokolaj kromkostoj;
- La gardprocezo `anydbd` bezonas reuseblan rultempan bazon: elektado de koroj, ligado, transkora malsukcesaverto, kunigo de fakturado kaj glata malŝalto estas ĉiuj koncentritaj ĉi tie.

## Rapida komenco

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Aldonu ankoraŭ unu Infra-koron, entute 3 korojn
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` havas nur unu instancan fendon en la nuna fadeno. Ripeta kreado redonas `Error::DuplicateInstance`; post la malkonstruo de la unua instanco, oni povas krei ĝin denove.

## Ĉefaj tipoj

- `AnyDbInstance`: havas unu Infra-koron kaj `worker_core_cnt` laborajn korojn; respondecas pri elekto de koroj, ordigita CDC-malsukcesaverto, fakturado kaj kontrolvico.
- `SessionHandle`: ne-`Send` enigita SQL-manipilo, ligita al la aktuala reaktoro. Instrukcioj plenumiĝas tra `anydb_parser -> anydb_plan -> anydb_exec`, virtualaj tabloj kunmetiĝas per `anydb_sysview`, `EXPLAIN` rendiĝas per `anydb_gen`; subtenas multtabelajn JOIN, `WHERE`, agregadon, fenestratajn funkciojn, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, eksplcitajn transakciojn kaj vastigitajn protokoloajn parametrojn.
- `PgTenantAuth`: ensaluta analizo kaj konekta permeso bazita sur `TenantPlane`, kiu routas laŭ la ordo de TLS SNI, parametro `tenant`, `user@tenant`, defaŭlta loĝtenanto, kaj per `SYS_CONN_LEASE` aplikas konektlimojn sur tri niveloj: loĝtenanto/datumbazo/rolo.
- `EmbedSqlSession`: realigas `SqlSessionSpi`, por ke `pg/server` povu rekte piloti ĝin sur PG Wire-konektoj.
- `EmbedReplBackend`: realigas `ReplBackend` de `pg/repl`; ŝlosiloj kaj momentbildaj niveloj faras atoman compare-and-put tra optimisma Percolator-transakcio; la ŝanĝofluo venas de CDC en la sama keyspace.
- `UsageFlushMsg`: fakturacia tranĉo de `Copy`, sendata tra `hio::chan` de la labora kerno al la Infra-kerno.

## Pordado de kapabloj

La kapablo `pg` aktivigas la kompletan SQL-plenuman ĉenon, Tier-2, tuttekstan serĉadon kaj partigon, kaj alportas dependaĵojn kiel `sql/*`, `anydb_fts`, `anydb_partition`; `mariadb`, `oracle`, `valkey` nuntempe nur registras siajn respektivajn `EngineModuleSpi`-priskribojn, sen enkonduki la SQL-stakon.

Se necesas nur ne-PostgreSQL-motoroj, oni povas uzi `--no-default-features --features valkey` (aŭ `mariadb`, `oracle`): la enigita tavolo nur ekspozicias agordojn, modulajn priskribojn, tempajn indikilojn kaj fakturajn tranĉojn; SQL-tipoj kiel `AnyDbInstance`, `EmbedSqlSession` ne estas kompilitaj.

## Agordoj

`AnyDbConfig` kovras keyspace, nukselektadon, work_mem, TiKV-9-agordon, gRPC-kunpremigon, AutoID-kaŝmemoron, TLS, fakturan elverŝadon kaj malvarmtavolan rezervon. Se `pd_endpoint_li` estas malplena, oni uzas enprocezan deterministan simulatan klusteron; se ne malplena, oni konektiĝas al PD, analizas aŭ kreas keyspace, malkovras store-ojn kaj establas veran TiKV-klienton.

`tls_mode_explicit` registras, ĉu la reĝimo estis eksplicite donita de la operaciumo: nur deduktita reĝimo estas altigita al `allow` kiam ĉiuj atestoj estas kompletaj; eksplicite donita `disabled` restas nesendita. `auto_create_keyspace` regas, ĉu keyspace estu kreata, se ĝi mankas.

Kritaj limigoj:

- `default_tenant_timeout` estas nur kreada-perioda ŝablono por `CREATE TENANT`; la defaŭla valoro `0` signifas senliman; dum funkciado ne ekzistas iu ajn ĝenerala rigida supralimo por tempolimoj.
- Sesiaj tempolimoj prenas la minimuman nuleman valoron el la kvar niveloj: loĝtenanto, datumbazo, rolo, sesio; nek `SET ... = 0` nek tro granda valoro povas superi la nuleman supralimon de pli alta nivelo.
- `autoid` defaŭte havas `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` defaŭte estas `None`.

## Semantiko de instrukcio-plenumo

- Unu `SimpleQuery` povas enhavi plurajn instrukciojn: `execute_simple` plenumas ilin unu post alia laŭ la instrukciaj limoj donitaj de la analizilo, returnas la eliron de ĉiu instrukcio kaj haltas ĉe la unua fielo. Fielo en eksplcita transakcio reruliĝas la aktualan transakcion kaj enigas la staton `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` konservas la profundon de savpunktoj ene de la aktuala transakcio; uzado ekster transakcio returnas `25P01`; `BEGIN ISOLATION LEVEL ...` komencas transakcion laŭ la petita izola nivelo; skriba devio de serialigita transakcio estas rifuzata per predikata kontrolado ĉe submeto kaj returnas `40001`.
- Pendanta Portal materialigas ĉiujn vicojn kaj kaŝmemoras ilin ĉe la unua `Execute`; sekvaj `Execute` nur tranĉas laŭ la deiko kaj ne re-plenas DML. Tempolimo estas kontrolata antaŭ ligado.
- Datum-modifaj CTE-oj unue plenumas `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materialigas la returnitajn vicojn kiel `VALUES`-relacion, kaj poste plenumas la ĉefan instrukcion; modifaj CTE-oj sen `RETURNING` ne estas subtenataj. En implicita transakcio la tuta instrukcio estas submetata en la sama transakcio.
- SQL-kurzoroj estas konkretigataj per `DECLARE ... CURSOR FOR` ene de transakcio; `FETCH`/`MOVE` subtenas `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` kaj `BACKWARD`, kaj `CLOSE` fermas unuon aŭ ĉiujn kurzorojn; ĉe komitado aŭ revoko neholditaj kurzoroj estas fermitaj, kaj `WITH HOLD` redonas `0A000`.
- La instrukcia tempo de `now()`, `current_timestamp` kaj similaj restas konstanta inter ĉiuj linioj kaj esprimoj de la sama instrukcio.
- DML sen `RETURNING` ankoraŭ generas `INSERT 0 N`, `UPDATE N` aŭ `DELETE N` laŭ la reala nombro de tuŝitaj linioj.
- `ON CONFLICT DO UPDATE` ekiras de la konflikta linio kaj supermetas nur la kolumnojn en `SET`; `EXCLUDED` kaj kolumnoj de la celotablo povas samtempe partopreni en esprimoj. Kiam `anydb.on_conflict_defer_autoid` estas ŝaltita, unue detektas konfliktojn de ĉefaj ŝlosiloj kaj unikaj indeksoj, poste asignas AutoID; se skribo malsukcesas, la lasta asigno estas revokata. Dua trafado de la sama konflikta celo ene de la sama komando redonas `21000`; `DO UPDATE`, `DO SELECT` kaj `MERGE` ĉiu portas la originalan indikilon de PostgreSQL.

## Kapabloj de nivelo 2

`SessionHandle` antaŭ la planilo prilaboras aron da etenditaj instrukcioj:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` kaj `SELECT func()` sen parametroj estas kompilataj kaj plenumataj de `anydb_plpgsql`. La nuna gastiganto plenumas nur kontrolfluon, asignojn, `RAISE` kaj esprimojn; SQL enplektita en funkcikorpo redonas `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` registras la priskribilojn de `anydb_trigger`; antaŭ kaj post `INSERT`/`UPDATE`/`DELETE`, instrukciaj `BEFORE`/`AFTER`-aktivigiloj estas lanĉataj unufoje por ĉiu evento. Simplaj demandoj kaj la etendita demanda protokolo sekvas la saman aktivigovan vojon; liniaj kaj transilaj tabelaj aktivigiloj ankoraŭ bezonas la linian prilaboradon de la plenumilo.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` kreas direktorion `anydb_partition`; `partition_for(table, key)` redonas la trafitan fizikan particion.
- `to_tsvector(...) @@ to_tsquery(...)` estas rekte taksata de `anydb_fts`; parametroj estas dividataj laŭ la komoj ĉe supranivelo, kaj komoj interne de ĉenoj ne estas disigitaj. `LISTEN`/`UNLISTEN`/`NOTIFY` estas disvastigataj per la sesia aŭskulta tabelo ene de la motoro, kaj `take_notification_li()` elprenas kaj liveras la mesaĝojn. `NOTIFY` estas liverata nur ĉe transakcia komitado; revoko aŭ malsukceso de instrukcio forĵetas la provizore konservitajn elementojn. `rls_visible(table, cmd, ...)` determinas la videblecon de linioj per `RlsPolicy`/`RlsPlan`.

## Topologio kaj malŝalto

`new()` elektas kernon per `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; se `pin_cpu_li` ne estas malplena, ĝi uzas `Placement::PinList`. Kiam limigita ujo rifuzas ligi al CPU, la elektita kerno estas konservata kaj unu klara avertaĵo estas registrita.

`run_topology()` uzas `hio::run_each` por lanĉi la realajn `N + 1` ligitajn fadenon: interne de ĉiu fadeno estas alvokata `pin_verify`; la Infra-kerno kolektas la `CoreState` de ĉiuj laboraj kernoj, transdonas la ricevajn finpunktojn apartigitajn de `ChangeWatcher` al la koncernaj laboraj kernoj, firmigas la fakturajn tranĉojn kaj antaŭenigas la sekurecajn punktojn de GC en la reala klastero. Ĉiu labora kerno starigas motoron kaj rulas la laborciklon provizitan de la alvokanto.

La Infra-kerno ekskluzive prizorgas la ordigitan CDC-laborfluon de katalogo, la kunordigon de GC kaj la firmigon de fakturado; inter la laboraj kernoj ne estas kunhavigata skribebla komerca stato. `CdcPipeline` bildigas jam komitatajn ŝanĝojn kiel kompaktajn `InvalidationKey`; `ChangeWatcher` liveras ilin laŭ la komita ordo al la katalogaj, lokanturaj, AutoID- kaj particiaj malvalidigaj procesoroj de ĉiu labora kerno. Kiam la ringa vico de labora kerno pleniĝas, la mesaĝoj estas kunigitaj en unu plena malvalidigo; post resaniĝo ili estas denove liverataj, sen silente perdi paketojn. La enkonstruita unu-fadena aranĝo kaj `run_topology` uzas la samajn finpunktojn de `ChangeWatcher`.

La unuopaĵa fendo estas atomika markilo je proceza nivelo: dua instanco en la sama procezo redonas `Error::DuplicateInstance`, kaj ĝi estas liberigata post la detruo de la unua instanco. `shutdown()` ĉesas ricevi laboron kaj liberigas tiun markilon; ĝi ne lasas postrestantajn pritraktantojn.
