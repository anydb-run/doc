# anydb_pg_repl

معیاری PostgreSQL 19 اور TiKV کے درمیان دوطرفہ منطقی نقلیگی۔

خارجہ سمت میں TiKV CDC کو `pgoutput` v1–v4 میں تبدیل کیا جاتا ہے؛ غیر تبدیل شدہ PostgreSQL 19 نقلہ براہِ راست `anydb` کے خلاف `CREATE SUBSCRIPTION` چلا سکتا ہے۔

داخلہ سمت میں معیاری پرایمری کا استعمال ہوتا ہے، غیر تبدیل شدہ TOAST کالموں کو محفوظ رکھتا ہے، اور ہر لکھائی کو برچمپن کرتا ہے تاکہ خارجہ CDC لکھائیاں پرایمری کی واپس نہ بھنکیں۔

## Outbound

`LsnTsoCodec` TiKV کے کمٹ ٹائم اسٹیمپ کو تین PostgreSQL پوزیشنز پر نقش کرتا ہے:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

یہ نقشہ TSO کے نچلے 59 بت پر ایک مکمل ترتیب کی تشکیل کرتا ہے۔ شروع میں، `assert_commit_ts` ونڈو سے باہر ٹائم اسٹیمپس کو مسترد کرتا ہے۔

`PrimaryKeepalive.wal_end` `(min_unflushed_commit_ts - 1) << 1` سے تجاوز نہیں کرتا؛ ہارٹبیٹس ان ٹرانزیکشنز کی تصدیق کبھی نہیں کرتے جو نقلے کو ابھی موصول نہیں ہوئے۔

`ReplHandlerSpi` `IDENTIFY_SYSTEM`، `TIMELINE_HISTORY`، `CREATE_REPLICATION_SLOT`، `DROP_REPLICATION_SLOT`، `READ_REPLICATION_SLOT`، اور `START_REPLICATION ... LOGICAL` کا اہتمام کرتا ہے۔ `systemid` کو `hash64(pd_cluster_id, keyspace_id)` مقرر کیا جاتا ہے، PD کی شناخت ظاہر نہیں کی جاتی۔

`START_REPLICATION` پر `streaming`، `two_phase`، اور `messages` آپشنز `StreamSetup` اور پبلش سٹریم میں لفظاً لفظاً گزرتے ہیں۔ `streaming` کے لیے `proto_version` ≥ 2 مطلوب ہے؛ `two_phase` کے لیے ≥ 3 اور یہ ضروری ہے کہ سلاٹ کی تخلیق پر `two_phase` فعال تھی، ورنہ پروٹوکول ٹردار واپس دیا جاتا ہے۔

سلاٹ کی حالت `SYS_REPL_SLOT` میں لکھی جاتی ہے؛ لیز ایپاک منواتونک انداز میں بڑھتی ہے۔ حصول، تصدیق، اور رہائی ساری پہلے پڑھی گئی قطار کے خلاف کمپیئر-اینڈ-پٹ لکھائیاں ہیں، اس لیے دو ورکرز کبھی بھی ایک ہی ایپاک نہیں جیت سکتے؛ پرانا ورکر `LeaseFenced` پاتا ہے اور پہلے تصدیق شدہ پوزیشن کو مٹا نہیں سکتا۔ ہر `StandbyStatusUpdate` PD کا `SetGCBarrier` `confirmed_commit_ts - 1` کے ساتھ کال کرتا ہے تاکہ GC بیریئر لگے، جس کی شناخت کیو اسپیس پریفکس والے `anydb_ks{id}_slot_{id}` سے ہوتی ہے۔

`SYS_REPL_SNAPSHOT` میں `SNAPSHOT 'export' | 'use' | 'nothing'` کی کلسٹر سطح کی ریکارڈز محفوظ ہوتی ہیں، تاکہ کسی بھی کور پر `tablesync` ورکر وہی `snapshot_ts` پڑھ سکے۔ اسنپ شاٹ ایگزپورٹ کرتے وقت، PD سروس سیف پوائنٹ بھی رجسٹر کیا جاتا ہے تاکہ ابتدائی `COPY` کی تکمیل سے پہلے اسے GC کی واپسی نہ ہو۔

## Frame

`ResolvedHeap` ڈیٹا سٹریمز کو `SYS_META_OBJ` / `SYS_DDL_JOB` ایونٹس کے ساتھ ایک واحد ترتیب میں جوڑتا ہے جو `(commit_ts, start_ts)` کے لحاظ سے ترتیب دی گئی ہے۔

- موڈ اے کی `TRUNCATE` اپنی commit timestamp پر `Truncate ('T')` خارج کرتی ہے، اسٹیٹمنٹ کے `CASCADE` اور `RESTART IDENTITY` آپشن بتس کے ساتھ، ریٹائرڈ old scopes رجسٹر کرتی ہے، اور `old_scope_id` کے لیے deferred-deletion key کو رد کرتی ہے۔
- ایکسٹینشن ٹائپس (`i8..u128`, `vector`) ان کی پہلی `Relation ('R')` سے پہلے `Type ('Y')` بھیجتے ہیں جس میں ان کا حوالہ دیا گیا ہو۔
- `Relation` صرف `0x01` primary-key فلگ سیٹ کرتی ہے؛ `NOT NULL` اور default values ریپلیکا کٹیلاگ کے ذریعے فراہم کیے جاتے ہیں۔
- ایک cold-miss `OldValue` کو `commit_ts - 1` پر تلاش کیا جاتا ہے؛ اگر وہ اب بھی موجود نہ ہو، تو ایک ایرر اٹھایا جاتا ہے—اپڈیٹس کو کبھی انسرٹس کے طور پر نہیں سمجھا جاتا۔
- v4 ایبرٹ ریکارڈز میں `abort_lsn` / `abort_time` کے 24 بائٹس ہوتے ہیں۔
- ٹرانزیکشنز رو سے رو خارج کی جاتی ہیں؛ سینڈ کوئیو روؤں کے درمیان فلش کیا جاتا ہے، اور ایک سنگل اسٹریم زیادہ سے زیادہ 64 MiB (`ReplConfig::max_buffer_len`) بافر کرتا ہے۔

## ان باؤنڈ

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

`SslMode` میں `disable`, `allow`, `prefer`, `require`, `verify-ca`, اور `verify-full` قبول کیے جاتے ہیں۔

`PgReplSubscriber` ترتیب سے `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, ابتدائی `COPY`, اور `START_REPLICATION ... (origin 'none', proto_version '4')` چلاتا ہے۔ `applied_lsn` آخری persisted commit پوزیشن دیتا ہے، جسے کالر reconnect کے بعد persist کر کے `resume_from` کو پاس کر سکتا ہے۔

`InboundState` موصول شدہ میسجز کو `InboundSink` پر لاگو کرتا ہے۔ `Origin` تازہ ترین اپ اسٹریم سورس پوزیشن ریکارڈ کرتا ہے اور consume ہوتا ہے؛ `Message` state کو بدلا بغیر consume کیا جاتا ہے؛ `BeginPrepare` ایک two-phase ٹرانزیکشن کھولتا ہے، اور `Prepare` `InboundSink::prepare` کے حوالے کرتا ہے۔ جب `'u'` کالم ملتا ہے، تو موجودہ رو پہلے TiKV سے پڑھی جاتی ہے اور اصل قیمت واپس لکھی جاتی ہے—یہ کبھی `NULL` کے طور پر نہیں لکھی جاتی۔

پراسرٹیوہ ہُک کو `session_replication_role = replica` بھی موصول ہوتا ہے؛ انجن ہر ٹرانزیکشن پر `REPL_INBOUND_SOURCE = 1` کا نشان لگاتا ہے، جو outbound `filter_loop` کے ساتھ مل کر دو سمتی zero-loop بناتا ہے۔

## بیک اینڈ باؤنڈری

`ReplBackend` واحد اسٹوریج کنٹریکٹ ہے۔ ڈپلوائمنٹ لیئر اسے keyspace کلینٹ، کٹیلاگ کیش، اور PD کلینٹ کے ذریعے لاگو کرتا ہے؛ `pg/repl` `pg/server` کے تحت ہے اور صرف `pg/spi` پر انحصار کرتا ہے۔

`PgReplService` `ReplHandlerSpi` کو نافذ کرتا ہے۔ کنکشن سرور کی طرف برقرار رہتا ہے، جو PostgreSQL 19 `tablesync` ضروریات کے مطابق SQL اور ریپلیکیشن کمانڈز کو ملا کر روٹ کرتا ہے۔

## محدودیتیں

- طیفیاتی ریپلیکیشن کمانڈز (`BASE_BACKUP`, `UPLOAD_MANIFEST`) مسترد کی جاتی ہیں۔
- `REPLICA IDENTITY NOTHING` والے ٹیبلز پر `DELETE` مسترد ہے: `pgoutput` کل ٹیوئل فراہم نہیں کر سکتا۔
- `prefer` پہلے TLS کی کوشش کرتا ہے اور صرف اس صورت میں plaintext پر واپس آتا ہے جب سرور اپ گریڈ سے انکار کر دے؛ `allow` پہلے plaintext کی کوشش کرتا ہے اور جب سرور plaintext مسترد کرے تو TLS کے ساتھ دوبارہ کوشش کرتا ہے۔ تصدیق کی ناکامی کی دوبارہ کوشش نہیں کی جاتی۔
- انجن بیک اینڈ سے علیحدہ ہے؛ TiKV اڈاپٹر کا PostgreSQL 19 container کے ساتھ اینڈ ٹو اینڈ ٹیسٹنگ ڈیپلومنٹ اور انٹیگریشن لیول کی ذمہ داری ہے۔
