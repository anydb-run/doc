# anydb

`anydb` er innfelldur crate-pakki anydb: hann setur saman „einn Infra/CDC/GC kjarni + N SQL vinnukjarna" innan ferlisins, kallar beint gagnaskrá, útfærara og TiKV forrit, og sleppir kóðun og afkóðun í PostgreSQL Wire.

Þetta leysir tvær tegundir vandamála:

- Notkun eða prófun þar sem raunverulegur fjártengdur SQL-hrekkari þarf að keyra í sama ferli, án net- eða samningskostnaðar;
- `anydbd` þjónusta þarf endurnotanlegan rúnvanda: kjarnaúrvall, tengingu, CDC-gjörleysisbrot yfir kjarna, rekningarsöfnun og stýrða niðurkeyringu eru öll miðlægð hér.

## Hraðræði

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Bæta við 1 Infra kjarna, 3 kjarnar samtals
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` leyfir aðeins eitt dæmi á hverri ítröð. Endurtekin sköpun skilar `Error::DuplicateInstance`; fyrsta dæmið má aðeins endurskapa eftir frelsun.

## Kjarnatýpur

- `AnyDbInstance`: eigir Infra kjarna og `worker_core_cnt` vinnukjarna; ábyrgur fyrir kjarnaúrvalli, raðaðri CDC-gjörleysisbroti, greiðslu og stjórnstreiðu.
- `SessionHandle`: innfelldur SQL-stikill, `!Send`, bundinn við núverandi Reactor. Setningar eru útfærðar í gegnum `anydb_parser -> anydb_plan -> anydb_exec`; gervitöflur samsettar af `anydb_sysview`, `EXPLAIN` teiknað af `anydb_gen`. Styður mörgjafla-JOIN, `WHERE`, samantekt, gluggaföll, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, sýnileg skipti og stækkaða samningsstilla.
- `PgOrgAuth`: innskráningargreining og tengslómgóðkenning byggð á `OrgPlane`; stýring í röð: TLS SNI, `org` stika, `user@org`, sjálfgefinn leigutaki; tengilökur framkvæmdar í leigutaka/gagnagrunn/ahlutverkastigi með `SYS_CONN_LEASE`.
- `EmbedSqlSession`: útfærir `SqlSessionSpi`, gerir `pg/server` kleift að rekja PG Wire tengingu beint.
- `EmbedReplBackend`: útfærir `ReplBackend` í `pg/repl`; garðar og myndsæi-þursmörk notuð sjálfsprottuð Percolator-skipti fyrir atóma samanburð-og-setja (CAS); breytingastraumur frá CDC í sama lykilrummi.
- `UsageFlushMsg`: `Copy` greiðslusnið sem vinnukjarnar senda í Infra kjarna með `hio::chan`.

## Eiginleikaskipti

`pg` eiginleiki getur virkjað allan SQL-útfærsluflokk, Tier-2, heildartextaleit og skiptingu og innleiðir `sql/*`, `anydb_fts` og `anydb_partition` sem birðingakreflur; en `mariadb`, `oracle` og `valkey` skráa nú aðeins sinn `EngineModuleSpi` lýsara og leiða ekki SQL-staka.

Þegar aðeins ó-PostgreSQL hrekkarar eru þarf, notið `--no-default-features --features valkey` (eða `mariadb`, `oracle`): innfellda lagið berr þá aðeins stillingar, efnislýsara, rúnvísmálar og greiðslusnið, og SQL-tög eins og `AnyDbInstance` og `EmbedSqlSession` eru ekki hleðin inn.

## Stillunir

`AnyDbConfig` nær yfir lykilrumm, kjarnaúrvall, vinnukortminn, TiKV 9-stillingu, gRPC þjöppun, AutoID-skyrðu, TLS, greiðsluuppblástur og kaldgeymsluplass. Þegar `pd_endpoint_li` er tómt er innferlisstæð, ákveðin hermið notuð; þegar ekki tómt er tengt við PD, leyst eða skapað lykilrumm, fundnar geymslunóðir og settur upp raunverulegur TiKV forrit.

`tls_mode_explicit` geymir hvort hamurinn var sérstaklega tilgreindur af stjóra: þegar vottorð er til fátt er aðeins áfréttaður hamur hækkaður í `allow`, en sérstaklega tilgreindur `disabled` breytist ekki. `auto_create_keyspace` stýrir því hvort lykilrummið eigi að vera sjálfkrafa skapað þegar það vantar.

Lykilskilyrði:

- `default_org_timeout` virkar aðeins sem mælikerruborð við sköpun á `CREATE ORG`; sjálfgefin `0` þýðir ótakmörkuð. Engin heildartakmarkun á tímaþrotum er við rún.
- Seimsí-tímaþrot er ákvarðað af lægsta ó-jöfnu gildinu á samtök-, gagnagrunns-, hlutverka- og seimsí-stigi; `SET ... = 0` eða of stórt gildi getur ekki yfirgengist ó-jöfnu hámarki efra stigs.
- Sjálfgefin `autoid` gildi: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` er sjálfgefið `None`.

## Merkingar yfirlýsinguútfærslu

- `SimpleQuery` getur innihaldið fleiri en eina setningu: `execute_simple` útfærir setningarnar ein af annari í mörkum sem skýrskyrðurinn gefur, skilar úttaki hverrar og stöðvar við fyrsta mistök. Mistök innan sýnilegrar skiptingar þrýstir aftur núverandi skiptingu og stöðvan er `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` halda varðgæslumarki innan núverandi skiptingar; notkun utan skiptingar skilar `25P01`. `BEGIN ISOLATION LEVEL ...` hefur skiptingu á óskaðri samlíkanleika-stigi; skrifvillur í samlíkaneiri skiptingu eru neitaðar með spáravalideringu við skrif og skila `40001`.
- Biðandi Portalar mynda og geyma allar línur við fyrstu `Execute`; seinni `Execute` kall klippa aðeins niðurstöðum eftir afdrátt án endurkeyringu DML. Tímaþrot er skoðað áður en tenging er gerð.
- Gögnabreytingar-CTE keyra fyrst `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, mynda til komna lína sem `VALUES` tengingu og keyra svo meginsetninguna; breytingar-CTE án `RETURNING` eru ekki studdar. Undir sjálfkrefri skiptingu er öll setningin lokuð í sömu skiptingu.
- SQL-gangaraðir verða gerðar áþreifanlegar innan viðskipta með `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` styðja `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` og `BACKWARD`. `CLOSE` loka einni gangarað eða öllum gangaraðum. Gangaraðir án `WITH HOLD` eru lokaðir við commit eða rollback. `WITH HOLD` skilar `0A000`.
- Tímaþrif setninga (eins og `now()` og `current_timestamp`) haldast samkvæm fyrir allar raðir og tjáningar innan sömu setningar.
- DML án `RETURNING` myndar samt `INSERT 0 N`, `UPDATE N` og `DELETE N` eftir raunverulegum fjölda áhrifahefta raða.
- `ON CONFLICT DO UPDATE` yfirskrifar aðeins dálkana í `SET`-hlutanum með gildum úr árekstrarraðinni. Bæði dálkar í `EXCLUDED` og í marktaflanu geta tekið þátt í útreikningi tjáninga. Þegar `anydb.on_conflict_defer_autoid` er virkt er fyrst athugað árekstrar við aðal- og einstakleikavísitölur og síðan úthlutað AutoID. Ef skrift mistekist er nýjasta AutoID-úthlutun afturkölluð. Önnur höfnun á sama árekstrarmarki innan sömu skipunar skilar `21000`. `DO UPDATE`, `DO SELECT` og `MERGE` bera hver sín eigin upphaflegu villuboð PostgreSQL.

## Aukafærni

`SessionHandle` vinnur úr röð viðbótarsetninga áður en skipuleggjinn kemur að:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` og `SELECT func()` án raka eru þýdd og keyrð af `anydb_plpgsql`. Núverandi gestir keyra aðeins stjórnflæði, úthlutun, `RAISE` og tjáningar. SQL sem er innflett í líkama fallar skilar `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` skrá lýsingu fyrir `anydb_trigger`. Fyrir og eftir `INSERT`/`UPDATE`/`DELETE` eru setningastigs `BEFORE`/`AFTER`-triggjarar kallaðir einu sinni fyrir hvern atburð. Einfalt fyrirspurnarferli og viðbótarfyrirspurnarferli deila sömu slóð fyrir triggarana. Triggarar á raðastigi og triggarar með umskiptatafla þurfa enn stuðning raðaráss keyranda.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` býr til `anydb_partition`-móppu. `partition_for(table, key)` skilar eðlisfræðilegri skiptingu sem passar við lykilinn.
- `to_tsvector(...) @@ to_tsquery(...)` er metið beint af `anydb_fts`. Rök eru aðskilin með toppstigs komma en komma innan strengja eru ekki notuð til skiptingar. `LISTEN`/`UNLISTEN`/`NOTIFY` eru dreifð með sessaskoðunartöflu vélarinnar. `take_notification_li()` sækir og afhendir tilkynningar. `NOTIFY` er aðeins afhent þegar viðskipti eru lokið með commit. Óafgreidd atriði eru fjarlægð við rollback eða mistök í setningu. `rls_visible(table, cmd, ...)` notar `RlsPolicy`/`RlsPlan` til að meta sjánleika raða.

## Topología og lokun

`new()` velur kjarna með `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Þegar `pin_cpu_li` er ekki tómt er `Placement::PinList` notað. Ef CPU-tenging er hafnað innan takmarkaðs samhengis er valinn kjarni haldinn og skýr viðvörun skráð í logga.

`run_topology()` notar `hio::run_each` til að ræsa raunverulega `N + 1` tengda þræði. Innan hvers þráðar er `pin_verify` kallað. Grunngerðarkjarninn safnar `CoreState` frá öllum vinnukjörnum, afhendir móttökuaðila sem `ChangeWatcher` skipti úr til samsvarandi vinnukjarna, lýkur gjaldskiptingum og ýtir áfram öryggispunktum GC á raunverulegum klasi. Hver vinnukjarni byggir sína eigin vél og keyrir vinnuhring sem kallandi veitir.

Grunngerðarkjarninn hefur einræði á skipulagðri CDC-rás fyrir möppu, samstillingu GC og reikningslokun. Vinnukjarnar deila ekki ritanlegri viðskiptastöðu sín á milli. `CdcPipeline` myndar þegar samþykktar breytingar sem þjappaðar `InvalidationKey`-upptökur. `ChangeWatcher` dreifir upptökum í samþykktarröð til möppu-, skipulags-, AutoID- og skiptingaraflýsingarvinnslu hvers vinnukjarna. Þegar hringrás vinnukjarna verður full eru uppfærslur sameinaðar í eina heildararflýsingartilkynningu og afhentar eftir endurheimt, án þess að týnast hljóðlega. Innflettaður einþráða-asm og `run_topology` deila sömu `ChangeWatcher`-móttökuaðila.

Einstaklingsrásin er atómmerki á ferlastigi. Ef annur instansur er búið til innan sama ferlis er `Error::DuplicateInstance` skilað. Þegar fyrri instansurinn er leystur úr minni er merkið einnig aflétt. `shutdown()` hættir að taka við verkefnum og leysir merkið án þess að skilja eftir neinar handföng.
