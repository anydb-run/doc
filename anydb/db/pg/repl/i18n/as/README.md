# anydb_pg_repl

মানক PostgreSQL 19 আৰু TiKV-ৰ মাজৰ দ্বিমুখী লজিকেল ৰেপ্লিকেচন।

বাহিৰমুখী দিশত TiKV CDC-ক `pgoutput` v1–v4-লৈ ৰূপান্তৰ কৰা হয়; অপরিৱৰ্তিত PostgreSQL 19 স্লেভে পোনপটীয়াকৈ `anydb`-ত `CREATE SUBSCRIPTION` চলাব পাৰে।

ভিতৰমুখী দিশে মানক মূল ডেটাবেছৰ ডেটা গ্ৰহণ কৰে, অপরিৱৰ্তিত TOAST কলমবোৰ ৰাখে আৰু প্ৰতিটো ৰাইটক টেগ কৰে, যাতে বাহিৰমুখী CDC-এ সেই ৰাইটবোৰ পুনৰ মূল ডেটাবেছলৈ পঠিয়াই নিদিয়ে।

## বাহিৰমুখী

`LsnTsoCodec`-এ এটা TiKV কমিট টাইমষ্টেম্পক তিনিটা PostgreSQL পজিচনলৈ মেপ কৰে:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

এই মেপিংটোৱে TSO-ৰ নিম্ন 59টা বিটত এটা সম্পূৰ্ণ ক্ৰম সৃষ্টি কৰে। আৰম্ভণিৰ সময়ত `assert_commit_ts`-এ উইণ্ডোৰ বাহিৰৰ টাইমষ্টেম্প প্ৰত্যাখ্যান কৰে।

`PrimaryKeepalive.wal_end`-এ `(min_unflushed_commit_ts - 1) << 1`-ক অতিক্ৰম নকৰে; হাৰ্টবিটে স্লেভলৈ এতিয়াও নপোৱা ট্ৰেঞ্জেকচন প্ৰমাণিত নকৰে।

`ReplHandlerSpi`-এ `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` আৰু `START_REPLICATION ... LOGICAL` প্ৰক্ৰিয়াকৰণ কৰে। `systemid`-এ `hash64(pd_cluster_id, keyspace_id)` গ্ৰহণ কৰে আৰু PD পৰিচয় প্ৰকাশ নকৰে।

`START_REPLICATION`-ৰ `streaming`, `two_phase` আৰু `messages` অপচনবোৰ যেনেকৈ আছে তেনেকৈ `StreamSetup` আৰু পাব্লিছিং ষ্ট্ৰীমত প্ৰৱেশ কৰে। `streaming`-ৰ বাবে `proto_version` অন্ততঃ 2 হ'ব লাগে; `two_phase`-ৰ বাবে অন্ততঃ 3 হ'ব লাগে আৰু স্লট সৃষ্টিৰ সময়ত `two_phase` সক্ৰিয় কৰা থাকিব লাগে, নহ'লে প্ৰ'ট'কল ত্ৰুটি ঘূৰাই দিয়া হয়।

স্লটৰ অৱস্থা `SYS_REPL_SLOT`-ত লিখা হয় আৰু লিজৰ epoch একঘাতভাৱে বৃদ্ধি পায়। লাভ কৰা, প্ৰমাণ কৰা আৰু মুক্ত কৰা—তিনিওটা কাৰ্যই পঢ়া হোৱা ৰ'তীৰ ওপৰত compare-and-put ৰাইট কৰে; দুটা worker-এ একে epoch একেলগে জিকিব নোৱাৰে। পুৰণি worker-এ `LeaseFenced` পায় আৰু ইয়াই প্ৰমাণিত পজিচন ওভৰৰাইট নকৰে। প্ৰতিটো `StandbyStatusUpdate`-এ `confirmed_commit_ts - 1` ব্যৱহাৰ কৰি PD-ৰ `SetGCBarrier` কল কৰি এটা GC Barrier স্থাপন কৰে; ইয়াৰ পৰিচয় হৈছে keyspace প্ৰিফিক্সযুক্ত `anydb_ks{id}_slot_{id}`।

`SYS_REPL_SNAPSHOT`-এ ক্লাষ্টাৰ-স্তৰত `SNAPSHOT 'export' | 'use' | 'nothing'`-ৰ ৰেকৰ্ড সংৰক্ষণ কৰে; যিকোনো কোৰৰ `tablesync` worker-এ একে `snapshot_ts` পঢ়িব পাৰে। স্নেপশট এক্সপ'ৰ্ট কৰাৰ সময়ত PD ছাৰ্ভিচৰ ছেফপইণ্টো ৰেজিষ্টাৰ কৰা হয়, যাতে প্ৰাৰম্ভিক `COPY` সম্পূৰ্ণ হোৱাৰ আগতেই ইয়াক GC-এ পুনৰুদ্ধাৰ নকৰে।

## ফ্ৰেম

`ResolvedHeap`-এ ডেটা ষ্ট্ৰীম আৰু `SYS_META_OBJ` / `SYS_DDL_JOB` ইভেণ্টবোৰ `(commit_ts, start_ts)` অনুসৰি একেটা ক্ৰমিক ষ্ট্ৰীমত একত্ৰিত কৰে।

- মডেল A-ৰ `TRUNCATE`-এ নিজৰ কমিট টাইমষ্টেম্পত `Truncate ('T')` পঠিয়ায়; ই কোৱাৰীৰ `CASCADE` আৰু `RESTART IDENTITY` অপচন বিটসমূহ সংলগ্ন কৰে, অবসৰপ্ৰাপ্ত পুৰণি স্কোপ ৰেজিষ্টাৰ কৰে আৰু `old_scope_id`-ৰ বিলম্বিত ডিলিট কী ব্লক কৰে।
- এক্সটেণ্ডেড টাইপসমূহ (`i8..u128`, `vector`) সেইবোৰ উল্লেখ কৰা প্ৰথম `Relation ('R')` ৰ'তীৰ আগতে `Type ('Y')` পঠিয়ায়।
- `Relation`-এ কেৱল `0x01` প্ৰাইমেৰী কী ফ্লেগ সেট কৰে; `NOT NULL` আৰু ডিফল্ট মান স্লেভ ডাইৰেক্টৰীৰ পৰা প্ৰদান কৰা হয়।
- কল্ড মিছৰ `OldValue`-ক `commit_ts - 1`-ত পুনৰ সন্ধান কৰা হয়; তথাপিও নাপালে ত্ৰুটি দিয়া হয় আৰু আপডেটক কেতিয়াও ইনছাৰ্ট হিচাপে গণ্য নকৰা হয়।
- v4-ৰ এবৰ্ট ৰেকৰ্ডত 24 বাইটৰ `abort_lsn` / `abort_time` থাকে।
- ট্ৰেঞ্জেকচনে ৰ'তী অনুসৰি আউটপুট দিয়ে আৰু প্ৰতিটো ৰ'তীৰ মাজত ছেণ্ড কিউ খালী কৰা হয়; এটা ষ্ট্ৰীমে সৰ্বাধিক 64 MiB (`ReplConfig::max_buffer_len`) বাফাৰ কৰিব পাৰে।

## ভিতৰমুখী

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

`SslMode`-এ `disable`, `allow`, `prefer`, `require`, `verify-ca` আৰু `verify-full` গ্ৰহণ কৰে।

`PgReplSubscriber`-এ ক্ৰমে `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, প্ৰাৰম্ভিক `COPY` আৰু `START_REPLICATION ... (origin 'none', proto_version '4')` সম্পন্ন কৰে। `applied_lsn`-এ শেষ ডিস্ক-লিখিত কমিট পজিচন দিয়ে; কলাৰে ইয়াক ডিউৰেবলভাৱে সংৰক্ষণ কৰি পুনৰ সংযোগৰ পিছত `resume_from`-লৈ পাঠাব পাৰে।

`InboundState`-এ প্ৰাপ্ত মেছেজবোৰ `InboundSink`-ত প্ৰয়োগ কৰে। `Origin`-এ শেহতীয়া আপষ্ট্ৰিম উৎসৰ পজিচন ৰেকৰ্ড কৰি সেয়া গ্ৰহণ কৰে; `Message` গ্ৰহণ কৰা হয় কিন্তু অৱস্থা সলনি নকৰে; `BeginPrepare`-এ দ্বি-পৰ্যায়ৰ ট্ৰেঞ্জেকচন আৰম্ভ কৰে আৰু `Prepare`-এ পিছত ইয়াক `InboundSink::prepare`-লৈ পঠিয়ায়। `'u'` কলম পোৱা গ'লে প্ৰথমে TiKV-ৰ বৰ্তমানৰ ৰ'তী পঢ়ি মূল মানটো পুনৰ লিখা হয়; ইয়াক কেতিয়াও `NULL` কৰি লিখা নহয়।

ডিস্ক-লিখা হুকে একে সময়তে `session_replication_role = replica` পায়; ইঞ্জিনে প্ৰতিটো ট্ৰেঞ্জেকচনত `REPL_INBOUND_SOURCE = 1` টেগ লগায়, যিয়ে বাহিৰমুখী `filter_loop`-ৰ সৈতে মিলি দ্বিমুখী জীৰো-লুপ গঠন কৰে।

## বেকএণ্ড সীমা

`ReplBackend` হৈছে একমাত্ৰ ষ্ট'ৰেজ চুক্তি। ডিপ্লয়মেণ্ট স্তৰে keyspace ক্লায়েণ্ট, ডাইৰেক্টৰী কেছ আৰু PD ক্লায়েণ্ট ব্যৱহাৰ কৰি ইয়াৰ কাৰ্যান্বয়ন কৰে; `pg/repl`-টো `pg/server`-ৰ অধীনত থাকে আৰু কেৱল `pg/spi`-ৰ ওপৰত নিৰ্ভৰ কৰে।

`PgReplService`-এ `ReplHandlerSpi` কাৰ্যান্বয়ন কৰে; সংযোগটো এতিয়াও ছাৰ্ভাৰে ধৰি ৰাখে আৰু PostgreSQL 19-ৰ `tablesync`-ৰ প্ৰয়োজন অনুসৰি SQL আৰু ৰেপ্লিকেচন নিৰ্দেশ মিশ্ৰিত ৰুটিং কৰে।

## সীমাবদ্ধতা

- ভৌত প্ৰতিলিপি নিৰ্দেশ (`BASE_BACKUP`, `UPLOAD_MANIFEST`) প্ৰত্যাখ্যান কৰা হয়।
- `REPLICA IDENTITY NOTHING` ব্যৱহাৰ কৰা তালিকাত `DELETE` প্ৰত্যাখ্যান কৰা হয়: `pgoutput`-এ কী টুপল প্ৰদান কৰিব নোৱাৰে।
- `prefer`-এ প্ৰথমে TLS ব্যৱহাৰ কৰে আৰু কেৱল ছাৰ্ভাৰে আপগ্ৰেড প্ৰত্যাখ্যান কৰিলেহে প্লেইনটেক্সটলৈ ঘূৰি যায়; `allow`-এ প্ৰথমে প্লেইনটেক্সট ব্যৱহাৰ কৰে আৰু ছাৰ্ভাৰে প্লেইনটেক্সট প্ৰত্যাখ্যান কৰিলে TLS ব্যৱহাৰ কৰি পুনৰ চেষ্টা কৰে। অনুমোদন বিফল হ’লে পুনৰ চেষ্টা কৰা নহয়।
- ইঞ্জিন আৰু বেকএণ্ড পৰস্পৰৰ পৰা বিচ্ছিন্ন; TiKV এডাপ্টাৰ আৰু PostgreSQL 19 কণ্টেইনাৰৰ প্ৰান্তৰ পৰা প্ৰান্তলৈ পৰীক্ষা ডিপ্লয়মেণ্ট আৰু ইণ্টিগ্ৰেচন স্তৰৰ অন্তৰ্গত।
