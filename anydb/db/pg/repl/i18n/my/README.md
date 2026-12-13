# anydb_pg_repl

စံ PostgreSQL 19 နှင့် TiKV တို့အကြား နှစ်ဖက်သဘောဆိုင်ရာ လိုဂျစ်ကူးယူမှု။

ထွက်ခွာသွားသည့်ဘက်တွင် TiKV CDC ကို `pgoutput` v1–v4 အဖြစ် ပြောင်းလဲပြီး မပြောင်းလဲထားသော PostgreSQL 19 နောက်ခံဒေတာဘေ့စ်များက `anydb` တွင် `CREATE SUBSCRIPTION` ကို တိုက်ရိုက်လုပ်ဆောင်နိုင်သည်။

ဝင်ရောက်လာသည့်ဘက်တွင် စံအဓိကဒေတာဘေ့စ်မှ ဒေတာများကို စားသုံးပြီး မပြောင်းလဲသေးသော TOAST ကော်လံများကို ထိန်းသိမ်းကာ ဝင်ရောက်လာသည့် CDC မှ အရေးသွင်းမှုများကို အဓိကဒေတာဘေ့စ်သို့ ပြန်ပို့ခြင်းမဖြစ်စေရန် အရေးသွင်းမှုတစ်ခုစီအား တံဆိပ်တပ်ထားသည်။

## ထွက်ခွာသွားသည့်ဘက်

`LsnTsoCodec` သည် TiKV အတည်ပြုချိန်တံဆိပ်တစ်ခုကို PostgreSQL နေရာသုံးခုအဖြစ် တွဲဖက်ပေးသည်။

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

ဤတွဲဖက်မှုသည် TSO ၏ အနိမ့်ဘစ် 59 တွင် အပြည့်အစုံသော အစဉ်ကို ဖန်တီးသည်။ စတင်ချိန်တွင် `assert_commit_ts` ဖြင့် ဝင်ရိုးပြင်လင်ပေါ်ကျသည့် ချိန်တံဆိပ်များကို ငြင်းပယ်သည်။

`PrimaryKeepalive.wal_end` သည် `(min_unflushed_commit_ts - 1) << 1` ထက် မကျော်လွန်သဖြင့် ဟန်းဘီးတ်များက နောက်ခံဒေတာဘေ့စ်သို့ မရောက်ရှိသေးသော transaction များကို အတည်ပြုမည်မဟုတ်။

`ReplHandlerSpi` သည် `IDENTIFY_SYSTEM`၊ `TIMELINE_HISTORY`၊ `CREATE_REPLICATION_SLOT`၊ `DROP_REPLICATION_SLOT`၊ `READ_REPLICATION_SLOT` နှင့် `START_REPLICATION ... LOGICAL` တို့ကို ကိုင်တွယ်ဆောင်ရွက်သည်။ `systemid` ကို `hash64(pd_cluster_id, keyspace_id)` မှ ရယူထားသဖြင့် PD ဖော်ပြချက်ကို ဖော်ထုတ်မထားပေ။

`START_REPLICATION` ၏ `streaming`၊ `two_phase` နှင့် `messages` ရွေးချယ်စရာများကို မပြောင်းလဲဘဲ `StreamSetup` နှင့် ထုတ်လွှင့်မှုစီးဆင်းမှုထဲသို့ တိုက်ရိုက်ဝင်ရောက်သည်။ `streaming` အတွက် `proto_version` သည် အနည်းဆုံး 2 ဖြစ်ရမည်။ `two_phase` အတွက် အနည်းဆုံး 3 ဖြစ်ရပြီး slot ဖန်တီးချိန်တွင် `two_phase` ကို ဖွင့်ထားရမည်၊ မဟုတ်ပါက protocol error ပြန်ပို့မည်။

slot အခြေအနေကို `SYS_REPL_SLOT` တွင် ရေးသားထားပြီး lease epoch သည် တစ်ဖက်သတ်တိုးလာသည်။ ရယူခြင်း၊ အတည်ပြုခြင်းနှင့် လွှတ်ပေးခြင်းတို့အားလုံးသည် ဖတ်ပြီးသား row တစ်ခုအပေါ် compare-and-put ရေးသားမှုများဖြစ်သဖြင့် worker နှစ်ခုသည် တစ်ခုတည်းသော epoch ကို တစ်ပြိုင်နက်မနိုင်နိုင်ပေ။ worker အဟောင်းသည် `LeaseFenced` ကို ရရှိမည်ဖြစ်ပြီး အတည်ပြုပြီးသားနေရာကို မဖုံးကွယ်ပေ။ `StandbyStatusUpdate` တစ်ခုစီတွင် `confirmed_commit_ts - 1` ဖြင့် PD ၏ `SetGCBarrier` ကို ခေါ်ဆို၍ GC Barrier ကို တပ်ဆင်သည်။ ယင်းကို keyspace prefix ပါသော `anydb_ks{id}_slot_{id}` ဖြင့် ဖော်ပြသည်။

`SYS_REPL_SNAPSHOT` သည် cluster အဆင့်တွင် `SNAPSHOT 'export' | 'use' | 'nothing'` မှတ်တမ်းများကို သိမ်းဆည်းထားသဖြင့် core မည်သည့်တစ်ခုတွင်မဆိုရှိသော `tablesync` worker တစ်ခုကပင် တစ်ခုတည်းသော `snapshot_ts` ကို ဖတ်နိုင်သည်။ snapshot ကို export လုပ်စဉ် PD service safety point ကိုလည်း မှတ်ပုံတင်ထားသဖြင့် မူလ `COPY` မပြီးဆုံးမီ GC မှ ပြန်လည်ရယူခြင်းမဖြစ်စေပေ။

## Frame များ

`ResolvedHeap` သည် data stream များနှင့် `SYS_META_OBJ` / `SYS_DDL_JOB` event များကို `(commit_ts, start_ts)` အတိုင်း အစဉ်တစ်ခုအဖြစ် ပေါင်းစပ်သည်။

- ပုံစံ A ၏ `TRUNCATE` သည် ၎င်း၏ own commit timestamp တွင် `Truncate ('T')` ကို ထုတ်ပြန်ပြီး statement ၏ `CASCADE` နှင့် `RESTART IDENTITY` option bit များကို ထည့်သွင်းသည်။ ထို့ပြင် အသုံးပြုမှုပိတ်သိမ်းပြီးသော အဟောင်း scope များကို မှတ်တမ်းတင်ကာ `old_scope_id` ၏ နှောင့်နှေးစွာဖျက်ပစ်မည့် key များကို ပိတ်ထားသည်။
- အပိုင်းအခြားများ (`i8..u128`၊ `vector`) ကို ၎င်းတို့ကို ရည်ညွှန်းသည့် ပထမဆုံး `Relation ('R')` မတိုင်မီ `Type ('Y')` ကို ပို့ဆောင်သည်။
- `Relation` သည် `0x01` primary key flag ကိုသာ သတ်မှတ်သည်။ `NOT NULL` နှင့် default value များကို နောက်ခံဒေတာဘေ့စ်၏ catalog က ပံ့ပိုးပေးသည်။
- အအေးစက်စက် missing ဖြစ်နေသော `OldValue` ကို `commit_ts - 1` တွင် ပြန်လည်ရှာဖွေသည်။ ထိုအချိန်တွင်လည်း မတွေ့ရှိပါက error ပေးပြီး update ကို insert အဖြစ် လုံးဝမယူဆပေ။
- v4 abort record တွင် ဘိုက် 24 အရှည်ရှိသော `abort_lsn` / `abort_time` ပါဝင်သည်။
- transaction များကို row တစ်ခုစီဖြင့် ထုတ်လုပ်ပြီး row တစ်ခုနှင့်တစ်ခုအကြား send queue ကို သန့်စင်သည်။ stream တစ်ခုစီတွင် အများဆုံး 64 MiB (`ReplConfig::max_buffer_len`) ကိုသာ buffer လုပ်နိုင်သည်။

## ဝင်ရောက်လာသည့်ဘက်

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

`PgReplSubscriber` သည် `IDENTIFY_SYSTEM`၊ `CREATE_REPLICATION_SLOT`၊ မူလ `COPY` နှင့် `START_REPLICATION ... (origin 'none', proto_version '4')` တို့ကို အစဉ်လိုက်လုပ်ဆောင်သည်။ `applied_lsn` သည် disk အပေါ်တွင် နောက်ဆုံးရေးသားပြီးသား commit နေရာကို ပေးထားသဖြင့် caller သည် ၎င်းကို persist လုပ်ပြီး reconnect ပြီးနောက် `resume_from` သို့ ပို့နိုင်သည်။

`InboundState` သည် ရရှိထားသော message များကို `InboundSink` တွင် apply လုပ်သည်။ `Origin` သည် နောက်ဆုံး upstream source နေရာကို မှတ်တမ်းတင်ပြီး စားသုံးသည်။ `Message` ကို စားသုံးသော်လည်း state ကို မပြောင်းလဲပေ။ `BeginPrepare` သည် two-phase transaction ကို စတင်ပြီး `Prepare` ကိုမူ `InboundSink::prepare` ထံ လွှဲပေးသည်။ `'u'` column တစ်ခုနှင့် ကြုံတွေ့သည့်အခါ TiKV ၏ လက်ရှိ row ကို ဦးစွာဖတ်ပြီး မူလ value ကိုပင် ပြန်ရေးသည်။ `NULL` အဖြစ် လုံးဝမရေးပေ။

disk အပေါ်ရေးသွင်းသည့် hook က `session_replication_role = replica` ကိုလည်း တစ်ပြိုင်နက်ရရှိသည်။ engine သည် transaction တစ်ခုစီအား `REPL_INBOUND_SOURCE = 1` ဖြင့် တံဆိပ်တပ်ပေးပြီး ထွက်ခွာသွားသည့် `filter_loop` နှင့် ပေါင်းစပ်ကာ နှစ်ဖက်သဘောဆိုင်ရာ zero-loop ကို ဖန်တီးသည်။

## Backend နယ်နိမိတ်

`ReplBackend` သည် storage contract တစ်ခုတည်းဖြစ်သည်။ deployment layer သည် keyspace client၊ directory cache နှင့် PD client တို့ဖြင့် ၎င်းကို အကောင်အထည်ဖော်ထားသည်။ `pg/repl` သည် `pg/server` အောက်တွင်ရှိပြီး `pg/spi` ကိုသာ မှီခိုသည်။

`PgReplService` သည် `ReplHandlerSpi` ကို အကောင်အထည်ဖော်ထားသည်။ connection ကို server ကပင် ဆက်လက်ထိန်းသိမ်းထားပြီး PostgreSQL 19 `tablesync` ၏ လိုအပ်ချက်များအတိုင်း SQL နှင့် replication command များကို ပေါင်းစပ် routing လုပ်သည်။

## ကန့်သတ်ချက်များ

- ရုပ်ပိုင်းဆိုင်ရာ ပွေ့ကူးညွှန်ကြားချက်များ (`BASE_BACKUP`၊ `UPLOAD_MANIFEST`) ကို ငြင်းပယ်ပါ။
- `REPLICA IDENTITY NOTHING` သတ်မှတ်ထားသော ဇယားပေါ်မှ `DELETE` ကို ငြင်းပယ်မည်ဖြစ်သည်။ `pgoutput` သည် key tuple ကို ပေးနိုင်ခြင်းမရှိသောကြောင့်ဖြစ်သည်။
- `prefer` သည် TLS ကို ဦးစွာအသုံးပြုပြီး၊ ဆာဗာက အဆင့်မြှင့်တင်မှုကို ငြင်းပယ်သည့်အခါသာ plaintext သို့ ပြန်ဆုတ်ယူသည်။ `allow` သည် plaintext ကို ဦးစွာအသုံးပြုပြီး၊ ဆာဗာက plaintext ကို ငြင်းပယ်သည့်အခါ TLS ဖြင့် ပြန်ကြိုးစားသည်။ authentication မအောင်မြင်ပါက ပြန်ကြိုးစားမည်မဟုတ်ပါ။
- အင်ဂျင်နှင့် backend တို့ကို ခွဲထုတ်ထားသည်။ TiKV adapter နှင့် PostgreSQL 19 container တို့၏ end-to-end စမ်းသပ်မှုများသည် deployment နှင့် integration အလွှာတွင် ပါဝင်သည်။
