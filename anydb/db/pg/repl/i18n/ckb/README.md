# anydb_pg_repl

ڕیکوپییەسیۆنی لۆژیکییی دووبیرەیی نێوان پۆستگڕەی ئێن‌ئایەڵ 19ی ستاندارد و TiKV.

ڕەوتی دەرەوە TiKV CDC بۆ `pgoutput` v1–v4 دەگۆڕێت؛ ڕیکۆپیا نۆژەنەکی پۆستگڕەی ئێن‌ئایەڵ 19 دەتوانێت بە ڕاستەوخۆ `CREATE SUBSCRIPTION` بەرامبەر `anydb` جێبەجێ بکات.

ڕەوتی ناوەوە پرایماری ستاندارد دەکێشێت، ستوونە TOASTە بێگۆڕەکان دەپارێزێت، و هەموو نووسینێک پێچێن دەکات بۆ ئەوەی ڕێبگرێت لە CDCی دەرەوەیەوە بگەڕێتەوە بۆ پرایمار.

## دەرەوە

`LsnTsoCodec` تێمپێسکی کۆمیتی TiKV بۆ سێ پۆزیزیۆنی پۆستگڕەی ئێن‌ئایەڵ دەگۆڕێت:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

ئەو ڕەوانگێڕانە ڕێکخراوی تەواوی بەسەر 59 بیتی خوارەوەی TSO دروست دەکات. لە کاتی دەستپێکردن، `assert_commit_ts` تێمپێسکەکانی دەرەوەی وشک ڕەت دەکاتەوە.

`PrimaryKeepalive.wal_end` نەماوە `(min_unflushed_commit_ts - 1) << 1` زۆرتر؛ هاوڕاوەکان هەر جارێک هەواڵی ترانزاکییەکان نادات کە هێشتا نەگەیشتوونەتە ڕیکۆپیا.

`ReplHandlerSpi` `IDENTIFY_SYSTEM`، `TIMELINE_HISTORY`، `CREATE_REPLICATION_SLOT`، `DROP_REPLICATION_SLOT`، `READ_REPLICATION_SLOT`، و `START_REPLICATION ... LOGICAL` دەکات. `systemid` دایەنێت بۆ `hash64(pd_cluster_id, keyspace_id)`، نەک ناسنامەی PD پیشان بدات.

ئامرازەکانی `streaming`، `two_phase`، و `messages` لەسەر `START_REPLICATION` بە وردی بۆ `StreamSetup` و ڕەوتی بڵاوکردنەوە دەپەڕێن. `streaming` پێویستی `proto_version` ≥ 2 هەیە؛ `two_phase` پێویستی ≥ 3 هەیە و ئەوەی `two_phase` لە کاتی دروستکردنی سلۆت چالاک بێت، ئەگینا هەڵەی پرۆتۆکۆل دەگەڕێتەوە.

دۆخی سلۆت لە `SYS_REPL_SLOT` نووسراو دەبێت؛ ئەپۆکی کرایە بە شێوەی مونۆتۆنیکی زیاد دەکات. وەرگرتن، ڕەزامەندی، و جێهێشتن هەموو نووسینی کۆمپایەر-ئانڈ-پوتن بەرامبەر ڕووبەری پێشوو خێندنین، بۆیە دوو کەر هەەر جارێک هەوڵ بدات هەمان ئەپۆک هەڵبژێرێت ناکات؛ کەرێکی کۆن `LeaseFenced` وەردەگرێت و شوێنێکی پێشتر ڕەزاییان پێدا ناکاتەوە. هەموو `StandbyStatusUpdate` یەک PD `SetGCBarrier` لەگەڵ `confirmed_commit_ts - 1` دا دەخات بۆ دامەزراندنی باریری GC، کە لەلایەن `anydb_ks{id}_slot_{id}`ی پێچێنکراو لەگەڵ keyspace ناسراوە.

`SYS_REPL_SNAPSHOT` تۆمەستە کۆمەڵە-ئاستەکانی `SNAPSHOT 'export' | 'use' | 'nothing'` هەڵدەگرێت، بۆ ئەوەی کارکەری `tablesync` لە هەر کەرێک دەتوانێت `snapshot_ts`ی هەمان بخوێنێت. لەکاتی دەرکردنی سناپشات، خاڵی سەلامەتی سروشتی PD یەک تۆمار دەکرێت بۆ ئەوەی ڕێبگرێت لە `COPY`ی سەرەتایی لەلایەن GC-وە بۆ پێش تەواوبوونی ڕابگیرێتەوە.

## چوارچێوە

`ResolvedHeap` ڕەوتە داتاکان لەگەڵ ڕویدایەکانی `SYS_META_OBJ` / `SYS_DDL_JOB` دەکاتەوە بۆ ڕیزێکی تاکانە بە ڕیزکردنی `(commit_ts, start_ts)`.

- ڕەوت A-ی `TRUNCATE` دەرچوونی `Truncate ('T')` لەسەر هەڵگەی ئامادەکردنی خۆی دەنێرێتەوە، کە بیتەکانی بژاردنی `CASCADE` و `RESTART IDENTITY` ی ڕاوێژکاری بەرپا دەکات، بەیرەکانی کۆن ڕەتکراوەکان تۆمار دەکات، و پاراستنی ڕازای سڕینەوەی درەنکراوی بۆ `old_scope_id` دەکات.
- جۆرە چوونەرزادەکان (`i8..u128`, `vector`) پێش یەکەم `Relation ('R')` کە سەماوەن دەکەن، `Type ('Y')` دەنێرن.
- `Relation` تەنها نیشانەی `0x01` ی ئاسایی سەرەکی ڕادەگرێت؛ `NOT NULL` و بەهایەکانی بنەڕەتی لەلایەن کاتاڵۆگی کۆپە دەدرێن.
- `OldValue`-ی خاوەندێکراوی سارد لە `commit_ts - 1` ڕادەگیرێت؛ ئەگەر هێشتا نەبووبێت، هەڵە دەدرێژێتەوە—نوێکردنەوەکان هەرگیز وەک دروستکردن تێگەستن ناکرێن.
- تۆمەرتەکانی ڕەتکردنەوەی v4 24 بای `abort_lsn` / `abort_time` ڕادەگرێن.
- گەڕانەوەکان ڕیز بە ڕیز دەردەچن؛ قەفەی ناردن لەنێوان ڕیزەکاندا بەتاڵ دەکرێتەوە، و ڕەوتێکی تاک بەرزترین 64 MiB (`ReplConfig::max_buffer_len`) ڕادەگرێت.

## ناوچوون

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

`SslMode` `disable`, `allow`, `prefer`, `require`, `verify-ca`, و `verify-full` قبوڵ دەکات.

`PgReplSubscriber` بەدوای یەکتر `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, یەکەم `COPY`, و `START_REPLICATION ... (origin 'none', proto_version '4')` جێبەجێ دەکات. `applied_lsn` شوێنی دوایین ئامادەکردنی سەتکراو پیشان دەدات، کە ئامرازکار دەتوانێت سەت بکات و دوای پەیوەندیکردنەوە بۆ `resume_from` بنێرێت.

`InboundState` پەیامە وەرگیراوەکان بۆ `InboundSink` جێبەجێ دەکات. `Origin` شوێنی دوایین سەرچاوەی سەرەوە تۆمار دەکات و بەکارهاتو دەبێت؛ `Message` بەبێ گۆڕینی بار تۆمار دەکرێت؛ `BeginPrepare` گەڕانەوەی دوو-قۆناغی دەکاتەوە، و `Prepare` بۆ `InboundSink::prepare` بۆن دەکاتەوە. کاتێک ستوونی `'u'` ڕادەگیرێت، ڕیزی ئێستایەک سەرەتا لە TiKV ڕادەگیرێت و بەهای بنەڕەتەوە ناوچوون دەکرێت—هەرگیز وەک `NULL` نامێنرێت.

هاکتی سەتکردنەوەش `session_replication_role = replica` وەردەگرێت؛ ئەنجین هەموو گەڕانەوەیەک بە `REPL_INBOUND_SOURCE = 1` لێس دەدات، کە لەگەڵ `filter_loop` ی دەرچوون، دەبێتە لوپەی دوو-ئارایەکی سفر.

## سنووری ناوین

`ReplBackend` تەنها ڕێکخراوی سەتکردنەوەیە. قۆناغی ڕەوتکردن لە ڕێگای کڵیێنتی keyspace، کەشی کاتاڵۆگ، و کڵیێنتی PD جێبەجێی دەکات؛ `pg/repl` لە ژێر `pg/server` دایە و تەنها بە `pg/spi` بەرەوامە.

`PgReplService` `ReplHandlerSpi` جێبەجێ دەکات. پەیوەندیەکە لای ڕووسەرەکە دەپارێزرێت، کە فەرمانە SQL و هاوسانکردنەکان بەپێی داواکارییەکانی `tablesync` لە PostgreSQL 19 تێکەڵ دەکات و ڕەوانەیان دەکات.

## سنوورەکان

- فەرمانە هاوسانکردنی فیزیکی (`BASE_BACKUP`, `UPLOAD_MANIFEST`) ڕەت دەکرێنەوە.
- `DELETE` لەسەر تابلۆیەکانی `REPLICA IDENTITY NOTHING` ڕەت دەکرێتەوە: `pgoutput` نەمەیت ڕیزی کلیلی پێشکەش بکات.
- `prefer` سەرەتا TLS تاقیدەکاتەوە و تەنها کاتێک ڕووسەرەکە باشکردن ڕەت بکاتەوە، دەگەڕێتەوە بۆ دەقکاری؛ `allow` سەرەتا دەقکاری تاقیدەکاتەوە و کاتێک ڕووسەرەکە دەقکاری ڕەت بکاتەوە، بە TLS دووبارە هەوڵدەدات. شکستی چەسپاندن دووبارە هەوڵ نادرێت.
- موۆڵەکە لە ڕووکارەکە جیاجێکراوەتەوە؛ تاقیکردنەوەی ڕاستەقینەی تەواوی ئەداپتەری TiKV لەگەڵ کۆنتەینەری PostgreSQL 19 دەکەوێتە قاتی ڕاگەیاندن و هاوکاری.
