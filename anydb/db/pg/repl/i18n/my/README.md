# anydb_pg_repl

စံ PostgreSQL 19 နှင့် TiKV တို့အကြား နှစ်ဖက်သဘောတရား ပရိုဂရမ်မင်း မှန်ကန်စွာ ကူးယူခြင်း။

အပြင်ဘက်သို့ စီးဆင်းရာတွင် TiKV CDC ကို `pgoutput` v1–v4 အဖြစ် ပြောင်းလဲပေးသည်။ မပြောင်းလဲထားသော PostgreSQL 19 ပြန်လည်ကူးယူစက်တစ်ခုသည် `anydb` ဆီသို့ တိုက်ရိုက် `CREATE SUBSCRIPTION` ကို လည်ပတ်နိုင်သည်။

အတွင်းဘက်သို့ စီးဆင်းရာတွင် စံအဓိကစက်တစ်ခုမှ ဒေတာကို ချေတ်လိုက်ပြီး မပြောင်းလဲသေးသော TOAST ကော်လံများကို ထိန်းသိမ်းထားကာ အပြင်ဘက် CDC က အဓိကစက်ထံ ပြန်လည်ပို့မိမည့် ရေးသားမှုများကို တားဆီးရန် ရေးသားမှုတိုင်းကို တံဆိပ်တပ်ထားသည်။

## အပြင်ဘက်သို့ စီးဆင်းမှု

`LsnTsoCodec` သည် TiKV ကော်မစ်တိုင်းမှန်းချိန်ကို PostgreSQL နေရာသုံးခုနှင့် တွဲဖက်ပေးသည်။

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

ဤတွဲဖက်မှုသည် TSO ၏ အနိမ့်ဆုံးဘစ် 59 ခုအပေါ်တွင် အစဉ်လိုက်အစဉ်တစ်ခုကို ဖွဲ့စည်းပေးသည်။ စတင်လည်ပတ်စဉ် `assert_commit_ts` သည် ဝင်ရိုးအပြင်ဘက်ရှိ တိုင်းမှန်းချိန်များကို ငြင်းပယ်သည်။

`PrimaryKeepalive.wal_end` သည် `(min_unflushed_commit_ts - 1) << 1` ထက် မကျော်လွန်ပေ။ ဟာ့တ်ဘိတ်များသည် ပြန်လည်ကူးယူစက်ထံ မပို့ဆောင်ရသေးသော လုပ်ငန်းစဉ်များကို ဘယ်တော့မှ အတည်ပြုမပေးပေ။

`ReplHandlerSpi` သည် `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` နှင့် `START_REPLICATION ... LOGICAL` တို့ကို ကိုင်တွယ်ပေးသည်။ `systemid` ကို `hash64(pd_cluster_id, keyspace_id)` အဖြစ် သတ်မှတ်ထားသဖြင့် PD အမှတ်သတ်မှတ်ချက်ကို ဖော်ထုတ်မထားပေ။

`START_REPLICATION` တွင်ရှိသော `streaming`, `two_phase` နှင့် `messages` ရွေးချယ်စရာများကို `StreamSetup` နှင့် ထုတ်လွှင့်စီးကြောင်းထဲသို့ မပြောင်းလဲဘဲ တိုက်ရိုက်ပို့ဆောင်သည်။ `streaming` အတွက် `proto_version` ≥ 2 လိုအပ်ပြီး `two_phase` အတွက် ≥ 3 နှင့် စလော့ဖန်တီးစဉ်တွင် `two_phase` ကို ဖွင့်ထားရန် လိုအပ်သည်။ မဟုတ်ပါက ပရိုတိုကောအမှားတစ်ခု ပြန်ပို့သည်။

စလော့အခြေအနေကို `SYS_REPL_SLOT` ထဲသို့ ရေးသားထားပြီး လိစ်စ်ယူဂျင်သည် တစ်ဖက်သတ်တိုးလာသည်။ ရယူခြင်း၊ အတည်ပြုခြင်းနှင့် လွှတ်ပေးခြင်းတို့အားလုံးသည် ယခင်ကဖတ်ထားသော အတန်းနှင့် နှိုင်းယှဉ်၍ ထည့်သွင်းသည့် ရေးသားမှုများဖြစ်သဖြင့် လုပ်ငန်းဆောင်တာသူနှစ်ဦးသည် တစ်ချိန်တည်းတွင် တူညီသော ယူဂျင်ကို မရနိုင်ပေ။ ရှေးကျနေသော လုပ်ငန်းဆောင်တာသူတစ်ဦးသည် `LeaseFenced` ကို ရရှိပြီး အတည်ပြုပြီးသား နေရာတစ်ခုကို ပြန်လည်ရေးသွင်းမည်မဟုတ်ပေ။ `StandbyStatusUpdate` တစ်ခုစီတွင် PD ၏ `SetGCBarrier` ကို `confirmed_commit_ts - 1` ဖြင့် ခေါ်ဆို၍ GC အတားအဆီးတစ်ခုကို တပ်ဆင်သည်။ ယင်းအတားအဆီးကို keyspace နာမည်ဖြင့် အရှေ့တွဲထားသော `anydb_ks{id}_slot_{id}` ဖြင့် ခွဲခြားသတ်မှတ်သည်။

`SYS_REPL_SNAPSHOT` တွင် `SNAPSHOT 'export' | 'use' | 'nothing'` နှင့်သက်ဆိုင်သော ကလစ်တစ်ခုလုံးအဆင့် မှတ်တမ်းများကို သိမ်းဆည်းထားသဖြင့် ကိုယ့်ရင်းတစ်ခုခုရှိ `tablesync` လုပ်ငန်းဆောင်တာသူတိုင်းသည် တူညီသော `snapshot_ts` ကို ဖတ်ရှုနိုင်သည်။ စနစ်တကျကို အပြင်သို့တင်ပို့စဉ်တွင် PD ဝန်ဆောင်မှု၏ ဘေးကင်းသော အချိန်အမှတ်တစ်ခုကိုလည်း မှတ်တမ်းတင်ထားသဖြင့် ပထမဆုံး `COPY` လုပ်ငန်းမပြီးဆုံးမီ GC ကြောင့် ပယ်ဖျက်ခံရမည်မဟုတ်ပေ။

## ဖရိမ်

`ResolvedHeap` သည် `SYS_META_OBJ` / `SYS_DDL_JOB` ဖြစ်ရပ်များနှင့်အတူ ဒေတာစီးကြောင်းများကို `(commit_ts, start_ts)` အစဉ်အလိုက် တစ်ခုတည်းသော အစဉ်တစ်ခုအဖြစ် ပေါင်းစပ်ပေးသည်။

- Mode A ရှိ `TRUNCATE` သည် ၎င်း၏ ကိုယ်ပိုင် commit timestamp တွင် `Truncate ('T')` ကို ထုတ်လွှတ်သည်။ ထို statement ၏ `CASCADE` နှင့် `RESTART IDENTITY` option bits များကို ဆောင်တင်ပြီး၊ ရပ်နားခံရသော old scopes များကို စာရင်းဝင်စေကာ၊ `old_scope_id` အတွက် deferred-deletion key ကို တားမြစ်သည်။
- Extension types (`i8..u128`၊ `vector`) များသည် ၎င်းတို့ကို ရည်ညွှန်းသော ပထမဆုံး `Relation ('R')` ကို မပို့မီ `Type ('Y')` ကို ပို့လွှတ်သည်။
- `Relation` သည် `0x01` primary-key flag ကိုသာ set လုပ်သည်။ `NOT NULL` နှင့် default values များကို replica catalog မှ ပေးအပ်သည်။
- Cold-miss ဖြစ်သော `OldValue` ကို `commit_ts - 1` တွင် ရှာဖွေသည်။ ရှာမတွေ့ပါက error တစ်ခု ထုတ်ပေးသည်—update များကို insert အဖြစ် မပေါ်မည်။
- v4 abort records များတွင် `abort_lsn` / `abort_time` အဖြစ် 24 bytes ပါဝင်သည်။
- Transaction များကို row တစ်ခုချင်းစီအားဖြင့် ထုတ်လွှတ်သည်။ Send queue ကို row များကြားတွင် flush လုပ်ပြီး၊ stream တစ်ခုလျှင် အများဆုံး 64 MiB ထိ buffer လုပ်သည် (`ReplConfig::max_buffer_len`)။

## Inbound

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

`SslMode` သည် `disable`၊ `allow`၊ `prefer`၊ `require`၊ `verify-ca` နှင့် `verify-full` တို့ကို လက်ခံသည်။

`PgReplSubscriber` သည် `IDENTIFY_SYSTEM`၊ `CREATE_REPLICATION_SLOT`၊ အစပျိုး `COPY` နှင့် `START_REPLICATION ... (origin 'none', proto_version '4')` တို့ကို ချိတ်ဆက်လုပ်ဆောင်သည်။ `applied_lsn` သည် နောက်ဆုံး ပြုစုထားသော commit position ကို ပြသပြီး၊ caller သည် reconnect ဖြစ်ပြီးနောက် ၎င်းကို persist လုပ်ကာ `resume_from` တွင် ပေးပို့နိုင်သည်။

`InboundState` သည် ရရှိသော message များကို `InboundSink` တွင် အသုံးပြုသည်။ `Origin` သည် နောက်ဆုံး upstream source position ကို မှတ်တမ်းတင်ပြီး consume လုပ်သည်။ `Message` ကို state ပြောင်းလဲခြင်း မရှိဘဲ consume လုပ်သည်။ `BeginPrepare` သည် two-phase transaction ကို ဖွင့်ပြီး၊ `Prepare` သည် `InboundSink::prepare` တွင် ပို့ဆောင်သည်။ `'u'` column တွေ့ပါက ပထမဦးစွာ row ချို့လွဲချက်ကို TiKV မှ ဖတ်ယူပြီး မူလတန်ဖိုးကို ပြန်ရေးသိမ်းသည်—`NULL` အဖြစ် မကြီးမားမည်။

Persistence hook သည်လည်း `session_replication_role = replica` ကို ရရှိသည်။ Engine သည် transaction တိုင်းကို `REPL_INBOUND_SOURCE = 1` ဖြင့် stamp လုပ်ပြီး၊ outbound `filter_loop` နှင့် ပေါင်းစပ်သောအခါ bidirectional zero-loop ဖြစ်ပေါ်သည်။

## Backend boundary

`ReplBackend` သည် storage contract တစ်ခုတည်းဖြစ်သည်။ Deployment layer သည် keyspace client၊ catalog cache နှင့် PD client များဖြင့် implement လုပ်ပြီး၊ `pg/repl` သည် `pg/server` အောက်တွင် တည်ရှိကာ `pg/spi` တစ်ခုတည်းပေါ်တွင်သာ မှီခိုသည်။

`PgReplService` သည် `ReplHandlerSpi` ကို အကောင်အထည်ဖော်ထားသည်။ PostgreSQL 19 `tablesync` လိုအပ်ချက်များအရ SQL နှင့် replication command များကို ရောစပ်ပြီး လမ်းကြောင်းခွဲပေးသည့် ဆာဗာဘက်တွင် ချိတ်ဆက်မှုကို ဆက်လက်ထိန်းသိမ်းထားသည်။

## ကန့်သတ်ချက်များ

- ရုပ်ပိုင်းဆိုင်ရာ replication command များ (`BASE_BACKUP`, `UPLOAD_MANIFEST`) ကို ပယ်ချသည်။
- `REPLICA IDENTITY NOTHING` ရှိသော table များပေါ်တွင် `DELETE` ကို ပယ်ချသည်။ အကြောင်းမှာ `pgoutput` သည် key tuple ကို ပေးနိုင်ခြင်းမရှိသောကြောင့် ဖြစ်သည်။
- `prefer` သည် TLS ကို ဦးစွာစမ်းသပ်ပြီး ဆာဗာက upgrade ကို ငြင်းပယ်သည့်အခါတွင်သာ plaintext သို့ ပြန်လည်ဆုတ်ယူသည်။ `allow` သည် plaintext ကို ဦးစွာစမ်းသပ်ပြီး ဆာဗာက plaintext ကို ငြင်းပယ်သည့်အခါ TLS ဖြင့် ပြန်လည်စမ်းသပ်သည်။ Authentication မအောင်မြင်မှုများကိုမူ ပြန်လည်စမ်းသပ်ခြင်းမရှိပေ။
- Engine သည် backend နှင့် သီးခြားခွဲထားသည်။ PostgreSQL 19 container နှင့်အတူ TiKV adapter ကို အစမှအဆုံး စမ်းသပ်ခြင်းသည် deployment နှင့် integration layer တွင် ပါဝင်သည်။
