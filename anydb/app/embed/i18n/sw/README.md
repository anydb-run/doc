# anydb

`anydb` ni crate ya injini iliyojengewa ndani ya anydb: hujumuisha "kiini kimoja cha Infra/CDC/GC + viini N vya wafanyakazi vya SQL" ndani ya mchakato, ikiungana moja kwa moja na katalogi, mtendaji, na mteja wa TiKV, huku ikikwata encoding/decoding ya PostgreSQL Wire.

Inatatua aina mbili za matatizo:

- Matumizi au majaribio yanahitaji kuendesha injini halisi ya SQL yenye mashirika mengi ndani ya mchakato mmoja bila kuleta gharama za ziada za mtandao au itifaki;
- Daemon ya `anydbd` inahitaji msingi wa utendaji unaoweza kutumika tena: uchaguzi wa viini, uunganishaji, utangazaji wa kufutwa kwa data kati ya viini, ukusanyaji wa malipo, na kuzimika kwa utulivu vyote vinahusishwa hapa.

## Mwanzo Haraka

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // huongeza kiini 1 cha Infra, jumla ya viini 3
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` ina nafasi moja tu ya mfano kwa kila uti. Kujaribu kuunda tena hurejesha `Error::DuplicateInstance`; mfano unaweza kuundwa upya baada ya wa kwanza kuondolewa.

## Aina za Kiini

- `AnyDbInstance`: inamiliki kiini cha Infra na viini vya wafanyakazi `worker_core_cnt`; inawajibika kwa uchaguzi wa viini, utangazaji wa kufutwa kwa CDC kwa mpangilio, malipo, na orodha za udhibiti.
- `SessionHandle`: kiungio cha SQL kilichojengewa ndani ambacho si `!Send`, kimeunganishwa na reactor ya sasa. Maamuzi hutekelezwa kupitia `anydb_parser -> anydb_plan -> anydb_exec`; meza bandia hutengenezwa na `anydb_sysview`, na `EXPLAIN` hurekebishwa na `anydb_gen`. Inaunga mkono JOIN ya meza nyingi, `WHERE`, ukusanyaji, vitendaji vya dirisha, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transaction wazi, na vigezo vya ziada vya itifaki.
- `PgOrgAuth`: kutatua utambulisho wa kuingia na kukubali muunganisho kwa kutegemea `OrgPlane`, ikielekeza kwa mpangilio wa TLS SNI, kigezo cha `org`, `user@org`, na shirika la chache, na kutekeleza mipaka ya muunganisho kwa viwango vya shirika/hifadhidata/darasa kupitia `SYS_CONN_LEASE`.
- `EmbedSqlSession`: hutekeleza `SqlSessionSpi`, ikiruhusu `pg/server` kuidhibiti moja kwa moja kupitia muunganisho wa PG Wire.
- `EmbedReplBackend`: hutekeleza `ReplBackend` kutoka `pg/repl`; nafasi na alama za maji za snapshot hutumia transaction za Percolator za matumaini kwa ajili ya kulinganisha na kuweka kwa atomiki, huku mtiririko wa mabadiliko ukichukuliwa kutoka CDC ya eneo hilo hilo la ufunguo.
- `UsageFlushMsg`: kipande cha malipo cha `Copy` kinachotumwa kutoka viini vya wafanyakazi kwenda kiini cha Infra kupitia `hio::chan`.

## Vipande vya Sifa

Sifa ya `pg` huwezesha mnyororo kamili wa utekelezaji wa SQL, Tier-2, utafutaji wa maandishi kamili, na uwezo wa kugawanya, huku ikivuta viambatisho kama `sql/*`, `anydb_fts`, na `anydb_partition`; kwa sasa, `mariadb`, `oracle`, na `valkey` zinarekodi tu vaelekezo vyao husika vya `EngineModuleSpi` bila kuvuta safu ya SQL.

Inapohitajika injini isiyo ya PostgreSQL pekee, tumia `--no-default-features --features valkey` (au `mariadb`, `oracle`): tabaka lililojengewa ndani linaonyesha tu usanidi, vaelekezo vya moduli, vipimo vya utendaji, na vipande vya bili, huku aina za SQL kama `AnyDbInstance` na `EmbedSqlSession` zikiondolewa kutoka kwenye uundaji.

## Usanidi

`AnyDbConfig` inahusu keyspace, uchaguzi wa kiini, work_mem, urekebishaji wa TiKV 9, ukandamizaji wa gRPC, akiba ya AutoID, TLS, kufuta bili, na nafasi za kiwango cha baridi. Wakati `pd_endpoint_li` ni tupu, kundi la uigaji la ndani lenye matokeo yanayotabirika hutumiwa; wakati si tupu, huunganisha na PD, kutatua au kuunda keyspace, kugundua maduka, na kuanzisha mteja halisi wa TiKV.

`tls_mode_explicit` hurekodi kama hali ilibainishwa waziwazi na mtendaji: hali iliyokadiriwa pekee ndiyo inayopandishwa kuwa `allow` wakati vyeti vipo, ilhali `disabled` iliyobainishwa waziwazi hubaki bila kubadilika. `auto_create_keyspace` hudhibiti kama keyspace itaundwa ikiwa haipo.

Vizuizi vya ufunguo:

- `default_org_timeout` ni kiolezo cha wakati wa kuunda tu kwa `CREATE ORG`; thamani chaguo-msingi ya `0` maana yake hakuna kikomo. Hakuna kikomo cha juu cha kimataifa cha muda wa utendaji.
- Muda wa kukoma kwa kikao huamuliwa kwa kuchukua thamani ndogo zaidi isiyo sifuri kati ya viwango vya org, database, jukumu, na kikao; `SET ... = 0` au thamani kubwa mno haiwezi kuzidi kikomo cha juu kilichopo katika kiwango cha juu.
- Thamani chaguo-msingi za `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` huwa `None` chaguo-msingi.

## Maadili ya Utekelezaji wa Maagizo

- `SimpleQuery` inaweza kujumuisha maelezo mengi: `execute_simple` huwaatekeleza moja kwa moja kwa mipaka inayotolewa na mchanganuzi, hurudisha matokeo ya kila maelezo, na husimama kwenye kushindwa kwanza. Kushindwa ndani ya mchakato wa wazi hurejesha mchakato wa sasa na kuingia katika hali ya `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` hudumisha kina cha savepoint ndani ya mchakato wa sasa; kutumia nje ya mchakato hurudisha `25P01`. `BEGIN ISOLATION LEVEL ...` huanza mchakato katika kiwango cha kutenganisha kilichoombwa; write-skew katika michakato inayoweza kufanywa kwa mfuatano hulekwa wakati wa kuthibitisha kwa uthibitishaji wa predicate na kurudisha `40001`.
- Portal inayosubiri hujitokeza na kuhifadhi kwenye cache safu zote wakati wa `Execute` ya kwanza; kuita `Execute` zilizofuata hunata katika offset na hazirudi kutekeleza DML. Vifungo vya muda huvikarabatiwa kabla ya kubindisha.
- CTEs zinazobadilisha data hutekeleza kwanza `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, hujitokeza safu zilizorudishwa kuwa uhusiano wa `VALUES`, kisha hutekeleza maelezo makuu; CTEs zinazobadilisha bila `RETURNING` hazinaendelezwa. Chini ya michakato ya kufichuka, maelezo yote yanathibitishwa ndani ya mchakato mmoja.
- Mabara ya SQL hujitokeza ndani ya mchakato kupitia `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` hudumisha `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD`, na `BACKWARD`. `CLOSE` hufunga mbara moja au mbara zote. Mabara yasiyohifadhiwa hufungwa wakati wa kuthibitisha au kurejesha. `WITH HOLD` hurudisha `0A000`.
- Vichwa vya muda vya maelezo kama vile `now()` na `current_timestamp` hubaki thabiti katika safu zote na maelezo yote ndani ya maelezo ilele.
- DML bila `RETURNING` bado huzalisha `INSERT 0 N`, `UPDATE N`, na `DELETE N` kulingana na idadi halisi ya safu zilizothiriwa.
- `ON CONFLICT DO UPDATE` hubadilisha tu safu za `SET` kutoka kwenye safu inayokinzana. Zote `EXCLUDED` na safu za jedwali lengwa zinaweza kushiriki katika maelezo. Wakati `anydb.on_conflict_defer_autoid` imefunguliwa, migongano ya ufunguo mkuu na fahirisi ya kipekee hutambuliwa kwanza kabla AutoID ya kugawiwa. Kushindwa kwa kuandika hurejesha ugawaji wa mwisho wa AutoID. Kugongwa mara ya pili katika lengo lilelile la mgongano ndani ya amri ileile hurudisha `21000`. `DO UPDATE`, `DO SELECT`, na `MERGE` kila moja huwa na ujumbe wake wa asili wa hitilafu wa PostgreSQL.

## Uwezo wa kiwango cha pili

`SessionHandle` hushughulikia seti ya maelezo ya upanuzi kabla ya mpangaji:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL`, na `SELECT func()` isiyo na vigezo huchapishwa na kutekelezwa na `anydb_plpgsql`. Hosti ya sasa hutekeleza tu mtiririko wa udhibiti, magawanyo, `RAISE`, na maelezo. SQL iliyojumuishwa katika mwili wa utendaji inarudisha `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` hurekodi maelezo ya `anydb_trigger`. Kabla na baada ya `INSERT`/`UPDATE`/`DELETE`, vitendaji vya `BEFORE`/`AFTER` vya kiwango cha kauli hutimiza mara moja kwa kila tukio. Protokoli za umboni na zilizoendelezwa zina njia moja ya vitendaji. Vitendaji vya kiwango cha mstari na vya meza ya mpito bado vinahitaji mtiririko wa mistari wa utekelezaji.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` huanzisha direktori ya `anydb_partition`. `partition_for(table, key)` inarudisha sehemu halisi inayolingana.
- `to_tsvector(...) @@ to_tsquery(...)` huchunguzwa moja kwa moja na `anydb_fts`. Vigezo hugawanywa kwenye virutubisho vya kiwango cha juu. Virutubisho vilivyopo ndani ya maneno hayagawanywi. `LISTEN`/`UNLISTEN`/`NOTIFY` hutumishwa kupitia jedwali la kusikiliza la kikao cha injini. `take_notification_li()` huchukua na kutoa taarifa. `NOTIFY` hupelekana tu wakati wa kuhakikisha shughuli. Vipande vilivyosubiri huvutishwa wakati wa kurejesha au kushindwa kwa kauli. `rls_visible(table, cmd, ...)` huamua uonekano wa mstari kwa kutumia `RlsPolicy`/`RlsPlan`.

## Muundo na kuzimwa

`new()` huchagua kiini kupitia `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Ikiwa `pin_cpu_li` si tupu, `Placement::PinList` hutumiwa. Ikiwa kuunganisha CPU kumekataliwa ndani ya chombo kilichozuiliwa, kiini kilichochaguliwa hudumishwa na onyo moja wazi huandikwa.

`run_topology()` hutumia `hio::run_each` kuanzisha nyuzi halisi zilizounganishwa za `N + 1`. Kila nyuzi haita `pin_verify` ndani yake. Kiini cha Infra hukuuma `CoreState` kutoka kwenye viini vyote vya wafanyakazi, hupatia vitufe vya kupokea vilivyotenganishwa kutoka `ChangeWatcher` kwenye viini vinavyolingana vya wafanyakazi, hukamilisha vipande vya malipo, na kuendeleza pointi salama za GC kwenye kundi halisi. Kila kiini cha mfanyakazi hujenga injini yake mwenyewe na kuendesha mzunguko wa kazi uliotolewa na maitaji.

Kiini cha Infra kinamiliki pekee mchakato wa CDC wa katalogi iliyopangwa, uratibu wa GC, na ukamilishaji wa malipo. Makini ya kazi hayashiriki hali ya biashara inayoweza kuandikwa. `CdcPipeline` hupanga mabadiliko yaliyoidhinishwa katika vigezo vifupi vya `InvalidationKey`. `ChangeWatcher` huwasilisha hivyo katika mpangilio wa ukamilishaji kwenye vifaa vya uharibishaji vya katalogi, shirika, AutoID, na sehemu za kila kiini cha kazi. Wakati foleni ya pete ya kiini cha kazi imejaa, masasisho huunganishwa kuwa uharibishaji mmoja kamili na kuwasilishwa baada ya kurejesha, bila kupoteza taarifa kimyakimya. Uunganishaji uliojengewa ndani una utundu mmoja na `run_topology` hutumia mizinga ile ile ya `ChangeWatcher`.

Sloti ya singleton ni bendera atomiki ya kiwango cha mchakato. Toleo la pili katika mchakato huo hurodisha `Error::DuplicateInstance`. Bendera hiyo hutoa baada ya toleo la kwanza kuondolewa. `shutdown()` huitisha kupokea kazi na hutoa bendera hiyo. Hakuna vifaa vilivyobaki vinavyozalishwa.
