# anydb

`anydb` ni crate ya injini iliyojengwa ndani ya anydb: ndani ya mchakato huunda "kiini kimoja cha Infra/CDC/GC + viini vya kazi N vya SQL", huwitoa moja kwa moja saraka, mtendaji na mteja wa TiKV, huku ikizunguka uwekaji na utoleaji wa msimbo wa PostgreSQL Wire.

Inatatua aina mbili za matatizo:

- Programu au majaribio yanahitaji kuendesha injini halisi ya SQL yenye wateja kadhaa ndani ya mchakato mmoja, bila kubeba gharama ya mtandao au ya itifaki;
- Kipokezi `anydbd` kinahitaji msingi wa utendaji unaoweza kutumiwa tena: uchaguzi wa viini, uunganishaji, utangazaji wa kushindwa kwa viini, ukusanyaji wa malipo na kuzimika kwa utulivu vyote vinahusishwa hapa.

## Mwanzo wa haraka

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Ongeza kiini kimoja cha Infra, jumla ya viini 3
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` ina nafasi moja tu ya mfano kwa kila uti. Ukuundwa upya utarudisha `Error::DuplicateInstance`; mfano wa kwanza unapaswa kuachiliwa kabla ya kuundwa upya.

## Aina za Kiini

- `AnyDbInstance`: ina kiini cha Infra na viini vya kazi `worker_core_cnt`; huwajibika kwa uchaguzi wa viini, utangazaji wa mpangilio wa kushindwa kwa CDC, malipo na mifuatano ya udhibiti.
- `SessionHandle`: kiungio cha SQL kilichojengwa ndani ambacho si `Send` na kimeunganishwa na Reactor ya sasa. Maagizo hutendeshwa kupitia `anydb_parser -> anydb_plan -> anydb_exec`; meza bandia hutengenezwa na `anydb_sysview`, na `EXPLAIN` huandikwa na `anydb_gen`. Inaunga mkono JOIN ya meza nyingi, `WHERE`, ujumuishaji, vitendaji vya dirisha, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, maamuzi ya wazi na vigezo vya itifaki ya ziada.
- `PgOrgAuth`: uchanganuzi wa kuingia na upokeaji wa muunganisho unaotegemea `OrgPlane`, unaoelekeza kwa mpangilio wa TLS SNI, kigezo cha `org`, `user@org` na mteja wa chaguo-msingi, huku ikitekeleza vikwazo vya muunganisho kwa ngazi ya mteja/hifadhidata/ukaribu kupitia `SYS_CONN_LEASE`.
- `EmbedSqlSession`: hutekeleza `SqlSessionSpi`, na kuwezesha `pg/server` kuunganisha na kuendesha moja kwa moja kupitia PG Wire.
- `EmbedReplBackend`: hutekeleza `ReplBackend` katika `pg/repl`; nafasi na viwango vya taswira hutumia maamuzi ya Percolator yenye matumaini kutekeleza ulinganisho na ubadilishaji atomiki (CAS), huku mtiririko wa mabadiliko ukitokana na CDC ya nafasi ileile ya ufungua.
- `UsageFlushMsg`: kipande cha malipo cha `Copy` kinachotumwa kutoka viini vya kazi hadi kiini cha Infra kupitia `hio::chan`.

## Viwango vya kufungua vipengele

Pengele ya `pg` inaweza kuwasha mnyororo kamili wa utekelezaji wa SQL, Tier-2, utafutaji wa maandishi kamili na vipengele vya sehemu, na kuleta tegemeo kama `sql/*`, `anydb_fts` na `anydb_partition`; ilhali `mariadb`, `oracle` na `valkey` kwa sasa zinarekodi tu maelezo yao ya `EngineModuleSpi`, bila kuleta safu ya SQL.

Ikiwa unahitaji tu injini isiyo ya PostgreSQL, tumia `--no-default-features --features valkey` (au `mariadb`, `oracle`): katika hali hii, tabaka la ndani hatoa tu mipangilio, maelezo ya moduli, viashiria vya utendaji na vipande vya malipo, na aina za SQL kama `AnyDbInstance` na `EmbedSqlSession` hazitajengwa.

## Usanidi

`AnyDbConfig` inahusisha nafasi ya ufungua, uchaguzi wa viini, kumbukumbu ya kazi, urekebishaji wa TiKV 9, ukandamizaji wa gRPC, akiba ya AutoID, TLS, uwasilishaji wa malipo na nafasi za akiba baridi. Ikiwa `pd_endpoint_li` ni tupu, kundi la uigaji lenye utabiri ndani ya mchakato litatumika; ikiwa halina utupu, itaunganisha na PD, itachanganua au itaunda nafasi ya ufungua, itagundua nodi za uhifadhi na itaanzisha mteja halisi wa TiKV.

`tls_mode_explicit` hutumika kurekodi ikiwa hali hii imetajwa wazi na mtendaji: nyaraka zinapopatikana, hali iliyokadiriwa tu ndiyo inayopandishwa kuwa `allow`, huku `disabled` iliyotajwa wazi ikiendelea kama ilivyo. `auto_create_keyspace` hutumika kudhibiti ikiwa nafasi ya ufungua itaundwa kiotomatiki ikiwa haipo.

Kanuni za ufungua:

- `default_org_timeout` hutumika tu kama kiolezo wakati wa kuunda `CREATE ORG`; thamani ya chaguo-msingi ya `0` inamaanisha hakuna kikomo. Hakuna kikomo kamili cha muda wa ulimwengu kote katika utendaji.
- Muda wa kutazama wa kikao huamuliwa na thamani ndogo zaidi isiyo sifuri kati ya viwango vya shirika, hifadhidata, ukaribu na kikao; `SET ... = 0` au thamani kubwa mno haziwezi kuzidi kikomo cha kiwango cha juu ambacho si sifuri.
- Thamani za chaguo-msingi za `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` kwa chaguo-msingi ni `None`.

## Maadili ya Utekelezaji wa Maagizo

- `SimpleQuery` inaweza kujumuisha maagizo mengi: `execute_simple` huyatendeshia moja baada ya mwingine kulingana na mipaka iliyotolewa na uchanganuzi, hukurudisha matokeo ya kila agizo na kusimama pale kwanza kushindwa. Kushindwa ndani ya muamala wa wazi kutarudisha muamala wa sasa na kuingia katika hali ya `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` hudumisha kina cha pointi zilizohifadhiwa ndani ya muamala wa sasa; kuzitumia nje ya muamala kutarudisha `25P01`. `BEGIN ISOLATION LEVEL ...` huanzisha muamala kwa kiwango cha upatikanano kilichoombwa; ukiukaji wa uandikaji katika muamala unaoweza kupangwa kwa mfululuo hukataliwa wakati wa kuthibitishwa kwa kigezo cha kielelezo, na kudarua `40001`.
- Portal isiyoshughulikiwa huundwa na kuhifadhi mistari yote wakati wa `Execute` ya kwanza; `Execute` zinazofuata huchukua matokeo kwa makadirio tu bila kutekeleza tena DML. Muda wa kutazama huhakikiwa kabla ya kuunganisha.
- CTE za kubadilisha data hutekeleza kwanza `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` na kugeuza mistari inayorudishwa kuwa uhusiano wa `VALUES`, kisha hutekeleza agizo kuu; CTE za kubadilisha zisizo na `RETURNING` hazinaungwi mkono. Chini ya muamala wa dhahiri, agizo lote huthibitishwa ndani ya muamala mmoja.
- Cursori ya SQL hutengenezwa ndani ya transaksheni kwa kutumia `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` hushikilia `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` na `BACKWARD`. `CLOSE` hufungua cursori moja au cursori zote. Cursori zisizo zimehifadhiwa hufungwa wakati wa commit au rollback. `WITH HOLD` hurudisha `0A000`.
- Vichapisho vya muda vya sentensi (kama vile `now()` na `current_timestamp`) hubaki vya kufanana katika mistari na usemi zote ndani ya sentensi moja.
- DML isiyo na `RETURNING` bado huzalisha `INSERT 0 N`, `UPDATE N` na `DELETE N` kulingana na idadi halisi ya safu zilizohusishwa.
- `ON CONFLICT DO UPDATE` hutumia thamani za safu zilizogongana tu kuzibeba upya katika safu za sehemu ya `SET`. `EXCLUDED` na safu za jedwali lengwa zote zinaweza kushiriki katika kuhesabisha usemi. Wakati `anydb.on_conflict_defer_autoid` imewashwa, kwanza hutambuliwa mgongano wa ufunguo mkuu na fahirisi ya kipekee, kisha AutoID hugawanywa. Kufeli kwa kuandika hurejesha mgawanyo wa hivi karibuni wa AutoID. Kugonga mara ya pili lengo hili la mgongano ndani ya amri moja hurudisha `21000`. `DO UPDATE`, `DO SELECT` na `MERGE` kila moja huleta ujumbe wa hitilafu wa asili wa PostgreSQL.

## Uwezo wa kiwango cha pili

`SessionHandle` hushughulikia seti ya sentensi za ziada kabla ya mpangaji:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` na `SELECT func()` isiyo na vigezo huzalishwa na kutekelezwa na `anydb_plpgsql`. Kiendeshi cha sasa hutekeleza tu mtiririko wa udhibiti, uwekaji wa thamani, `RAISE` na usemi. SQL iliyojengwa ndani ya mwili wa utendaji hurudisha `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` hurejista vaelezo kwa `anydb_trigger`. Kabla na baada ya `INSERT`/`UPDATE`/`DELETE`, triggeri za kiwango cha sentensi za `BEFORE`/`AFTER` huzinduliwa mara moja kwa kila tukio. Protokoli ya uchunguzi rahisi na ya uchunguzi uliopanuliwa zinaushiriki njia hiyo hiyo ya triggeri. Triggeri za kiwango cha safu na triggeri za jedwali la mpito bado zinahitaji msaada wa mstari wa utekelezaji.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` huanzisha direktori ya `anydb_partition`. `partition_for(table, key)` hurudisha kipande cha kimwili kinacholingana.
- `to_tsvector(...) @@ to_tsquery(...)` hahesabiwa moja kwa moja na `anydb_fts`. Vigezo hutenganishwa kwa kometi za kiwango cha juu; kometi zilizo ndani ya mstari hazitenganishwi. `LISTEN`/`UNLISTEN`/`NOTIFY` hugawanywa kupitia jedwali la usikilizaji wa vikao la injini. `take_notification_li()` huchukua na kuleta taarifa. `NOTIFY` huleta taarifa tu wakati wa commit ya transaksheni. Vipande vilivyosubiri hupotezwa wakati wa rollback au kufeli kwa sentensi. `rls_visible(table, cmd, ...)` hutumia `RlsPolicy`/`RlsPlan` kuamua uonekani wa safu.

## Topolojia na Kufungua

`new()` huchagua kiini kupitia `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Wakati `pin_cpu_li` si tupu, `Placement::PinList` hutumiwa. Ikiwa uunganishaji wa CPU kwenye kontena yenye vizuizi ukakataliwa, kiini kilichochaguliwa hushikiliwa na kumbukumbu ya onyo dhahiri huandikwa.

`run_topology()` hutumia `hio::run_each` kuanzisha threadi halisi `N + 1` zilizounganishwa. Ndani ya kila thread, `pin_verify` haitwa. Kiini cha Infra hikusanya `CoreState` kutoka kwenye viini vyote vya kazi, hupitisha ncha za kupokea zilizotenganishwa kutoka `ChangeWatcher` kwa viini vinavyohusika vya kazi, hukamilisha vipande vya uhesabu, na kusukuma mbele pointi salama za GC kwenye klabu halisi. Kila kiini cha kazi hujenga injini yake mwenyewe na kuendesha mzunguko wa kazi uliotolewa na mwaitaji.

Kiini cha Infra hushikilia peke yake njia ya CDC ya direktori iliyopangwa, uratibu wa GC na uhesabu wa bili. Viini vya kazi havishiriki hali ya biashara inayoweza kuandikwa. `CdcPipeline` hurekebisha mabadiliko yaliyokomitiwa kuwa vigezo vya `InvalidationKey` vilivyojumuishwa. `ChangeWatcher` hugawanya vigezo hivyo kwa mpangilio wa commit kwa viini vya kazi, ili vifanyikie kazi na vichakataji vya kulegeza direktori, mashirika, AutoID na vipande. Wakati safu ya duara ya kiini fulani cha kazi imejaa, masasisho hujumuishwa kuwa taarifa moja ya kulegeza kwa ujumla na kuletweka baada ya kurejesha; hayapotezi kimya. Assembly ya utendaji mmoja iliyojengwa ndani hushiriki ncha hiyo hiyo ya `ChangeWatcher` na `run_topology`.

Sloti ya singletoni ni alama atomiki ya kiwango cha mchakato. Ikiwa mfano wa pili unatengenezwa ndani ya mchakato mmoja, `Error::DuplicateInstance` hurudishwa. Baada ya mfano wa kwanza kuachiliwa, alama hiyo hufutwa. `shutdown()` huanza kusitisha kupokea kazi na huiachilia alama hiyo, bila kuacha vinyugunygu vyovyote.
