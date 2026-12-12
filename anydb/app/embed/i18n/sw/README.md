# anydb

`anydb` ni crate ya injini ya kujenga ndani ya anydb: ndani ya mchakato huunda "kiini kimoja cha Infra/CDC/GC + viini N vya kazi vya SQL", ikitoa wito moja kwa moja kwa catalog, mfanyaji na mteja wa TiKV, huku ikiruka uundaji na utenganishaji wa PostgreSQL Wire.

Inatatua aina mbili za matatizo:

- Programu au majaribio yanahitaji kuendesha injini halisi ya SQL yenye wateja kadhaa ndani ya mchakato mmoja, bila kuingiza gharama za mtandao na itifaki;
- Mchakato wa huduma `anydbd` unahitaji msingi wa utendaji unaoweza kutumiwa tena: uchaguzi wa kiini, uunganishaji, utangazaji wa kushindwa kwa viini, ukusanyaji wa hesabu na kuzimwa kwa utulivu vyote vinakusanywa hapa.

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

`AnyDbInstance` ina nafasi moja tu ya mfano kwenye uti wa mstari wa sasa. Kujaribu kuunda tena kutarudisha `Error::DuplicateInstance`; baada ya mfano wa kwanza kuangushwa, unaweza kuundwa tena.

## Aina kuu

- `AnyDbInstance`: ina kiini cha Infra na viini vya kazi `worker_core_cnt`; huwajibika kwa uchaguzi wa kiini, utangazaji wa mpangilio wa kushindwa kwa CDC, hesabu na folio za udhibiti.
- `SessionHandle`: kiungio cha SQL kilichojengewa ndani ambacho si `Send`, kimeunganishwa na reactor ya sasa. Maagizo hutendekwa kupitia `anydb_parser -> anydb_plan -> anydb_exec`; meza bandia hutengenezwa na `anydb_sysview`, na `EXPLAIN` huonyeshwa na `anydb_gen`; inasaidia JOIN ya meza nyingi, `WHERE`, ujumuishaji, vitendaji vya dirisha, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, masharti ya wazi na vigezo vya itifaki ya ziada.
- `PgTenantAuth`: uchanganuzi wa kuingia na upokeaji wa muunganisho unaotegemea `TenantPlane`; hupeleka kulingana na mpangilio wa TLS SNI, kigezo cha `tenant`, `user@tenant` na mwenyekiti wa kawaida, na hutumia `SYS_CONN_LEASE` kutekeleza kikomo cha idadi ya miunganisho katika tabaka tatu: mwenyekiti, hifadhidata na jukumu.
- `EmbedSqlSession`: hutekeleza `SqlSessionSpi`, ili `pg/server` iweze kuendesha moja kwa moja kwenye muunganisho wa PG Wire.
- `EmbedReplBackend`: hutekeleza `ReplBackend` ya `pg/repl`; nafasi na viwango vya snapshot hutumia masharti ya Percolator ya matumaini kufanya compare-and-put kwa njia ya atomiki, na mtiririko wa mabadiliko unatokana na CDC ya keyspace ileile.
- `UsageFlushMsg`: kipande cha hesabu cha `Copy` kinachotumwa kutoka kiini cha kazi kwenda kiini cha Infra kupitia `hio::chan`.

## Udhibiti wa vipengele

Pipili `pg` huweka kwenye uendeshaji mnyororo kamili wa utekelezaji wa SQL, Tier-2, utafutaji wa maandishi kamili na uwezo wa vipande, na pia huvuta tegemeo kama `sql/*`, `anydb_fts` na `anydb_partition`; `mariadb`, `oracle` na `valkey` kwa sasa husajili tu maelezo ya `EngineModuleSpi` yao, bila kuingiza safu ya SQL.

Ukikitaka tu injini isiyo ya PostgreSQL, unaweza kutumia `--no-default-features --features valkey` (au `mariadb` au `oracle`): tabaka la kujenga ndani halifichui zaidi ya mipangilio, maelezo ya moduli, vipimo vya utendaji na vipande vya hesabu; aina za SQL kama `AnyDbInstance` na `EmbedSqlSession` hazijahesabiwi.

## Mipangilio

`AnyDbConfig` hujumuisha keyspace, uchaguzi wa kiini, work_mem, urekebishaji 9 wa TiKV, ukandamizaji wa gRPC, akiba ya AutoID, TLS, uandikishaji wa hesabu na nafasi ya tabaka baridi. Ikiwa `pd_endpoint_li` ni tupu, kundi la uigaji la ndani la mchakato hutumiwa; ikiwa halina thamani tupu, huunganishwa na PD, huchanganua au kuunda keyspace, hutambua store na huunda mteja halisi wa TiKV.

`tls_mode_explicit` hurekodi kama hali imewekwa wazi na mtumiaji: hali iliyogunduliwa pekee ndiyo inayoweza kuongezwa kuwa `allow` ikiwa vyeti vyote vipo; `disabled` iliyowekwa wazi hubaki bila kubadilika. `auto_create_keyspace` huamua kama keyspace itaundwa ikiwa haipo.

Aziimisho muhimu:

- `default_tenant_timeout` ni kiolezo cha kipindi cha uundaji cha `CREATE TENANT` pekee; thamani ya kawaida `0` maana yake hakuna kikomo; katika utendaji hakuna kikomo kali cha jumla cha muda.
- Muda wa kikao huchukua thamani ndogo zaidi isiyo sifuri kati ya tabaka nne: mwenyekiti, hifadhidata, jukumu na kikao; `SET ... = 0` au thamani kubwa mno haziwezi kuvuka kikomo cha juu ambacho si sifuri.
- `autoid` kwa kawaida huwa na `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768` na `max_step_i32 = 4096`.
- `cold_store` kwa kawaida ni `None`.

## Maana ya utekelezaji wa maagizo

- `SimpleQuery` moja inaweza kujumuisha maagizo mengi: `execute_simple` huyatekeleza moja baada ya jingine kulingana na mipaka ya maagizo iliyotolewa na changanuzi, hurudisha matokeo ya kila agizo na kusimama pale agizo la kwanza linaposhindwa. Kushindwa ndani ya sharti la wazi hurejesha sharti hilo na kuingia katika hali ya `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` hudumisha kina cha pointi zilizohifadhiwa ndani ya sharti la sasa; matumizi nje ya sharti hurudisha `25P01`; `BEGIN ISOLATION LEVEL ...` huanzisha sharti kwa kiwango cha upatikanaji kilichoombwa, na upendeleo wa uandikaji katika sharti la serializability hukataliwa wakati wa kuwasilisha kwa kuthibitisha masharti, huku kurudishwa `40001`.
- Portal iliyosimama huunda mstari wote na kuuhifadhi wakati wa `Execute` ya kwanza; `Execute` zinazofuata huchukua vipande tu kulingana na ofseti na hazirudii kutekeleza DML. Muda unakaguliwa kabla ya kuunganisha.
- CTE zinazobadilisha data hutekeleza kwanza `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` na kugeuza mstari unaorudiwa kuwa uhusiano wa `VALUES`, kisha hutekeleza agizo kuu; CTE zinazobadilisha bila `RETURNING` hazisaidiwi. Chini ya sharti lisilo la wazi, agizo lote huwasilishwa ndani ya sharti moja.
- Cursori ya SQL hushikishwa kimahsusi ndani ya transaksi kwa `DECLARE ... CURSOR FOR`; `FETCH`/`MOVE` zinaunga mkono `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` na `BACKWARD`; `CLOSE` hufunga cursori moja au zote; wakati wa commit au rollback, cursori zisizobebwa hufungwa, na `WITH HOLD` hurudisha `0A000`.
- Muda wa kauli kama `now()` na `current_timestamp` hubaki ukiwa sawa katika mistari yote na vielelezo vyote vya kauli ileile.
- DML isiyo na `RETURNING` bado huzalisha `INSERT 0 N`, `UPDATE N` na `DELETE N` kulingana na idadi halisi ya mistari iliyohusika.
- `ON CONFLICT DO UPDATE` huanzia kwenye mstari uliogongana na kufunika tu safu zilizo katika `SET`; `EXCLUDED` na safu za jedwali lengwa zinaweza kushiriki pamoja katika vielelezo. Wakati `anydb.on_conflict_defer_autoid` imewashwa, kwanza hutambuliwa migongano ya ufunguo mkuu na fahirisi za kipekee, kisha AutoID hupewa; uandishi usiofanikiwa hurudisha mgao wa mwisho. Kwa lengo lilelile la mgongano linalokutwa mara ya pili katika amri moja, `21000` hurudishwa, na `DO UPDATE`, `DO SELECT` na `MERGE` kila moja huleta taarifa asili ya PostgreSQL.

## Uwezo wa Tier-2

`SessionHandle` huchakata kundi la kauli za ziada kabla ya planner:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` na `SELECT func()` isiyo na vigezo huchapishwa na kutekelezwa na `anydb_plpgsql`. Kiendeshi cha sasa hutekeleza tu mtiririko wa udhibiti, uwekaji wa thamani, `RAISE` na vielelezo; SQL iliyojengwa ndani ya mwili wa function hurudisha `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` hurekodi maelezo ya `anydb_trigger`; kabla na baada ya `INSERT`/`UPDATE`/`DELETE`, triggeri za kiwango cha kauli za `BEFORE`/`AFTER` huzinduliwa mara moja kwa kila tukio. Kauli rahisi na kauli za ziada hutumia njia moja ya triggeri, lakini triggeri za kiwango cha mstari na transition table bado zinahitaji mstari wa utendaji wa kiendeshi.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` huunda direktori ya `anydb_partition`, na `partition_for(table, key)` hurudisha kipande cha kimwili kilichopatikana.
- `to_tsvector(...) @@ to_tsquery(...)` huhesabiwa moja kwa moja na `anydb_fts`; vigezo hugawanywa kwa kuzingatia virutubisho vya viwango vya juu, na virutubisho vilivyo ndani ya mfululizo havigawanywi. `LISTEN`/`UNLISTEN`/`NOTIFY` hutawanywa kupitia jedwali la usikilizaji la session ndani ya injini, na `take_notification_li()` huchukua na kuzituma. `NOTIFY` hutumwa tu wakati wa commit ya transaksi; rollback au kauli isiyofanikiwa hufuta vitembe vilivyohifadhiwa. `rls_visible(table, cmd, ...)` hutumia `RlsPolicy`/`RlsPlan` kuamua uonekano wa mstari.

## Topolojia na kuzimwa

`new()` huchagua kiini kupitia `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; ikiwa `pin_cpu_li` si tupu, `Placement::PinList` hutumiwa. Ikiwa kontena yenye vikwazo haidhinishi kuunganishwa na CPU, kiini kilichochaguliwa hubaki na onyo moja rasmi hurekodiwa.

`run_topology()` hutumia `hio::run_each` kuanzisha tekezo `N + 1` halisi zilizounganishwa na viini: ndani ya kila tekezo, `pin_verify` haitwa; kiini cha Infra hikusanya `CoreState` kutoka viini kila kimoja cha kazi, hupewa ncha za upokeaji zilizotenganishwa na `ChangeWatcher` kwa viini vinavyohusika, huhakikisha vipande vya ukadiriaji, na husukuma mbele pointi salama za GC kwenye kundi halisi. Kila kiini cha kazi huunda injini yake na kuendesha mzunguko wa kazi uliotolewa na maitaji.

Kiini cha Infra huchukua mstari wa CDC wa katalogi uliopangwa, uratibu wa GC na ukadiriaji wa gharama pekee; viini vya kazi havishiriki hali ya biashara inayoweza kuandikwa. `CdcPipeline` hupanga mabadiliko yaliyokamilishwa kuwa `InvalidationKey` zenye muhtasari, na `ChangeWatcher` huzituma kwa mpangilio wa commit kwa kila kiini cha kazi ili zishughulikie kulemewa kwa katalogi, tenant, AutoID na vipande; nukuu ya mzunguko ya kiini cha kazi ikiwa imejaa, mabadiliko hujumuishwa kuwa ulemavu mmoja wa jumla na kutumwa tena baada ya kurejesha, bila kupoteza pakiti kimya. Uunganishaji wa tekezo moja la ndani na `run_topology` hutumia seti ileile ya ncha za `ChangeWatcher`.

Sloti ya singletoni ni alama atomiki ya kiwango cha mchakato: toleo la pili ndani ya mchakato huo huleta `Error::DuplicateInstance`, na alama hiyo hutoa baada ya toleo la kwanza kulipinduliwa. `shutdown()` huanza kusitisha kazi zinazopokelewa na kutoa alama hiyo; haizidi kuacha handle zozote.
