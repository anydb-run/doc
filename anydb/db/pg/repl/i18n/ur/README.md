# anydb_pg_repl

معیاری PostgreSQL 19 اور TiKV کے درمیان دو طرفہ منطقی نقل۔

باہر جانے والی سمت میں TiKV CDC کو `pgoutput` v1–v4 میں تبدیل کیا جاتا ہے؛ بغیر کسی تبدیلی کے PostgreSQL 19 کے غلام انستانس براہِ راست `anydb` پر `CREATE SUBSCRIPTION` چلا سکتے ہیں۔

اندرونی سمت معیاری ماخذ انستانس سے ڈیٹا وصول کرتی ہے، غیر تبدیل شدہ TOAST کالم برقرار رکھتی ہے، اور ہر تحریر کو نشان زد کرتی ہے تاکہ باہر جانے والا CDC تحریر کو دوبارہ ماخذ انستانس پر واپس نہ بھیجے۔

## باہر جانے والی سمت

`LsnTsoCodec` ایک TiKV کمیٹ ٹائم اسٹیمپ کو تین PostgreSQL پوزیشنوں میں نقش کرتا ہے:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

یہ نقشہ TSO کے کم ترین 59 بٹس پر مکمل ترتیب قائم کرتا ہے۔ آغاز کے وقت `assert_commit_ts` ایسے ٹائم اسٹیمپس مسترد کرتا ہے جو ونڈو سے باہر ہوں۔

`PrimaryKeepalive.wal_end` کی قدر `(min_unflushed_commit_ts - 1) << 1` سے زیادہ نہیں ہوتی؛ اس لیے ہارٹ بیٹ ایسے معاملات کی تصدیق نہیں کرتا جو ابھی غلام انستانس تک پہنچے ہی نہ ہوں۔

`ReplHandlerSpi`، `IDENTIFY_SYSTEM`، `TIMELINE_HISTORY`، `CREATE_REPLICATION_SLOT`، `DROP_REPLICATION_SLOT`، `READ_REPLICATION_SLOT` اور `START_REPLICATION ... LOGICAL` کو سنبھالتا ہے۔ `systemid` کے لیے `hash64(pd_cluster_id, keyspace_id)` استعمال ہوتا ہے، اس لیے PD شناخت ظاہر نہیں ہوتی۔

`START_REPLICATION` کے آپشنز `streaming`، `two_phase` اور `messages` کو جوں کے توں `StreamSetup` میں منتقل کرکے جاری اسٹریم میں بھیجا جاتا ہے۔ `streaming` کے لیے `proto_version` کم از کم 2 ہونا چاہیے؛ `two_phase` کے لیے کم از کم 3 اور سلاٹ بناتے وقت `two_phase` کا فعال ہونا ضروری ہے، ورنہ پروٹوکول ایرر واپس کیا جاتا ہے۔

سلاٹ کی حالت `SYS_REPL_SLOT` میں لکھی جاتی ہے اور لیز کا epoch مسلسل بڑھتا رہتا ہے۔ حصول، تصدیق اور رہائی سبھی پڑھی ہوئی قطار پر compare-and-put تحریریں ہیں؛ دو workers ایک ہی epoch ایک ساتھ حاصل نہیں کر سکتے۔ پرانے worker کو `LeaseFenced` ملتا ہے اور وہ تصدیق شدہ پوزیشن کو اوور رائٹ نہیں کرتا۔ ہر `StandbyStatusUpdate` `confirmed_commit_ts - 1` کے ساتھ PD کا `SetGCBarrier` کال کرکے GC Barrier قائم کرتا ہے؛ اسے keyspace پیشگی لگے ہوئے `anydb_ks{id}_slot_{id}` کے طور پر نشان زد کیا جاتا ہے۔

`SYS_REPL_SNAPSHOT` کلسٹر سطح پر `SNAPSHOT 'export' | 'use' | 'nothing'` کے ریکارڈ محفوظ کرتا ہے؛ کسی بھی core کے `tablesync` worker کو ایک ہی `snapshot_ts` پڑھنے کو ملتا ہے۔ اسنیشاٹ برآمد کرتے وقت PD سروس کا سیفٹی پوائنٹ بھی رجسٹر کیا جاتا ہے تاکہ ابتدائی `COPY` مکمل ہونے سے پہلے اسے GC ختم نہ کر دے۔

## فریم

`ResolvedHeap` ڈیٹا اسٹریم اور `SYS_META_OBJ` / `SYS_DDL_JOB` ایونٹس کو `(commit_ts, start_ts)` کے مطابق یکجا کرکے ایک ترتیب وار قطار بناتا ہے۔

- ماڈل A میں `TRUNCATE` اپنی کمیٹ ٹائم اسٹیمپ پر `Truncate ('T')` جاری کرتا ہے؛ اس کے ساتھ اسٹیٹمنٹ کے `CASCADE` اور `RESTART IDENTITY` آپشنز کے بٹس بھی شامل ہوتے ہیں۔ یہ ریٹائر ہو چکے پرانے اسکوپز کو رجسٹر کرتا ہے اور `old_scope_id` کی تاخیری حذف شدہ کلیدوں کو بلاک کرتا ہے۔
- توسیدی اقسام (`i8..u128`، `vector`) کو انہیں حوالہ دینے والی پہلی `Relation ('R')` سے پہلے `Type ('Y')` بھیجا جاتا ہے۔
- `Relation` صرف `0x01` پرائمری کی نشان لگاتا ہے؛ `NOT NULL` اور ڈیفالٹ قدریں غلام انستانس کے ڈائریکٹری سے فراہم کی جاتی ہیں۔
- فریج سے غائب `OldValue` کو `commit_ts - 1` پر دوبارہ تلاش کیا جاتا ہے؛ اگر پھر بھی نہ ملے تو ایرر دیا جاتا ہے اور اپ ڈیٹ کو کبھی بھی انسیرٹ نہیں سمجھا جاتا۔
- v4 کے اٹھالے گئے ریکارڈز میں 24 بائٹس کا `abort_lsn` / `abort_time` شامل ہوتا ہے۔
- ٹرانزیکشنیں قطار بہ قطار تیار کی جاتی ہیں؛ ہر قطار کے درمیان سینڈنگ کیو خالی کر دی جاتی ہے اور ایک اسٹریم زیادہ سے زیادہ 64 MiB (`ReplConfig::max_buffer_len`) تک محفوظ رکھ سکتی ہے۔

## اندر آنے والی سمت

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

`SslMode`، `disable`، `allow`، `prefer`، `require`، `verify-ca` اور `verify-full` قبول کرتا ہے۔

`PgReplSubscriber` ترتیب سے `IDENTIFY_SYSTEM`، `CREATE_REPLICATION_SLOT`، ابتدائی `COPY` اور `START_REPLICATION ... (origin 'none', proto_version '4')` انجام دیتا ہے۔ `applied_lsn` آخری ڈسک پر لکھی گئی کمیٹ پوزیشن فراہم کرتا ہے؛ کال کرنے والا اسے مستقل طور پر محفوظ کر سکتا ہے اور دوبارہ منسلک ہونے کے بعد `resume_from` کو پاس کر سکتا ہے۔

`InboundState` موصولہ پیغامات کو `InboundSink` پر لاگو کرتا ہے۔ `Origin` تازہ ترین اَپ اسٹریم ماخذ پوزیشن ریکارڈ کرتا اور اسے کھاتا ہے؛ `Message` کھایا جاتا ہے مگر حالت تبدیل نہیں ہوتی؛ `BeginPrepare` دو مرحلوں والی ٹرانزیکشن شروع کرتا ہے، اور `Prepare` اسے مزید `InboundSink::prepare` کو سونپ دیتا ہے۔ `'u'` کالم سامنے آنے پر پہلے TiKV کی موجودہ قطار پڑھی جاتی ہے اور پھر اصل قدر واپس لکھی جاتی ہے؛ `NULL` کبھی نہیں لکھا جاتا۔

ڈسک پر لکھنے والا ہک بھی `session_replication_role = replica` وصول کرتا ہے؛ اس پر انجن ہر ٹرانزیکشن کو `REPL_INBOUND_SOURCE = 1` کا نشان لگاتا ہے جو باہر جانے والے `filter_loop` کے ساتھ مل کر دو طرفہ زیرو لوپ بناتا ہے۔

## بیک اینڈ حدیں

`ReplBackend` واحد اسٹوریج معاہدہ ہے۔ ڈیپلائمنٹ تہہ اسے keyspace کلائنٹ، ڈائریکٹری کیش اور PD کلائنٹ کے ذریعے نافذ کرتی ہے؛ `pg/repl`، `pg/server` کے نیچے واقع ہے اور صرف `pg/spi` پر انحصار کرتا ہے۔

`PgReplService`، `ReplHandlerSpi` کو نافذ کرتا ہے؛ کنکشن سرور ہی کے پاس رہتا ہے، اور وہ PostgreSQL 19 کے `tablesync` تقاضوں کے مطابق SQL اور نقلی احکامات کو ملا کر روٹ کرتا ہے۔

## حدود

- فزیکل ریپلیکیشن کے احکامات (`BASE_BACKUP`، `UPLOAD_MANIFEST`) مسترد کر دیے جاتے ہیں۔
- `REPLICA IDENTITY NOTHING` والی ٹیبل پر `DELETE` مسترد ہو جائے گا: `pgoutput` کل ٹیپل فراہم نہیں کر سکتا۔
- `prefer` پہلے TLS استعمال کرتا ہے، اور صرف اس صورت میں plain text پر واپس آتا ہے جب سرور TLS اپ گریڈ سے انکار کر دے؛ `allow` پہلے plain text استعمال کرتا ہے، اور اگر سرور plain text سے انکار کر دے تو TLS پر دوبارہ کوشش کرتا ہے۔ تصدیق ناکام ہونے پر دوبارہ کوشش نہیں کی جاتی۔
- انجن اور بیک اینڈ کو علیحدہ کیا گیا ہے؛ TiKV ایڈاپٹر اور PostgreSQL 19 کنٹینر کے end-to-end ٹیسٹ تعیناتی اور انضمام کی سطح میں شامل ہیں۔
