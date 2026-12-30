# anydb_fts

anydb ၏ ဒုတိယအဆင့်စွမ်းရည် သုံးရပ်။ အပြည့်အစုံရှာဖွေခြင်း၊ အတန်းအဆင့်လုံခြုံရေးနှင့် ကလပ်ကာဖြစ်ရပ်အသိပေးခြင်း။

ယေဘုယျစနစ်ခွဲ သုံးခုသည် တစ်ခုနှင့်တစ်ခု လွတ်လပ်ပြီး အားလုံးကို core တစ်ခုတည်း ပိုင်ဆိုင်မှု ဒီဇိုင်းဖြင့် တည်ဆောက်ထားသည်။ session၊ plan cache နှင့် storage handle တို့ကို thread များကြား မမျှဝေဘဲ core များကြားတွင် `hio_mesh` မှတစ်ဆင့်သာ message များ ပို့ဆောင်သည်။

## အပြည့်အစုံရှာဖွေခြင်း

`TsVector` တွင် စကားလုံးအစဉ်အလိုက် စီထားသော token၊ နေရာနှင့် အလေးချိန်များကို သိမ်းဆည်းထားသည်။ `TsQuery` က `&`၊ `|`၊ `!` နှင့် `<->` နေရာ phrase များကို ပံ့ပိုးသည်။

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

အင်္ဂလိပ်ချိန်ညှိမှုတွင် stopword များကို ဖယ်ရှားသော်လည်း နေရာရေတွက်ခြင်းကိုမူ ဆက်လက်လုပ်ဆောင်သဖြင့် stopword များကို ဖြတ်သန်းသော phrase များအကြား အကွာအဝေးသည် PostgreSQL နှင့် ကိုက်ညီသည်။ စ

ပိုင်းခြားချက်ချောက် (inverted index) က posting list တစ်ခုလုံးကို key တစ်ခုထဲ ထည့်ခြင်းမရှိပါ။ ဇယားစာမျက်နှာအားလုံးသည် `t{phys}_i{idx}{scope}` prefix ကို အတူတူသုံးကြပြီး၊ `ShardedGin::with_prefix` က SQL မဟုတ်သော engine များအတွက် `v{org}{db}V{ver}` logic prefix အဖြစ် ပြောင်းသုံးခွင့်ပေးပါသည်။

- `\x00 || တိုကွ (token) || \x01 || u48 shard`: compressed shard ဖြစ်ပြီး၊ value သည် `roaring::RoaringBitmap` ဖြစ်ကာ၊ shard တစ်ခုလျှင် document offset အများဆုံး `2^16` ခု။
- `\x02 || doc_id`: document မှ handle သို့သွားသော compact row။ `\x03 || မျိုးအစား || handle`: handle မှ document number သို့သွားသော row။
- `\x04 || တိုကွ (token) || \x01 || doc_id`: online write လုပ်သည့်အခါ `+1` / `-1` increment။
- `\x06 || doc_id`: စံတိ `tsvector` ဖြစ်ပြီး၊ phrase သို့မဟုတ် sort accuracy check လုပ်သည့်အခါသာ ဖတ်ခြင်း။
- `\x07 || doc_id`: BM25 statistics row ဖြစ်ပြီး၊ document length နှင့် token တစ်ခုစီ၏ word frequency ကို encode ထားသည်။ sort လုပ်သည့်အခါ full vector ကို ပြန်ဖတ်စရိမလိုပါ။

Document number များကို `anydb_autoid` ရှိ `GinDoc` sequence မှ assign ပေးထားပြီး၊ restart၊ delete နှင့် compaction တို့တွင်နောက်ပြန်ဆုတ်မည်မဟုတ်ပါ။

Boolean evaluation သည် query ကို suffix program အဖြစ် ဦးစွာ compile ပြီးနောက် iteration ဖြင့် execute လုပ်ကာ node တစ်ခုစီအတွက် boxed future များ မဖန်တီးပါ။ `Not` က stream-based complement scan ဖြင့် document rows များကို scan လုပ်သဖြင့် document အားလုံးကို ဦးစွာ materialize လုပ်စရာမလိုတော့ပါ။ `And` ၏ negative terms များကို ရှေ့ terms များ၏ result ထဲမှ တိုက်ရိုက်လျှော့ချပါသည်။ Phrase negation နှင့် weighted negation တို့တွင် position သို့မဟုတ် weight အတိကျအရ စစ်ဆေးရသေးသဖြင့် candidate အစုံကို ဆက်လက်ထားရှိပြီး table lookup ဖြင့် စစ်ဆေးကာ narrow လုပ်ပါသည်။ Table lookup စစ်ဆေးမှုက `SCAN_PAGE` အရ page-by-page ဖြင့် vector များနှင့် handle များကို ဖတ်သဖြင့် wide query များတွင် vector အားလုံး တစ်ပြိုင်နက် resident ဖြစ်နေခြင်းမရှိပါ။

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

Production environment တွင် `TiKvGinStore` ကို အသုံးပြု၍ `GinStore` ကို လက်ရှိ `SqlTxn` နှင့် bind လုပ်ထားသည်။ Read/write method တစ်ခုစီသည် caller ရှိ `TimeoutBudget` ကို ဦးစွာ စစ်ဆေးကာ apply လုပ်ပြီး budget ကုန်ဆုံးနေပါက batch request များ ပို့မပေးမီ `Error::Timeout` ကို ပြန်ပေးသည်။ `GinStore` ၏ ကျန် implementation များကို embed လုပ်ခြင်းနှင့် testing အတွက် အသုံးပြုနိုင်သည်။

## Row-level security

`RlsPolicy` သည် `pg_policy` row တစ်ခုနှင့် ကိုက်ညီသည်။ `RlsPlanner::compile` က `RlsRequest` တစ်ခုကို `using`၊ `check`၊ security barrier နှင့် plan cache key အဖြစ် compile လုပ်သည်။

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

Rule combination က PostgreSQL နှင့် ကိုက်ညီသည်။ `PERMISSIVE` policy များကို ဦးစွာ `OR` လုပ်ပြီး `RESTRICTIVE` policy များကို နောက် `AND` လုပ်ကာ policy အုပ်စုနှစ်ခုကြား `AND` လုပ်သည်။ applicable ဖြစ်သော permissive policy တစ်ခုမျှ မရှိပါက default အားဖြင့် ပယ်ချသည်။ Policy ရှိ `role_li` ဟာ empty ဖြစ်ပါက `PUBLIC` ဖြစ်ကြောင်း ဖော်ပြသည်။

`WITH CHECK` က `INSERT`၊ `UPDATE`၊ `INSERT ... ON CONFLICT DO UPDATE`၊ `MERGE` နှင့် `COPY FROM` တို့ကို ဖုံးကွယ်သည်။ Update statement တွင် `WITH CHECK` မရေးထားပါက `USING` သို့ ပြန်ဆုတ်သည်။ စစ်ဆေးမှု မအောင်မြင်ပါက `Error::RlsViolation` ကို ပြန်ပေးပြီး SQLSTATE သည် `42501` ဖြစ်သည်။ Error report တွင် `USING` တွင်သာ ပါဝင်ခဲ့သည့် policy သို့မဟုတ် `SELECT` အတွက်သာ အသုံးပြုခဲ့သည့် policy မဟုတ်ဘဲ `WITH CHECK` expression ကို တကယ်အကျုံးဝင်စေခဲ့သော ပထမဆုံး policy ကို ဖော်ပြသည်။

`LEAKPROOF` barrier က policy predicate ကို အပိုင်းနှစ်ပိုင်း ခွဲထားသည်။

- `barrier.pushdown` တွင် leakproof expression များသာ ပါဝင်သဖြင့် storage သို့မဟုတ် index ထဲသို့ ဘေးကင်းစွာ pushdown လုပ်နိုင်သည်။
- `barrier.local` တွင် ကျန် expression များ ပါဝင်ပြီး barrier ၏ အပေါ်ဘက်တွင်သာ evaluate လုပ်ရမည်။

User ပေးထားသော non-leakproof condition များကို policy predicate များထက် အရင် execute လုပ်ခြင်းမရှိပါ။ `1 / (secret - 10)` က policy က ဖုံးကွယ်ထားသော row များကို မမြင်နိုင်ပါ။ `AND` ကို item တစ်ခုစီ ခွဲထားပြီး `OR` တစ်ခုတွင် non-leakproof branch တစ်ခုမျှ ရှိပါက `OR` တစ်ခုလုံးကို local တွင်သာ ထားရှိသည်။


Plan cache key `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` တွင် view security context ကို parse ပြီးနောက် ရရှိသော valid role နှင့် predicate ထဲသို့ ပျုံ့ချပြီးထားသည့် Pattern A scope တို့ ပါဝင်သည်။ `SECURITY DEFINER` view သည် owner role နှင့် policy ကို ကိုက်ညီစေပြီး `SecurityMode::definer` မှတစ်ဆင့် owner ရှိ `bypass_rls`/`is_owner` flag များကို ထင်ထင်ရှားရှား သယ်ဆောင်သည်။ ထို့ကြောင့် `BYPASSRLS` သို့မဟုတ် table owner အသိအမှတ်ပြုမှုရှိသော caller များပင် ယင်း function ၏ permission များကို မြှင့်တင်နိုင်ခြင်းမရှိပါ။ `SECURITY INVOKER` ကမူ caller ၏ own flag များကို အသုံးပြုသည်။

`INSERT ... ON CONFLICT DO UPDATE` နှင့် `MERGE` တို့တွင် statement တစ်ခုအတွင်း branch အများအပြား သွားနိုင်သည်။ `RlsPlan::branch_check_li` နှင့် `branch_using_li` တို့သည် action တစ်ခုစီအတွက် predicate ကို သီးခြားထိန်းသိမ်းထားသည်။ `enforce_branch` နှင့် `visible_branch` တို့သည် တကယ် execute လုပ်သော branch ကိုသာ စစ်ဆေးပြီး `enforce` ကမူ branch အားလုံးအတွက် conservative `AND` ကို ထိန်းသိမ်းထားသည်။

`FilterPlan::barrier` သည် policy predicate နှင့် user condition များ ပေါင်းစပ်ပြီးနောက် barrier လိုအပ်သေးမဟုတ်ကို ဖော်ပြသည်။ Policy အားလုံး leakproof ဖြစ်သော်လည်း user condition သာ leakproof မဟုတ်ပါက ဤ flag သည် true ဖြစ်နေဆဲပင်။

## Cluster notification

`NotifyBuffer` သည် transaction အတွင်း `NOTIFY` များကို ယာယီသိမ်းဆည်းထားသည်။

- Payload အများဆုံး 8000 bytes နှင့် channel name အများဆုံး 63 bytes ဖြစ်သည်။
- Transaction တစ်ခုအတွင်း `(channel, payload)` ကို deduplicate လုပ်သည်။
- `SAVEPOINT` သည် depth ကို မှတ်တမ်းတင်ပြီး `RELEASE` က inner layer notification များကို parent layer နှင့် ပေါင်းစပ်သည်။ `ROLLBACK TO` ကမူ inner layer များကိုသာ ပယ်ဖျက်သည်။
- ခေါ်သုံးသူက `COMMIT` ကို လုပ်ဆောင်သည့်အခါမှသာ `commit_buffer` သည် တစ်ပြေးညီ transaction ရှိ `MutationOverlay` ထဲသို့ liveness notification ကို ရေးသွင်းမည်။

`SYS_NOTIFY_LOG` ၏ key မှာ—:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

စကင်န်နှင့် GC အားလုံးသည် `(org_id, database_id)` prefix မှ စတင်ပြီး organization ကြားတွင် မမြင်နိုင်ပါ။ time bucket များကို TSO physical millisecond အရ 60 စက္ကန့်တိုင်း ခွဲခြားပြီး GC သည် bucket တစ်ခုလ

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` သည် ဖွဲ့စည်းချိန်တွင် စတင်အချိန် `now_tso` ကို လက်ခံပြီး ထို timestamp မှစတင် subscribe လုပ်ကာ ပိုရှေးဟောင်းသော သမိုင်းကို replay မပြုလုပ်ပါ။ `poll` သည် မြင်ကွင်း (watermark) မှတစ်ဆင့် မကြာခဏ ပြန်စစ်ဆေးကာ ပြည်ပကိတ်ချက် key ဖြင့် ထပ်တူမှုကို ဖယ်ရှားသည်။ Key များကို `start_ts` အလိုက် စီရန် သော်လည်း transaction များသည် commit အလိုက် ကိုယ်တိုင် တွေ့ရခြင်းဖြစ်သဖြင့် key အလိုက်ကို မြင်ကွင်းအဖြစ် သုံးပါက နောက်မှ commit ပြီးသော အပေါက် transaction များကို အမြဲ ကျော်လွန်သွားနိုင်သည်။ ထပ်တူမှုဖယ်ရှားမှု set သည် ထို မှန်ကန်မှုအတွက် ကျန်ရသော အဆင့်ဖြစ်ပြီး၊ `advance_since_ts` သည် မြင်ကွင်းကို GC-မစ်ဖမ္မိတ် commit boundary အထိ တိုးအောင် ပြောင်းရွှေ့ကာ ထို boundary အောက်ရှိ key များအားလုံးကို ရှင်းလင်းပေးသည်။ ရာရီ subscription တွင် set အရွယ်အစား ကန့်သတ်ထားနိုင်ပါသည်။

`poll` သည် `'A'` frame ကို target session queue ထဲသို့ ထည့်ကာ၊ `WakeMatrix` ၏ `CoreWakeGate` မှတစ်ဆင့် သက်ဆိုင်ရာ Worker Core ကို ဝန်ဆောင်မှု (wake) ပေးသည်။ အလုပ်လုပ်နေသော core သည် system call မဖြစ်စေဘဲ၊ နှောင့် (sleep) ခဲ့သည့် မြင်ကွင်းမှသာ တကယ် ဝန်ဆောင်မှု ပေးသည်။ `drain_core_frame_li` သည် core တစ်ခု၏ ပို့ရန် frame များအားလုံးကို Infra Core သို့ ဝန်ဆောင်မှု ပေးပြီး၊ သူ့က mesh ကြီးဖြင့် ပို့သည်။ နောက်ဆုံး `SessionNotifyQueue` သည် Worker Core ကိုယ်တိုင် ကိုင်ဆောင်ထားပြီး၊ `ready_for_query` ကို ခေါ်ဆိုကာ လွှတ်ပေးသည်။

Session တစ်ခုစီ၏ frame များသည် `ReadyForQuery('I')` မြင်ကွင်းတွင်သာ ပို့သည်။ `T` သို့မဟုတ် `E` မြင်ကွင်းတွင် ဆက်လက် သိမ်းဆည်းထားသဖြင့်၊ notification များသည် မျိုးကွဲ `DataRow` အလယ်တွင် ဝင်ရောက်ခြင်း မဖြစ်စေပါ။

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## အသုံးပြုမှု ကန့်သတ်ချက်များ

- index တစ်ခု၊ channel subscription set တစ်ခုကို core တစ်ခုက ကိုင်ဆောင်သည်။ Writer များသည် မဏ္ဍပ် မမျှဝေဘဲ၊ core များကြားတွင် `hio_mesh` ဖြင့် ပို့ဆောင်သည်။
- Document position သည် `u16` ကို အသုံးပြုပြီး၊ document တစ်ခုလျှင် token position 16383 ကို ကိုယ်စားပြုနိုင်သည်။
- Tokenization သည် ASCII case လုံးဝ ကိုယ်စားပြုရန်သာ ဖြစ်ပြီး၊ tokenizer သည် stemming မပြုလုပ်ပါ။ `english` setting သည် stop words များကိုသာ filter လုပ်သည်။
- Position phrase ၏ operand များသည် token သို့မဟုတ် phrase chain ဖြစ်ရမည်။ Boolean sub-expression များသည် `<->` တွင် ပါဝင်ပါက position range မပေးနိုင်ပါ။
- `NotifyHub` သည် Hub-level မြင်ကွင်းဖြင့် subscribe လုပ်ပြီး၊ key ဖြင့် ထပ်တူမှုဖယ်ရှားမှုဖြင့် နောက်မှ commit ပြီးသော transaction များ မဆုံးရှုံးစေသည်။ ပြည်ပကိတ်ချက် log ကိုယ်တိုင်သည် commit အလိုက် queue မဟုတ်ပါ။
- `drain_core_frame_li` သည် core များကြား ဝန်ဆောင်မှု အဆက်အတွဲဖြစ်သည်။ Frame များသည် Hub mapping မှ ထွက်ပြီး mesh ကြီးဖြင့် session ကိုယ်တိုင် ဖိုင်ရှင် Worker သို့ ရောက်သည်။
- GC သည် အချိန် bucket အစီအစဉ်အဖြစ် လုပ်ပြီး၊ လက်ရှိ bucket ကို အစောပွဲ ရှင်းလင်းမည် မဟုတ်ပါ။

## စမ်းသပ်မှုများ

`engine/fts/tests/` ဖြင့် သက်ဆိုင်ရာများ။

- Shard ကြားတွင် ကြိမ်ဝန်များ ညွှန်းကြား နှုန်းနှင့် compression merge။ Test သည် shard boundary မတိုင်မီမှ document နံပါတ် ချထားပြီး၊ auto-merge၊ manual increment ရှင်းလင်းမှု၊ merge ဖြင့် တိုင်းတာမှု မတူညီသော hit set များကို စစ်ဆေးသည်။
- Phrase `<->` နှင့် အကွာအဝေး `<N>`၊ tombstone နှင့် rebuild။
- RLS lenient/strict ချိတ်ဆက်မှုများ၊ default deny၊ `WITH CHECK` ၏ `42501`၊ ON CONFLICT/`MERGE` branch စစ်ဆေးမှု၊ `LEAKPROOF` barrier၊ mode A scope နှင့် plan cache key။
- Notification ထပ်တူမှုဖယ်ရှားမှု၊ `SAVEPOINT` rollback၊ commit/rollback ဝင်ရိုးစာတမ်း၊ organization နှင့် database ကွဲပြားမှု၊ စတင်သည့် သမိုင်းကို replay မပြုလုပ်ခြင်း၊ နောက်မှ commit ပြီးသော transaction၊ core များကြား frame ဝန်ဆောင်မှု၊ နှောင့်အနေအထားရှိ core ကို ဝန်ဆောင်မှု၊ `ReadyForQuery('I')` frame မြင်ကွင်း။
