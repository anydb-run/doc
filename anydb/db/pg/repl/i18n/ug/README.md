# anydb_pg_repl

Standard PostgreSQL 19 بىلەن TiKV ئوتتۇرىسىدىكى ئىككى يۆنىلىشلىك لوگىكىلىق كۆپەيتىش.

چىقىش يۆنىلىشىدە TiKV CDC نى `pgoutput` v1–v4 قا ئايلاندۇرىدۇ؛ ئۆزگەرتىلمىگەن PostgreSQL 19 تارماق مەنبەسى `anydb` غا بىۋاسىتە `CREATE SUBSCRIPTION` ئىجرا قىلالايدۇ.

كىرىش يۆنىلىشىدە ستاندارت ئاساسىي مەنبەدىن سانلىق مەلۇمات ئىستېمال قىلىنىپ، ئۆزگەرمىگەن TOAST تۈرلىرى ساقلىنىدۇ؛ ھەر بىر يېزىشقا بەلگە قويۇلۇپ، چىقىش CDC سىنىڭ يېزىشلارنى ئاساسىي مەنبەگە قايتۇرۇپ يوللاپ قويۇشىدىن ساقلىنىلىدۇ.

## چىقىش

`LsnTsoCodec` بىر TiKV تەستىقلاش زامانىنى PostgreSQL نىڭ ئۈچ ئورنىغا ماسلاشتۇرىدۇ:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

بۇ ماسلاشتۇرۇش TSO نىڭ تۆۋەنكى 59 بىتلىق قىسمىدا تولۇق تەرتىپ ھاسىل قىلىدۇ. قوزغىتىش ۋاقتىدا `assert_commit_ts` ئارقىلىق دىۋازىن سىرتىدىكى زامانلار رەت قىلىنىدۇ.

`PrimaryKeepalive.wal_end` قىممىتى `(min_unflushed_commit_ts - 1) << 1` دىن ئېشىپ كەتمەيدۇ؛ يۈرەك سوقۇشى تارماق مەنبەگە تېخى يەتمىگەن مامۇرىيەتلەرنى تەستىقلاپ بەرمەيدۇ.

`ReplHandlerSpi` `IDENTIFY_SYSTEM`、`TIMELINE_HISTORY`、`CREATE_REPLICATION_SLOT`、`DROP_REPLICATION_SLOT`、`READ_REPLICATION_SLOT` ۋە `START_REPLICATION ... LOGICAL` نى بىر تەرەپ قىلىدۇ. `systemid` قىممىتى `hash64(pd_cluster_id, keyspace_id)` دىن ئېلىنىدۇ ھەمدە PD سىنىپى ئاشكارىلانمايدۇ.

`START_REPLICATION` نىڭ `streaming`、`two_phase` ۋە `messages` تاللاشلىرى ئۆزگەرتىلمەي `StreamSetup` قا كىرگۈزۈلۈپ، يېيىش ئېقىمىغا چىقىرىلىدۇ. `streaming` ئۈچۈن `proto_version` كەم دېگەندە 2 بولۇشى، `two_phase` ئۈچۈن بولسا كەم دېگەندە 3 بولۇشى ھەمدە ئورۇن يارىتىلغاندا `two_phase` نىڭ قوزغىتىلغان بولۇشى كېرەك؛ بولمىسا پروتوكول خاتالىقى قايتۇرۇلىدۇ.

ئورۇن ھالىتى `SYS_REPL_SLOT` قا يېزىلىدۇ، ئىجارە epoch ى مۇقىم ئۆسىدۇ. ئېلىش، تەستىقلاش ۋە قويۇپ بېرىشنىڭ ھەممىسى ئوقۇلغان قۇرلارغا قارىتا compare-and-put يېزىشىدۇر؛ ئىككى worker بىر epoch نى تەڭ يېڭىپ ئالالمايدۇ. كونا worker `LeaseFenced` نى ئالىدۇ ۋە تەستىقلانغان ئورۇننى قاپلاپ قويمايدۇ. ھەر قېتىملىق `StandbyStatusUpdate` دا `confirmed_commit_ts - 1` ئارقىلىق PD نىڭ `SetGCBarrier` مېتودى چاقىرىلىپ GC Barrier ئورنىتىلىدۇ؛ بۇنىڭ سىنىپى keyspace ئالدىقىسى بار `anydb_ks{id}_slot_{id}` دۇر.

`SYS_REPL_SNAPSHOT` توپلام سەۋىيەسىدە `SNAPSHOT 'export' | 'use' | 'nothing'` خاتىرىلىرىنى ساقلايدۇ؛ ھەر قايسى يادرودىكى `tablesync` worker لىرى بىرلا `snapshot_ts` نى ئوقۇيالايدۇ. سىرتقا snapshot چىقىرىش ۋاقتىدا PD مۇلازىمىتىنىڭ بىخەتەرلىك نۇقتىسىمۇ تىزىمغا ئېلىنىدۇ، بۇ دەسلەپكى `COPY` تاماملانمىغاندا GC تەرىپىدىن يىغىۋېتىلىپ كېتىشىدىن ساقلايدۇ.

## رامكا

`ResolvedHeap` سانلىق مەلۇمات ئېقىمى بىلەن `SYS_META_OBJ` / `SYS_DDL_JOB` ۋەقەلىرىنى `(commit_ts, start_ts)` بويىچە بىر تەرتىپلىك قۇرغا بىرلەشتۈرىدۇ.

- A مودېلىدىكى `TRUNCATE` ئۆزىنىڭ تەستىقلاش زامانىدا `Truncate ('T')` نى چىقىرىدۇ؛ بۇنىڭغا باياننىڭ `CASCADE` ۋە `RESTART IDENTITY` تاللاش بەلگىلىرى قوشۇلىدۇ، ئىشلىتىشتىن چىققان كونا scope تىزىمغا ئېلىنىدۇ ھەمدە `old_scope_id` نىڭ كېچىكتۈرۈلگەن ئۆچۈرۈش ئاچقۇچى توسۇلىدۇ.
- كېڭەيتىلگەن تۈرلەر (`i8..u128`、`vector`) ئۇلارغا مەلۇمات قىلىدىغان تۇنجى `Relation ('R')` دىن ئىلگىرى `Type ('Y')` نى يوللايدۇ.
- `Relation` پەقەت `0x01` ئاساسىي ئاچقۇچ بەلگىسىنىلا بەلگىلەيدۇ؛ `NOT NULL` ۋە كۆڭۈلدىكى قىممەتلەرنى تارماق مەنبە دىرېكتورى تەمىنلەيدۇ.
- سوغۇق يوقىتىلغان `OldValue`، `commit_ts - 1` دە قايتا ئىزدىلىدۇ؛ يەنىلا تاپىلمىسا خاتالىق چىقىرىلىدۇ، يېڭىلانما ھەرگىز كىرگۈزۈش دەپ قارىلىدۇ.
- v4 توختىتىش خاتىرىسى 24 بايتلىق `abort_lsn` / `abort_time` نى ئۆز ئىچىگە ئالىدۇ.
- مامۇرىيەت قۇر سېلىپ چىقىرىلىدۇ، ھەر بىر قۇر ئارىلىقىدا يوللاش نۆۋەت تىزىملىكى بوشىتىلىدۇ؛ بىر يېيىش ئېقىمى ئەڭ كۆپ بولغاندا 64 MiB (`ReplConfig::max_buffer_len`) بوفېرلايدۇ.

## كىرىش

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

`SslMode` `disable`、`allow`、`prefer`、`require`、`verify-ca` ۋە `verify-full` نى قوبۇل قىلىدۇ.

`PgReplSubscriber` تەرتىپ بويىچە `IDENTIFY_SYSTEM`、`CREATE_REPLICATION_SLOT`、دەسلەپكى `COPY` ۋە `START_REPLICATION ... (origin 'none', proto_version '4')` نى ئىجرا قىلىدۇ. `applied_lsn` ئەڭ ئاخىرقى دىسكىغا يېزىلغان تەستىقلاش ئورنىنى بېرىدۇ؛ چاقىرغۇچى ئۇنى ساقلاپ، قايتا ئۇلىنىشتىن كېيىن `resume_from` غا يوللىيالايدۇ.

`InboundState` قوبۇل قىلىنغان ئۇچۇرلارنى `InboundSink` قا قوللىنىدۇ. `Origin` ئەڭ يېڭى يۇقىرى ئېقىم مەنبەسىنىڭ ئورنىنى خاتىرىلەپ ئىستېمال قىلىدۇ، `Message` ئىستېمال قىلىنىدۇ ئەمما ھالەتنى ئۆزگەرتمەيدۇ، `BeginPrepare` ئىككى باسقۇچلۇق مامۇرىيەتنى باشلايدۇ، `Prepare` بولسا ئاندىن `InboundSink::prepare` غا تاپشۇرۇلىدۇ. `'u'` تۈرىگە يولۇققاندا، ئالدى بىلەن TiKV دىكى ھازىرقى قۇر ئوقۇلۇپ، ئەسلى قىممەت قايتا يېزىلىدۇ؛ ھەرگىز `NULL` قىلىپ يېزىلمايدۇ.

دىسكىغا يېزىش قىلىچىسى ھەمبەھەر `session_replication_role = replica` نى قوبۇل قىلغاندا، ماتورىز ھەر بىر مامۇرىيەتكە `REPL_INBOUND_SOURCE = 1` بەلگىسى قويىدۇ؛ بۇ چىقىش يۆنىلىشىدىكى `filter_loop` بىلەن بىرلىكتە ئىككى يۆنىلىشلىك نۆل قايتا ئايلىنىش ھاسىل قىلىدۇ.

## ئارقا تەرەپ چېگراسى

`ReplBackend` بىردىنبىر ساقلاش توختامىدۇر. ئورۇنلاشتۇرۇش قاتلىمى keyspace خېرىدارى، دىرېكتورىيە بوفېرى ۋە PD خېرىدارى ئارقىلىق ئۇنى ئەمەلگە ئاشۇرىدۇ؛ `pg/repl` بولسا `pg/server` نىڭ ئاستىدا بولۇپ، پەقەت `pg/spi` غا تايىنىدۇ.

`PgReplService` `ReplHandlerSpi` نى ئەمەلگە ئاشۇرىدۇ؛ ئۇلىنىش يەنىلا مۇلازىمەتچى تەرەپتە ساقلىنىدۇ ۋە PostgreSQL 19 `tablesync` نىڭ تەلىپى بويىچە SQL بىلەن كۆپەيتىش بۇيرۇقلىرىنى ئارىلاشتۇرۇپ يوللايدۇ.

## چەكلىمىلەر

- فىزىكىلىق كۆپەيتىش بۇيرۇقلىرى (`BASE_BACKUP`، `UPLOAD_MANIFEST`) رەت قىلىنىدۇ.
- `REPLICA IDENTITY NOTHING` بولغان جەدۋەللەردىكى `DELETE` رەت قىلىنىدۇ: `pgoutput` ئاچقۇچ تۈركۈمىنى تەمىنلىيەلمەيدۇ.
- `prefer` ئالدى بىلەن TLS ئارقىلىق ئالاقە قىلىدۇ، پەقەت مۇلازىمەتچى يېڭىلاشنى رەت قىلغاندا تېكىست ھالىتىگە قايتىدۇ؛ `allow` ئالدى بىلەن تېكىست ھالىتىدە ئالاقە قىلىدۇ، مۇلازىمەتچى تېكىست ھالىتىنى رەت قىلغاندا TLS ئارقىلىق قايتا سىنايدۇ. كىرىش مەغلۇپ بولسا قايتا سىنىمايدۇ.
- ماتور بىلەن ئارقا تەرەپ ئۆزئارا ئايرىلغان؛ TiKV ماسلاشتۇرغۇچىسى ۋە PostgreSQL 19 قۇتىسىنىڭ ئۇچتىن-ئۇچقىچە سىنىقى ئورۇنلاشتۇرۇش ۋە بىرلەشتۈرۈش قاتلىمىغا تەۋە.
