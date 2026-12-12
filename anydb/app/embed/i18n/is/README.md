# anydb

`anydb` er innbyggður vélaíra crate fyrir anydb: innan ferlisins er sett saman „einn Infra/CDC/GC-kjarni + N SQL-vinnukjarnar", beint kallið á skráningarkerfi, framkvæmdakerfi og TiKV-viðskipta, sleppt er við kóðun og afkóðun PostgreSQL Wire.

Þetta leysir tvo tegundir vandamála:

- Forrit eða prófanir þurfa að keyra raunverulegt fjölleigju SQL-vélkerfi í sama ferli án net- og samskiptaregluóþarfa;
- Þjónustuskilningi `anydbd` þarf endurnýtanlegan keyrslugrunn: val kjarna, binding, útbreiðsla bilana milli kjarna, samantekt gjaldskrár og fagleg lokun eru öll samræmd hér.

## Fljótleg upphaf

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Bættu við einum Infra-kjarna, alls 3 kjarnar
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` hefur aðeins eitt sessarými á núverandi þráði. Endurtekin stofnun skilar `Error::DuplicateInstance`, en hægt er að stofna aftur eftir að fyrsta tilvikið hefur verið eytt.

## Kjarnategundir

- `AnyDbInstance`: hefur Infra-kjarna og `worker_core_cnt` vinnukjarna; sér um val kjarna, röðuð útbreiðslu CDC-bilana, gjaldskrár og stjórnunarröð.
- `SessionHandle`: `!Send` innbyggður SQL-handfesti, bundinn við núverandi reactor. Setningar eru framkvæmdar í gegnum `anydb_parser -> anydb_plan -> anydb_exec`, sýndarvörur eru samsettar af `anydb_sysview`, `EXPLAIN` er endurgerð af `anydb_gen`; styður JOIN milli fleiri talna, `WHERE`, samantekt, gluggafall, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, skýrar viðskipti og viðbótar samskiptareglustika.
- `PgTenantAuth`: innskráningargreining og tengingarundirbúningur byggð á `TenantPlane`, beinir samkvæmt röðinni TLS SNI, `tenant`-stikunni, `user@tenant` og sjálfgefnum leigjanda, og framkvæmir hámarksfjölda tenginga á þremur stigum (leigjandi/gagnagrunnur/hlutur) með `SYS_CONN_LEASE`.
- `EmbedSqlSession`: útfærir `SqlSessionSpi`, gerir `pg/server` kleift að stýra beint yfir PG Wire-tengingu.
- `EmbedReplBackend`: útfærir `ReplBackend` í `pg/repl`; sessarými og stöðustig skjásetningar eru háð atómlegri compare-and-put með bjartsýni Percolator-viðskiptum, breytingarásin kemur frá CDC í sama keyspace.
- `UsageFlushMsg`: `Copy` gjaldskrárhluti, sendur frá vinnukjarna til Infra-kjarna með `hio::chan`.

## Eiginleikastýring

`pg`-eiginleikinn virkjar heila SQL-framkvæmdarrás, Tier-2, textaleit og deilingargetu, og dregur inn háðan `sql/*`, `anydb_fts`, `anydb_partition` o.s.frv.; `mariadb`, `oracle` og `valkey` skráa í bili aðeins eigin `EngineModuleSpi`-lýsingar og innleiða ekki SQL-stakk.

Ef aðeins þarf vélkerfi sem ekki er PostgreSQL má nota `--no-default-features --features valkey` (eða `mariadb`, `oracle`): innbyggða lagið afhendir aðeins stillingar, lýsingar eininga, keyrslumælikvarða og gjaldskrárhluta; SQL-tegundir eins og `AnyDbInstance` og `EmbedSqlSession` eru ekki þýddar inn.

## Stillingar

`AnyDbConfig` nær yfir keyspace, val kjarna, work_mem, stillingar fyrir TiKV 9, gRPC-þjöppun, AutoID-geymslu, TLS, gjaldskrárþurrkun og kalda lagerpláss. Ef `pd_endpoint_li` er tómur er notað ákvarðanlegt mock-safn innan ferlisins; annars er tengt við PD, greint eða búið til keyspace, fundið store og reist raunverulegur TiKV-viðskiptavinur.

`tls_mode_explicit` skráir hvort aðgerðaraðilinn hafi gefið stillinguna skýrt: aðeins ályktað stilling er uppfærð í `allow` þegar öll vottorð eru til staðar, en skýrt gefin `disabled` helst óbreytt. `auto_create_keyspace` stýrir því hvort búið sé til keyspace þegar það vantar.

Mikilvægar takmarkanir:

- `default_tenant_timeout` er aðeins sniðmát fyrir `CREATE TENANT`-sköpun, sjálfgefið `0` þýðir engin takmörk; á keyrslutíma er engin yfirgripstímamörk.
- Tímamörk sessar eru tekin sem minnsta ekki-núllgildið af fjórum stigum (leigjandi, gagnagrunnur, hlutur, sessi), `SET ... = 0` eða of stór gildi geta ekki farið fram yfir ekki-núll hámark æðra stigs.
- `autoid` notar sjálfgefið `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` er sjálfgefið `None`.

## Merking framkvæmdar setninga

- Ein `SimpleQuery` getur innihaldið margar setningar: `execute_simple` framkvæmir þær eina af annarri samkvæmt setningamörkum greinirans, skilar úttaki hverrar setningar og stöðvar við fyrstu mistök. Mistök innan skýrra viðskipta valda afturköllun viðskiptanna og setja sessina í `Failed`-stöðu. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` halda skammti varapunkta innan núverandi viðskipta; notkun þeirra utan viðskipta skilar `25P01`; `BEGIN ISOLATION LEVEL ...` opnar viðskipti með óskandi einangrunarstigi, skrifa-afvik í raðaðri einangrun er hafnað við samþykki með skilyrðisathugun og skilar `40001`.
- Væntanlegt Portal er gert áþreifanlegt og geymt í minni við fyrstu `Execute`; síðari `Execute` skera aðeins út frá fjarlægð og endursenda ekki DML. Tímamörk eru athuguð áður en binding fer fram.
- CTE sem breyta gögnum eru fyrst framkvæmd sem `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, og skilaröðin er gerð að `VALUES`-tengslum áður en aðalsetningin er keyrð. CTE sem breyta gögnum án `RETURNING` eru ekki studd. Í óskýrum viðskiptum eru öll setningarnar samþykktar innan sama viðskipta.
- SQL-gangaraðar eru myndaðir með `DECLARE ... CURSOR FOR` innan viðskipta; `FETCH`/`MOVE` styðja `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` og `BACKWARD`, en `CLOSE` loka einum eða öllum gangaraðum; gangaraðar sem eru ekki í eigu eru lokaðir við staðfestingu eða afturköllun, `WITH HOLD` skilar `0A000`.
- Útsagnartímar á borð við `now()` og `current_timestamp` eru samkvæmir á milli allra raða og úttrykka í sömu útsögn.
- DML án `RETURNING` skilar samt `INSERT 0 N`, `UPDATE N` og `DELETE N` eftir raunverulegu fjölda áhrifa á raðir.
- `ON CONFLICT DO UPDATE` yfirskrifar aðeins `SET`-sétturnar frá mótsagnarráðunum; bæði `EXCLUDED` og setur marktaflsins geta tekið þátt í úttrykkjunum; þegar `anydb.on_conflict_defer_autoid` er virkt er fyrst skoðað hvort mótsögn sé við lykilvísun eða einstakleikavísun áður en AutoID er úthlutað, og ef skráning mistekst er síðasta úthlutunin afturkallað. Ef sama mótsagnarmarkmið er fundið í annað sinn í sömu skipun skilar hún `21000`; `DO UPDATE`, `DO SELECT` og `MERGE` bera hver sína upprunalega PostgreSQL-viðvörun.

## Hæfileikar af tísku 2

`SessionHandle` vinnur úr hóp af viðbótarútsögnum fyrir skipuleggjann:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` og `SELECT func()` án færibreyta eru þýdd og keyrð af `anydb_plpgsql`. Núverandi gestvirki keyra aðeins stjórnunarflæði, úthlutanir, `RAISE` og úttrykk; SQL sem er innfelld í líkama fallar skilar `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` skráir lýsingarmerki fyrir `anydb_trigger`; fyrir og eftir `INSERT`/`UPDATE`/`DELETE` eru hvatar á útsagnastigi, `BEFORE`/`AFTER`, keyrðir einu sinni fyrir hvern atburð; einfaldar og víðkaðar fyrirspurnir fylgja sömu hvataferli, en hvatar á raðastigi og með umskiptatöflum krefjast enn raðaflæðis keyrslumaskíns.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` býr til möppuna `anydb_partition`, og `partition_for(table, key)` skilar þeirri eðlilegu skiptingu sem fundin er.
- `to_tsvector(...) @@ to_tsquery(...)` er metin beint af `anydb_fts`; færibreyturnar eru skiptar eftir kommum á efsta stigi, en kommur innan strengja eru ekki skildir; `LISTEN`/`UNLISTEN`/`NOTIFY` eru dreift með sessaskoðunartöflu í vélinni og `take_notification_li()` sækir og afhendir þau. `NOTIFY` er aðeins afhent við staðfestingu viðskipta; við afturköllun eða mistök útsagnar eru geymd atriði fargað. `rls_visible(table, cmd, ...)` ákvarðar sjánleika raða með `RlsPolicy`/`RlsPlan`.

## Topología og lokun

`new()` velur kjarna með `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; ef `pin_cpu_li` er ekki tómt er `Placement::PinList` notað. Ef takmarkað ílát neitar að binda við CPU er valinn kjarni haldið og skráð er ein skýr ávarningur.

`run_topology()` notar `hio::run_each` til að ræsa `N + 1` bundna þræði í raun: innan hvers þráðs er `pin_verify` kallað; Infra-kjarninn safnar `CoreState` frá öllum vinnukjörnum, afhendir móttökuaðila sem `ChangeWatcher` hefur skilið til viðeigandi vinnukjarna, þjappar gjaldskilaskiptingunni og ýrir áfram öryggispunktum GC á raunverulegu klöstri. Hver vinnukjarni stofnar sína eigin vél og keyrir vinnuhring sem kallandinn veitir.

Infra-kjarninn hefur einræði á skipulagðri CDC-þræðingu fyrir skrár, samstillingu GC og þjöppun gjaldskilja; vinnukjarnarnir deila ekki ritanlegri viðskiptastöðu síná milli. `CdcPipeline` umbreytir staðfestum breytingum í þjappaðar `InvalidationKey`, og `ChangeWatcher` afhendir þær í staðfestingaröðu til skráa-, leigjanda-, AutoID- og skiptingarskerðingarvinnslu hvers vinnukjarna. Þegar hringrásarröð vinnukjarna er full eru atburðir sameinaðir í eina heildarskerðingu og afhentir að nýju eftir endurheimt, án þess að pakkar fargist hljóðlega. Innbyggð einþræða uppsetning og `run_topology` nota sömu `ChangeWatcher`-aðila.

Einstaklingsstaða er atómmerki á ferlastigi: annað tilfelli í sama ferli skilar `Error::DuplicateInstance`, og merkinu er sleppt þegar fyrsta tilfellið er eytt. `shutdown()` hættir að móta vinnu og sleppir merkinu; engin eftirstandandi handföng myndast.
