# anydb

`anydb` သည် anydb ၏ embedded engine crate ဖြစ်သည်။ ၎င်းသည် process အတွင်း "Infra/CDC/GC core 1 ခု + SQL worker core N ခု" ကို တည်ဆောက်ပြီး directory၊ executor နှင့် TiKV client တို့ကို တိုက်ရိုက် invoke လုပ်ကာ PostgreSQL Wire ၏ encoding/decoding ကို ဖြတ်ကျော်သည်။

၎င်းသည် ပြဿနာအမျိုးအစားနှစ်မျိုးကို ဖြေရှင်းပေးသည်:

- application သို့မဟုတ် test များသည် network သို့မဟုတ် protocol overhead မရှိဘဲ process တစ်ခုတည်းအတွင်း တကယ့် multi-tenant SQL engine တစ်ခုကို run လိုအပ်သည်။
- `anydbd` daemon သည် reusable runtime base တစ်ခု လိုအပ်သည်။ core selection၊ binding၊ cross-core invalidation broadcast၊ billing aggregation နှင့် graceful shutdown တို့အားလုံးကို ဤနေရာတွင် စုစည်းထားသည်။

## Quick Start

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Infra core 1 ခု ထပ်မံဖြည့်စွက်ကာ core စုစုပေါင်း 3 ခု ဖစ်စေသည်
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` တွင် thread တစ်ခုစီအတွက် instance slot တစ်ခုသာ ရှိသည်။ ထပ်ခါတလဲလဲ create လုပ်ပါက `Error::DuplicateInstance` ကို ပြန်ပို့မည်။ ပထမဆုံး instance ကို release ပြီးနောက်သာ ပြန်လည် create လုပ်နိုင်သည်။

## Core အမျိုးအစားများ

- `AnyDbInstance` သည် Infra core တစ်ခုနှင့် `worker_core_cnt` ခုရှိသော worker core များကို ပိုင်ဆိုင်သည်။ core selection၊ ordered CDC invalidation broadcast၊ billing နှင့် control queue တို့ကို တာဝန်ယူသည်။
- `SessionHandle` သည် လက်ရှိ Reactor နှင့် binding လုပ်ထားသော `!Send` embedded SQL handle ဖြစ်သည်။ statement များကို `anydb_parser -> anydb_plan -> anydb_exec` မှတစ်ဆင့် execute လုပ်သည်။ virtual table များကို `anydb_sysview` ဖြင့် synthesize လုပ်ပြီး `EXPLAIN` ကို `anydb_gen` ဖြင့် render လုပ်သည်။ multi-table JOIN၊ `WHERE`၊ aggregation၊ window function၊ `ORDER BY`၊ `MERGE`၊ `COPY ... TO`၊ `UPDATE`၊ `DELETE`၊ `ON CONFLICT`၊ explicit transaction နှင့် extended protocol parameter များကို ပံ့ပိုးသည်။
- `PgOrgAuth` သည် `OrgPlane` အပေါ် အခြေခံထားသော login parsing နှင့် connection admission ဖြစ်သည်။ TLS SNI၊ `org` parameter၊ `user@org` နှင့် default tenant အစဉ်အလိုက် route လုပ်ပြီး `SYS_CONN_LEASE` မှတစ်ဆင့် tenant/database/role level တွင် connection limit များကို enforce လုပ်သည်။
- `EmbedSqlSession` သည် `SqlSessionSpi` ကို implement လုပ်ပြီး `pg/server` ကို PG Wire မှတစ်ဆင့် တိုက်ရိုက် connect လုပ်နိုင်စေသည်။
- `EmbedReplBackend` သည် `pg/repl` အတွင်းရှိ `ReplBackend` ကို implement လုပ်သည်။ slot နှင့် snapshot watermark များကို optimistic Percolator transaction မှတစ်ဆင့် atomic compare-and-set (CAS) ဖြင့် အကောင်အထည်ဖော်ပြီး၊ change stream သည် key space တစ်ခုတည်းမှ CDC မှ ဆင်းသက်လာသည်။
- `UsageFlushMsg` သည် worker core များက `hio::chan` မှတစ်ဆင့် Infra core သို့ ပို့သော `Copy` billing slice ဖြစ်သည်။

## Feature flags

`pg` feature သည် ပြည့်စုံသော SQL execution chain၊ Tier-2၊ full-text search နှင့် partition လုပ်ဆောင်ချက်များကို enable လုပ်နိုင်ပြီး `sql/*`၊ `anydb_fts` နှင့် `anydb_partition` ကဲ့သို့သော dependency များကို ထည့်သွင်းသည်။ `mariadb`၊ `oracle` နှင့် `valkey` တို့မှာမူ လက်ရှိတွင် ၎င်းတို့၏ `EngineModuleSpi` descriptor များကိုသာ register လုပ်ပြီး SQL stack ကို ထည့်သွင်းမည်မဟုတ်ပေ။

PostgreSQL မဟုတ်သော engine သာ လိုအပ်ပါက `--no-default-features --features valkey` (သို့မဟုတ် `mariadb`၊ `oracle`) ကို အသုံးပြုပါ။ ဤအခြေအနေတွင် embedded layer သည် configuration၊ module descriptor၊ runtime metric နှင့် billing slice များကိုသာ expose ပေးပြီး `AnyDbInstance` နှင့် `EmbedSqlSession` ကဲ့သို့သော SQL type များကို compile မလုပ်ပေ။

## ပိတ်ချာမှု

`AnyDbConfig` တွင် key space၊ core selection၊ worker memory၊ TiKV 9 tuning၊ gRPC compression၊ AutoID cache၊ TLS၊ billing flush နှင့် cold storage placeholder များ ပါဝင်သည်။ `pd_endpoint_li` သည် empty ဖြစ်ပါက process အတွင်း deterministic simulation cluster ကို အသုံးပြုမည်။ empty မဟုတ်ပါက PD နှင့် connect ပြီး key space ကို parse သို့မဟုတ် create လုပ်ကာ storage node များကို discover လုပ်ပြီး တကယ့် TiKV client ကို တည်ဆောက်မည်။

`tls_mode_explicit` သည် ဤ mode ကို operator က explicitly သတ်မှတ်ခဲ့သမည် မှတ်တမ်းတင်ရန် အသုံးပြုသည်။ certificate ရှိနေပါက inferred mode ကိုသာ `allow` သို့ မြှင့်တင်ပြီး explicitly သတ်မှတ်ထားသော `disabled` ကိုမူ မပြောင်းလဲဘဲ ထားရှိမည်။ `auto_create_keyspace` သည် key space မရှိသောအခါ အလိုအလျောက် create လုပ်မလုပ်ကို ထိန်းချုပ်သည်။

Key constraints:

- `default_org_timeout` သည် `CREATE ORG` ဖြင့် create လုပ်သောအခါ template အဖြစ်သာ အသုံးပြုသည်။ default `0` သည် unlimited ကို ဆိုလိုသည်။ runtime တွင် global timeout hard limit မရှိပေ။
- session timeout ကို organization၊ database၊ role နှင့် session level တစ်ခုစီရှိ non-zero value များအနက် အနည်းဆုံးတန်ဖိုးဖြင့် ဆုံးဖြတ်သည်။ `SET ... = 0` သို့မဟုတ် အလွန်ကြီးမားသော value သည် non-zero ဖြစ်သော upper-level limit ကို override မလုပ်နိုင်ပေ။
- `autoid` default values: `max_entry = 65536`၊ `ttl_ms = 60000`၊ `min_step = 8`၊ `max_step = 32768`၊ `max_step_i32 = 4096`။
- `cold_store` သည် default အားဖြင့် `None` ဖြစ်သည်။

## စာပိုင်း ထိသွင်းမှု သဘာဝ

- `SimpleQuery` တွင် statement အများအပြား ပါဝင်နိုင်သည်။ `execute_simple` သည် parser က ပေးထားသော boundary များအတိုင်း statement တစ်ခုစီကို execute လုပ်ပြီး statement တစ်ခုစီ၏ output ကို ပြန်ပို့ကာ ပထမဆုံး failure ဖြစ်ပေါ်သည့်နေရာတွင် ရပ်တန့်သည်။ explicit transaction အတွင်း failure ဖြစ်ပေါ်ပါက လက်ရှိ transaction ကို rollback လုပ်ပြီး `Failed` state သို့ ဝင်သွားမည်။ `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` တို့သည် လက်ရှိ transaction အတွင်း savepoint depth ကို maintain လုပ်သည်။ transaction အပြင်တွင် အသုံးပြုပါက `25P01` ကို ပြန်ပို့မည်။ `BEGIN ISOLATION LEVEL ...` သည် တောင်းဆိုထားသော isolation level ဖြင့် transaction ကို စတင်သည်။ serializable transaction အတွင်း write skew များကို commit လုပ်သောအခါ predicate validation ဖြင့် reject လုပ်ပြီး `40001` ကို ပြန်ပို့မည်။
- pending portal သည် ပထမဆုံး `Execute` အခါ row အားလုံးကို materialize ပြီး cache လုပ်သည်။ နောက်ပိုင်း `Execute` call များသည် offset အတိုင်း result ကိုသာ slice လုပ်ပြီး DML ကို ထပ်မံ replay မလုပ်ပေ။ timeout ကို binding မလုပ်မီ စစ်ဆေးသည်။
- data-modifying CTE သည် `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` ကို ဦးစွာ execute လုပ်ပြီး ပြန်ပို့သော row များကို `VALUES` relation အဖြစ် materialize လုပ်ကာ main statement ကို execute လုပ်သည်။ `RETURNING` မပါသော modifying CTE များကို ပံ့ပိုးမည်မဟုတ်ပေ။ implicit transaction အောက်တွင် statement တစ်ခုလုံးကို တစ်ခုတည်းသော transaction အတွင်း commit လုပ်သည်။
- SQL cursor ကို `DECLARE ... CURSOR FOR` ဖြင့် transaction အတွင်း materialize လုပ်သည်။ `FETCH`/`MOVE` သည် `NEXT`၊ `PRIOR`၊ `FIRST`၊ `LAST`၊ `ALL`၊ `FORWARD` နှင့် `BACKWARD` ကို ပံ့ပိုးသည်။ `CLOSE` သည် cursor တစ်ခု သို့မဟုတ် cursor အားလုံးကို ပိတ်သည်။ non-held cursor များကို commit သို့မဟုတ် rollback လုပ်သည့်အခါ ပိတ်သည်။ `WITH HOLD` သည် `0A000` ကို ပြန်ပေးသည်။
- statement timestamp များ (ဥပမာ `now()` နှင့် `current_timestamp`) သည် တ
- DML များသည် `RETURNING` မပါဝင်စေသော်လည်း လက်တွေ့ထိခိုက်သော မျဉ်းရေအရ `INSERT 0 N`၊ `UPDATE N` နှင့် `DELETE N` တို့ကို ဆက်လက်ထုတ်ပေးမည်။
- `ON CONFLICT DO UPDATE` သည် ပဋိပက္ခဖြစ်သော မျဉ်း၏ တန်ဖိုးများကိုသာ `SET` clause တွင်ပါသော ကော်လံများကို ဖုံးအုပ်သည်။ `EXCLUDED` နှင့် target table ၏ ကော်လံများသုံးမျိုးလုံးကို expression တွက်ချက်မှုတွင် အသုံးပြုနိုင်သည်။ `anydb.on_conflict_defer_autoid` ကို အသက်သွင်းထားပါက primary key နှင့် unique index ပဋိပက္ခကို ဦးစွာ စစ်ဆေးပြီးမှ AutoID ကို ခွဲဝေမည်။ ရေးသွင်းမှု မအောင်မြင်ပါက နောက်ဆုံး AutoID ခွဲဝေမှုကို ပြန်လည်ယူဆောင်မည်။ အမိန့်တစ်ခုအတွင်း တူညီသော ပဋိပက္ခ target ကို ဒုတိယအကြိမ် တွေ့ရှိပါက `21000` ကို ပြန်ပေးမည်။ `DO UPDATE`၊ `DO SELECT` နှင့် `MERGE` တို့သည် PostgreSQL မူလ error message များကို အသီးသီး သယ်ဆောင်သည်။

## ဒုတိယအဆင့် စွမ်းရည်များ

`SessionHandle` သည် planner မတိုင်မီ ချဲ့ထွင်ထားသော statement အစုတစ်ခုကို ကိုင်တွယ်သည်:

- `DO $$ ... $$`၊ `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`၊ `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`၊ `CALL` နှင့် ပါရာမီတာမပါသော `SELECT func()` တို့ကို `anydb_plpgsql` က compile လုပ်ပြီး execute လုပ်သည်။ လက်ရှိ host သည် control flow၊ assignment၊ `RAISE` နှင့် expression တို့ကိုသာ execute လုပ်သည်။ function body အတွင်း တပ်ဆင်ထားသော SQL က `0A000` ကို ပြန်ပေးမည်။
- `CREATE TRIGGER`/`DROP TRIGGER` သည် `anydb_trigger` အတွက် ဖော်ပြချက်များကို မှတ်ပုံတင်သည်။ `INSERT`/`UPDATE`/`DELETE` မတိုင်မီနှင့် နောက်ပိုင်းတွင် statement-level `BEFORE`/`AFTER` trigger များသည် event တစ်ခုစီတိုင်းတွင် တစ်ကြိမ်စီ လှုံ့ဆော်မည်။ Simple query protocol နှင့် extended query protocol တို့သည် trigger လမ်းကြောင်းတစ်ခုတည်းကို မျှဝေသည်။ Row-level trigger များနှင့် transition table trigger များသည် executor ၏ row pipeline ထောက်ပံ့မှုကို ဆက်လက်လိုအပ်နေဆဲဖြစ်သည်။
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` သည် `anydb_partition` directory တစ်ခုကို ဖန်တီးမည်။ `partition_for(table, key)` သည် ကိုက်ညီသော physical partition ကို ပြန်ပေးမည်။
- `to_tsvector(...) @@ to_tsquery(...)` ကို `anydb_fts` တစ်ဆင့်ဖြင့် တိုက်ရိုက် ချိတ်တွက်သည်။ ပါရာမီတာများကို အထက်အဆင့် ကော်မာဖြင့် ခွဲခြားပြီး၊ string အတွင်းရှိ ကော်မာများကို ခွဲခြားရာတွင် မသုံးပါ။ `LISTEN`/`UNLISTEN`/`NOTIFY` များကို engine ၏ session listener table မှတစ်ဆင့် ဖြန့်ဝေသည်။ `take_notification_li()` သည် notification များကို ရယူပြီး ပို့ဆောင်သည်။ `NOTIFY` သည် transaction commit ဖြစ်သည့်အခါသာ ပို့ဆောင်သည်။ rollback သို့မဟုတ် statement မအောင်မြင်ပါက pending item များကို ဖယ်ရှားသည်။ `rls_visible(table, cmd, ...)` သည် `RlsPolicy`/`RlsPlan` ကို အသုံးပြု၍ row visibility ကို ဆုံးဖြတ်သည်။

## Topology နှင့် Shutdown

`new()` သည် `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` ကို အသုံးပြု၍ core များကို ရွေးချယ်သည်။ `pin_cpu_li` ကွေမဖြစ်လျှင် `Placement::PinList` ကို အသုံးပြုသည်။ restricted container အတွင်း CPU binding ကို ငြင်းဆယ်ပါက ရွေးချယ်ထားသော core ကို ထိန်းသိမ်းပြီး ရှင်းလင်းသော warning log တစ်ခုကို မှတ်တမ်းတင်သည်။

`run_topology()` သည် `hio::run_each` ကို အသုံးပြု၍ `N + 1` bound thread များကို စတင်ထိန်းချုပ်သည်။ thread တစ်ခုစီသည် အတွင်းပိုင်းတွင် `pin_verify` ကို ခေါ်ဝေါ်သည်။ Infra core သည် worker core အားလုံးမှ `CoreState` ကို စုဆောင်းပြီး၊ `ChangeWatcher` တွေခွဲထုတ်ထားသော receiver endpoint များကို သက်ဆိုင်ရာ worker core များသို့ အပ်နှင်းကာ၊ billing slice များကို ပြီးစီးစေပြီး၊ အစစ်အမှန် cluster တွင် GC safe point များကို ရှေ့ဆက်အလွှားသည်။ Worker core တစ်ခုစီသည် မိမိ engine ကို တည်ဆောက်ပြီး caller က ပေးထားသော work loop ကို လည်ပတ်သည်။

Infra core သည် ordered directory CDC pipeline၊ GC coordination နှင့် billing settlement တို့ကို တစ်ခုတည်းတာဝန်ယူသည်။ Worker core များအကြား writable business state ကို မမျှဝေပါ။ `CdcPipeline` သည် commit ပြီးသော ပြောင်းလဲမှုများကို compact `InvalidationKey` entry များအဖြစ် ပုံဖော်ပေးသည်။ `ChangeWatcher` သည် entry များကို commit အစဉ်အလိုက် worker core တစ်ခုစီ၏ directory၊ organization၊ AutoID နှင့် partition invalidation handler များထံ ဖြန့်ဝေပေးသည်။ worker core တစ်ခု၏ ring queue ပြည့်သွားပါက update များကို full invalidation notification တစ်ခုအဖြစ် ပေါင်းစည်းပြီး ပြန်လည်ထူထောင်ပြီးနောက် delivery ပြုလုပ်မည်ဖြစ်ကာ silent loss မဖြစ်ပေါ်ပါ။ Embedded single-threaded assembly နှင့် `run_topology` တို့သည် တူညီသော `ChangeWatcher` endpoint ကို မျှဝေသုံးစွဲကြသည်။

Singleton slot သည် process-level atomic flag တစ်ခုဖြစ်သည်။ process တစ်ခုတည်းအတွင်း ဒုတိယ instance ကို ဖန်တီးပါက `Error::DuplicateInstance` ကို ပြန်လည်ပေးမည်။ ပထမ instance ကို release ပြုလုပ်ပြီးနောက် ယင်း flag သည်လည်း ပြန်လည်ဖျက်သိမ်းသွားမည်။ `shutdown()` သည် task လက်ခံခြင်းကို ရပ်တန့်ပြီး ယင်း flag ကို release ပြုလုပ်မည်ဖြစ်ကာ ကျန်ရစ်သော handle များ မဖြစ်ပေါ်ပါ။
