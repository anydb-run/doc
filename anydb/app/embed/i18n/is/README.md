# anydb

`anydb` er innbyggður vélapakki fyrir anydb: hann setur „einn Infra/CDC/GC-kjarna + N SQL-vinnukjarna“ saman innan ferlis, kallar beint á gagnaskrána, framkvæmdaraðilinn og TiKV-þjónustuklútna, án þess að nota PostgreSQL Wire-kóðun/afkóðun.

Þetta leysir tvær tegundir vandamála:

- Forrit eða prófunir þurfa að keyra raunverulegan SQL-vél fyrir mörg samtök í sama ferli, án net- eða samskiptaregluálags;
- `anydbd`-þjónninn þarf endurnýjanlegan keyrslugrunn: val kjarna, binding, útsending ógildingar milli kjarna, samantekt gjaldskráar og róleg lokun eru öll miðstýrð hér.

## Fljótleg byrjun

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // bætir við 1 Infra-kjarna, alls 3 kjarnar
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` hefur eitt instansslóð á hverjum þráð. Tvíföld sköpun skilar `Error::DuplicateInstance`; hægt er að endurmynda instansinn eftir að fyrri instans hefur verið eytt.

## Kjarnatýpur

- `AnyDbInstance`: á Infra-kjarnann og `worker_core_cnt` vinnukjarna; ber ábyrgð á val kjarna, röðuðri CDC-ógildingarútsendingu, gjaldskrá og stýrilöðum.
- `SessionHandle`: `!Send` innbyggður SQL-handfari sem er bundinn við núverandi endurvakt. Yfirlýsingar eru framkvæmdar í gegnum `anydb_parser -> anydb_plan -> anydb_exec`; sýndarvörur eru myndaðar af `anydb_sysview` og `EXPLAIN` er teiknað af `anydb_gen`. Styður JOIN milli mörgra taflna, `WHERE`, samantekt, gluggaföll, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, skýrar gagnaviðskipti og útvíktaðar samskiptareglustika.
- `PgOrgAuth`: leysir innritun og samþykkir tengingar á grundvelli `OrgPlane`, beinir samkvæmt röðinni TLS SNI, `org`-stika, `user@org` og sjálfgefnu samtökinu, og framfylgir takmörkunum á tengingum á samtaka-, gagnagrunns- og hlutastigi með `SYS_CONN_LEASE`.
- `EmbedSqlSession`: útfærir `SqlSessionSpi`, sem gerir `pg/server` kleift að stýra henni beint yfir PG Wire-tengingar.
- `EmbedReplBackend`: útfærir `ReplBackend` úr `pg/repl`; slóðir og vatnsm
- `UsageFlushMsg`: `Copy`-reikningshluti sem sendur er frá vinnukjörnum til Infra-kjarnans með `hio::chan`.

## Eiginleikasvæði

`pg`-eiginleikinn virkjar alla SQL-útfærslukeðjuna, Tier-2, fulltextaleit og skiptingareiginleika og dregur með sér háðleika á borð við `sql/*`, `anydb_fts` og `anydb_partition`; `mariadb`, `oracle` og `valkey` skráa í dag aðeins eigin `EngineModuleSpi`-lýsingar án þess að draga SQL-stakkinn inn.

Þegar aðeins er óskað eftir vélinni sem ekki er PostgreSQL skal nota `--no-default-features --features valkey` (eða `mariadb`, `oracle`): innbyggða lagið afhendir þá aðeins stillingar, modúlulýsingar, keyrslumælikvarða og reikningsskila, en SQL-gerðir á borð við `AnyDbInstance` og `EmbedSqlSession` eru útilokaðar úr smíði.

## Stillunir

`AnyDbConfig` nær yfir lyklarými, kjarnaval, work_mem, stillingu TiKV 9, gRPC-þjöppun, AutoID-geymslu, TLS, reikningsflutning og staðgengla fyrir köldu lög. Þegar `pd_endpoint_li` er tómt er fastur svigrússkluster inni í ferlinu notaður; þegar það er ekki tómt er tengt við PD, lyklarýmið leyst eða búið til, geymslur fundnar og raunverulegur TiKV-þjónn settur upp.

`tls_mode_explicit` skráir hvort stjórnandinn tilgreindi haminn skýrt: aðeins sjálfkrafa ályktaður hamur er uppfærður í `allow` þegar vottorð eru tiltæk, en skýrt tilgreindur `disabled` breytist ekki. `auto_create_keyspace` stýrir því hvort lyklarými sé búið til þegar það vantar.

Lykilatrið:

- `default_org_timeout` er aðeins fyrirmynd við stofnun fyrir `CREATE ORG`; sjálfgefið gildi `0` þýðir engin takmörk. Engin heildarbörn tímamörk eru til á keyrslutíma.
- Tímamörk setningar er ákvarðað með því að taka minnsta gildið sem er ekki núll yfir org-, gagnagrunns-, hlut- og setningastigi; `SET ... = 0` eða of stórt gildi getur ekki yfirskrifað takmörk sem eru ekki núll á hárráðandi stigi.
- Sjálfgefn gildi `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` er sjálfgefið `None`.

## Merkingar yfirlýsinguútfærslu

- Eitt `SimpleQuery` getur innihaldið fleiri yfirlýsingar: `execute_simple` keyrir þær hverja fyrir sig við mörkin sem greinirinn skilgreinir, skilar úttaki hverrar yfirlýsingar og stöðvar við fyrsta mistök. Mistök innan skýrrar viðskiptaröðar afturkalla núverandi viðskiptiröð og koma kerfinu í `Failed`-ástandið. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` viðhalda vistunarpunktadýpt innan núverandi viðskiptaröðar; notkun þeirra utan viðskiptaröðar skilar `25P01`. `BEGIN ISOLATION LEVEL ...` byrjar viðskiptiröð á óskaðu einangrunarstigi; skrifufrávíking í samræmdum viðskiptaröðum er hafnað við samþykki með skilyrðasannprófun og skilar `40001`.
- Væntandi skrunari (Portal) efna og geymir allar raðir við fyrsta `Execute`-kallið; síðari `Execute`-köll skera aðeins út frá fjarlægð og endurkvæma ekki DML. Tímatakmarkanir eru athugaðar áður en tenging fer fram.
- Gagnabreytingar-CTE keyra fyrst `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, efna skiluðum röðum í `VALUES`-samband og keyra síðan aðalyfirlýsinguna; breytingar-CTE án `RETURNING` eru ekki studd. Við óbeinar viðskiptaröður er all yfirlýsingin samþykkt innan sömu viðskiptaröðar.
- SQL-skrunara verða efnaðir innan viðskiptaröðar með `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` styðja `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` og `BACKWARD`. `CLOSE` loka einum skrunara eða öllum skrunörum. Óhaldnir skrunara eru lokaðir við samþykki eða afturköllun. `WITH HOLD` skilar `0A000`.
- Tímasegl yfirlýsinga, svo sem `now()` og `current_timestamp`, haldast samkvæm í öllum röðum og formúlum innan sömu yfirlýsingar.
- DML án `RETURNING` mynda samt `INSERT 0 N`, `UPDATE N` og `DELETE N` út frá raunverulega fjölda áhrifaraka.
- `ON CONFLICT DO UPDATE` yfirskrifar aðeins `SET`-dálkana úr mótsagnarröðinni. Bæði `EXCLUDED` og dálkar marktafls geta tekið þátt í formúlum. Þegar `anydb.on_conflict_defer_autoid` er virkt eru mótsagnir við aðallykil og einstaklegan vísibun greindir fyrst áður en AutoID er úthlutað. Skrifamistök afturkalla síðustu AutoID-úthlutun. Önnur högg á sama mótsagnarmarkmið innan sömu skipan skilar `21000`. `DO UPDATE`, `DO SELECT` og `MERGE` bera hvert sitt eiginleika villuboð PostgreSQL.

## Getur af 2. stigi

`SessionHandle` vinnur safn af viðbótaryfirlýsingum áður en skipuleggjinn tekur við:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` og `SELECT func()` án stika eru þýdd og keyrð af `anydb_plpgsql`. Núverandi gesthvöl keyrji aðeins stjórnunarrásir, úthlutanir, `RAISE` og tjáningar. SQL sem er innfellt í líkama fallis skilar `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` skráir lýsikerfi fyrir `anydb_trigger`. Fyrir og eftir `INSERT`/`UPDATE`/`DELETE` virkjast yfirlýsingarstig `BEFORE`/`AFTER`-triggjar einu sinni fyrir hvern atburð. Einföldu og víðtæku fyrirspurnarsamkomulagið deila sama triggjarstíg. Triggjar á röðastigi og umskiptatöflur krefjast enn röðleiðslu keyrsluumsjónarinnar.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` býr til `anydb_partition`-mappu. `partition_for(table, key)` skilar samsvarandi eðlisfræðilega skiptingunni.
- `to_tsvector(...) @@ to_tsquery(...)` er metið beint af `anydb_fts`. Stikar eru skiptir upp við kommur á efsta stigi. Kommur innan strengja eru ekki skiptar. `LISTEN`/`UNLISTEN`/`NOTIFY` eru sendar í gegnum hlustunartöflu sesssins í vélinni. `take_notification_li()` sækir og afhendir tilkynningar. `NOTIFY` er aðeins afhent við staðfesting viðskipta. Bíandi atriði eru felld við afturköllun eða mistök yfirlýsingar. `rls_visible(table, cmd, ...)` ákvarðar sjánleika raða með `RlsPolicy`/`RlsPlan`.

## Topólógía og lokun

`new()` velur kjarna með `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Þegar `pin_cpu_li` er ekki tóm er `Placement::PinList` notað. Ef CPU-tenging er hafnað í takmarkaðri íláti er valinn kjarni haldinn og ein skýr viðvörun skráð.

`run_topology()` notar `hio::run_each` til að ræsa raunverulegu `N + 1` bundnu þræðina. Hver þráður kallar innanhúss `pin_verify`. Infra-kjarninn safnar `CoreState` frá öllum vinnukjörnum, afhendir móttökuaðgangana sem eru skildir frá `ChangeWatcher` viðeigandi vinnukjörnum, loksar endurgjaldsskeið og færir öryggispunkta GC fram á raunverulega klöstrið. Hver vinnukjarni byggir sína eigin vélmót og keyrir vinnuhringinn sem kallandinn veitir.

Infra-kjarninn á eitt og sér CDC-ferlunni fyrir vörulistann, GC-samstillingu og lokafestingu reikninga. Vinnukjarnar deila ekki ritanlegri viðskiptastöðu. `CdcPipeline` fletur staðfestar breytingar út í þjappaðar `InvalidationKey`-færslur. `ChangeWatcher` miðlar þeim í staðfestingaröð til ógildingarstýra vörulista, stofnana, AutoID og skiptingaraðila hvers vinnukjarna. Þegar hringröð vinnukjarna er full eru uppfærslur sameinaðar í eina heildarógildingu og miðlað eftir endurheimt, án hljóðlausa tapa. Innbyggða einþræða safnið og `run_topology` deila sömu `ChangeWatcher`-endanum.

Einstaklingsstaðan er atómmerki á ferlastigi. Ef annur instansur er búinn til í sama ferli skilar `Error::DuplicateInstance`. Merkinu er sleppt þegar fyrri instansurinn er eyttur. `shutdown()` hættir að taka við vinnu og sleppir merkinu. Engar eftirstöðvandi hönd verða til.
