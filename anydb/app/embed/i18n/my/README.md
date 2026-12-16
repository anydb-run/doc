# anydb

`anydb` သည် anydb ၏ embedded engine crate ဖြစ်သည်: ၎င်းသည် process အတွင်း "Infra/CDC/GC core တစ်ခု + SQL worker core N ခု" ကို တည်ဆောက်ပေးပြီး catalog၊ executor နှင့် TiKV client တို့ကို တိုက်ရိုက်ခေါ်ဆိုကာ PostgreSQL Wire encode/decode ကို ဖြတ်ကျော်သည်။

၎င်းသည် ပြဿနာအမျိုးအစားနှစ်မျိုးကို ဖြေရှင်းပေးသည်:

- အသုံးပြုသူများ သို့မဟုတ် စမ်းသပ်မှုများသည် ကွန်ရက် သို့မဟုတ် ပရိုတိုကော အပိုအားကုန်မရှိဘဲ process တစ်ခုတည်းတွင် multi-org SQL အင်ဂျင်စစ်စစ်ကို လည်ပတ်နိုင်ရန် လိုအပ်သည်;
- `anydbd` daemon သည် ပြန်လည်အသုံးပြုနိုင်သော runtime substrate လိုအပ်သည်: core ရွေးချယ်မှု၊ binding၊ cross-core invalidation broadcast၊ billing aggregation နှင့် graceful shutdown တို့အားလုံးကို ဤနေရာတွင် ဗဟိုချုပ်ထားသည်။

## အလျင်မြန်စွာ စတင်အသုံးပြုခြင်း

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Infra core 1 ခု ထည့်သွင်းပြီး စုစုပေါင်း core 3 ခု ဖြစ်သည်
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` သည် thread တစ်ခုစီအတွက် instance slot တစ်ခုသာ ရှိသည်။ ထပ်တလဲလဲ ဖန်တီးလျှင် `Error::DuplicateInstance` ပြန်ပေးသည်; ပထမ instance ကို drop ပြီးနောက် ပြန်လည်ဖန်တီးနိုင်သည်။

## Core အမျိုးအစားများ

- `AnyDbInstance`: Infra core နှင့် `worker_core_cnt` worker core များကို ပိုင်ဆိုင်သည်; core ရွေးချယ်မှု၊ အစဉ်လိုက် CDC invalidation broadcast၊ billing နှင့် control queue များအတွက် တာဝန်ရှိသည်။
- `SessionHandle`: လက်ရှိ reactor နှင့် ချိတ်ဆက်ထားသော `!Send` embedded SQL handle ဖြစ်သည်။ Statement များကို `anydb_parser -> anydb_plan -> anydb_exec` မှတစ်ဆင့် လည်ပတ်သည်; virtual table များကို `anydb_sysview` ဖြင့် ဖန်တီးပြီး `EXPLAIN` ကို `anydb_gen` ဖြင့် ရေးဆွဲသည်။ multi-table JOIN၊ `WHERE`၊ aggregation၊ window function၊ `ORDER BY`၊ `MERGE`၊ `COPY ... TO`၊ `UPDATE`၊ `DELETE`၊ `ON CONFLICT`၊ explicit transaction နှင့် extended protocol parameter များကို ပံ့ပိုးသည်။
- `PgOrgAuth`: `OrgPlane` အပေါ် အခြေခံ၍ login resolution နှင့် connection admission ကို ဆောင်ရွက်သည်။ TLS SNI၊ `org` parameter၊ `user@org` နှင့် default org အစဉ်အတိုင်း routing ဆောင်ရွက်ပြီး `SYS_CONN_LEASE` မှတစ်ဆင့် org/database/role အဆင့်များတွင် connection limit များကို အတည်ပြုသည်။
- `EmbedSqlSession`: `SqlSessionSpi` ကို အကောင်အထည်ဖော်ပြီး `pg/server` ကို PG Wire connection များမှတစ်ဆင့် တိုက်ရိုက် လည်ပတ်နိုင်စေသည်။
- `EmbedReplBackend`: `pg/repl` ၏ `ReplBackend` ကို အကောင်အထည်ဖော်သည်။ slot များနှင့် snapshot watermark များသည် optimistic Percolator transaction များကို အသုံးပြု၍ atomic compare-and-put ကို ဆောင်ရွက်ပြီး change stream ကို same keyspace ၏ CDC မှ ရယူသည်။
- `UsageFlushMsg`: worker core များမှ Infra core သို့ `hio::chan` မှတစ်ဆင့် ပို့သော `Copy` billing slice ဖြစ်သည်။

## လုပ်ဆောင်ချက် ဖိတ်ချာများ

`pg` ဖိတ်ချာသည် SQL execution chain အပြည့်အစုံ၊ Tier-2၊ full-text search နှင့် partitioning လုပ်ဆောင်ချက်များကို ဖွင့်လှစ်ပေးပြီး `sql/*`၊ `anydb_fts`၊ `anydb_partition` တို့ကဲ့သို့သော dependency များကို ချိတ်ဆက်ရယူသည်။ `mariadb`၊ `oracle` နှင့် `valkey` တို့သည် လက်ရှိတွင် ၎င်းတို့၏ `EngineModuleSpi` descriptor များကိုသာ register လုပ်ပြီး SQL stack ကို မပါဝင်စေဘဲ တည်း။

PostgreSQL မဟုတ်သော engine တစ်ခုသာ လိုအပ်ပါက `--no-default-features --features valkey` (သို့မဟုတ် `mariadb`၊ `oracle`) ကို အသုံးပြုပါ။ ထိုအခါ embedded layer သည် configuration၊ module descriptors၊ runtime metrics နှင့် billing slices များကိုသာ ဖော်ပြပြီး `AnyDbInstance` နှင့် `EmbedSqlSession` ကဲ့သို့သော SQL type များကို compilation မှ ချထားသည်။

## ပိတ်ချာမှု

`AnyDbConfig` သည် keyspace၊ core selection၊ work_mem၊ TiKV 9 tuning၊ gRPC compression၊ AutoID cache၊ TLS၊ billing flush နှင့် cold-tier placeholder များကို ပါဝင်စွာ ဖြစ်သည်။ `pd_endpoint_li` အလွတ်ဖြစ်ပါက in-process deterministic mock cluster ကို အသုံးပြုပြီး အလွတ်မဟုတ်ပါက PD နှင့် ချိတ်ဆက်ကာ keyspace ကို resolve သို့မဟုတ် ဖန်တီးပြီး store များကို ရှာဖွေကာ တကယ့် TiKV client ကို တည်ဆောက်သည်။

`tls_mode_explicit` သည် mode ကို operator ရေ ရွေးချယ်တွင်ကြား သတ်မှတ်သားကို မှတ်တမ်းတင်သည်။ certificate များ ရရှိနိုင်လျှင် inferred mode သာ `allow` သို့ မြှင့်တင်ပြီး ရေရှင်းအားဖြင့် သတ်မှတ်ထားသော `disabled` သည် မပြောင်းလဲဘဲ ထက်သားသည်။ `auto_create_keyspace` သည် keyspace မရှိပါက ဖန်တီးမည်မဟုတ်မည်ကို ထိန်းချုပ်သည်။

အဓိက ကန့်သတ်ချက်များ-

- `default_org_timeout` သည် `CREATE ORG` အတွက် creation-time template သာ ဖြစ်ပြီး default `0` သည် ကန့်သတ်ချက် မရှိကြောင်းကို ကိုယ်စားပြုသည်။ runtime တွင် global timeout hard cap မရှိပါ။
- Session timeout ကို org၊ database၊ role နှင့် session အဆင့်များတွင် non-zero minimum ကို ရယူ၍ သတ်မှတ်သည်။ `SET ... = 0` သို့မဟုတ် အလွန်ကြီးမားသော တန်ဖိုးဖြင့် non-zero upper-level cap ကို ဖြတ်လွှာ၍ မရနိုင်ပါ။
- `autoid` default တန်ဖိုးများ- `max_entry = 65536`၊ `ttl_ms = 60000`၊ `min_step = 8`၊ `max_step = 32768`၊ `max_step_i32 = 4096`။
- `cold_store` သည် default တွင် `None` ဖြစ်သည်။

## စာပိုင်း ထိသွင်းမှု သဘာဝ

- `SimpleQuery` တစ်ခုတွင် statement အများအပြား ပါဝင်နိုင်သည်။ `execute_simple` သည် parser က ပေးထားသော နယ်နိမိတ်များတွင် ၎င်းတို့ကို တစ်ခုပြီးတစ်ခု အကောင်အထည်ဖော်ပြီး statement တစ်ခုစီ၏ ထုတ်လဒ်ကို ပြန်ပေးကာ ပထမဆုံး အရှုံးရသည့်နေရာတွင် ရပ်တန့်သည်။ explicit transaction အတွင်း အရှုံးရပါက လက်ရှိ transaction ကို ပြန်လည်ပယ်ဖျက်ပြီး `Failed` အခြေအနေသို့ ဝင်သွားသည်။ `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` တို့သည် လက်ရှိ transaction အတွင်း savepoint depth ကို ထိန်းသိမ်းပေးသည်။ transaction အပြင်တွင် ၎င်းတို့ကို အသုံးပြုပါက `25P01` ကို ပြန်ပေးသည်။ `BEGIN ISOLATION LEVEL ...` သည် တောင်းဆိုထားသော isolation level ဖြင့် transaction တစ်ခုကို စတင်ပေးသည်။ serializable transaction များတွင် write-skew ကို commit အချိန်၌ predicate validation ဖြင့် ပယ်ချပြီး `40001` ကို ပြန်ပေးသည်။
- pending Portal တစ်ခုသည် ပထမဆုံး `Execute` အချိန်တွင် row အားလုံးကို materialize ပြီး cache လုပ်ထားသည်။ နောက်ပိုင်း `Execute` ခေါ်ဆိုမှုများသည် offset အရသာ slice လုပ်ပြီး DML ကို ပြန်လည်မကျင့်သုံးပေ။ binding မပြုလုပ်မီ timeout များကို စစ်ဆေးသည်။
- data-modifying CTE များသည် ပထမဦးစွာ `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` ကို အကောင်အထည်ဖော်ပြီး ပြန်ပေးထားသော row များကို `VALUES` relation တစ်ခုအဖြစ် materialize လုပ်ကာ ထို့နောက် main statement ကို အကောင်အထည်ဖော်သည်။ `RETURNING` မပါသော modifying CTE များကို ထောက်ပံ့မည်မဟုတ်။ implicit transaction အောက်တွင် statement တစ်ခုလုံးသည် တစ်ခုတည်းသော transaction အတွင်း commit ဖြစ်သည်။
- SQL cursor များကို transaction အတွင်း `DECLARE ... CURSOR FOR` ဖြင့် materialize လုပ်သည်။ `FETCH`/`MOVE` တို့သည် `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` နှင့် `BACKWARD` ကို ထောက်ပံ့သည်။ `CLOSE` သည် cursor တစ်ခုတည်း သို့မဟုတ် cursor အားလုံးကို ပိတ်သည်။ မထိန်းသိမ်းထားသော cursor များသည် commit သို့မဟုတ် rollback အခါ ပိတ်သည်။ `WITH HOLD` သည် `0A000` ကို ပြန်ပေးသည်။
- `now()` နှင့် `current_timestamp` ကဲ့သို့သော statement timestamp များသည် တစ်ခုတည်းသော statement အတွင်းရှိ row အားလုံးနှင့် expression အားလုံးတွင် တစ်သမတ်တည်း ဖြစ်နေသည်။
- `RETURNING` မပါသော DML သည်လည်း လက်တွေ့ထိခိုက်ခဲ့သော row အရေအတွက်အပေါ် အခြေခံ၍ `INSERT 0 N`, `UPDATE N` နှင့် `DELETE N` ကို ထုတ်ပေးသည်။
- `ON CONFLICT DO UPDATE` သည် ပဋိပက္ခဖြစ်သော row မှ `SET` column များကိုသာ ပြန်လည်သတ်မှတ်သည်။ `EXCLUDED` နှင့် target-table column များ နှစ်မျိုးစလုံးသည် expression များတွင် ပါဝင်နိုင်သည်။ `anydb.on_conflict_defer_autoid` ကို enable လုပ်ထားသည့်အခါ primary-key နှင့် unique-index ပဋိပက္ခများကို AutoID သတ်မှတ်မီ ပထမဦးစွာ ရှာဖွေသတ်မှတ်သည်။ write failure တစ်ခုသည် နောက်ဆုံး AutoID သတ်မှတ်မှုကို ပြန်လည်ပယ်ဖျက်သည်။ တစ်ခုတည်းသော command အတွင်း တစ်ခုတည်းသော ပဋိပက္ခ target ကို ဒုတိယအကြိမ် ထိတွေ့ပါက `21000` ကို ပြန်ပေးသည်။ `DO UPDATE`, `DO SELECT` နှင့် `MERGE` တစ်ခုစီသည် ၎င်းတို့၏ PostgreSQL-native error message ကို သီးသန့် ပြန်ပေးသည်။

## Tier-2 အစွမ်းသတ္တများ

`SessionHandle` သည် planner မတိုင်မီ extension statement စုစုပေါင်းတစ်ဆောင်းကို ကိုင်တွယ်သည်:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` နှင့် ပါရာမီတာမဲ့ `SELECT func()` တို့ကို `anydb_plpgsql` က ကွန်ပိုယ်လ်လုပ်၍ အကောင်အထည်ဖော်သည်။ လက်ရှိ host က ထိန်းချုပ်မှုစီးဆင်းမှု၊ assignment များ၊ `RAISE` နှင့် expression များကိုသာ အကောင်အထည်ဖော်သည်။ function body အတွင်း ထည့်သွင်းထားသော SQL သည် `0A000` ကို ပြန်ပေးသည်။
- `CREATE TRIGGER`/`DROP TRIGGER` သည် `anydb_trigger` အတွက် descriptor များကို မှတ်ပုံတင်သည်။ `INSERT`/`UPDATE`/`DELETE` များ၏ ရှေ့နှင့်နောက်တွင် statement-level `BEFORE`/`AFTER` trigger များသည် event တစ်ခုစီအလိုက် တစ်ကြိမ်စီ လုပ်ဆောင်သည်။ Simple နှင့် extended query protocol များသည် trigger path တစ်ခုတည်းကို မျှဝေသည်။ Row-level နှင့် transition-table trigger များသည် executor ၏ row pipeline ကို ဆက်လက်လိုအပ်နေဆဲဖြစ်သည်။
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` သည် `anydb_partition` directory တစ်ခုကို ဖန်တီးသည်။ `partition_for(table, key)` သည် ကိုက်ညီသော physical partition ကို ပြန်ပေးသည်။
- `to_tsvector(...) @@ to_tsquery(...)` ကို `anydb_fts` က တိုက်ရိုက်တွက်ချက်သည်။ ပါရာမီတာများကို အထက်အပိုင်း comma များတွင် ခွဲထားသည်။ string အတွင်းရှိ comma များကိုမူ ခွဲမထားပေ။ `LISTEN`/`UNLISTEN`/`NOTIFY` တို့ကို engine ၏ session listening table မှတစ်ဆင့် ပို့ဆောင်သည်။ `take_notification_li()` သည် notification များကို ရယူပြီး ပို့ဆောင်ပေးသည်။ `NOTIFY` ကို transaction commit ဖြစ်သည့်အခါတွင်သာ ပို့ဆောင်သည်။ Pending item များကို rollback သို့မဟုတ် statement failure ဖြစ်သည့်အခါ ဖျက်ပစ်သည်။ `rls_visible(table, cmd, ...)` သည် `RlsPolicy`/`RlsPlan` ကို အသုံးပြု၍ row visibility ကို ဆုံးဖြတ်သည်။

## Topology နှင့် shutdown

`new()` သည် `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` မှတစ်ဆင့် core တစ်ခုကို ရွေးချယ်သည်။ `pin_cpu_li` သည် empty မဟုတ်ပါက `Placement::PinList` ကို အသုံးပြုသည်။ restricted container တွင် CPU binding ကို ငြင်းပယ်ခံရပါက ရွေးချယ်ထားသော core ကို ဆက်လက်ထိန်းသိမ်းထားပြီး explicit warning တစ်ခုကိုသာ log တင်သည်။

`run_topology()` သည် `hio::run_each` ကို အသုံးပြု၍ အမှန်တကယ် `N + 1` bound thread များကို စတင်သည်။ thread တစ်ခုစီသည် အတွင်းပိုင်းတွင် `pin_verify` ကို ခေါ်ဆိုသည်။ Infra core သည် worker core အားလုံးမှ `CoreState` များကို စုဆောင်းပြီး `ChangeWatcher` မှ ခွဲထုတ်ထားသော receive endpoint များကို သက်ဆိုင်ရာ worker core များထံ လွှဲပြောင်းပေးသည်။ ထို့နောက် billing slice များကို အဆုံးသတ်ပြီး real cluster ပေါ်ရှိ GC safe point များကို ရှေ့ဆက်သည်။ Worker core တစ်ခုစီသည် ကိုယ်ပိုင် engine ကို တည်ဆောက်ပြီး caller က ပေးထားသော work loop ကို လည်ပတ်သည်။

Infra core သည် အစဉ်လိုက် catalog CDC pipeline၊ GC ညှိနှိုင်းမှုနှင့် ငွေကြေးစစ်ဆေးမှု နောက်ဆုံးအတည်ပြုခြင်းတို့ကို တစ်ခုတည်း ခွင့်ဝေမည်ဖြစ်စွာ ထိန်းချုပ်ပိုင်ဆိုင်သည်။ Worker core များသည် ရေးသွင်းနိုင်သော လုပ်ငန်းဆိုင်ရာ state များကို မမျှဝေကြပါ။ `CdcPipeline` သည် အတည်ပြုပြီးသော ပြောင်းလဲမှုများကို compact `InvalidationKey` entries အဖြစ် ပုံဖော်ပေးသည်။ `ChangeWatcher` သည် ၎င်းတို့ကို commit order အတိုင်း worker core တစ်ခုစီ၏ catalog၊ org၊ AutoID နှင့် partition invalidation handlers များထံ ပို့ဆောင်ပေးသည်။ Worker core တစ်ခု၏ ring queue ပြည့်နေသည့်အခါ update များကို တစ်ခုတည်းသော full invalidation အဖြစ် စုစည်းပြီး ပြန်လည်ရရှိပြီးနောက် ပို့ဆောင်ပေးသဖြင့် အသံမထွက်ဘဲ ဆုံးရှုံးမှု မဖြစ်ပေါ်ပါ။ ပါဝင်တပ်ဆင်ထားသော single-threaded assembly နှင့် `run_topology` တို့သည် တူညီသော `ChangeWatcher` endpoints များကို မျှဝေသုံးစွဲကြသည်။

Singleton slot သည် process-level atomic flag တစ်ခုဖြစ်သည်။ process တစ်ခုတည်းအတွင်း ဒုတိယ instance ဖန်တီးပါက `Error::DuplicateInstance` ကို ပြန်ပေးသည်။ ပထမ instance ကို ဖျက်သိမ်းပြီးနောက် flag ကို လွှတ်ပေးသည်။ `shutdown()` သည် လုပ်ငန်းများ လက်ခံခြင်းကို ရပ်တန့်ပြီး flag ကို လွှတ်ပေးသည်။ ကျန်ရစ်နေသော handle များ မဖြစ်ပေါ်ပါ။
