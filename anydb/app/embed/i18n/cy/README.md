# anydb

`anydb` yw crate injan fewnosodedig anydb: mewn proses, mae'n adeiladu «un craidd Infra/CDC/GC + N craidd gweithio SQL», gan alw'n uniongyrchol y catalog, yr ategolyn a chleient TiKV, gan ymadael â chodiw a dhadcodi PostgreSQL Wire.

Mae'n datrys dau fath o broblem:

- Mae angen i ap neu brofiad redeg injan SQL aml-denant go iawn yn yr un proses, heb ychwanegu cost rhwydwaith nac ystumul protocol;
- Mae angen i'r broses gefnogol `anydbd` gael sylfaen redeg ail-ddefnyddiol: mae dewis craiddau, neilltuo, darlledu methiant rhwng craiddau, casglu cyfrifon a chau'n drefnus i gyd yn cael eu canolbwyntio yma.

## Dechrau'n gyflym

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Ychwanegwch un craidd Infra arall, 3 craidd i gyd
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

Mae gan `AnyDbInstance` un safle safon yn y thread presennol. Bydd creu eto yn dychwelyd `Error::DuplicateInstance`; ar ôl i'r safon gyntaf gael ei ddadfeilio, gellir ei chreu eto.

## Prif fathau

- `AnyDbInstance`: mae ganddo craidd Infra a `worker_core_cnt` o graiddau gweithio; mae'n gyfrifol am ddewis craiddau, darlledu methiant CDC mewn trefn, cyfrifon a chornwg rheoli.
- `SessionHandle`: ysgwydd SQL fewnosodedig `!Send` sy'n gysylltiedig â'r reactor presennol. Cyflawnir ymholiadau drwy `anydb_parser -> anydb_plan -> anydb_exec`; mae tablau rhithwir yn cael eu cyfansoddi gan `anydb_sysview`, ac mae `EXPLAIN` yn cael ei ddarlunio gan `anydb_gen`; mae'n cefnogi JOIN sawl tabl, `WHERE`, cyfansoddi, ffwythiannau ffenestri, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, trafodion amlwg a pharamedrau protocol estynedig.
- `PgTenantAuth`: dadansoddiad mewngofnodi a chynnal cysylltiad yn seiliedig ar `TenantPlane`; mae'n llywio yn ôl trefn TLS SNI, y paramedr `tenant`, `user@tenant` a'r tenant rhagosol, ac mae'n gweithredu terfynau nifer cysylltiadau ar draws tri lefel: tenant/cronfa ddata/rôl, drwy `SYS_CONN_LEASE`.
- `EmbedSqlSession`: gweithredu `SqlSessionSpi`, i'w ddefnyddio gan `pg/server` i redeg yn uniongyrchol dros gysylltiad PG Wire.
- `EmbedReplBackend`: gweithredu `ReplBackend` yn `pg/repl`; mae'r safle a lefel y snapshot yn cael eu gwneud yn atomig drwy `compare-and-put` ar draul transaction Percolator optimistaidd, a mae'r llif newidiadau yn dod o CDC yr un keyspace.
- `UsageFlushMsg`: darn cyfrif `Copy`, a anfonir o'r craidd gweithio i'r craidd Infra drwy `hio::chan`.

## Rheoli nodweddion

Mae nodwedd `pg` yn actifadu'r gadwyn gyflawn o weithredu SQL, Tier-2, chwiliad testun llawn a gallu rhannu, ac mae'n tynnu dibyniaethau fel `sql/*`, `anydb_fts` a `anydb_partition`; ar hyn o bryd, dim ond disgrifwyr `EngineModuleSpi` eu hunain y mae `mariadb`, `oracle` a `valkey` yn eu cofrestru, heb ychwanegu stac SQL.

Os dim ond injan nad yw'n PostgreSQL sydd ei angen, gellir defnyddio `--no-default-features --features valkey` (neu `mariadb`, `oracle`): dim ond gosodiadau, disgrifwyr modwl, metrigau redeg a darnau cyfrif y mae'r haen fewnosodedig yn eu datgelu; ni chaiff mathau SQL fel `AnyDbInstance` a `EmbedSqlSession` eu cyfieithu i mewn.

## Gosodiadau

Mae `AnyDbConfig` yn cwmpasu keyspace, dewis craiddau, work_mem, optimeiddio TiKV 9, cywasgu gRPC, cach AutoID, TLS, gollwng cyfrifon a lleoliadau oer-haen. Os yw `pd_endpoint_li` yn wag, defnyddir clwstwr mock pendant mewn proses; os nad yw'n wag, mae'n cysylltu â PD, dadansoddi neu greu keyspace, darganfod storfa a sefydlu cleient TiKV go iawn.

Mae `tls_mode_explicit` yn cofio a yw'r modd wedi'i roi'n amlgeg gan y gweithredwr: dim ond modd a ddeillir y bydd yn cael ei uwchraddio i `allow` pan fydd y certificateau'n gyflawn; bydd `disabled` a nodwyd yn amlgeg yn aros yn ddibaid. Mae `auto_create_keyspace` yn rheoli a yw keyspace yn cael ei greu pan fydd ar goll.

Cyfyngiadau allweddol:

- `default_tenant_timeout` yw dim ond templed ar gyfer y cyfnod creu `CREATE TENANT`; mae `0` yn rhagosol yn golygu dim terfyn; nid oes unrhyw derfyn amser cenedlaethol caled yn ystod rhedeg.
- Mae terfyn amser y sesiwn yn cymryd y gwerth isaf nad yw'n sero o bedair lefel: tenant, cronfa ddata, rôl a sesiwn; ni all `SET ... = 0` na gwerthoedd mawr drosi terfyn y lefel uwch nad yw'n sero.
- `autoid` yn rhagosol: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` yn rhagosol: `None`.

## Ymddygiad cyflawni ymholiadau

- Gall `SimpleQuery` unigol gynnwys sawl ymholiad: mae `execute_simple` yn eu cyflawni un ar ôl y llall yn ôl y ffiniau ymholiad a roddir gan y parser, gan ddychwelyd allbwn pob ymholiad ac yn stopio pan fydd y cyntaf yn methu. Mewn trafodiad amlwg, bydd methiant yn dadfeilio'r trafodiad presennol ac yn mynd i'r cyflwr `Failed`. Mae `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` yn cadw dyfnder y pwyntiau cadw o fewn y trafodiad presennol; os defnyddir y tu allan i drafodiad, dychwelir `25P01`; mae `BEGIN ISOLATION LEVEL ...` yn agor trafodiad yn ôl y lefel ysgaru a geisir; mae gwrthiant ysgrifennu mewn trafodion cyfresol yn cael ei wrthod wrth gyflwyno drwy wirio predigedig, gan ddychwelyd `40001`.
- Pan fydd Portal sydd wedi'i ohirio yn cael ei `Execute` am y tro cyntaf, mae'n materoli'r holl rhesi a'u storio mewn cach; ar gyfer `Execute` dilynol, dim ond darnau yn ôl yr offset y caiff eu defnyddio, heb ailchwarae DML. Gwirir terfyn amser cyn y rhwymo.
- Mae CTE sy'n newid data yn gyntaf yn cyflawni `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, gan ddefnyddio'r rhesi a ddychwelir i greu perthynas `VALUES`, ac yna'n cyflawni'r prif ymholiad; nid yw'n cefnogi CTE newidiol heb `RETURNING`. Mewn trafodiad cudd, cyflwynir yr holl ymholiad o fewn yr un trafodiad.
- Mae cursors SQL yn cael eu deallgofio o fewn trafodiad gan `DECLARE ... CURSOR FOR`; mae `FETCH`/`MOVE` yn cefnogi `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` a `BACKWARD`; mae `CLOSE` yn cau cursor un neu bob cursor; ar gyflwyno neu gwrthdroi, caiff cursors nad ydynt yn cael eu dal eu cau, ac mae `WITH HOLD` yn dychwelyd `0A000`.
- Mae amser ymadroddion fel `now()` a `current_timestamp` yn aros yn gyson ym mhob rhes ac ym mhob mynegiad o fewn yr un ymadrodd.
- Mae DML heb `RETURNING` yn dal i gynhyrchu `INSERT 0 N`, `UPDATE N` a `DELETE N` yn ôl nifer y rhesi a effeithiwyd mewn gwirionedd.
- Mae `ON CONFLICT DO UPDATE` yn dechrau o'r rhes gwrthdaro ac yn drosi dim ond colofnau `SET`; gall `EXCLUDED` a cholofnau'r tabl targed gymryd rhan yn yr un mynegiad ar yr un pryd; pan fydd `anydb.on_conflict_defer_autoid` wedi'i actifadu, canfyddir gwrthdaro allwedd brif a mynegai unigryw yn gyntaf, yna caiff AutoID ei neilltuo; os ffailir yr ysgrifennu, caiff y neilltuad diwethaf ei adileu. Os caiff yr un targed gwrthdaro ei chyrchu am yr ail waith o fewn yr un gorchymyn, dychwelir `21000`; mae `DO UPDATE`, `DO SELECT` a `MERGE` pob un yn cario'r neges gynorthwyingol wreiddiol PostgreSQL.

## Gallu Tier-2

`SessionHandle` yn trin set o ymadroddion estynedig cyn y planner:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` a `SELECT func()` heb ragolygon yw `anydb_plpgsql` sy'n eu cyfieithu a'u gweithredu. Ar hyn o bryd, dim ond llif rheoli, neilltuo, `RAISE` ac mynegiadau y mae'r gwesteiwr yn eu gweithredu; bydd SQL a fewnosodir ym mhorff y ffwythiant yn dychwelyd `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` yn cofrestru disgrifwyr `anydb_trigger`; cyn ac ar ôl `INSERT`/`UPDATE`/`DELETE`, mae trigyri lefel-ymadrodd `BEFORE`/`AFTER` yn cael eu sbarduno unwaith ar gyfer pob digwyddiad; mae ymholiadau syml a phrotocol ymholiadau estynedig yn dilyn yr un llwybr trigyri, ond mae trigyri lefel-rhes a thabl trawsnewid yn dal angen llinell gynhyrchu rhes y gweithredydd.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` yn sefydlu cyfeiriadur `anydb_partition`; mae `partition_for(table, key)` yn dychwelyd y rhaniad ffisegol a ddeilliodd.
- `to_tsvector(...) @@ to_tsquery(...)` yn cael ei werthuso'n uniongyrchol gan `anydb_fts`; rhennir y paramedrau yn ôl commas ar lefel uchaf, nid yw commas o fewn llythrennau yn cael eu haddasu; mae `LISTEN`/`UNLISTEN`/`NOTIFY` yn cael eu dosbarthu drwy dabl wrando sesiwn y peiriant, ac mae `take_notification_li()` yn eu tynnu a'u cyflwyno. Dim ond pan fydd y trafodiad yn cael ei gyflwyno y caiff `NOTIFY` ei anfon; os gwrthdroadir neu os yw'r ymadrodd yn methu, caiff eitemau dros dro eu taflu i ffwrdd. Mae `rls_visible(table, cmd, ...)` yn defnyddio `RlsPolicy`/`RlsPlan` i benderfynu gwelededd rhes.

## Topoleg a chau i lawr

Mae `new()` yn dewis craidd drwy `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; os nad yw `pin_cpu_li` yn wag, defnyddir `Placement::PinList`. Pan fydd cynhwysydd cyfyngedig yn gwrthod cysylltu CPU, cadwir y craidd a ddewiswyd a chofnodir rhybudd clir unwaith.

Mae `run_topology()` yn defnyddio `hio::run_each` i ddechrau `N + 1` o linynnau cysylltiedig go iawn: mae pob llinyn yn galw `pin_verify` y tu mewn; mae craidd Infra yn casglu `CoreState` pob craidd gweithio, yn rhoi pwyntiau derbyn a gollwyd gan `ChangeWatcher` i'r craidd gweithio cyfatebol, yn cadarnhau'r darnau talu, ac yn symud ymlaen â phwyntiau diogelwch GC ar y clwstwr go iawn. Mae pob craidd gweithio yn sefydlu peiriant ac yn rhedeg y cylch gweithio a ddarparwyd gan y galwr.

Mae craidd Infra yn unigryw yn rheoli'r llif gwaith catalog CDC trefnus, cydgysylltu GC a chadarnhau talu; nid yw craiddau gweithio'n rhannu cyflwr busnes ysgrifennadwy. Mae `CdcPipeline` yn mapio newidiadau a gyflwynwyd i `InvalidationKey` cryno; mae `ChangeWatcher` yn eu cyflwyno yn ôl y drefn gyflwyno i broseswyr aneffeithiolrwydd catalog, tenant, AutoID a rhaniad pob craidd gweithio. Pan fydd y ciwl cylchol y craidd gweithio yn llawn, maent yn cael eu cyfuno'n un aneffeithiolrwydd llawn; ar ôl adfer, cânt eu cyflwyno eto heb golli pecynnau'n dawel. Mae cyfansoddiad un-llinyn mewnblaniol a `run_topology` yn defnyddio'r un set o bwyntiau derbyn `ChangeWatcher`.

Mae slot un-enghraifft yn farc atomig ar lefel broses: mae ail enghraifft yn yr un broses yn dychwelyd `Error::DuplicateInstance`, ac mae'r enghraifft gyntaf yn rhyddhau'r farc ar ôl ei dadstrwythu. Mae `shutdown()` yn stopio derbyn gwaith ac yn rhyddhau'r farc hon; nid yw'n gadael dalennau gweddilliol.
