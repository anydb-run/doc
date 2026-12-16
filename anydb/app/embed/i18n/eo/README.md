# anydb

`anydb` estas la enkonstruita motor-paketo por anydb: ĝi kunmetas en la procezo "unan Infra/CDC/GC-kernon + N SQL-laboristajn kernojn", rekte alvokante la katalogon, la plenumilon kaj la TiKV-klienton, preterirante la kodi-/malkodi-procezon de PostgreSQL Wire.

Ĝi abordas du kategoriojn da problemoj:

- Aplikoj aŭ testoj bezonas ruli veran SQL-motoron por pluraj organizaĵoj en la sama procezo sen kromŝarĝo de reto aŭ protokolo;
- La daŭrprogramo `anydbd` bezonas reuzeblan rultempan substraton: elekto de kernoj, ligado, interkerna dissendo de malvalidigo, kunigo de fakturado kaj glata malŝalto – ĉio estas ĉi tie centrigita.

## Rapida Komenco

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // aldonas 1 Infra-kernon, entute 3 kernoj
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` havas unu instancan lokon por ĉiu fadeno. Duobla kreado redonas `Error::DuplicateInstance`; la instanco povas esti rekreada post kiam la unua estis forĵetita.

## Kernaj Tipoj

- `AnyDbInstance`: posedas la Infra-kernon kaj `worker_core_cnt` laboristajn kernojn; respondecas pri elekto de kernoj, ordigita dissendo de CDC-malvalidigoj, fakturado kaj kontrolvicoj.
- `SessionHandle`: `!Send`-enkonstruita SQL-maniero ligita al la nuna reaktoro. Deklaroj estas plenumataj tra `anydb_parser -> anydb_plan -> anydb_exec`; virtualaj tabloj estas sintezataj de `anydb_sysview` kaj `EXPLAIN` estas prezentata de `anydb_gen`. Subtenas multtabelan JOIN, `WHERE`, agregadon, fenestrajn funkciojn, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, eksplicitajn transakciojn kaj etenditajn protokoloajn parametrojn.
- `PgOrgAuth`: solvo de ensalutoj kaj permeso de konektoj surbaze de `OrgPlane`, rutado laŭ la ordo TLS SNI, `org`-parametro, `user@org` kaj defaŭlta organizaĵo, kaj apliko de konektaj limoj je la niveloj de organizaĵo/databazo/rolo per `SYS_CONN_LEASE`.
- `EmbedSqlSession`: efektivigas `SqlSessionSpi`, permesante al `pg/server` rekte regi ĝin tra PG Wire-konektoj.
- `EmbedReplBackend`: efektivigas `ReplBackend` el `pg/repl`; fendoj kaj akvomarkoj de momentbildo uzas optimismajn Percolator-transakciojn por atomaj komparo-kaj-meti-operacioj, kun la ŝanĝofluo fontanta el CDC de la sama ŝlosilspaco.
- `UsageFlushMsg`: `Copy`-faktura segmento sendata de laboristaj kernoj al la Infra-kerno per `hio::chan`.

## Funkciaj pordoj

La trajto `pg` ebligas la plenan SQL-plenuman ĉenon, Tion 2, plentekstan serĉadon kaj kapablojn de partigado, alportante dependecojn kiel `sql/*`, `anydb_fts` kaj `anydb_partition`; `mariadb`, `oracle` kaj `valkey` nuntempe nur registras siajn respektivajn `EngineModuleSpi`-priskribojn sen alporti la SQL-stakon.

Kiam necesas nur ne-PostgreSQL-motoro, uzu `--no-default-features --features valkey` (aŭ `mariadb`, `oracle`): la enkonstruita tavolo tiam ekspozas nur agordojn, modulpriskribojn, tempajn mezurojn kaj fakturajn segmentojn, dum SQL-tipoj kiel `AnyDbInstance` kaj `EmbedSqlSession` estas ekskluditaj el kompilado.

## Agordoj

`AnyDbConfig` ampleksas ŝlosilspacon, elekton de kernoj, work_mem, agordojn por TiKV 9, gRPC-kunpremion, memorkaĉon de AutoID, TLS, elverŝadon de fakturado kaj loktenilojn por malvarma tavolo. Kiam `pd_endpoint_li` estas malplena, estas uzata determinisma ŝerca klustro enprocesa; kiam ne estas malplena, ĝi konektiĝas al PD, solvas aŭ kreas la ŝlosilspacon, trovas stokejojn kaj starigas veran TiKV-klienton.

`tls_mode_explicit` registras, ĉu la reĝimo estis eksplicite specifita de la operatoro: nur kondukita reĝimo estas promociita al `allow`, kiam atestiloj disponeblas, dum eksplicite specifita `disabled` restas senŝanĝa. `auto_create_keyspace` regas, ĉu la ŝlosilspacejo estu kreita, kiam ĝi mankas.

Ŝlosilaj limigoj:

- `default_org_timeout` estas nur kreada ŝablono por `CREATE ORG`; la defaŭlta `0` signifas neniun limon. Dum funkciado ne ekzistas ĝenerala malmola supra limo por tempolimo.
- La tempolimo de seanco estas determinita per la nepula minimumo tra la niveloj de organizaĵo, datumbazo, rolo kaj seanco; `SET ... = 0` aŭ trogranda valoro ne povas superregi nepulan supran limon.
- Defaŭltoj por `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` defaŭlte estas `None`.

## Semantiko de plenumado de instrukcioj

- `SimpleQuery` povas enhavi plurajn instrukciojn: `execute_simple` plenumas ilin unu post alia ĉe la limoj provizitaj de la analizilo, redonas la eliron de ĉiu instrukcio, kaj haltas ĉe la unua malsukceso. Malsukceso ene de eksplicita transakcio revokas la aktualan transakcion kaj enigas la staton `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` konservas la profundon de la savopunkto ene de la aktuala transakcio; uzi ilin ekster transakcio redonas `25P01`. `BEGIN ISOLATION LEVEL ...` komencas transakcion je la petita izoleco-nivelo; skribskreo en serialeblaj transakcioj estas rifuzata ĉe la komitado per predikata validigo kaj redonas `40001`.
- Penda Portalo materialigas kaj kaŝmemorigas ĉiujn vicojn dum la unua `Execute`; postaj alvokoj de `Execute` nur tranchas laŭ ofseto kaj ne reprenas DML. Tempolimoj estas kontrolataj antaŭ ligado.
- Datum-modifaj CTE-oj unue plenumas `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materialigas la redonitajn vicojn en `VALUES`-rilation, kaj poste plenumas la ĉefan instrukcion; modifaj CTE-oj sen `RETURNING` ne estas subtenataj. Sub implicitaj transakcioj, la tuta instrukcio estas komitata ene de la sama transakcio.
- SQL-kursoroj estas materialigitaj ene de transakcio per `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` subtenas `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` kaj `BACKWARD`. `CLOSE` fermas unu kursoron aŭ ĉiujn kursorojn. Nekonservataj kursoroj estas fermitaj ĉe komitado aŭ revoko. `WITH HOLD` redonas `0A000`.
- Tempmarkoj de instrukcioj, kiel `now()` kaj `current_timestamp`, restas konsistantaj tra ĉiuj vicoj kaj esprimoj ene de la sama instrukcio.
- DML sen `RETURNING` ankoraŭ generas `INSERT 0 N`, `UPDATE N` kaj `DELETE N` laŭ la faktura nombro de tuŝitaj vicoj.
- `ON CONFLICT DO UPDATE` superregas nur la kolumnojn de `SET` el la konflikta vico. Kaj `EXCLUDED` kaj kolumnoj de la celotablo povas partopreni en esprimoj. Kiam `anydb.on_conflict_defer_autoid` estas ebligita, konfliktoj de ĉefŝlosilo kaj unika indekso estas detektataj unue antaŭ ol AŭtoID estas atribuita. Skriva malsukceso revokas la lastan atribucion de AŭtoID. Dua renkonto kun la sama konflikta celo ene de la sama komando redonas `21000`. `DO UPDATE`, `DO SELECT` kaj `MERGE` ĉiu portas sian propran erarmesaĝon naturan al PostgreSQL.

## Kapabloj de la nivelo 2

`SessionHandle` prilaboras aron da etendaj instrukcioj antaŭ la planilo:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` kaj parametro-malplenaj `SELECT func()` estas kompilitaj kaj plenumataj de `anydb_plpgsql`. La nuna gastiganto plenumas nur kontrolfluon, asignojn, `RAISE` kaj esprimojn. SQL enmetita en funkcian korpon redonas `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registras deskriptorojn por `anydb_trigger`. Antaŭ kaj post `INSERT`/`UPDATE`/`DELETE`, deklara-nivelaj `BEFORE`/`AFTER`-trigiloj ekfunkcias unufoje por evento. Simplaj kaj vastigitaj demandoprotokoloj uzas la saman trigilvojon. Viconivelaj kaj transir-tabulaj trigiloj ankoraŭ bezonas la vicon-pipelineon de la plenumilo.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` kreas direktorion `anydb_partition`. `partition_for(table, key)` redonas la kongruan fizikan particion.
- `to_tsvector(...) @@ to_tsquery(...)` estas tuj taksata de `anydb_fts`. Parametroj estas disigitaj laŭ supernivelaj komoj. Komoj ene de signoĉenoj ne estas disigitaj. `LISTEN`/`UNLISTEN`/`NOTIFY` estas sendataj tra la aŭskulta tabelo de la sesio de la motoro. `take_notification_li()` eltiras kaj liveras notifojn. `NOTIFY` estas liverata nur ĉe komito de transakcio. Pendaj elementoj estas forĵetitaj ĉe retroiro aŭ malsukceso de deklaro. `rls_visible(table, cmd, ...)` determinas videblecon de vicoj per `RlsPolicy`/`RlsPlan`.

## Topologio kaj malŝaltado

`new()` elektas kernon per `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Kiam `pin_cpu_li` estas ne-malplena, `Placement::PinList` estas uzata. Se CPU-ligo estas rifuzita en limigita ujo, la elektita kerno estas konservata kaj unu eksplicita averto estas registrita.

`run_topology()` uzas `hio::run_each` por lanĉi la efektivajn `N + 1` ligitajn fadenojn. Ĉiu fadeno interne vokas `pin_verify`. La Infra-kerno kolektas `CoreState` de ĉiuj labor-kernoj, transdonas la ricevajn finpunktojn disigitajn el `ChangeWatcher` al la respondaj labor-kernoj, finas fakturajn fendojn kaj antaŭenigas sekurajn punktojn de GC en la reala klastero. Ĉiu labor-kerno konstruas sian propran motoron kaj plenumas la labor-ciklon provizitan de la vokanto.

La Infra-kerno ekskluzive posedas la ordigitan katalogan CDC-pipelineon, la GC-kunordigon kaj la fakturan finigon. Laboristaj kernoj ne dividas skribeblan komercan staton. `CdcPipeline` projekcias konfirmitajn ŝanĝojn en kompaktajn enirojn de `InvalidationKey`. `ChangeWatcher` liveras ilin laŭ la konfirma ordo al la katalogaj, organizaĵaj, AutoID-aj kaj particiaj malvalidigaj traktantoj de ĉiu laborista kerno. Kiam la ringa vico de laborista kerno estas plena, ĝisdatigoj estas kunigitaj en unu plenan malvalidigon kaj liverataj post resaniĝo, sen silenta perdo. La enkonstruita unufadena asembleo kaj `run_topology` dividas la samajn `ChangeWatcher`-finpunktojn.

La unuopa fendo estas atomia flago sur proceza nivelo. Dua ekzemplero en la sama procezo redonas `Error::DuplicateInstance`. La flago estas liberigita post kiam la unua ekzemplero estas forĵetita. `shutdown()` ĉesas akcepti laboron kaj liberigas la flagon. Neniuj restantaj pririgardoj estas produktitaj.
