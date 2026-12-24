# anydb_usage

အဖွဲ့အစည်းအသီးသီး၏ CPU ကာလနှင့် storage ပြောင်းလဲမှုများကို TiKV သို့ batch write လုပ်သည်။ Frontend request များသည် local queue သို့ increment တစ်ခုတည်းသာ forward လုပ်သည်။ PostgreSQL နှင့် Valkey service များတွင် `UsageReceiver::into_metered` ကိုသုံးပြီး billing detail နှင့် commit progress တစ်ခုတည်းသာ write လုပ်သည်။ Login role, network traffic, read/write count စသည့် diagnostic metrics များကို admin-side memory view တွင်သာ ထားရှိသည်။

## အသုံးပြုသူအလိုက် CPU ချို့တွဲခြင်း

အဖွဲ့အစည်း, engine, database instance, UTC နာရီနှင့် database user ID အလိုက် actual thread CPU nanoseconds များကို accumulate လုပ်သည်။ Connection, role, node များက user ID တစ်ခုတည်းသုံးနေလျှင် consolidate လုပ်သည်။ User ID တူသော်လည်း အဖွဲ့အစည်း, engine သို့ database instance မတူလျှင် သီးခြားစီ independent ဖြစ်သည်။ User ID မပေးထားသော request များကို သီးသန့် record လုပ်သည်။ System request နှင့် dedicated admin database တွင် billing မလုပ်သည်။

`TiKvUsageStore::cpu_usage` သည် `UsagePeriod` အရ database တစ်ခု၏ complete hour range ကို (start included, end excluded) ဖတ်လေ့လာသည်။ Key range paging ဖြင့် single pass တွင် user အားလုံး၏ cumulative nanoseconds များကိုဖတ်ပြီး return value တွင် `None` သည် unattributed usage ကိုညွှန်ပြသည်။ Database-level total သည် detail အားလုံး၏ပေါင်းလဒ်ဖြစ်ပြီး database တစ်ခုအတွက်ထပ်ဆောင်း store သို့ bill မလုပ်သည်။ Unit conversion သည် output တွင်သာလုပ်ပြီး nanosecond 500 သုံးစီဖြစ်သော statements နှစ်ခု၏ပေါင်းလဒ်သည် microsecond 1 ဖြစ်သည်။

`cpu_usage`, `storage_usage` နှင့် `database_usage` သည် low-level reconciliation interface များဖြစ်ပြီး caller ချဉ်းကပ်ပေးသော range ကိုသုံးသည်။ Bill ထုတ်ပြန်ရာတွင် `confirmed_usage` ကိုသုံးပြီး persistent progress ကိုလည်း verify လုပ်သည်။

## Database အကွဲအပြား reconciliation

`TiKvUsageStore::database_usage` သည် TiKV snapshot တစ်ခုတည်းဖြင့် CPU နှင့် capacity နှစ်ခုလုံးကိုဖတ်လေ့လာသည်။ CPU သည် specified range တစ်ခုတည်းကိုသာဖတ်သည်။ Capacity သည် holder နှင့် hour အလိုက် paging ဖြင့် database ၏ change history ကိုဖတ်ပြီး period-start ကိုပြန်လည်ရရှိရန် period-start အလွန် net change ကိုသုံးသည်။ Cross-page တွင် current holder ၏ computation state နှင့် aggregated user readings တစ်ခုတည်းသာ retain လုပ်သည်။

ဥပမာအားဖြင့်၊ ယခင်လတွင် byte 24 ကို write လုပ်ပြီး၊ လအသစ်ပထမရက်တွင် operation မည်သည့်မှမရှိသော်လည်း တစ်နေ့လုံး byte·day 24 ၏ occupancy ရှိနေဆဲဖြစ်သည်။ Background read တွင်ယခုကာလကို supplement တွက်ချက်ပြီး idle database အတွက် hour-by-hour record မလိုအပ်။ Historical changes သည် period-start balance ပြန်လည်ရရှိရန်လည်းသုံးပြီး carryover record ပေါ်တင်မမီ ထိထိရောက်ရောက် preserve လုပ်ရသည်။

Return value သည် user ID အလိုက် `Share` ကိုခွဲခြားသည်။ CPU သည် executor သို့ပြန်ပြီး capacity သည် holder သို့ပြန်သည်။ Unattributed items ကိုသီးသန့် record လုပ်သည်။ Read usage သည် TiKV သို့ write မလုပ်ဘဲ၊ historical changes များလေချင်း recalculation အတွက် reads များလေဖြစ်သည်။

## Flush

- `UsageCollector::flush_in` သည် next commit သို့ကြာချိန်ကို return လုပ်သည်။ Registered writer များ idle ဖြစ်နေလျှင် next UTC top-of-hour တစ်ခုတည်းသာ wait လုပ်ပြီး organization တစ်ခုချင်းစီအတွက် timer သီးသန့် start မလုပ်။ Collector တစ်ခုတည်းရှိ organization အားလုံးသည် deadline တစ်ခုတည်းကို share လုပ်သည်။
- PostgreSQL ၏ detail နှင့် write progress သည် `<prefix>_pg` တွင်ရှိပြီး၊ Valkey ၏သည် `<prefix>_valkey` တွင်ရှိသည်။ Target key space အသီးသီး၏ changes များကို key order ဖြင့် sort လုပ်ပြီး chunk-wise commit လုပ်သည်။ Committed batch များ retry လုပ်သောအခါ completed chunks များကို skip လုပ်သည်။ Retry interval သည် configured period နှင့် 5 စက္ကန့်တွင်သေးငယ်သောတန်ဖိုးကိုသုံးပြီး new request အတွက် wait မလုပ်ပါ။
- Mixed deployment တွင် PostgreSQL နှင့် Valkey သည် worker core အားလုံး၏ usage ကိုသီးသန့် aggregate လုပ်သည်။ နှစ်ခုလုံးသည် admin-side view ကို share လုပ်ပြီး commit progress ကိုသီးခြားစီ record လုပ်သည်။ Admin-side view သည် observation အတွက်သာဖြစ်ပြီးထပ်မံ bill မည်မဖြစ်ပါ။

Queue full ဖြစ်သောအခါ PostgreSQL သည် next measurement ကြား retry လုပ်သည်။ Retry တွင်လည်း full ဆဲဆိုလျှင် new statements များကို reject လုပ်ပြီး embedded caller သည် same task အတွင်း queue ထွက်ခွာရန်အလိုမရှိအောင်မှေးသည်။ Valkey သည် identity သို့ database ပြောင်းလဲသောအခါ old attribution ကို retain လုပ်ပြီး queue တွင် space ရမှ delivery လုပ်သည်။ Wait time သည် CPU တွင်မရေတွက်ပါ။ Persistence failure ဖြစ်ပြီး pending CPU details များ threshold သို့ရောက်လျှင် collector သည် queue မှ new data ယူရန် pause လုပ်ပြီး original batch အရပုံစံဖြင့် commit ပြန်လုပ်သည်။ PostgreSQL shutdown တွင် `finish_input` ဖြင့် queue မှကျန်ရှိသော data များကိုယူပြီး last batch ကို commit လုပ်သည်။ Batch retry သည် recoverable records များကိုသာ process လုပ်ပြီး process abnormal termination မီမီမသေးသော in-memory data များကိုပြန်လည်ရရှိရန်မဖြစ်ပါ။

## ပြောင်းလဲသော storage usage များသာ write လုပ်ခြင်း

Process တစ်ခုချင်းစီသည် local capacity changes များကိုသီးသန့် accumulate လုပ်သည်။ CPU သည် default အရ minute-wise batch commit လုပ်သည်။ Storage net change သည် MB 128 သို့ရောက်လျှင် minute boundary တွင် commit လုပ်သည်။ အခြား changes များသည် next UTC top-of-hour အထိ wait လုပ်သည်။ Change မရှိသော database များတွင် record မထွက်ပါ။ Normal shutdown, explicit flush, capacity pressure တို့သည် early commit လုပ်နိုင်သည်။

## Node များအကြား duplicate များဖယ်ရှားခြင်း

Same batch ၏ retry များကိုသာ deduplicate လုပ်သည်။ Node နှစ်ခုစီက ms 5 စီသုံးကြာလျှင်တန်ဖိုးတူသော်လည်းစုစုပေါင်း ms 10 ဟု count လုပ်ရသည်။ Node နှစ်ခုစီက MB 80 စီတိုးလာလျှင်ကိုယ်ပိုင် local တွင် top-of-hour အထိ hold လုပ်ပြီး MB 128 ကျော်မကျော်စစ်ရန် cross-node query မလုပ်ပါ။

Node နှစ်ခုစီက MB 128 စီတိုးလာလျှင်စုစုပေါင်း MB 256 တိုးသင့်သည်။ TiKV တွင် same transaction အတွင်း commit progress နှင့် changed rows များကို batch read လုပ်ပြီး merge ပြီးနောက် atomic write လုပ်သည်။ Timeout retry တွင် original batch ID ကို reuse လုပ်သည်။ Committed chunks များကို skip လုပ်ပြီး conflict ဖြစ်သော chunks များကိုပြန်လည်ဖတ်သည်။ Writer တစ်ခုချင်းစီတွင် independent node ID ရှိရပြီး business change တစ်ခုတည်းကို writer တစ်ခုတည်းသို့သာ handoff လုပ်သည်။

- Local estimation သည် session ကို report လုပ်သော net change ကို reuse လုပ်ပြီး collection time အရ hour တွင် attribute လုပ်သည်။ PostgreSQL တွင် row data ကို provisional count လုပ်ပြီး index deletion တွင် complete original size မရှိ။ Valkey တွင် string overwrite အတွက် write transaction မှဖတ်လိုက်သော old length ကိုသုံး၍ net difference တွက်ပြီး batch set တွင် same-name key အတွက် last value တစ်ခုတည်းသာ count လုပ်သည်။ Attribution မသိရှိရသော capacity ကိုသီးသန့် record လုပ်သည်။ Session report မီမီ offset ဖြစ်သွားသော changes များကိုပြန်လည်ရရှိရန်မဖြစ်ပါ။
- Change တစ်ခုချင်းစီရရှိနိုင်သောအခါ `StorageBatch::record` တွင် holder, commit time, change ǹဟာယ byte counts များကို pass လုပ်သည်။ Source-confirmed minute အရ `advance` ကို call လုပ်ပြီး collector ၏ `flush` ကို call လုပ်သည်။ Same batch ကြား changes များအတွက် source တစ်ခုတည်းသာ select လုပ်သည်။
- `TiKvUsageStore::storage_usage` သည် period-start capacity နှင့် confirmed full-hour range အရ period-end capacity နှင့် cumulative byte-milliseconds ကို return လုပ်သည်။ Query သည် idle periods များကို skip လုပ်ပြီး balance နှင့် interval အရတိုက်ရိုက်တွက်ချက်သည်။ MB 100 တိုးပြီးနာရီဝါးကာလအတွင်း clear လျှင်، changes နှစ်ခုလုံး report ရပြီးဆိုလျှင် MB·hour 50 ဟု count လုပ်သည်။

## အသင့်တော်စွာ report ပြီးမဟုတ်ဘူးလျှင်စစ်ဆေးခြင်း

Engine တစ်ခုချင်းစီ၏ node တစ်ခုချင်းစီအတွက် commit progress row တစ်ကြောင်းတည်းကို reuse လုပ်သည်။ Service startup တွင် `register_writer` ကို call လုပ်ပြီး TiKV သို့ process timestamp ကို register လုပ်သည်။ Worker cores များသည် registration ပြီးမှ business requests များကို accept လုပ်သည်။ Batch sequence numbers သည် target key space အလိုက်သီးခြားစီ increment လုပ်ပြီး replay တွင်အခြား engines ၏ processing order ပေါ်မမှီခို။ Rolling deployment ကာလအတွင်း simultaneously running writer တစ်ခုချင်းစီအတွက် independent node ID လိုအပ်သည်။

Top-of-hour တိုင်းတိုင်းတွင် `flush_metered` သည် queued data များကိုအရင် process လုပ်ပြီး chunks အားလုံး commit ပြီးမှ progress ကို update လုပ်သည်။ Node သည် usage မရှိပါစေ၊ row တစ်ခုတည်းကိုသာ update လုပ်သည်။ Collector သည် delivered increment အရ confirm လုပ်သည်။ Closing ပြီးမှ handoff လုပ်သော CPU သည်မသေသေးသော hour တွင် attribute လုပ်ပြီး capacity estimation သည် collection time အရ bill လုပ်သည်။ မသေးသေးသောသို့ offset ဖြစ်သွားသော changes များကိုပြန်လည်ရရှိရန်မဖြစ်ပါ။

`source_progress` သည် node ID နှင့် status ကို return လုပ်သည်။ Hour သည် confirmed range တွင်မပါဝင်သော cutoff value ဖြစ်သည်။

- `Starting` သည် node ID ကို register ပီးပြီးဖြစ်ပြီး engine ၏ node များ၏ confirmation times များကိုနှုန်းနေကြောင်းညွှန်ပြသည်။ ဤအချိန်တွင် usage write မလုပ်နိုင်။ Reconciliation မအောင်မြင်လျှင် same node ID ဖြင့် retry လုပ်နိုင်ပြီး gap မဟုတ်ဘဲပေါ်လာရန်မဖြစ်ပါ။
- `Active` သည် writing ခွင့်အပ်ပြီဖြစ်ကြောင်းညွှန်ပြသည်။ Node disconnect ဖြစ်ပြီးနောက် progress သည် last confirmation တွင် stop လုပ်သည်။
- `Closed` ဆိုသည်မှာ shutdown commit ပြီးဆုံးပြီဖြစ်ကြောင်း ဖော်ပြသည်။ writer များ နောက်မှန်နေသေးပါက closed node များကို စောင့်မနေပါ။ node အားလုံး close လုပ်ပြီးသည့်အခါ နောက်ဆုံးအတည်ပြုထားသော နာရီတစ်ခုလျှာအချိန်အထိသာ ဖတ်ရှုနိုင်သည်။
- `Gap` ဆိုသည်မှာ abnormal takeover၊ drain မပြည့်စုံသော shutdown သို့မဟုတ် capacity record ဆုံးရှုံးခြင်းတို့ကို ဖော်ပြသည်။ ပြီးသောကာလတွင် ဆက်လက်စုဆောင်းနိုင်သော်လည်း restart ပြုလုပ်ခြင်းဖြင့် gap ကို အလိုအလျောက် ဖယ်ရှားနိုင်မည်မဟုတ်ပါ။
- `Unknown` ဆိုသည်မှာ မှတ်ပုံတင်မထားသော write များ ရှိနေကြောင်း ဖော်ပြသည်။ registration record မရှိသည့်အခြေအနေ သို့မဟုတ် unknown source ရှိပါက အတည်ပြုခြင်းကို ငြင်းပယ်သည်။

`confirmed_usage` သည် TiKV snapshot တစ်ခုတည်းအတွင်း ဤ engine ၏ node အားလုံးနှင့် database တစ်ခုချင်းစီ၏ အသုံးပြုမှုပမာဏကို ဖတ်ရှုသည်။ အတည်ပြုချိန်ကို active node များနှင့် report မတိတိသော node များအနက် အနည်းဆုံးချိန်ဖြင့် သတ်မှတ်သည်။ registered node များသည် ဤချိန်ကိုသာ ကန့်သတ်နိုင်ပြီး အသုံးပြုမှုသည် သုညဖြစ်ကြောင်း သီးသန့်အထောက်အထား ပေးနိုင်မည်မဟုတ်ပါ။ node တစ်ခုတွင် gap ရှိပါက ယင်း engine အတွင်း အဖွဲ့အစည်းအားလုံးသည် နောက်တစ်ခါသို့ ထုတ်ပြန်နိုင်မည်မဟုတ်ပါ။ စစ်ဆေးရာတွင် node number၊ time နှင့် raw detail များကို ဦးစွာစစ်ဆေးပြီး commit progress ကို ထိန်းသိမ်းကာ ထိခိုက်ခံရသော period များ၏ settlement ကို ယာယီရပ်ဆိုင်းထားရမည်။ gap ပြန်လည်ပြင်ဆင်ခြင်းနှင့် ပြန်လည်အတည်ပြုခြင်းတို့သည် ယခုအချိန်အထိ မချိတ်ဆက်နိုင်သေးပါ။

ယခုအကြိမ်တွင် commit progress ၏ binary format ကို ပြင်ဆင်ထားသည်။ prototype integration test ကို empty test key space ဖြင့် လုပ်ဆောင်သည်။ format အဟောင်းဖြင့် ဖတ်ရှုပါက error ပေါ်လာမည်ဖြစ်သဖြင့် progress row များကို တိုက်ရိုက်ဖျက်ပြီး old batch များကို ပြန်လည် replay လုပ်၍မရပါ။

commit မလုပ်သေးသော in-memory data များ၊ node အများအပြားက event တစ်ခုတည်းကို ထပ်တလဲလဲ စုဆောင်းခြင်း၊ restart ပြီးနောက် batch number ပြောင်း၍ replay လုပ်ခြင်းတို့အားလုံးကို upstream က ကိုယ်တိုင်ညှိနှိုင်းရမည်။ estimate data များကိုတော့ တိုက်ရိုက် settlement မလုပ်ပါ။

## ဖတ်ရှုမှုဥပမာ

`examples/read_cpu.rs` သည် trusted background ဖြင့် confirmed interval တစ်ခုကို ဖတ်ရှုပုံကို ပြသထားသည်။ ဤဥပမာသည် ရှိပြီးသား key space များကိုသာ ဖတ်ရှုပြီး resource များကို မဖန်တီးပါ။ downstream user များသည် authorized read-only billing interface မှတစ်ဆင့်သာ query လုပ်သင့်ပြီး TiKV credential များကို မဖြန့်ဝေသင့်ပါ။

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

output တွင် `source` ဖြင့် စတင်သော node progress များကို ဦးစွာစာရင်းပြပြီးနောက် တစ်ကြောင်းချင်းစီတွင် database user ID နှင့် CPU nanosecond တို့ကို အစဉ်လိုက် ဖော်ပြသည်။ user ID သုညသည် unattributed ကို ဆိုလိုသည်။ hour number များကို Unix epoch မှ စတင်ရေတွက်ပြီး ဥပမာတွင်ပါသော confirmed time ကို source က တကယ်အစီရင်ခံပြီးသည့် deadline ဖြင့် အစားထိုး
