# anydb

`anydb` yw'r grate injan fewnosodedig ar gyfer anydb: mae'n adeiladu "un craidd Infra/CDC/GC + N craidd gweithredydd SQL" o fewn un broses, gan alw'r catalog, yr atebwr a chleient TiKV yn uniongyrchol, gan osgodi amgodio/goddeinu Wire PostgreSQL.

Mae'n ymdrin â dau gategori o broblemau:

- Mae angen i aplications neu brofion redeg injan SQL aml-organig go iawn yn yr un broses heb godi gwariant rhwydwaith neu brotocol;
- Mae angen i'r demon `anydbd` gael sylfaen amser-gweithredu ail-ddefnyddiol: mae dewis craiddau, rhwymo, darlledu gwrthdroi rhwng craiddau, crynhoi bilio a chau ddelwynol i gyd yn cael eu canoli yma.

## Dechrau'n Gyflym

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // ychwanegir 1 craidd Infra, 3 craidd i gyd
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

Mae gan `AnyDbInstance` un slot enghraifft fesul trwyth. Mae creu dwbl yn dychwelyd `Error::DuplicateInstance`; gellir ail-greu'r enghraifft ar ôl i'r un gyntaf gael ei hepgor.

## Mathau Craidd

- `AnyDbInstance`: mae'n berchen ar y craidd Infra a'r `worker_core_cnt` craidd gweithredydd; mae'n gyfrifol am ddewis craiddau, darlledu gwrthdroi CDC trefnus, bilio a chiw iau rheoli.
- `SessionHandle`: llawer SQL fewnosodedig `!Send` sy'n gysylltiedig â'r reactor cyfredol. Gweithredir datganiadau trwy `anydb_parser -> anydb_plan -> anydb_exec`; mae tablau rhithwir yn cael eu syntheseiddio gan `anydb_sysview` ac mae `EXPLAIN` yn cael ei darlunio gan `anydb_gen`. Mae'n cefnogi JOIN aml-dabl, `WHERE`, crynhoi, ffwythiannau ffenestr, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, trafodion eglur, a pharamedrau protocol estynedig.
- `PgOrgAuth`: datrys mewngofnodi a chaniatu cysylltiadau yn seiliedig ar `OrgPlane`, lwybro yn yr drefn hon: TLS SNI, y paramedr `org`, `user@org`, a'r org ddiofyn, ac yn gorfodi terfynau cysylltiad ar lefelau org/data/rol trwy `SYS_CONN_LEASE`.
- `EmbedSqlSession`: mae'n weithredu `SqlSessionSpi`, gan ganiatáu i `pg/server` ei gyrru'n uniongyrchol dros gysylltiadau PG Wire.
- `EmbedReplBackend`: mae'n weithredu `ReplBackend` o `pg/repl`; mae slotiau a marcwyr dŵr snapshot yn defnyddio trafodion Percolator optimistaidd ar gyfer cymharu-a-chudio atomig, gyda'r llif newidiadau yn cael ei ffynhonnellu o CDC yr un goferfaen allweddol.
- `UsageFlushMsg`: darn bilio `Copy` a anfonir gan graiddau gweithredydd i'r craidd Infra trwy `hio::chan`.

## Porthau Nodweddion

Mae'r nodwedd `pg` yn galluogi'r gadwyn weithrediad SQL lawn, Tier-2, chwilio testun-lawn, a nodweddion rhannu, gan dynnu dibynnau fel `sql/*`, `anydb_fts` a `anydb_partition`; ar hyn, mae `mariadb`, `oracle` a `valkey` yn cofrestru eu myneidiau `EngineModuleSpi` priodol yn unig, heb dynnu'r stac SQL i mewn.

Pan fo angen peiriant nad yw'n PostgreSQL yn unig, defnyddiwch `--no-default-features --features valkey` (neu `mariadb`, `oracle`): mae'r haen fewneddol yna'n datgelu gosodiad, myneidiau modlau, metrigau gweithrediadol, a slices bilio yn unig, tra bod mathau SQL fel `AnyDbInstance` a `EmbedSqlSession` wedi'u hebrwyddu o gyfluniad.

## Gosodiad

Mae `AnyDbConfig` yn amgáu ymgebyd, dewis cais, work_mem, twnio TiKV 9, cywasgu gRPC, cychwyn AutoID, TLS, gollwng bilio, a manyleddion haen oer. Pan fo `pd_endpoint_li` yn wag, defnyddir clustwr moc pendant mewn proses; pan fo'n anwag, mae'n cysylltu â PD, yn datrys neu'n creu'r ymgebyd, yn darganfod stôrs, ac yn sefydlu clefyd TiKV go iawn.

Mae `tls_mode_explicit` yn cofrestru a ydyw'r modd wedi'i bennu yn eglur gan y gweithredwr: dim modd a ddeilliodd sy'n cael ei uwchraddio i `allow` pan fo tystysgrifau ar gael, tra bod `disabled` eglur yn aros yn ddadlaniedig. Mae `auto_create_keyspace` yn rheoli a ddylir creu'r ymgebyd pan fo'n absennol.

Cynfyngiadau allweddol:

- Mae `default_org_timeout` yn ddim ond templat amser creu ar gyfer `CREATE ORG`; mae'r rhagosodiad `0` yn golygu na oes terfyn. Nid oes cefr caled terfynamser byd-eang ar weithrediad.
- Pennir terfynamder sesiwn trwy gymryd y minimum di-sero drwy'r lefelau org, ddb, rhol, a sesiwn; ni all `SET ... = 0` na gwerth gormodedig gwrthyrru cefr lefel uchaf ddim-sero.
- Rhagosodiadau `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Mae `cold_store` yn rhagosodiad o `None`.

## Semegoleg Gweithrediad Dyfyniadau

- Gall `SimpleQuery` gynnwys nifer o gymalau: mae `execute_simple` yn eu gweithredu un ar ôl y llall ar y ffiniau a ddarparir gan yr esblynydd, yn dychwelyd allbwn pob cymal, ac yn oedi ar y methiant cyntaf. Mae methiant o fewn trawsnewidiad esboniadol yn dychweryd y trawsnewidiad presennol ac yn myned i'r cyflwr `Failed`. Mae `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` yn cadw dwysedd pwyntiau cadw o fewn y trawsnewidiad presennol; eu defnydd allan o drawsnewidiad yn dychwelyd `25P01`. Mae `BEGIN ISOLATION LEVEL ...` yn dechrau trawsnewidiad ar y lefel gwyliwyr a ofynnwyd; gwrthodir gwall sgrifennu mewn trawsnewidiadau cyfunadwy ar bryd cymeradwyo trwy ddilysu rhagdybiaethau ac mae hyn yn dychwelyd `40001`.
- Mae Portal anghyson yn deallgrynu ac yn clymu pob rhes ar y `Execute` cyntaf; mae alwadau `Execute` diwedyn ond yn trinch fesul gwedd a ni chynirio DML eto. Gwiriadir amseroedd terfyn cyn rhwymo.
- Mae CTEs sy'n newid data yn gweithredu `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` gyntaf, yn deallgrynu'r rhai a ddychwelir i gylchran `VALUES`, ac yna yn gweithredu'r cymal pwynol; nid yw CTEs sy'n newid heb `RETURNING` wedi'u cefnogi. O dan drawsnewidiadau anghyfarwydd, caiff y gymal cyfan ei gymeradwyo o fewn yr un trawsnewidiad.
- Mae crysorau SQL yn cael eu deallgrynu o fewn trawsnewidiad trwy `DECLARE ... CURSOR FOR`. Mae `FETCH`/`MOVE` yn cefnogi `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD`, a `BACKWARD`. Mae `CLOSE` yn cau crysor unigol neu bob crysor. Caeir crysorau heb eu cadw ar gymeradwyo neu ddychweryd. Mae `WITH HOLD` yn dychwelyd `0A000`.
- Mae argraffau amser cymal megis `now()` a `current_timestamp` yn aros yn gyson drwy'r holl rhesi a mynegiadau o fewn yr un cymal.
- Mae DML heb `RETURNING` dal yn cynhyrchu `INSERT 0 N`, `UPDATE N`, a `DELETE N` yn seiliedig ar nifer y rhesi a ddaeth dan effaith.
- Mae `ON CONFLICT DO UPDATE` yn gorffenidig unigol y colofnau `SET` o'r rhes gwrthdaro. Gall colofnau `EXCLUDED` a cholefnau'r tabl targed gymryd rhan mewn mynegiadau. Pan fo `anydb.on_conflict_defer_autoid` wedi'i gychwynnol, caiff gwrthdarïadau allwedd bennaf ac ymdeimyn unigyn eu canfod gyntaf cyn ysgor AutoID. Mae methiant sgrifennu yn dychweryd yr ysgoriad AutoID diwethaf. Mae trafod eilaidd ar y targed gwrthdarw yr un o fewn yr un orchymyn yn dychwelyd `21000`. Mae `DO UPDATE`, `DO SELECT`, a `MERGE` bob un yn cario eu neges wall neidiau PostgreSQL eu hunain.

## Cyfarwyddyd Dosbarth-2

Mae `SessionHandle` yn processio set o gymalau estynell cyn y pelyddwr:

- Mae `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL`, a `SELECT func()` heb barametrau yn cael eu cyfieithu a gweithredu gan `anydb_plpgsql`. Mae'r hoschyn presennol yn gweithredu llif rheoli, ysgaliadau, `RAISE`, a chyfluniadau yn unig. Mae SQL wedi'i gysylltu mewn corff ffwythiad yn dychwelyd `0A000`.
- Mae `CREATE TRIGGER`/`DROP TRIGGER` yn cofrestru disgrifiwyr ar gyfer `anydb_trigger`. Cyn ac ar ôl `INSERT`/`UPDATE`/`DELETE`, mae treichiau lefel symliad `BEFORE`/`AFTER` yn digwydd unwaith yr un digwyddiad. Mae protocolau ymholiad syml a hewledig yn rhannu'r un llwybr treich. Mae treichiau lefel rhes a thablweddau newid yn dal angen pibell rhes y gweithredydd.
- Mae `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` yn creu ffolder `anydb_partition`. Mae `partition_for(table, key)` yn dychwelyd y rhanbarth ffisig cyfatebol.
- Mae `to_tsvector(...) @@ to_tsquery(...)` yn cael ei bwerhynu'n uniongyrchol gan `anydb_fts`. Caiff paramedrau eu gollwng ar goma lefel uchaf. Nid yw comas mewn dilyniadau yn cael eu gollwng. Caiff `LISTEN`/`UNLISTEN`/`NOTIFY` eu rhychdynnu trwy dabl gwrando sesiwn yr injan. Mae `take_notification_li()` yn adfer ac yn darosod hysbysiadau. Dim ond ar gymeradwyo transaction y mae `NOTIFY` yn cael ei darosod. Caiff eitemau ar aros eu hatal ar ad-dadfer neu fethiant symliad. Mae `rls_visible(table, cmd, ...)` yn penderfynu ar welededd rhes gan ddefnyddio `RlsPolicy`/`RlsPlan`.

## Topoleg a chau i lawr

Mae `new()` yn dewis cric trwy `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Pan fo `pin_cpu_li` heb fod yn wag, defnyddir `Placement::PinList`. Os yw clymu CPU yn cael ei wrthod mewn cynwysydd cyfyngedig, caiff y cric a ddewiswyd ei gadw ac mae rhybudd esboniol unigol yn cael ei gofnodi.

Mae `run_topology()` yn defnyddio `hio::run_each` i leicio'r `N + 1` hread clymedig go iawn. Mae pob hread yn galw `pin_verify` yn fewnol. Mae'r cric Infra yn casglu `CoreState` o bob cric gweithredydd, yn rhoi pwynti derbyn a gollwygwyd o `ChangeWatcher` i'r craich gweithredydd cyfatebol, yn gorffen trwsiadau bilio, ac yn symud pwyntiau diogel GC ymlaen ar y cwlustwr go iawn. Mae pob cric gweithredydd yn adeiladu ei injan ei hun ac yn rhedeg y dolen waith a ddarparir gan yr alwriad.

Mae craidd Infra yn berchen yn unig ar bibbinell CDC catalog wedi'i orchestr, cydgysylltu GC, a thrwyddo bilio. Nid yw craiddau gweithwyr yn rhannu cyflwr busnes y gellir ei ysgrifennu. Mae `CdcPipeline` yn prosiectio newidiadau wedi'u cadarnhau i mewnodion `InvalidationKey` cryno. Mae `ChangeWatcher` yn eu cyflwyno mewn trefn commits i drinwyr anghydnabod catalog, org, AutoID a rhaniad pob craidd gweithiwr. Pan fydd cylchffordd craidd gweithiwr yn llawn, cyfunir diweddariadau i un anghydnabod llawn a'u cyflwyno ar ôl adferiad, heb golli'n dawel. Mae'r cynulliad un-llwybr mewnblanedig a `run_topology` yn rhannu'r un derfynfeydd `ChangeWatcher`.

Mae'r slot singleton yn fan nod atomig ar lefel y broses. Os caiff enghraifft arall ei chreu yn yr un broses, mae'n dychwelyd `Error::DuplicateInstance`. Rhyddheir y fan nod ar ôl dileu'r enghraifft gyntaf. Mae `shutdown()` yn rhoi'r gorau i dderbyn gwaith ac yn rhyddhau'r fan nod. Nid yw dalwyr gweddilliol yn cael eu cynhyrchu.
