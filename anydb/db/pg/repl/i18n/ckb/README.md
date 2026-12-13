# anydb_pg_repl

هاوێنەری لۆجیکی دوولایەن لەنێوان PostgreSQL 19ی ستاندارد و TiKV.

لە ئاراستەی دەرچوودا، TiKV CDC دەگۆڕدرێت بۆ `pgoutput` v1–v4؛ دابەشکراوی PostgreSQL 19ی نەگۆڕدراو دەتوانێت ڕاستەوخۆ لەسەر `anydb` فەرمانی `CREATE SUBSCRIPTION` جێبەجێ بکات.

لە ئاراستەی چوونەژوورەوە، داتای دابەشکراوی سەرچاوەی ستاندارد هەڵدەگیرێت، ستوونەکانی TOASTی نەگۆڕدراو دەپارێزرێن و هەر نووسینێک نیشانەدار دەکرێت، بۆ ئەوەی CDCی دەرچوو نووسینەکە بگەڕێنێتەوە بۆ سەرچاوە.

## ئاراستەی دەرچوو

`LsnTsoCodec` تۆمەستێکی کاتی پێشکەشکردنی TiKV دەگوازێتەوە بۆ سێ شوێنی PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

ئەم گواستنەوەیە لە 59 بیتە نزمەکەی TSO ڕیزبەندییەکی تەواو دروست دەکات. لە کاتی دەستپێکردندا، بە `assert_commit_ts` تۆمەستە کاتیەکانی دەرەوەی پەنجەرە ڕەت دەکرێنەوە.

`PrimaryKeepalive.wal_end` لە `(min_unflushed_commit_ts - 1) << 1` زیاتر نابێت؛ هارتبیتەکان مامەڵەیەکی هێشتا نەگەیشتوو بە دابەشکراو پشتڕاست ناکەنەوە.

`ReplHandlerSpi` فەرمانەکانی `IDENTIFY_SYSTEM`، `TIMELINE_HISTORY`، `CREATE_REPLICATION_SLOT`، `DROP_REPLICATION_SLOT`، `READ_REPLICATION_SLOT` و `START_REPLICATION ... LOGICAL` دەجێبەجێنێت. `systemid` بە `hash64(pd_cluster_id, keyspace_id)` وەردەگیرێت و ناسنامەی PD ئاشکرا ناکات.

هەڵبژاردەکانی `streaming`، `two_phase` و `messages` لە `START_REPLICATION` بە هەمان شێوە دەچنە ناو `StreamSetup` و ڕەوتی بڵاوکردنەوە. `streaming` پێویستی بە `proto_version`ی لانیکەم 2 هەیە؛ `two_phase`یش پێویستی بە لانیکەم 3 هەیە و دەبێت کاتی دروستکردنی سڵۆت `two_phase` چالاک بووبێت، ئەگەرنا هەڵەی پرۆتۆکۆڵ دەگەڕێتەوە.

دۆخی سڵۆت لە `SYS_REPL_SLOT` دەنووسرێت و epochی کرێکە بە شێوەیەکی یەکئاڕاستە زیاد دەکات. وەرگرتن، پشتڕاستکردنەوە و ئازادکردن هەموویان نووسینی compare-and-putن لەسەر ڕیزە خوێندراوەکان؛ دوو worker ناتوانن هەمان epoch بە یەک کاتدا بەدەست بهێنن. workerی کۆن `LeaseFenced` وەردەگرێت و شوێنی پشتڕاستکراو ناپۆشێتەوە. هەر `StandbyStatusUpdate`ێک بە `confirmed_commit_ts - 1` فەرمانی `SetGCBarrier`ی PD جێبەجێ دەکات و Barrierی GC دادەنێت؛ ناسنامەکە بە پێشگرێکی keyspace وەک `anydb_ks{id}_slot_{id}` دروست دەکرێت.

`SYS_REPL_SNAPSHOT` تۆماری `SNAPSHOT 'export' | 'use' | 'nothing'` لە ئاستی کڵاستەر هەڵدەگرێت؛ هەر `tablesync` workerێک لە هەر coreیەکدا دەتوانێت هەمان `snapshot_ts` بخوێنێتەوە. لە کاتی هەڵگرتنی snapshot، خاڵی سەلامەتیی خزمەتگوزاریی PDیش تۆمار دەکرێت، بۆ ئەوەی پێش تەواوبوونی `COPY`ی سەرەتایی بە GC پاک نەکرێتەوە.

## فریم

`ResolvedHeap` ڕەوتی داتا و ڕووداوەکانی `SYS_META_OBJ` / `SYS_DDL_JOB` بەپێی `(commit_ts, start_ts)` یەک دەخات و دەیانکاتە ڕیزبەندییەکی یەکپارچە.

- `TRUNCATE`ی مۆد A لە تۆمەستە کاتی پێشکەشکردنی خۆیدا `Truncate ('T')` دەنێرێت؛ هەروەها بیتەکانی هەڵبژاردەکانی `CASCADE` و `RESTART IDENTITY`ی دەقەکە لەگەڵ خۆی دەبات، دامەزراوەی کۆنی دەرچووی تۆمار دەکات و کیلی سڕینەوەی دواخراوی `old_scope_id` بلۆک دەکات.
- جۆرە فراوانکراوەکان (`i8..u128`، `vector`) پێش یەکەم `Relation ('R')`ی سەندراو کە پێیان ئاماژە دەکات، `Type ('Y')` دەنێرن.
- `Relation` تەنها نیشانەی کلیل سەرەکیی `0x01` دادەنێت؛ `NOT NULL` و بەهای بنەڕەتی لەلایەن کاتالۆگی دابەشکراوەکەوە دابین دەکرێن.
- `OldValue`ی سارد و ون بە `commit_ts - 1` دووبارە دەپشکنرێت؛ ئەگەر هێشتا ون بوو، هەڵە دەدرێت و هەرگیز نوێکردنەوە وەک زیادکردن هەژمار ناکرێت.
- تۆماری پچڕانی v4، `abort_lsn` / `abort_time`ی 24 بایتی لەگەڵ خۆی دەبات.
- مامەڵەکان ڕیزبەڕیز دروست دەکرێن و لەنێوان هەر ڕیزێکدا ڕیزەی ناردن پاک دەکرێتەوە؛ هەر ڕەوتێک زۆرترین 64 MiB هەڵدەگرێت (`ReplConfig::max_buffer_len`).

## ئاراستەی چوونەژوورەوە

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

`SslMode` هەڵبژاردەکانی `disable`، `allow`، `prefer`، `require`، `verify-ca` و `verify-full` قبوڵ دەکات.

`PgReplSubscriber` بە ڕیز فەرمانەکانی `IDENTIFY_SYSTEM`، `CREATE_REPLICATION_SLOT`، `COPY`ی سەرەتایی و `START_REPLICATION ... (origin 'none', proto_version '4')` جێبەجێ دەکات. `applied_lsn` دوا شوێنی پێشکەشکردنی نووسراو لەسەر دیسک دەدات؛ لایەنی بانگکەر دەتوانێت بەردەوامی پێ بدات و دوای دووبارە پەیوەستبوون بە `resume_from` بگوازێتەوە.

`InboundState` پەیامە وەرگیراوەکان لە `InboundSink` جێبەجێ دەکات. `Origin` نوێترین شوێنی سەرچاوەی سەرەوە تۆمار دەکات و هەڵیدەگرێت؛ `Message` هەڵدەگیرێت بەڵام دۆخ ناگۆڕێت؛ `BeginPrepare` مامەڵەی دوو-قۆناغ دەست پێ دەکات و `Prepare`یش دەیداتە `InboundSink::prepare`. کاتێک بە ستوونی `'u'` دەگات، سەرەتا ڕیزی ئێستای TiKV دەخوێنێتەوە و پاشان بەهای کۆن دەنووسێتەوە؛ هەرگیز بە `NULL` نانووسێت.

هوکەکانی نووسین لەسەر دیسک هەمان کات `session_replication_role = replica` وەردەگرن؛ ئەنژین هەر مامەڵەیەک بە `REPL_INBOUND_SOURCE = 1` نیشانەدار دەکات؛ ئەمەش لەگەڵ `filter_loop`ی دەرچوو بازنەی گەڕانەوەی دوولایەنەیی سفر دروست دەکات.

## سنووری لای دواوە

`ReplBackend` تەنها گرێبەستی هەڵگرتنی داتایە. چینەکانی جێبەجێکردن بە کلایەنتی keyspace، کاشی کاتالۆگ و کلایەنتی PD ئەنجامی دەدەن؛ `pg/repl` لە ژێر `pg/server` هەڵکەوتووە و تەنها پشت بە `pg/spi` دەبەستێت.

`PgReplService`، `ReplHandlerSpi` جێبەجێ دەکات؛ پەیوەندییەکە هێشتا لەلایەن سێرڤەرەوە هەڵدەگیرێت و ئەویش بەپێی پێداویستییەکانی `tablesync`ی PostgreSQL 19، SQL و فەرمانەکانی هاوێنەری تێکەڵ و ڕێنیشاندەدات.

## سنووردارکردنەکان

- فەرمانەکانی کۆپیکردنی فیزیکی (`BASE_BACKUP`، `UPLOAD_MANIFEST`) ڕەت دەکرێنەوە.
- `DELETE` لەسەر تەبڵەکانی `REPLICA IDENTITY NOTHING` ڕەت دەکرێتەوە: `pgoutput` ناتوانێت توپڵی کلیل دابنێت.
- `prefer` سەرەتا TLS بەکاردەهێنێت و تەنها کاتێک سێrvسەر ڕەتکردنەوەی بەرزکردنەوە دەکاتەوە، دەگەڕێتەوە بۆ دەقی سادە؛ `allow` سەرەتا دەقی سادە بەکاردەهێنێت و کاتێک سێrvسەر دەقی سادە ڕەت دەکاتەوە، بە TLS هەوڵی دووبارە دەداتەوە. شکستی ناسنامەدان دووبارە هەوڵ ناداتەوە.
- ئەنژین و دواوە لە یەکتر جیا کراونەتەوە؛ تاقیکردنەوەی ڕوو-بە-ڕووی ئادەپتەری TiKV و کۆنتەینەری PostgreSQL 19، لە چینەی جێگیرکردن و یەکخستنەوەدان.
