# anydb_pg_repl

በመደበኛው PostgreSQL 19 እና TiKV መካከል ያለ የሁለት-አቅጣጫ ሎጂካዊ ሪፕሊኬሽን።

የወደ-ውጭ አቅጣጫው TiKV CDCን ወደ `pgoutput` v1–v4 ይለውጣል፤ ምንም ለውጥ ሳይደረግበት ማቆየው PostgreSQL 19 ራፒሊካ በቀጥታ በ`anydb` ላይ `CREATE SUBSCRIPTION`ን ማስፈጸም ይችላል።

የወደ-ውስጥ አቅጣጫው መደበኛውን ፕራይመሪ ዳታቤዝ ይፈጽማል፣ ሳይለወጡ የቀሩትን TOAST ኮሎሞች ይጠብቃል፣ እንዲሁም ለእያንዳንዱ ጽሑፍ መለያ ይጨምራል፣ ይህም የወደ-ውጭ CDC ጽሑፉን ወደ ፕራይመሪ እንዳያስመልሰው ይከላከላል።

## ወደ ውጭ

`LsnTsoCodec` አንድን የTiKV ኮሚት ጊዜ-ታምፕ ወደ ሦስት የPostgreSQL ቦታዎች ይመድባል፦

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

ይህ መመደብ በTSO ዝቅተኛዎቹ 59 ቢቶች ላይ ሙሉ ቅደም-ተከተል ይፈጥራል። በመጀመሪያ ጊዜ `assert_commit_ts` ከመስኮቱ ውጭ ያሉትን ጊዜ-ታምፖችን ይግድባል።

`PrimaryKeepalive.wal_end` ከ `(min_unflushed_commit_ts - 1) << 1` አይበልጥም፤ ሂት-ቢቶችም ገና ወደ ራፒሊካው ያልደረሰውን ትራንዚክሽን አያረጋግጡም።

`ReplHandlerSpi` የ `IDENTIFY_SYSTEM`፣ `TIMELINE_HISTORY`፣ `CREATE_REPLICATION_SLOT`፣ `DROP_REPLICATION_SLOT`፣ `READ_REPLICATION_SLOT` እና `START_REPLICATION ... LOGICAL`ን ይደግፋል። `systemid` `hash64(pd_cluster_id, keyspace_id)`ን ይወሰዳል፣ የPD መለያንም አይጋራም።

`START_REPLICATION` የ `streaming`፣ `two_phase` እና `messages` አማራጮች ምንም ሳይለወጡ ወደ `StreamSetup` እና ወደ ፕብሊኬሽን ፍሰት ይገቡ። `streaming` ቢያንስ `proto_version` 2 እንዲሆን ይጠይቃል፣ `two_phase` ደግሞ ቢያንስ 3 እንዲሆን እና ስሎቱ በተፈጠረበት ጊዜ `two_phase` እንዲነቃ የተሰራ እንዲሆን ይጠይቃል፤ ካልሆነ የፕሮቶኮል ስህተት ይመለሳል።

የስሎት ሁኔታ `SYS_REPL_SLOT` ውስጥ ይጻፋል፣ የኪራይ ኢፖክም በቀጣይነት ይጨምራል። ማግኘት፣ ማረጋገጥ እና ማስለቀቅ ሁሉም በተነበበው ረድፍ ላይ compare-and-put ጽሑፎች ናቸው፤ ሁለት ወርከሮች በአንድ ጊዜ ተመሳሳይ ኢፖክን ማሸነፍ አይችሉም። የቆየው ወርከር `LeaseFenced` ይቀበላል፣ የተረጋገጠውን ቦታም አይተካም። እያንዳንዱ `StandbyStatusUpdate` በ `confirmed_commit_ts - 1` ላይ PD `SetGCBarrier`ን ጠይቆ GC Barrier ይጫናል፤ መለያውም ከ keyspace ፕሬፊክስ ጋር `anydb_ks{id}_slot_{id}` ነው።

`SYS_REPL_SNAPSHOT` በክላስተር ደረጃ የ `SNAPSHOT 'export' | 'use' | 'nothing'` መዝገብን ይቀምጣል፤ በማንኛውም ኮር ላይ ያለው `tablesync` ወርከር ተመሳሳይ `snapshot_ts`ን ማንበብ ይችላል። ስናፕሾትን ሲያውጥ የPD አገልጋይ ደህንነት ነጥብንም ይመዘግባል፤ ይህም መነሻው `COPY` ሳይጠናቀቅ በGC እንዳይወገድ ይከላከላል።

## ፍሬሞች

`ResolvedHeap` የዳታ ፍሰቱን እና የ `SYS_META_OBJ` / `SYS_DDL_JOB` ኢቨንቶችን በ `(commit_ts, start_ts)` መሠረት ወደ አንድ ቅደም-ተከተል ይዋህዳል።

- በሞድ A ውስጥ `TRUNCATE` በራሱ የኮሚት ጊዜ-ታምፕ `Truncate ('T')`ን ይልካል፤ የቃሉን `CASCADE` እና `RESTART IDENTITY` አማራጭ ቢቶችን ይሸፍናል፣ የተቆራረቡትን ሴኮፖች ይመዘግባል፣ እንዲሁም የ `old_scope_id`ን ዘግይተው የሚወገዱ ቁልፎችን ይጠብቃል።
- የተስፋፉ ዓይነቶች (`i8..u128`፣ `vector`) ከሚያጋጥማቸው የመጀመሪያ `Relation ('R')` በፊት `Type ('Y')`ን ይልካሉ።
- `Relation` የ `0x01`ን ቀዳሚ ቁልፍ ምልክት ብቻ ይቀምጣል፤ `NOT NULL` እና የነበረ ክፍት ዋጋዎች የራፒሊካውን ካታሎግ ከሚሰጣቸው ናቸው።
- በቀዝቃዛ ጊዜ ላይ የጎደለው `OldValue` በ `commit_ts - 1` ላይ ይፈለጋል፤ አሁንም ካልተገኘ ስህተት ይወጣል፣ ምምውንም ፈጽሞ እንደ መቀየሪያ ሳይሆን እንደ ግማሽ አይቆጥርም።
- v4 የማቋረጫ መዝገቦች 24 ባይቶችን የሚይዙ `abort_lsn` / `abort_time` አሏቸው።
- ትራንዚክሽኖች በየረድፉ ይመነጫሉ፤ በእያንዳንዱ ረድፍ መካከል የልኬት ተራው ይጣላል፣ አንድ ፍሰትም ቢበዛ 64 MiB (`ReplConfig::max_buffer_len`) ይቀምጣል።

## ወደ ውስጥ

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

`SslMode` `disable`፣ `allow`፣ `prefer`፣ `require`፣ `verify-ca` እና `verify-full`ን ይቀበላል።

`PgReplSubscriber` በቅደም-ተከተል `IDENTIFY_SYSTEM`፣ `CREATE_REPLICATION_SLOT`፣ መነሻውን `COPY` እና `START_REPLICATION ... (origin 'none', proto_version '4')`ን ያከናውናል። `applied_lsn` በዲስክ ላይ የተጻፈውን የመጨረሻ የኮሚት ቦታ ይሰጣል፤ ጠያቂውም ይዘው በመልሶ መገናኘት በኋላ ወደ `resume_from` ሊላከው ይችላል።

`InboundState` የተቀበለውን መልእክት ወደ `InboundSink` ይተገብራል። `Origin` የቅርቡን የላይኛው ምንጭ ቦታ ይመዘግባል እና ይፈጽማል፣ `Message` ይፈጸማል ግን ሁኔታውን አይለውጥም፣ `BeginPrepare` ሁለት-ደረጃ ትራንዚክሽንን ይጀምራል፣ `Prepare` ደግሞ ወደ `InboundSink::prepare` ይላካል። `'u'` ኮሎም ሲገኝ መጀመሪያ የTiKVን የአሁኑን ረድፍ ያንብባል፣ ከዚያም የነበረውን እሴት ወደዚያው ይመልሳል፤ ፈጽሞ `NULL` አይጽፍም።

የዲስክ-ጽሑፍ ማስተላለፊያ `session_replication_role = replica`ንም በአንድ ጊዜ ይቀበላል፤ ኢንጂኑም ለእያንዳንዱ ትራንዚክሽን `REPL_INBOUND_SOURCE = 1` ይለጥፋል፤ ይህም ከወደ-ውጭ `filter_loop` ጋር ተባብሮ የሁለት-አቅጣጫ ዜሮ-ሉፕ ይፈጥራል።

## የኋላ-ክፍል ወሰን

`ReplBackend` ብቸኛው የማከማቻ ውሉ ነው። የዝግጅት ንብርብሩ keyspace ክላይንት፣ የካታሎግ ካሽ እና PD ክላይንትን በመጠቀም ይተገብረዋል፤ `pg/repl` ደግሞ ከ `pg/server` በታች ሲሆን `pg/spi`ን ብቻ ይመረኮዛል።

`PgReplService` `ReplHandlerSpi`ን ይተገብራል፤ ግንኙነቱን አሁንም ሰርቨሩ ይይዛል፣ እሱም በPostgreSQL 19 `tablesync` መስፈርት መሠረት SQLን እና የሪፕሊኬሽን ትእዛዞችን በማጣመር ይመራል።

## ገደቦች

- ፊዚካዊ ኮፒ ትእዛዞችን (`BASE_BACKUP`፣ `UPLOAD_MANIFEST`) ውድቅ ያድርጉ።
- `REPLICA IDENTITY NOTHING` ከሆነ ሰንጠረዥ ላይ `DELETE` ይውደቃል፦ `pgoutput` የቁልፍ ቱፕልን ሊያቀርብ አይችልም።
- `prefer` መጀመሪያ TLSን ይጠቀማል፣ አገልጋዩ ማሻሻያን ሲውድቅ ብቻ ወደ ግልጽ ጽሑፍ ይመለሳል፤ `allow` ደግሞ መጀመሪያ ግልጽ ጽሑፍን ይጠቀማል፣ አገልጋዩ ግልጽ ጽሑፍን ሲውድቅ በTLS ዳግም ይሞክራል። የማረጋገጫ ስህተት ዳግም አይሞክርም።
- ኢንጂኑ ከባክ-ኧንድ ጋር የተነጠለ ነው፤ የTiKV አዳፕተር እና የPostgreSQL 19 ኮንቴይነር ከጫፍ እስከ ጫፍ ሙከራዎች የመዝገቢያና የመዋሃድ ንብርብር ናቸው።
