# anydb_pg_repl

মানক PostgreSQL 19 এবং TiKV-এর মধ্যে দ্বিমুখী লজিক্যাল রেপ্লিকেশন।

আউটবাউন্ড দিকে TiKV CDC-কে `pgoutput` v1–v4-এ রূপান্তর করা হয়; অপরিবর্তিত PostgreSQL 19 স্ট্যান্ডবাই সরাসরি `anydb`-এর ওপর `CREATE SUBSCRIPTION` চালাতে পারে।

ইনবাউন্ড দিকে মানক প্রাইমারি ডেটাবেস থেকে ডেটা গ্রহণ করে অপরিবর্তিত TOAST কলামগুলো বজায় রাখা হয় এবং প্রতিটি রাইটকে ট্যাগ করা হয়, যাতে আউটবাউন্ড CDC সেই রাইটগুলো আবার প্রাইমারি ডেটাবেসে ফেরত পাঠায় না।

## আউটবাউন্ড

`LsnTsoCodec` একটি TiKV কমিট টাইমস্ট্যাম্পকে PostgreSQL-এর তিনটি অবস্থানে ম্যাপ করে:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

এই ম্যাপিং TSO-র নিম্ন 59টি বিটে একটি সম্পূর্ণ ক্রম তৈরি করে। স্টার্টআপের সময় `assert_commit_ts` ব্যবহার করে উইন্ডোর বাইরের টাইমস্ট্যাম্প প্রত্যাখ্যান করা হয়।

`PrimaryKeepalive.wal_end` কখনো `(min_unflushed_commit_ts - 1) << 1`-এর বেশি হয় না; ফলে হার্টবিট সেই ট্রানজ্যাকশনগুলোকে নিশ্চিত করে না, যেগুলো এখনো স্ট্যান্ডবাইতে পৌঁছায়নি।

`ReplHandlerSpi` `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` এবং `START_REPLICATION ... LOGICAL` প্রক্রিয়াকরণ করে। `systemid` হিসেবে `hash64(pd_cluster_id, keyspace_id)` নেওয়া হয়, ফলে PD আইডি প্রকাশ পায় না।

`START_REPLICATION`-এর `streaming`, `two_phase` এবং `messages` অপশনগুলো অপরিবর্তিতভাবে `StreamSetup`-এ পাঠানো হয় এবং পাবলিশিং স্ট্রিমে প্রবেশ করে। `streaming`-এর জন্য `proto_version` অন্তত 2, আর `two_phase`-এর জন্য অন্তত 3 হতে হবে; পাশাপাশি স্লট তৈরির সময় `two_phase` সক্ষম করা থাকতে হবে। অন্যথায় প্রোটোকল ত্রুটি ফেরত পাঠানো হয়।

স্লটের অবস্থা `SYS_REPL_SLOT`-এ লেখা হয় এবং লিজের epoch একচেটিয়াভাবে বৃদ্ধি পায়। স্লট অর্জন, নিশ্চিতকরণ এবং মুক্ত করা—সবই পড়া হয়ে যাওয়া রো-এর ওপর compare-and-put লেখা হিসেবে সম্পন্ন হয়; তাই দুটি worker একই epoch একসঙ্গে জিততে পারে না। পুরোনো worker-কে `LeaseFenced` পাঠানো হয় এবং নিশ্চিত করা অবস্থান ওভাররাইট হয় না। প্রতিটি `StandbyStatusUpdate`-এ `confirmed_commit_ts - 1` ব্যবহার করে PD-তে `SetGCBarrier` কল করে একটি GC Barrier স্থাপন করা হয়; এর আইডি হলো keyspace প্রিফিক্সসহ `anydb_ks{id}_slot_{id}`।

`SYS_REPL_SNAPSHOT` ক্লাস্টার-স্তরে `SNAPSHOT 'export' | 'use' | 'nothing'`-এর রেকর্ড সংরক্ষণ করে; যে কোনো কোরের `tablesync` worker একই `snapshot_ts` পড়তে পারে। স্ন্যাপশট এক্সপোর্টের সময় PD সার্ভিসের সিকিউরিটি পয়েন্টও নিবন্ধন করা হয়, যাতে প্রাথমিক `COPY` সম্পন্ন হওয়ার আগে সেগুলো GC দ্বারা অপসারণ না হয়।

## ফ্রেম

`ResolvedHeap` ডেটা স্ট্রিম এবং `SYS_META_OBJ` / `SYS_DDL_JOB` ইভেন্টগুলোকে `(commit_ts, start_ts)` অনুযায়ী একটি ক্রমবদ্ধ স্ট্রিমে একত্র করে।

- মোড A-তে `TRUNCATE` নিজের কমিট টাইমস্ট্যাম্পে `Truncate ('T')` পাঠায়; সঙ্গে স্টেটমেন্টের `CASCADE` এবং `RESTART IDENTITY` অপশনের বিটগুলো পাঠানো হয়, অবসরপ্রাপ্ত পুরোনো স্কোপ নিবন্ধন করা হয় এবং `old_scope_id`-এর বিলম্বিত ডিলিট কিগুলো ব্লক করা হয়।
- এক্সটেনশন টাইপগুলো (`i8..u128`, `vector`) সেগুলোর প্রথম উল্লেখকারী `Relation ('R')` পাঠানোর আগে `Type ('Y')` পাঠায়।
- `Relation` শুধু `0x01` প্রাইমারি কি ফ্ল্যাগ সেট করে; `NOT NULL` এবং ডিফল্ট মান স্ট্যান্ডবাই ডিরেক্টরি থেকে প্রদান করা হয়।
- কোল্ড মিসের ক্ষেত্রে `OldValue`-কে `commit_ts - 1`-এ পুনরায় খোঁজা হয়; তখনো না পাওয়া গেলে ত্রুটি দেওয়া হয় এবং আপডেটকে কখনো ইনসার্ট হিসেবে গণ্য করা হয় না।
- v4-এর অ্যাবর্ট রেকর্ডে 24 বাইটের `abort_lsn` / `abort_time` থাকে।
- ট্রানজ্যাকশনগুলো লাইন-অনুসারে উৎপন্ন হয়; প্রতিটি লাইনের পর সেন্ড কিউ খালি করা হয়। একটি স্ট্রিম সর্বাধিক 64 MiB (`ReplConfig::max_buffer_len`) বাফার করতে পারে।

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

`SslMode` `disable`, `allow`, `prefer`, `require`, `verify-ca` এবং `verify-full` গ্রহণ করে।

`PgReplSubscriber` পর্যায়ক্রমে `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, প্রাথমিক `COPY` এবং `START_REPLICATION ... (origin 'none', proto_version '4')` সম্পন্ন করে। `applied_lsn` শেষ ডিস্ক-লেখা কমিট অবস্থান দেয়; কলার এটি স্থায়ীভাবে সংরক্ষণ করে পুনরসংযোগের পর `resume_from`-এ পাঠাতে পারে।

`InboundState` প্রাপ্ত মেসেজগুলো `InboundSink`-এ প্রয়োগ করে। `Origin` সর্বশেষ আপস্ট্রিম উৎসের অবস্থান রেকর্ড করে এবং সেগুলো কনজ্যুম করে; `Message` কনজ্যুম হলেও অবস্থা পরিবর্তন করে না; `BeginPrepare` দ্বিপর্যায় ট্রানজ্যাকশন শুরু করে, আর `Prepare` পরে `InboundSink::prepare`-কে হস্তান্তর করে। `'u'` কলমের মুখোমুখি হলে প্রথমে TiKV-এর বর্তমান রো পড়ে তারপর মূল মানটি ফেরত লেখা হয়; কখনোই `NULL` লেখা হয় না।

ডিস্ক-লেখা হুক একই সঙ্গে `session_replication_role = replica` পেলে ইঞ্জিন প্রতিটি ট্রানজ্যাকশনে `REPL_INBOUND_SOURCE = 1` ট্যাগ দেয়; এটি আউটবাউন্ড `filter_loop`-এর সঙ্গে মিলে দ্বিমুখী শূন্য-লুপ তৈরি করে।

## ব্যাকএন্ড সীমানা

`ReplBackend` হলো একমাত্র স্টোরেজ কন্ট্র্যাক্ট। ডিপ্লয়মেন্ট স্তরে keyspace ক্লায়েন্ট, ডিরেক্টরি ক্যাশ এবং PD ক্লায়েন্ট ব্যবহার করে এটি বাস্তবায়ন করা হয়; `pg/repl` `pg/server`-এর নিচে অবস্থিত এবং শুধু `pg/spi`-এর ওপর নির্ভরশীল।

`PgReplService` `ReplHandlerSpi` বাস্তবায়ন করে। সংযোগটি এখনো সার্ভারের অধীনে থাকে এবং PostgreSQL 19-এর `tablesync`-এর প্রয়োজন অনুযায়ী এটি SQL ও রেপ্লিকেশন নির্দেশ মিশিয়ে রুট করে।

## সীমাবদ্ধতা

- ফিজিক্যাল রিপ্লিকেশন ইনস্ট্রাকশন (`BASE_BACKUP`, `UPLOAD_MANIFEST`) প্রত্যাখ্যান করা হয়।
- `REPLICA IDENTITY NOTHING` টেবিলে `DELETE` প্রত্যাখ্যান করা হয়: `pgoutput` কী-টুপল সরবরাহ করতে পারে না।
- `prefer` প্রথমে TLS ব্যবহার করে, শুধুমাত্র সার্ভার আপগ্রেড প্রত্যাখ্যান করলে প্লেইনটেক্সটে ফিরে যায়; `allow` প্রথমে প্লেইনটেক্সট ব্যবহার করে, সার্ভার প্লেইনটেক্সট প্রত্যাখ্যান করলে TLS দিয়ে পুনঃচেষ্টা করে। সনাক্তকরণ ব্যর্থ হলে পুনঃচেষ্টা করা হয় না।
- ইঞ্জিন ও ব্যাকএন্ড পরস্পর থেকে স্বাধীন; TiKV অ্যাডাপ্টার এবং PostgreSQL 19 কন্টেইনারের এন্ড-টু-এন্ড পরীক্ষা ডিপ্লয়মেন্ট ও ইন্টিগ্রেশন স্তরের অন্তর্ভুক্ত।
