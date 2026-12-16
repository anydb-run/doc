# anydb_pg_repl

স্ট্যান্ডার্ড PostgreSQL 19 এবং TiKV-এর মধ্যে দ্বিমুখী লজিক্যাল রিপ্লিকেশন।

আউটবাউন্ড দিকটি TiKV CDC-কে `pgoutput` v1–v4-এ রূপান্তর করে; কোনো পরিবর্তন ছাড়াই PostgreSQL 19 রিপ্লিকা সরাসরি `anydb`-এর বিরুদ্ধে `CREATE SUBSCRIPTION` চালাতে পারে।

ইনবাউন্ড দিকটি একটি স্ট্যান্ডার্ড প্রাইমারি থেকে ডেটা গ্রহণ করে, অপরিবর্তিত TOAST কলাম সংরক্ষণ করে এবং প্রতিটি লেখকে ট্যাগ করে, যাতে আউটবাউন্ড CDC লেখাগুলো প্রাইমারিতে ফিরিয়ে না পাঠায়।

## আউটবাউন্ড

`LsnTsoCodec` একটি TiKV কমিট টাইমস্ট্যাম্পকে তিনটি PostgreSQL পজিশনে মেপ করে:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

এই ম্যাপিং TSO-র নিচের 59 বিটের ওপর একটি মোট ক্রম তৈরি করে। স্টার্টআপের সময় `assert_commit_ts` উইন্ডোর বাইরের টাইমস্ট্যাম্প বাতিল করে দেয়।

`PrimaryKeepalive.wal_end` `(min_unflushed_commit_ts - 1) << 1`-এর বেশি হয় না; হার্টবিট কখনও রিপ্লিকায় পৌঁছানো অপ্রাপ্ত ট্রানজ্যাকশন স্বীকার করে না।

`ReplHandlerSpi` `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` এবং `START_REPLICATION ... LOGICAL` হ্যান্ডল করে। `systemid`-এর মান `hash64(pd_cluster_id, keyspace_id)` সেট করা হয়, যাতে PD আইডেনটিটি প্রকাশ না হয়।

`START_REPLICATION`-এর `streaming`, `two_phase` এবং `messages` অপশনগুলো `StreamSetup` এবং পাবলিশ স্ট্রিমে অক্ষতভাবে পাস হয়। `streaming`-এর জন্য `proto_version` ≥ 2 আবশ্যক; `two_phase`-এর জন্য ≥ 3 এবং স্লট তৈরির সময় `two_phase` সক্রিয় থাকা আবশ্যক, অন্যথায় একটি প্রটোকল এরর রিটার্ন হয়।

স্লট স্টেট `SYS_REPL_SLOT`-এ লেখা হয়; লিজ ইপক মোনোটোনিকভাবে বাড়ে। অধিগ্রহণ, স্বীকৃতি এবং মুক্তির সবগুলোই পূর্বে পড়া রো-এর বিরুদ্ধে কম্পেয়ার-এন্ড-পুট লেখা, তাই দুইটি ওয়ার্কার কখনও একই ইপক একসাথে জিততে পারে না; একটি পুরনো ওয়ার্কার `LeaseFenced` পায় এবং ইতিমধ্যে স্বীকৃত পজিশন ওভরাইট করে না। প্রতিটি `StandbyStatusUpdate` PD `SetGCBarrier`-কে `confirmed_commit_ts - 1`-এর সাথে কল করে একটি GC বারিয়ার স্থাপন করতে, যা keyspace-প্রিফিক্সযুক্ত `anydb_ks{id}_slot_{id}` দ্বারা চিহ্নিত।

`SYS_REPL_SNAPSHOT` ক্লাস্টার-স্তরের `SNAPSHOT 'export' | 'use' | 'nothing'` রেকর্ড সংরক্ষণ করে, যেন যেকোনো কোর-এর `tablesync` ওয়ার্কার একই `snapshot_ts` পড়তে পারে। স্ন্যাপশট এক্সপোর্ট করার সময়, প্রাথমিক `COPY` সম্পন্ন হওয়ার আগে GC দ্বারা পুনরুদ্ধার না হতে PD সার্ভিস সেফ পয়েন্টও নিবন্ধন করা হয়।

## ফ্রেম

`ResolvedHeap` ডেটা স্ট্রিমগুলোকে `SYS_META_OBJ` / `SYS_DDL_JOB` ইভেন্টের সাথে `(commit_ts, start_ts)` অনুযায়ী ক্রমবিন্যস্ত একটি একক সিকোয়েন্সে মার্জ করে।

- মোড A-এর `TRUNCATE` নিজস্ব কমিট টাইমস্ট্যাম্পে `Truncate ('T')` প্রেরণ করে, যেখানে স্টেটমেন্টের `CASCADE` ও `RESTART IDENTITY` অপশন বিটস অন্তর্ভুক্ত থাকে; এটি অবসরপ্রাপ্ত পুরোনো স্কোপগুলো নিবন্ধন করে এবং `old_scope_id`-এর স্থগিত-মূল্যায়ন কীটি দমন করে।
- এক্সটেনশন টাইপগুলো (`i8..u128`, `vector`) প্রথম `Relation ('R')`-এর আগে `Type ('Y')` প্রেরণ করে, যা সেগুলোকে রেফারেন্স করে।
- `Relation` কেবল `0x01` প্রাইমারি-কী ফ্ল্যাগ সেট করে; `NOT NULL` ও ডিফল্ট মানগুলো রেপ্লিকা ক্যাটালগ থেকে প্রদান করা হয়।
- কোল্ড-মিস `OldValue`-কে `commit_ts - 1`-এ খোঁজা হয়; তবুও না পাওয়া গেলে ত্রুটি প্রদর্শিত হয়—আপডেট কখনো ইনসার্ট হিসেবে গণ্য হয় না।
- v4 আবর্ট রেকর্ডগুলো `abort_lsn` / `abort_time`-এর 24 বাইট বহন করে।
- ট্রানজ্যাকশনগুলো সারি অনুসারে প্রেরণ করা হয়; প্রতিটি সারির মধ্যে সেন্ড কিউ ফ্লাশ করা হয়, এবং একটি স্ট্রিম সর্বাধিক 64 MiB (`ReplConfig::max_buffer_len`) বাফার করে।

## ইনবাউন্ড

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

`SslMode`-এ `disable`, `allow`, `prefer`, `require`, `verify-ca` এবং `verify-full` গ্রহণযোগ্য।

`PgReplSubscriber` ক্রমানুসারে `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, প্রাথমিক `COPY` এবং `START_REPLICATION ... (origin 'none', proto_version '4')` নির্বাহ করে। `applied_lsn` সর্বশেষ স্থায়ীভাবে সংরক্ষিত কমিট অবস্থান দেয়, যা কলার পুনরসংযোগের পর `resume_from`-এ পাঠানোর জন্য সংরক্ষণ করতে পারে।

`InboundState` প্রাপ্ত মেসেজগুলো `InboundSink`-এ প্রয়োগ করে। `Origin` সর্বশেষ আপস্ট্রিম উৎসের অবস্থান রেকর্ড করে এবং ব্যবহৃত হয়; `Message` অবস্থা পরিবর্তন না করেই ব্যবহৃত হয়; `BeginPrepare` দ্বিপর্যায় ট্রানজ্যাকশন খোলে, এবং `Prepare` `InboundSink::prepare`-এর কাছে কার্যভার হস্তান্তর করে। `'u'` কলাম পাওয়া গেলে প্রথমে বর্তমান সারিটি TiKV থেকে পড়া হয় এবং মূল মানটি পুনরায় লেখা হয়—এটি কখনোই `NULL` হিসেবে লেখা হয় না।

পারসিস্টেন্স হুকটি `session_replication_role = replica`ও পায়; ইঞ্জিন প্রতিটি ট্রানজ্যাকশনে `REPL_INBOUND_SOURCE = 1` স্ট্যাম্প করে, যা আউটবাউন্ড `filter_loop`-এর সঙ্গে মিলে দ্বিমুখী শূন্য-লুপ তৈরি করে।

## ব্যাকএন্ড সীমানা

`ReplBackend` হলো একমাত্র স্টোরেজ চুক্তি। ডিপ্লয়মেন্ট লেয়ার এটিকে একটি কি-স্পেস ক্লায়েন্ট, একটি ক্যাটালগ ক্যাশ এবং একটি PD ক্লায়েন্ট দিয়ে বাস্তবায়ন করে; `pg/repl` `pg/server`-এর অধীনে অবস্থিত এবং কেবল `pg/spi`-এর ওপর নির্ভরশীল।

`PgReplService` `ReplHandlerSpi` বাস্তবায়ন করে। সংযোগটি সার্ভার-পক্ষ থেকে ধরে রাখা থাকে, যা PostgreSQL 19-এর `tablesync` প্রয়োজনের প্রেক্ষাপটে SQL ও রিপ্লিকেশন কমান্ডগুলোকে মিশিয়ে পথ নির্ধারণ করে।

## সীমাবদ্ধতা

- ভৌত রিপ্লিকেশন কমান্ড (`BASE_BACKUP`, `UPLOAD_MANIFEST`) প্রত্যাখ্যান করা হয়।
- `REPLICA IDENTITY NOTHING` বিশিষ্ট টেবিলে `DELETE` প্রত্যাখ্যান করা হয়: `pgoutput` কী টুপল সরবরাহ করতে সক্ষম নয়।
- `prefer` প্রথমে TLS চেষ্টা করে এবং সার্ভার আপগ্রেড প্রত্যাখ্যান করলে শুধুমাত্র তখন প্লেইনটেক্সটে ফিরে আসে; `allow` প্রথমে প্লেইনটেক্সট চেষ্টা করে এবং সার্ভার প্লেইনটেক্সট প্রত্যাখ্যান করলে TLS-এ পুনরায় চেষ্টা করে। প্রমাণীকরণ ব্যর্থতা পুনরায় চেষ্টা করা হয় না।
- ইঞ্জিনটি ব্যাকএন্ড থেকে বিচ্ছিন্ন; PostgreSQL 19 কন্টেইনারের সাথে TiKV অ্যাডাপ্টরের এন্ড-টু-এন্ড পরীক্ষা ডিপ্লয়মেন্ট এবং ইন্টিগ্রেশন স্তরের অন্তর্ভুক্ত।
