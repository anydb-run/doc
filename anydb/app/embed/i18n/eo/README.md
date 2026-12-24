# anydb

`anydb` estas la enkonstruita motor-krate de anydb: ĝi en-procese kunmetas "unu Infra/CDC/GC-kernon + N SQL-laborajn kernojn", rekte alvokante la katalogon, la ekzekutilon kaj la TiKV-klienton, preterirante la kodadon/malkodadon de PostgreSQL Wire.

Ĝi abordas du kategoriojn da problemoj:

- Aplicoj aŭ testoj bezonas ruli veran plurtenantan SQL-motoron en la sama procezo, sen porti la koston de reto aŭ protokolo;
- La `anydbd`-daŭrprocezo bezonas reuzeblan rultempan bazon: kerna elekto, ligado, interkerna invalidiga disvastigo, faktura kunigo kaj glata malŝalto ĉiuj koncentriĝas ĉi tie.

## Rapida komenco

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // aldonu 1 Infra-kernon, entute 3 kernojn
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` havas nur unu instancon fenden por ĉiu fadeno. Ripeta kreado redonos `Error::DuplicateInstance`; nur post kiam la unua instanco estas liberigita, nova instanco povas esti kreita.

## Kernaj Tipoj

- `AnyDbInstance`: havas unu Infra-kernon kaj `worker_core_cnt` laborajn kernojn; respondecas pri kerna elekto, ordigita CDC-invalidiga disvastigo, fakturado kaj kontrolvico.
- `SessionHandle`: enkonstruita SQL-manipilo `!Send` ligita al la nuna Reactor. Komandoj estas plenumataj per `anydb_parser -> anydb_plan -> anydb_exec`; virtualaj tabloj estas sintezataj per `anydb_sysview`, kaj `EXPLAIN` estas renderezata per `anydb_gen`. Subtenas plur-tablan JOIN, `WHERE`, agregadon, fenestrajn funkciojn, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, eksplicitajn transakciojn kaj vastigitajn protokolajn parametrojn.
- `PgOrgAuth`: ensaluta analizo kaj konekta akcepto bazitaj sur `OrgPlane`; rutadas laŭ la sinsekvo de TLS SNI, la parametro `org`, `user@org` kaj la defaŭlta inquilano, kaj per `SYS_CONN_LEASE` devige efektivigas konektajn limojn je la niveloj de inquilano/datumbazo/rolo.
- `EmbedSqlSession`: efektivigas `SqlSessionSpi`, tiel ke `pg/server` povas rekte konektiĝi al la stirilo per PG Wire.
- `EmbedReplBackend`: efektivigas `ReplBackend` en `pg/repl`; la fendoj kaj la akvoniveloj de momentbildoj uzas optimisman Percolator-tranzakcion por atoma komparado kaj metado (CAS), kaj la ŝanĝofluo devenas de CDC de la sama ŝlosilspaco.
- `UsageFlushMsg`: `Copy`-faktura segmento sendata de laboraj kernoj al la Infra-kerno per `hio::chan`.

## Funkciaj ŝaltiloj

La funkcio `pg` aktivigas la kompletan SQL-ekzekan ĉenon, Tier-2, plentekstan serĉadon kaj partigajn funkciojn, kaj enkondukas dependaĵojn kiel `sql/*`, `anydb_fts` kaj `anydb_partition`; dum `mariadb`, `oracle` kaj `valkey` nuntempe nur registras siajn proprajn `EngineModuleSpi`-priskribojn kaj ne enkondukas SQL-stakon.

Kiam nur ne-PostgreSQL-motoro bezatas, uzu `--no-default-features --features valkey` (aŭ `mariadb`, `oracle`): en tiu okazo la enkonstruita tavolo nur ekspozigas agordojn, modulajn priskribojn, rultempajn indikilojn kaj fakturajn segmentojn, dum SQL-tipoj kiel `AnyDbInstance` kaj `EmbedSqlSession` ne estos kompilitaj.

## Agordoj

`AnyDbConfig` ampleksas ŝlosilspacon, kernan elekton, laboran memoron, agordojn por TiKV 9, gRPC-kunpremadon, aŭtokaŝon de AutoID, TLS, fakturan skribadon kaj rezervspacon por malvarma konservado. Kiam `pd_endpoint_li` estas malplena, oni uzas determinisman simulitan klusteron en-procese; kiam ĝi ne estas malplena, oni konektiĝas al PD, analizos aŭ kreas la ŝlosilspacon, trovas konservajn nodojn kaj starigas veran TiKV-klienton.

`tls_mode_explicit` registras, ĉu la reĝimo estis eksplicite difinita de la funkciigisto: kiam atestiloj disponeblas, nur la deduktita reĝimo estas altigita al `allow`, dum eksplicite difinita `disabled` restas senŝanĝa. `auto_create_keyspace` kontrolas, ĉu la ŝlosilspaco estu aŭtomate kreata, se ĝi mankas.

Ŝlosilaj limigoj:

- `default_org_timeout` servas nur kiel ŝablono dum `CREATE ORG`; la defaŭlta `0` signifas senliman. En rultempo ne ekzistas ĝenerala rigida supra limo por tempolimo.
- Seanca tempolimo estas determinata per la plej malgranda nula valoro inter la niveloj de organizo, datumbazo, rolo kaj seanco; `SET ... = 0` aŭ tro granda valoro ne povas superregi la nulan supran limon de pli alta nivelo.
- Defaŭltaj valoroj de `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` defaŭte estas `None`.

## Semantiko de plenumado de instrukcioj

- `SimpleQuery` povas enhavi plurajn komandojn: `execute_simple` plenumas ilin unu post alia laŭ la limoj donitaj de la analizilo, redonas la eliron de ĉiu komando kaj haltas ĉe la unua fiasko. Fiasko ene de eksplicita transakcio revokas la nunan transakcion kaj enigas la staton `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` konservas la profundon de konservopunktoj ene de la nuna transakcio; ilia uzo ekster transakcio redonos `25P01`. `BEGIN ISOLATION LEVEL ...` komencas transakcion kun la petita izoleca nivelo; skribaj devioj en serialeblaj transakcioj estas rifuzataj dum submetado per predikata kontrolado kaj redonas `40001`.
- Trajtoj Portaloj estas konkretigitaj kaj ĉiuj iliaj linioj kaŝmemorataj dum la unua `Execute`; postaj `Execute`-alvokoj nur elprenas rezultojn laŭ la ofseto, sen replenumi DML. Tempolimoj estas kontrolataj antaŭ la ligado.
- CTE por datummodifo unue plenumas `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, konkretigas la redonitajn liniojn kiel `VALUES`-rilaton, kaj poste plenumas la ĉefan komandon; modifaj CTE sen `RETURNING` ne estas subtenataj. En implicita transakcio, la tuta komando estas submetata en la sama transakcio.
- SQL-kurzoroj estas materialigitaj ene de transakcio per `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` subtenas `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` kaj `BACKWARD`. `CLOSE` fermas unu kurzoron aŭ ĉiujn kurzorojn. Ne tenataj kurzoroj estas fermataj ĉe komento aŭ revoko. `WITH HOLD` redonas `0A000`.
- La tempomarkoj de la instrukcio (ekz. `now()` kaj `current_timestamp`) restas konstantaj inter ĉiuj vicoj kaj esprimoj ene de la sama instrukcio.
- DML sen `RETURNING` ankoraŭ generas `INSERT 0 N`, `UPDATE N` kaj `DELETE N` laŭ la nombro de efektive tuŝitaj vicoj.
- `ON CONFLICT DO UPDATE` supermetas la kolumnojn en la `SET`-klauzo nur per la valoroj de la konflikta vico. Kaj `EXCLUDED` kaj la kolumnoj de la celotablo povas partopreni en la esprimakalkulo. Kiam `anydb.on_conflict_defer_autoid` estas aktivigita, unue estas kontrolataj konfliktoj de ĉefaj ŝlosiloj kaj unikaj indeksoj, kaj poste estas asignata AutoID. Malsukcesa skribo revokas la lastan asignon de AutoID. Dua trafo de la sama konflikta celo ene de la sama komando redonas `21000`. `DO UPDATE`, `DO SELECT` kaj `MERGE` ĉiu portas sian natan erarmesaĝon de PostgreSQL.

## Dua-rangaj kapabloj

`SessionHandle` prilaboras aron da etenditaj instrukcioj antaŭ la planilo:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` kaj senparametra `SELECT func()` estas kompilitaj kaj plenumataj de `anydb_plpgsql`. La nuna gastiganto plenumas nur kontrolfluon, asignojn, `RAISE` kaj esprimojn. SQL enplektita en la funkcikorpo redonas `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registras deskriptorojn por `anydb_trigger`. Antaŭ kaj post `INSERT`/`UPDATE`/`DELETE`, instrukci-nivelaj `BEFORE`/`AFTER`-ekscitiloj estas ekscititaj unufoje por ĉiu evento. La protokolo de simplaj demandoj kaj tiu de etenditaj demandoj dividas la saman vojon de ekscitiloj. Viconivelaj ekscitiloj kaj ekscitiloj de transiraj tabloj ankoraŭ bezonas subtenon de la vica pipo de la plenumilo.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` kreas direktorion `anydb_partition`. `partition_for(table, key)` redonas la kongruan fizikan particion.
- `to_tsvector(...) @@ to_tsquery(...)` estas rekte taksata de `anydb_fts`. La parametroj estas disigitaj laŭ la komoj sur la plej supra nivelo; komoj ene de katenaj valoroj ne estas disigitaj. `LISTEN`/`UNLISTEN`/`NOTIFY` estas disvastigataj per la aŭskultotablo de la sesio de la motoro. `take_notification_li()` retrovas kaj liveras notifojojn. `NOTIFY` estas liverata nur kiam la transakcio estas komentita. Pendantaj elementoj estas forĵetitaj ĉe revoko aŭ malsukceso de instrukcio. `rls_visible(table, cmd, ...)` determinas la videblecon de vicoj per `RlsPolicy`/`RlsPlan`.

## Topologio kaj fermo

`new()` elektas kernon per `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Kiam `pin_cpu_li` ne estas malplena, estas uzata `Placement::PinList`. Se CPU-ligo estas rifuzita en limigita ujo, la elektita kerno estas konservata kaj estas registrita klara averta taglibra eniro.

`run_topology()` uzas `hio::run_each` por lanĉi la efektivajn `N + 1` ligitajn fadenojn. Ĉiu fadeno interne vokas `pin_verify`. La Infra-kerno kolektas `CoreState` de ĉiuj laboraj kernoj, transdonas la ricevajn finpunktojn apartigitajn de `ChangeWatcher` al la koncernaj laboraj kernoj, kompletigas la fakturajn fendojn kaj antaŭenigas la sekurecajn punktojn de GC en la reala klastero. Ĉiu labora kerno konstruas sian propran motoron kaj rulas la laborciklon provizitan de la vokanto.

La Infra-kerno ekskluzive regas la ordigitan direktorian CDC-pipon, la kunordigon de GC kaj la fakturitan likvidon. Inter la laboraj kernoj ne estas dividata skribebla komerca stato. `CdcPipeline` projekcias komentitajn ŝanĝojn kiel kompaktajn enirojn de `InvalidationKey`. `ChangeWatcher` distribuas la enirojn laŭ la ordo de komento al la direktoriaj, organizaĵaj, AutoID-aj kaj particiaj malvalidigaj prilaborantoj de ĉiu labora kerno. Kiam la ringa vico de iu labora kerno plenigas, la ĝisdatigoj estas kunigitaj en unu tutan malvalidigan notifon kaj liverataj post resaniĝo, sen silente perdiĝi. La enplektita unu-fadena assembleja kodo dividas la saman `ChangeWatcher`-finpunkton kun `run_topology`.

La unuopaĵa fendo estas atomia flago sur proceza nivelo. Kiam dua instanco estas kreita en la sama procezo, estas redonata `Error::DuplicateInstance`. Post kiam la unua instanco estas liberigita, la flago sekve estas liberigita. `shutdown()` ĉesas ricevi taskojn kaj liberigas la flagon, sen lasi iujn ajn restaĵajn tenilojn.
