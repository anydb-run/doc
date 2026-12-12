# anydb

`anydb` သည် anydb ၏ embedded engine crate ဖြစ်သည်။ process တစ်ခုအတွင်း "Infra/CDC/GC core တစ်ခု + SQL worker core N ခု" ကို တည်ဆောက်ပြီး catalog၊ executor နှင့် TiKV client တို့ကို တိုက်ရိုက်ခေါ်ဆိုကာ PostgreSQL Wire encoding/decoding ကို ဖြတ်ကျော်သည်။

၎င်းသည် ပြဿနာအမျိုးအစားနှစ်မျိုးကို ဖြေရှင်းပေးသည်။

- application သို့မဟုတ် test များသည် network နှင့် protocol overhead မထည့်သွင်းဘဲ process တစ်ခုတည်းအတွင်း တကယ့် multi-tenant SQL engine ကို run လိုအပ်သည်။
- daemon process `anydbd` သည် ပြန်လည်အသုံးပြုနိုင်သော runtime foundation တစ်ခု လိုအပ်သည်။ core ရွေးချယ်ခြင်း၊ binding၊ cross-core invalidation broadcast၊ billing aggregation နှင့် graceful shutdown တို့အားလုံးကို ဤနေရာတွင် စုစည်းထားသည်။

## လျင်မြန်စွာ စတင်အသုံးပြုခြင်း

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Infra core 1 ခု ထပ်ထည့်ပါက core စုစုပေါင်း 3 ခု ဖြစ်သည်
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` တွင် လက်ရှိ thread အတွက် instance slot တစ်ခုသာ ရှိသည်။ ထပ်ခါတလဲလဲ ဖန်တီးပါက `Error::DuplicateInstance` ကို ပြန်ပို့မည်ဖြစ်ပြီး ပထမ instance ကို destructor အပြီးတွင် ပြန်လည်ဖန်တီးနိုင်သည်။

## အဓိက type များ

- `AnyDbInstance`：Infra core နှင့် `worker_core_cnt` ခုသော worker core များကို ပိုင်ဆိုင်သည်။ core ရွေးချယ်ခြင်း၊ စနစ်တကျ CDC invalidation broadcast၊ billing နှင့် control queue တို့ကို တာဝန်ယူသည်။
- `SessionHandle`：`!Send` embedded SQL handle ဖြစ်ပြီး လက်ရှိ reactor နှင့် binding လုပ်ထားသည်။ statement များကို `anydb_parser -> anydb_plan -> anydb_exec` ဖြင့် execute လုပ်ပြီး virtual table များကို `anydb_sysview` က synthesize လုပ်သည်။ `EXPLAIN` ကို `anydb_gen` က render လုပ်သည်။ multi-table JOIN၊ `WHERE`၊ aggregation၊ window function၊ `ORDER BY`၊ `MERGE`၊ `COPY ... TO`၊ `UPDATE`၊ `DELETE`၊ `ON CONFLICT`၊ explicit transaction နှင့် extension protocol parameter များကို ထောက်ပံ့သည်။
- `PgTenantAuth`：`TenantPlane` အပေါ် အခြေခံထားသော login parsing နှင့် connection admission ဖြစ်သည်။ TLS SNI၊ `tenant` parameter၊ `user@tenant` နှင့် default tenant အစဉ်အလိုက် routing လုပ်ပြီး `SYS_CONN_LEASE` မှတစ်ဆင့် tenant/database/role အဆင့်သုံးဆင့်တွင် connection count upper limit ကို အကောင်အထည်ဖော်သည်။
- `EmbedSqlSession`：`SqlSessionSpi` ကို အကောင်အထည်ဖော်ပြီး `pg/server` က PG Wire connection ပေါ်တွင် တိုက်ရိုက် drive လုပ်နိုင်စေသည်။
- `EmbedReplBackend`：`pg/repl` ၏ `ReplBackend` ကို အကောင်အထည်ဖော်သည်။ slot နှင့် snapshot watermark များကို optimistic Percolator transaction မှတစ်ဆင့် atomic compare-and-put ဖြင့် စီမံပြီး change stream သည် keyspace တစ်ခုတည်းမှ CDC မှ ရရှိသည်။
- `UsageFlushMsg`：`Copy` billing slice ဖြစ်ပြီး `hio::chan` မှတစ်ဆင့် worker core မှ Infra core သို့ ပို့သည်။

## Feature gating

`pg` feature သည် full SQL execution chain၊ Tier-2၊ full-text search နှင့် partitioning capability တို့ကို enable လုပ်ပြီး `sql/*`၊ `anydb_fts`၊ `anydb_partition` စသည့် dependency များကို ဆွဲသွင်းသည်။ `mariadb`၊ `oracle` နှင့် `valkey` တို့သည် လက်ရှိတွင် သက်ဆိုင်ရာ `EngineModuleSpi` descriptor များကိုသာ register လုပ်ပြီး SQL stack ကို မထည့်သွင်းပေ။

PostgreSQL မဟုတ်သော engine သာလိုအပ်ပါက `--no-default-features --features valkey` (သို့မဟုတ် `mariadb`၊ `oracle`) ကို အသုံးပြုနိုင်သည်။ embedding layer သည် configuration၊ module descriptor၊ runtime metric နှင့် billing slice များကိုသာ expose လုပ်ပြီး `AnyDbInstance`၊ `EmbedSqlSession` စသည့် SQL type များကို compile ထဲသို့ ထည့်သွင်းမည်မဟုတ်ပေ။

## Configuration

`AnyDbConfig` သည် keyspace၊ core ရွေးချယ်မှု၊ work_mem၊ TiKV 9 tuning၊ gRPC compression၊ AutoID cache၊ TLS၊ billing flush နှင့် cold-layer placeholder တို့ကို ဖုံးကွယ်ထားသည်။ `pd_endpoint_li` သည် empty ဖြစ်ပါက process အတွင်း deterministic mock cluster ကို အသုံးပြုမည်။ empty မဟုတ်ပါက PD နှင့် connect ပြီး keyspace ကို parse သို့မဟုတ် create လုပ်ကာ store များကို discover ပြီး တကယ့် TiKV client ကို တည်ဆောက်မည်။

`tls_mode_explicit` သည် mode ကို operator က explicit ဖြင့် သတ်မှတ်ခဲ့ခြင်း ရှိ/မရှိကို မှတ်တမ်းတင်သည်။ certificate များ ပြည့်စုံနေသည့်အခါ inference လုပ်ထားသော mode သာ `allow` သို့ မြှင့်တင်နိုင်ပြီး explicit `disabled` ကိုမူ မပြောင်းလဲဘဲ ထားရှိမည်။ `auto_create_keyspace` သည် keyspace မရှိသည့်အခါ create လုပ်မလုပ်ကို ထိန်းချုပ်သည်။

အဓိက ကန့်သတ်ချက်များ။

- `default_tenant_timeout` သည် `CREATE TENANT` ၏ creation period template သာဖြစ်ပြီး default `0` သည် limit မရှိဟု ဆိုလိုသည်။ runtime တွင် global hard timeout upper limit တစ်စုံတစ်ရာ မရှိပေ။
- session timeout သည် tenant၊ database၊ role နှင့် session အဆင့်လေးဆင့်တို့မှ non-zero value အနည်းဆုံးကို ရွေးချယ်သည်။ `SET ... = 0` သို့မဟုတ် အလွန်ကြီးမားသော value ကို သတ်မှတ်ခြင်းဖြင့်လည်း အထက်အဆင့်ရှိ non-zero upper limit ကို ဖောက်ထွင်းနိုင်မည်မဟုတ်ပေ။
- `autoid` ၏ default တန်ဖိုးများမှာ `max_entry = 65536`၊ `ttl_ms = 60000`၊ `min_step = 8`၊ `max_step = 32768` နှင့် `max_step_i32 = 4096` ဖြစ်သည်။
- `cold_store` ၏ default တန်ဖိုးမှာ `None` ဖြစ်သည်။

## Statement လုပ်ဆောင်မှု semantics

- `SimpleQuery` တစ်ခုတွင် statement အများအပြား ပါဝင်နိုင်သည်။ `execute_simple` သည် parser က ပေးထားသော statement boundary များအလိုက် တစ်ခုပြီးတစ်ခု execute လုပ်ပြီး statement တစ်ခုစီ၏ output ကို ပြန်ပို့သည်။ ပထမ statement မှာ failure ဖြစ်ပါက execution ကို ရပ်တန့်မည်။ Explicit transaction အတွင်း failure ဖြစ်ပါက လက်ရှိ transaction ကို rollback လုပ်ပြီး `Failed` state သို့ ဝင်သွားမည်။ `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` တို့သည် လက်ရှိ transaction အတွင်း savepoint depth ကို ထိန်းသိမ်းပြီး transaction အပြင်တွင် အသုံးပြုပါက `25P01` ကို ပြန်ပို့မည်။ `BEGIN ISOLATION LEVEL ...` သည် တောင်းဆိုထားသော isolation level အတိုင်း transaction ကို စတင်ပေးပြီး serializable transaction ၏ write skew ကို commit အချိန်တွင် predicate validation ဖြင့် ပယ်ချကာ `40001` ကို ပြန်ပို့မည်။
- pending Portal သည် ပထမဆုံး `Execute` အချိန်တွင် row အားလုံးကို materialize ပြီး cache လုပ်သည်။ နောက်ပိုင်း `Execute` များတွင် offset အရ slice သာ လုပ်ဆောင်ပြီး DML ကို ပြန်လည် execute မလုပ်ပေ။ timeout ကို binding မလုပ်မီ စစ်ဆေးသည်။
- data-modifying CTE သည် ဦးစွာ `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` ကို execute လုပ်ပြီး ပြန်ပို့သော row များကို `VALUES` relation အဖြစ် materialize ပြီးမှ main statement ကို execute လုပ်သည်။ `RETURNING` မရှိသော modifying CTE ကို ထောက်ပံ့မည်မဟုတ်ပေ။ implicit transaction အောက်တွင် statement တစ်ခုလုံးကို တစ်ခုတည်းသော transaction အတွင်း commit လုပ်သည်။
- SQL cursor များကို `DECLARE ... CURSOR FOR` ဖြင့် transaction အတွင်း materialize လုပ်ထားပြီး `FETCH`/`MOVE` သည် `NEXT`၊ `PRIOR`၊ `FIRST`၊ `LAST`၊ `ALL`၊ `FORWARD` နှင့် `BACKWARD` တို့ကို ထောက်ပံ့သည်။ `CLOSE` သည် cursor တစ်ခု သို့မဟုတ် အားလုံးကို ပိတ်သည်။ commit သို့မဟုတ် rollback လုပ်သည့်အခါ မပိုင်ဆိုင်ထားသော cursor များကို ပိတ်ပြီး၊ `WITH HOLD` က `0A000` ကို ပြန်ပေးသည်။
- `now()`၊ `current_timestamp` စသည်ဖြင့် statement-level time သည် statement တစ်ခုတည်းအတွင်းရှိ row အားလုံးနှင့် expression များအကြား တစ်သမတ်တည်း ကိုယ့်ပုံဖြစ်နေသည်။
- `RETURNING` မပါသော DML များသည်လည်း လက်တွေ့ ထိခိုက်မှု row အရေအတွက်အလိုက် `INSERT 0 N`၊ `UPDATE N`၊ `DELETE N` ကို ထုတ်ပေးနေဆဲဖြစ်သည်။
- `ON CONFLICT DO UPDATE` သည် conflict row မှစတင်၍ `SET` column များကိုသာ overwrite လုပ်ပြီး `EXCLUDED` နှင့် target table column များကို expression တွင် တစ်ပြိုင်နက် ပါဝင်စေနိုင်သည်။ `anydb.on_conflict_defer_autoid` ကို enable လုပ်ထားသည့်အခါ primary key နှင့် unique index conflict များကို ဦးစွာ probe လုပ်ပြီးမှ AutoID ကို assign လုပ်သည်။ ရေးသွင်းမှု မအောင်မြင်ပါက နောက်ဆုံး assign လုပ်ခဲ့သောတန်ဖိုးကို ပြန်လည်ရုပ်သိမ်းမည်။ command တစ်ခုတည်းအတွင်း conflict target တစ်ခုတည်းနှင့် ဒုတိယအကြိမ် ကိုက်တွေ့ပါက `21000` ကို ပြန်ပေးပြီး `DO UPDATE`၊ `DO SELECT` နှင့် `MERGE` တစ်ခုချင်းစီသည် PostgreSQL မူရင်း hint ကို ပါပေးသည်။

## Tier-2 capacity များ

`SessionHandle` သည် planner မတိုင်မီတွင် extension statement အုပ်စုတစ်ခုကို ကိုင်တွယ်သည်။

- `DO $$ ... $$`၊ `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`၊ `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`၊ `CALL` နှင့် parameter မပါသော `SELECT func()` တို့ကို `anydb_plpgsql` ဖြင့် compile လုပ်၍ execute လုပ်သည်။ လက်ရှိ host သည် control flow၊ assignment၊ `RAISE` နှင့် expression များကိုသာ execute လုပ်ပြီး function body အတွင်း embed လုပ်ထားသော SQL က `0A000` ကို ပြန်ပေးမည်။
- `CREATE TRIGGER` / `DROP TRIGGER` သည် `anydb_trigger` descriptor ကို မှတ်တမ်းတင်ပြီး `INSERT`/`UPDATE`/`DELETE` ၏ ရှေ့နှင့်နောက်တွင် event အလိုက် statement-level `BEFORE`/`AFTER` trigger များကို တစ်ကြိမ်စီ fire လုပ်သည်။ simple query နှင့် extended query protocol တို့သည် trigger path တစ်ခုတည်းကို အသုံးပြုသော်လည်း row-level နှင့် transition table trigger များအတွက် executor row pipeline ကို ဆက်လက်လိုအပ်နေဆဲဖြစ်သည်။
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` သည် `anydb_partition` directory ကို ဖန်တီးပြီး `partition_for(table, key)` က ကိုက်ညီသော physical partition ကို ပြန်ပေးသည်။
- `to_tsvector(...) @@ to_tsquery(...)` ကို `anydb_fts` ဖြင့် တိုက်ရိုက် evaluate လုပ်ပြီး parameter များကို top-level comma အလိုက် ခွဲခြားသည်။ string အတွင်းရှိ comma များကိုမူ ခွဲမထားပေ။ `LISTEN`/`UNLISTEN`/`NOTIFY` များကို engine အတွင်းရှိ session listener table ဖြင့် distribute လုပ်ပြီး `take_notification_li()` ကဖြင့် ယူဆောင်၍ ပို့ဆောင်သည်။ `NOTIFY` သည် transaction commit လုပ်သည့်အခါသာ ပို့ဆောင်ပြီး rollback သို့မဟုတ် statement မအောင်မြင်ပါက pending item များကို ဖျက်ပစ်သည်။ `rls_visible(table, cmd, ...)` သည် `RlsPolicy`/`RlsPlan` ကို အသုံးပြု၍ row visibility ကို ဆုံးဖြတ်သည်။

## Topology နှင့် shutdown

`new()` သည် `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` ကို အသုံးပြု၍ core ကို ရွေးချယ်သည်။ `pin_cpu_li` သည် မထွက်ရှိပါက `Placement::PinList` ကို အသုံးပြုသည်။ ကန့်သတ်ထားသော container မှ CPU binding ကို ငြင်းပယ်ပါက ရွေးချယ်ထားသော core ကို ထိန်းသိမ်းထားပြီး တစ်ကြိမ်တည်း explicit warning ကို မှတ်တမ်းတင်သည်။

`run_topology()` သည် `hio::run_each` ကို အသုံးပြု၍ လက်တွေ့ binding thread `N + 1` ခုကို စတင်သည်။ thread တစ်ခုစီအတွင်း `pin_verify` ကို ခေါ်ဆိုပြီး Infra core က လုပ်ငန်း core တစ်ခုစီ၏ `CoreState` ကို စုဆောင်းကာ `ChangeWatcher` မှ ခွဲထုတ်ထားသော receive endpoint များကို သက်ဆိုင်ရာ လုပ်ငန်း core များထံ ပေးအပ်သည်။ billing slice များကို compact လုပ်ကာ လက်တွေ့ cluster တွင် GC safe point ကို ရှေ့ဆက်သည်။ လုပ်ငန်း core တစ်ခုစီသည် engine တစ်ခုစီ ဖန်တီးပြီး caller က ပေးထားသော work loop ကို run လုပ်သည်။

Infra core သည် ordered catalog CDC pipeline၊ GC coordination နှင့် billing compaction တို့ကို သီးသန့် တာဝန်ယူသည်။ လုပ်ငန်း core များအကြား writable business state များကို မမျှဝေပေ။ `CdcPipeline` သည် commit ပြီးသော ပြောင်းလဲမှုများကို compact `InvalidationKey` များအဖြစ် project လုပ်ပြီး `ChangeWatcher` သည် commit အစဉ်အလိုက် လုပ်ငန်း core တစ်ခုစီ၏ catalog၊ tenant၊ AutoID နှင့် partition invalidation handler များထံ ပို့ဆောင်သည်။ လုပ်ငန်း core ၏ ring queue ပြည့်ပါက full invalidation တစ်ကြိမ်အဖြစ် ပေါင်းစည်းပြီး ပြန်လည်ဖြေလျှော့ပြီးနောက် ထပ်မံပို့ဆောင်ကာ silent packet loss မဖြစ်စေရ။ embedded single-threaded assembly နှင့် `run_topology` တို့သည် `ChangeWatcher` endpoint အစုတစ်ခုတည်းကို အသုံးပြုသည်။

Singleton slot သည် process-level atomic flag တစ်ခုဖြစ်သည်။ process တစ်ခုတည်းအတွင်း ဒုတိယ instance ပေါ်လာပါက `Error::DuplicateInstance` ကို ပြန်ပေးပြီး ပထမ instance ကို destruct လုပ်ပြီးနောက် ယင်း flag ကို release လုပ်သည်။ `shutdown()` သည် work လက်ခံမှုကို ရပ်တန့်ပြီး ယင်း flag ကို release လုပ်သဖြင့် residual handle မဖြစ်ပေါ်စေ။
