# anydb

Mae `anydb` yn greadyn injan fewnosod anydb: mae'n adeiladu "un craidd Infra/CDC/GC + N craidd gweithio SQL" o fewn y broses, gan alw'r cyfeiriadur, yr ategolyn a chleient TiKV yn uniongyrchol, gan fynd heibio codio a dadgodio PostgreSQL Wire.

Mae'n ymdrin â dau gategori o broblemau:

- Mae angen i gymhwysiadau neu brogledi redeg injan SQL aml-tenant go iawn o fewn yr un broses, heb oroesi costau rhwydwaith na chostau ymhlith;
- Mae angen i warcheigydd `anydbd` sylfaen amser rhedeg ail-ddefnyddiol: mae dewis cregynnau, ymuno, darlledu annila rhwng gregynnau, crynodebau cyfradd a chau drefnus i gyd wedi'u canolbwyntio yma.

## Dechrau'n gyflym

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Ychwanegu 1 craidd Infra, cyfanswm 3 chraidd
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

Dim un lle slot gweithredol fesul thread ar gyfer `AnyDbInstance`. Bydd creu eto yn dychwelyd `Error::DuplicateInstance`; dim ond ar ôl i'r cyntaf gael ei ryddhau y gellir ei ail-greu.

## Mathau Craidd

- `AnyDbInstance`: mae ganddo craidd Infra a `worker_core_cnt` o gregynnau gweithio; mae'n gyfrifol am ddewis craidd, darlledu andil CDC trefnus, cyfradd a chwi dul rheoli.
- `SessionHandle`: llawr SQL mewnosodol `!Send` sydd wedi'i gysylltu â'r Reactor cyfredol. Gweithredir ymadroddion trwy `anydb_parser -> anydb_plan -> anydb_exec`; mae tablau rhithwir yn cael eu cydosod gan `anydb_sysview`, ac mae `EXPLAIN` yn cael ei ddarlunio gan `anydb_gen`. Cefnogir JOI aml-dabl, `WHERE`, crynodebau, ffwythiannau ffenestr, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, trafodion pendant a pharamedrau ymestynedig y protocol.
- `PgOrgAuth`: dadansoddiad mewngofnodi a chaniatâd cysylltu ar sail `OrgPlane`, gan reidio yn ôl y drefn TLS SNI, paramedr `org`, `user@org` a'r tenant rhagosbodlon, ac yn gorfodi cyfyngiadau cysylltu ar lefel tenant/basesgrifn/rol trwy `SYS_CONN_LEASE`.
- `EmbedSqlSession`: gweithredu `SqlSessionSpi`, gan galluogi `pg/server` i gyrru cysylltiadau trwy PG Wire yn uniongyrchol.
- `EmbedReplBackend`: gweithredu `ReplBackend` mewn `pg/repl`; mae'r slot a llinell lefel y snapshot yn defnyddio trafodion Percolator optimaidd i wneud cymhariaeth ac osod atomig (CAS), ac mae'r llofnod newid yn tarddu o gylchrediad CDC'r un gofod allwedd.
- `UsageFlushMsg`: darn cyfradd `Copy` a anfonir gan y craidd gweithio i craidd Infra trwy `hio::chan`.

## Switshiau swyddogaeth

Gellir i'r swyddogaeth `pg` gymhwyso'r gadwyn weithrediad SQL lawn, Tier-2, chwiliad testun llawn a swyddogaethau rhannu, ac yn cyflwyno dibyniaethau fel `sql/*`, `anydb_fts` a `anydb_partition`; tra bod `mariadb`, `oracle` a `valkey` ar hyn o bryd yn cofrestru dim ond eu disgrifiadur `EngineModuleSpi` penodol, heb gyflwyno'r stac SQL.

Pan fo angen injan nad yw'n PostgreSQL yn unig, defnyddiwch `--no-default-features --features valkey` (neu `mariadb`, `oracle`): ar y pryd, dim ond cyflwyno cyfluniadau, disgrifiaduron modiwl, metrigau amser rhedeg a darnau cyfradd y mae'r haen fewnosodol yn ei dangos, a ni fydd mathau SQL fel `AnyDbInstance` a `EmbedSqlSession` yn cael eu cyfieithu i mewn.

## Gosodiad

Mae `AnyDbConfig` yn cwmpasu gofod allwedd, dewis cregynnau, cof gweithio, optimeiddio TiKV 9, cywasgu gRPC, cach AutoID, TLS, gosod cyfradd a phlygyn cadw oer. Pan fo `pd_endpoint_li` yn wag, defnyddir clwstwr difrifol mewnol; pan nad yw'n wag, cysylltir â PD, dadansoddir neu greir gofod allwedd, darganfyddir nodau storio a sefydlir cleient TiKV go iawn.

Defnyddir `tls_mode_explicit` i gofnodi a yw'r modd wedi'i bennu'n amlwg gan y gweithredwr: pan fo tystysgrif ar gael, dim ond y modd a ddeillir sy'n cael ei godi i `allow`, tra bydd `disabled` a bennwyd yn amlwg yn aros yn ddiofyn. Defnyddir `auto_create_keyspace` i reoli a chreu gofod allwedd yn awtomatig pan fo'n absennol.

Cyfyngiadau allwedd:

- `default_org_timeout` yw'r templed ar gyfer creu `CREATE ORG` yn unig; mae'r `0` rhagosbodlon yn golygu dim cyfyngiad. Nid yw terfyn uchaf cenhedlaethol ar oriau aros yn bodoli ar amser rhedeg.
- Caiff oriau aros sesiwn ei bennu gan y gwerth lleiaf nad yw'n sero o'r lefelau sefydliad, basesgrifn, rol a sesiwn; ni all `SET ... = 0` na gwerth gormodol fawr drosi terfyn uwch lefel nad yw'n sero.
- Gwerthoedd rhagosbodlon `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Mae `cold_store` yn rhagosbodlon o `None`.

## Semegoleg Gweithrediad Dyfyniadau

- Mae `SimpleQuery` yn gallu cynnwys sawl ymadrodd: mae `execute_simple` yn eu gweithredu un ar ôl y llall yn ôl y ffiniau a ddarperir gan y dadansoddwr, yn dychwelyd allbwn pob ymadrodd, ac yn stopio ar y methiant cyntaf. Bydd methiant o fewn trafodion pendant yn adfer y trafodion cyfredol ac yn pasio i gyflwr `Failed`. Mae `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` yn cadw dyfnder y pwyntiau cadw o fewn y trafodion cyfredol; bydd eu defnyddio y tu allan i drafodion yn dychwelyd `25P01`. Mae `BEGIN ISOLATION LEVEL ...` yn agor trafodion ar y lefel ysgaru a geisir; bydd gwyriad ysgrifennu mewn trafodion cyfresynnadwy yn cael ei wrthod ar gyflwyno trwy wirio pheredig, ac yn dychwelyd `40001`.
- Mae'r Portal sydd ar gefn yn cael ei fodelu a'i gachio'n llawn ar gyfer pob rhes ar y `Execute` cyntaf; mae galwadau `Execute` dilynol yn torri'r canlyniad yn unig yn ôl y golygfa, heb ail-gludio DML. Gwiriir oriau aros cyn ymuno.
- Mae CTE newid data yn gweithredu `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` yn gyntaf, yn fodelu'r rhesi a ddychwelir fel perthynas `VALUES`, ac yna'n gweithredu'r ymadrodd prif; nid yw CTE newidiol heb `RETURNING` yn cael ei gefnogi. O dan drafodion cudd, cyflwynir yr ymadrodd llawn o fewn yr un trafodion.
- Mae cyrsorau SQL yn cael eu materialised o fewn trafodiad drwy `DECLARE ... CURSOR FOR`. Mae `FETCH`/`MOVE` yn cefnogi `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` a `BACKWARD`. Mae `CLOSE` yn cau un cyrsor neu bob cyrsor. Caiff cyrsorau heb eu dal eu cau wrth gyflwyno neu wrth adfer. Mae `WITH HOLD` yn dychwelyd `0A000`.
- Mae tymhorau amser y datganiad (fel `now()` a `current_timestamp`) yn aros yn gyson rhwng pob rhes ac mynegiad o fewn yr un datganiad.
- Bydd DML heb `RETURNING` yn dal i gynhyrchu `INSERT 0 N`, `UPDATE N` a `DELETE N` yn ôl nifer y rhesi a effeithiwyd mewn gwirionedd.
- Mae `ON CONFLICT DO UPDATE` yn unig yn drosysgrifennu colofnau'r isadnod `SET` gan ddefnyddio gwerthoedd y rhes sy'n gwrthdaro. Gall colofnau `EXCLUDED` a cholofnau'r tabl targed y ddau gyfrannu at gyfrifiadau mynegiadau. Pan fo `anydb.on_conflict_defer_autoid` wedi'i alluogi, caiff gwrthdaro allwedd brif a mynegiadau unigryw eu canfod yn gyntaf, ac yna caiff AutoID ei ddyrannu. Os bydd ysgrifennu'n methu, caiff y dyraniad AutoID diwethaf ei adfer. Mae'r ail daro ar yr un targed gwrthdaro o fewn yr un gorchymyn yn dychwelyd `21000`. Mae `DO UPDATE`, `DO SELECT` a `MERGE` pob un yn cario negeseuon camgymeriad gwreiddiol PostgreSQL.

## Galluoedd ail lefel

Mae `SessionHandle` yn prosesu set o ddatganiadau estynedig cyn y cynllunydd:

- Mae `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` a `SELECT func()` heb ragolygon yn cael eu cyfieithu a'u gweithredu gan `anydb_plpgsql`. Dim ond llif rheoli, neilltuo, `RAISE` a mynegiadau y mae'r gwesteiwr cyfredol yn eu gweithredu. Bydd SQL fewnosodedig mewn corff ffwythiant yn dychwelyd `0A000`.
- Mae `CREATE TRIGGER`/`DROP TRIGGER` yn cofrestru disgrifwyr ar gyfer `anydb_trigger`. Cyn ac ar ôl `INSERT`/`UPDATE`/`DELETE`, mae trigrwr lefel-datganiad `BEFORE`/`AFTER` yn cael ei sbarduno unwaith am bob digwyddiad. Mae'r protocol ymholiad syml a'r protocol ymholiad estynedig yn rhannu'r un llwybr trigrwr. Mae trigrwyr lefel-rhes a thrigrwyr tabl trawsnewid yn dal angen cefnogaeth llinell-fân rhesi gan yr echdynnydd.
- Mae `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` yn creu cyfeiriadur `anydb_partition`. Mae `partition_for(table, key)` yn dychwelyd y rhaniad ffisegol sy'n cyfateb.
- Mae `to_tsvector(...) @@ to_tsquery(...)` yn cael ei werthusio'n uniongyrchol gan `anydb_fts`. Mae paramedrau'n cael eu gwahanu gan goma ar y lefel uchaf, ond ni chaiff comâu o fewn llinynnau eu gwahanu. Mae `LISTEN`/`UNLISTEN`/`NOTIFY` yn cael eu dosbarthu drwy dabl wrando sesiynau'r pieriant. Mae `take_notification_li()` yn casglu a chyflwyno hysbysiadau. Dim ond wrth gyflwyno trafodiad y cyflwynir `NOTIFY`. Wrth adfer neu wrth i datganiad fethu, caiff eitemau'n aros eu taflu. Mae `rls_visible(table, cmd, ...)` yn defnyddio `RlsPolicy`/`RlsPlan` i benderfynu gweldusrwydd rhesi.

## Topoleg a chau

Mae `new()` yn dewis craidd drwy `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Pan na fydd `pin_cpu_li` yn wag, defnyddir `Placement::PinList`. Os caiff rhwymo CPU ei wrthod mewn cynhwysydd cyfyngedig, cadwir y craidd a ddewiswyd a chofnodir log rhybudd clir.

Mae `run_topology()` yn defnyddio `hio::run_each` i ddechrau'r `N + 1` o ddarnau wedi'u rhwymo mewn gwirionedd. Mewn pob darn, gelwir `pin_verify`. Mae craidd Infra yn casglu `CoreState` o bob craidd gweithio, yn rhoi pwyntiau derbyn a wahanwyd gan `ChangeWatcher` i'r craidd gweithio cyfatebol, yn cwblhau darnau cyfrif, ac yn symud ymlaen â phwyntiau diogelwch GC ar y clwstwr go iawn. Mae pob craidd gweithio yn adeiladu ei bieriant ei hun ac yn rhedeg y cylch gwaith a ddarperir gan y galwr.

Mae craidd Infra yn unig yn rheoli pibell CDC catalog trefnus, cydgysylltu GC a setlo biliau. Nid yw craiddau gweithio yn rhannu cyflwr busnes a gellir ysgrifennu iddo. Mae `CdcPipeline` yn taflunio newidiadau a gyflwynwyd i fewnodion `InvalidationKey` cryno. Mae `ChangeWatcher` yn dosbarthu'r rhodion i broseswyr anghywirdeb catalog, trefniadau, AutoID a rhaniadau pob craidd gweithio yn ôl trefn y cyflwyniadau. Pan fydd ciwl cylchrog craidd gweithio yn llawn, cyfunir diweddariadau i un hysbysiad anghywirdeb llawn, a chynhyrchir eu cyflwyniad ar ôl adfer, heb eu colli'n dawel. Mae'r assemblad un-darn mewnblaniol a `run_topology` yn rhannu'r un pwynt derbyn `ChangeWatcher`.

Mae slot un-enghraifft yn fanwl arwydd ar lefel broses. Pan fydd ail enghraifft yn cael ei chreu yn yr un broses, caiff `Error::DuplicateInstance` ei dychwelyd. Pan fydd yr enghraifft gyntaf yn cael ei rhyddhau, caiff yr arwydd ei dynnu. Mae `shutdown()` yn stopio derbyn tasgau ac yn rhyddhau'r arwydd, heb adael unrhyw dalenwedd wedd ar ôl.
