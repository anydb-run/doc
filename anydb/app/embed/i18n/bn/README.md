# anydb

`anydb` হলো anydb-এর ইমবেডেড ইঞ্জিন ক্রেট: এটি একই প্রসেসের মধ্যে "একটি Infra/CDC/GC কোর + Nটি SQL ওয়ার্কার কোর" সমন্বয় করে, ক্যাটালগ, এক্সিকিউটর এবং TiKV ক্লায়েন্টকে সরাসরি কল করে, PostgreSQL Wire-এর এনকোড/ডিকোড প্রক্রিয়া এড়িয়ে যায়।

এটি দুই শ্রেণির সমস্যার সমাধান করে:

- অ্যাপ্লিকেশন বা পরীক্ষাগুলোকে নেটওয়ার্ক বা প্রোটোকলের অতিরিক্ত বোঝা ছাড়াই একই প্রসেসের মধ্যে একটি বাস্তব মাল্টি-অর্গ SQL ইঞ্জিন চালানোর প্রয়োজন হয়;
- `anydbd` ডিমনকে একটি পুনঃব্যবহারযোগ্য রানটাইম ভিত্তির প্রয়োজন: কোর নির্বাচন, বাইন্ডিং, কোর-অন্তর্ভুক্ত ইনভ্যালিডেশন ব্রডকাস্ট, বিলিং একত্রীকরণ এবং মসৃণ শাটডাউন—সবই এখানে কেন্দ্রীভূত।

## দ্রুত শুরু

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // ১টি Infra কোর যোগ করে, মোট ৩টি কোর
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance`-এর প্রতিটি থ্রেডে একটি মাত্র ইনস্ট্যান্স স্লট থাকে। পুনরায় তৈরি করলে `Error::DuplicateInstance` ফেরত আসে; প্রথম ইনস্ট্যান্সটি ড্রপ হওয়ার পর নতুন করে তৈরি করা যায়।

## কোর টাইপ

- `AnyDbInstance`: Infra কোর এবং `worker_core_cnt`টি ওয়ার্কার কোরের মালিক; কোর নির্বাচন, ক্রমবদ্ধ CDC ইনভ্যালিডেশন ব্রডকাস্ট, বিলিং এবং নিয়ন্ত্রণ কিউ পরিচালনার দায়িত্বে থাকে।
- `SessionHandle`: বর্তমান রিঅ্যাক্টরের সঙ্গে বাইন্ড করা একটি `!Send` ইমবেডেড SQL হ্যান্ডল। স্টেটমেন্টগুলো `anydb_parser -> anydb_plan -> anydb_exec` পথে নির্বাহিত হয়; ভার্চুয়াল টেবিল `anydb_sysview` দ্বারা তৈরি হয় এবং `EXPLAIN` `anydb_gen` দ্বারা রেন্ডার করা হয়। এটি মাল্টি-টেবিল JOIN, `WHERE`, অ্যাগ্রিগেশন, উইন্ডো ফাংশন, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, স্পষ্ট ট্রানজ্যাকশন এবং সম্প্রসারিত প্রোটোকল প্যারামিটার সমর্থন করে।
- `PgOrgAuth`: `OrgPlane`-এর ভিত্তিতে লগইন রেজোলিউশন এবং কানেকশন অনুমোদন; TLS SNI, `org` প্যারামিটার, `user@org` এবং ডিফল্ট অর্গের ক্রমে রাউটিং করে, এবং `SYS_CONN_LEASE` ব্যবহার করে অর্গ/ডেটাবেস/রোল স্তরে কানেকশন সীমা জারি করে।
- `EmbedSqlSession`: `SqlSessionSpi` বাস্তবায়ন করে, যা `pg/server`-কে PG Wire কানেকশনের মাধ্যমে সরাসরি এটি পরিচালনা করতে দেয়।
- `EmbedReplBackend`: `pg/repl`-এর `ReplBackend` বাস্তবায়ন করে; স্লট এবং স্ন্যাপশট ওয়াটারমার্কের জন্য আশাবাদী Percolator ট্রানজ্যাকশন ব্যবহার করে অ্যাটমিক compare-and-put সম্পন্ন করে, আর পরিবর্তন স্ট্রিমটি একই কিইস্পেসের CDC থেকে পাওয়া যায়।
- `UsageFlushMsg`: `hio::chan`-এর মাধ্যমে ওয়ার্কার কোরগুলো থেকে Infra কোরে পাঠানো একটি `Copy` বিলিং স্লাইস।

## ফিচার গেট

`pg` ফিচার পূর্ণাঙ্গ SQL এক্সিকিউশন চেইন, Tier-2, ফুল-টেক্সট সার্চ এবং পার্টিশনিং সক্ষমতা সক্রিয় করে, এতে `sql/*`, `anydb_fts`, এবং `anydb_partition`-এর মতো নির্ভরতাগুলো সংযুক্ত হয়; `mariadb`, `oracle`, এবং `valkey` বর্তমানে শুধুমাত্র তাদের নিজস্ব `EngineModuleSpi` ডেসক্রিপ্টার রেজিস্টার করে, SQL স্ট্যাক টেনে আনে না।

যখন শুধুমাত্র একটি নন-PostgreSQL ইঞ্জিন প্রয়োজন হয়, তখন `--no-default-features --features valkey` (অথবা `mariadb`, `oracle`) ব্যবহার করুন: তখন এমবেডেড লেয়ার শুধুমাত্র কনফিগারেশন, মডিউল ডেসক্রিপ্টার, রানটাইম মেরিক্স, এবং বিলিং স্লাইস প্রকাশ করে, আর `AnyDbInstance` এবং `EmbedSqlSession`-এর মতো SQL টাইপগুলো কম্পিলেশন থেকে বাদ পড়ে।

## কনফিগারেশন

`AnyDbConfig` কীস্পেস, কোর সিলেকশন, work_mem, TiKV 9 টিউনিং, gRPC কম্প্রেশন, AutoID ক্যাশ, TLS, বিলিং ফ্ল্যাশ, এবং কল্ড-টায়ার প্লেসহোল্ডার সম্বলিত। যখন `pd_endpoint_li` খালি থাকে, তখন একটি ইন-প্রসেস নির্ণায়ক মক ক্লাস্টার ব্যবহৃত হয়; যখন এটি খালি না থাকে, তখন এটি PD-এর সাথে সংযোগ করে, কীস্পেস সুরাহা বা তৈরি করে, স্টোর শনাক্ত করে, এবং একটি প্রকৃত TiKV ক্লায়েন্ট স্থাপন করে।

`tls_mode_explicit` নথিভুক্ত করে যে মোডটি অপারেটর দ্বারা স্পষ্টভাবে উল্লেখ করা হয়েছিল কি না: শুধুমাত্র অনুমিত মোডটি সার্টিফিকেট উপলব্ধ হলে `allow`-তে উন্নীত হয়, অথচ একটি স্পষ্ট `disabled` অপরিবর্তিত থাকে। `auto_create_keyspace` নিয়ন্ত্রণ করে যে কীস্পেস অনুপস্থিত থাকলে সেটি তৈরি করা হবে কি না।

মূল সীমাবদ্ধতা:

- `default_org_timeout` শুধুমাত্র `CREATE ORG`-এর তৈরির সময়ের টেমপ্লেট; ডিফল্ট `0`-এর অর্থ হলো কোনো সীমা নেই। রানটাইমে কোনো বৈশ্বিক টাইমআউটের কঠোর সীমা নেই।
- সেশন টাইমআউট নির্ণয় করা হয় অর্গ, ডেটাবেস, রোল, এবং সেশন স্তরে নন-জিরো সর্বনিম্ন মান ধরে নিয়ে; `SET ... = 0` অথবা অতিরিক্ত বড় মান কোনো নন-জিরো উপরের স্তরের সীমা অতিক্রম করতে পারে না।
- `autoid` ডিফল্ট: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`।
- `cold_store` ডিফল্টভাবে `None`।

## স্টেটমেন্ট সম্পাদনের অর্থবিদ্যা

- একটি `SimpleQuery`-তে একাধিক statement থাকতে পারে: `execute_simple` parser-এর নির্ধারিত সীমানায় সেগুলো একটার পর একটা সম্পাদন করে, প্রতিটি statement-এর আউটপুট রিটার্ন করে, এবং প্রথম ব্যর্থতায় থেমে যায়। একটি explicit transaction-এর ভেতর কোনো ব্যর্থতা হলে বর্তমান transaction rollback হয়ে `Failed` স্টেটে প্রবেশ করে। `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` বর্তমান transaction-এর মধ্যে savepoint depth বজায় রাখে; transaction-এর বাইরে এগুলো ব্যবহার করলে `25P01` রিটার্ন হয়। `BEGIN ISOLATION LEVEL ...` অনুরোধকৃত isolation level-এ transaction শুরু করে; serializable transaction-এ write-skew commit-এর সময় predicate validation দ্বারা প্রত্যাখ্যাত হয় এবং `40001` রিটার্ন করে।
- একটি pending Portal প্রথম `Execute`-এ সমস্ত row materialize করে এবং cache করে; পরবর্তী `Execute` কল শুধু offset অনুযায়ী slice করে এবং DML replay করে না। Timeout binding-এর আগে পরীক্ষা করা হয়।
- Data-modifying CTE প্রথমে `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` সম্পাদন করে, রিটার্ন করা row গুলোকে একটি `VALUES` relation-এ materialize করে, এবং তারপর মূল statement সম্পাদন করে; `RETURNING` ছাড়া modifying CTE সমর্থিত নয়। Implicit transaction-এর অধীনে পুরো statement একই transaction-এ commit হয়।
- SQL cursor transaction-এর মধ্যে `DECLARE ... CURSOR FOR` ব্যবহার করে materialize করা হয়। `FETCH`/`MOVE`-এ `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD`, এবং `BACKWARD` সাপোর্ট করা হয়। `CLOSE` একটি একক cursor বা সব cursor বন্ধ করে। Non-held cursor commit বা rollback-এর সময় বন্ধ হয়ে যায়। `WITH HOLD` ব্যবহার করলে `0A000` রিটার্ন হয়।
- `now()` এবং `current_timestamp`-এর মতো statement timestamp একই statement-এর মধ্যে সব row এবং expression জুড়ে ধারাবাহিক থাকে।
- `RETURNING` ছাড়া DML-ও প্রভাবিত row-এর প্রকৃত সংখ্যা অনুযায়ী `INSERT 0 N`, `UPDATE N`, এবং `DELETE N` তৈরি করে।
- `ON CONFLICT DO UPDATE` শুধুমাত্র conflicting row-এর `SET` column গুলো override করে। `EXCLUDED` এবং target-table-এর column দুটোই expression-এ অংশ নিতে পারে। `anydb.on_conflict_defer_autoid` সক্রিয় থাকলে AutoID assign-এর আগে primary-key এবং unique-index conflict শনাক্ত করা হয়। কোনো write ব্যর্থ হলে শেষ AutoID assign rollback হয়ে যায়। একই command-এ একই conflict target-এ দ্বিতীয়বার ধাক্কা পেলে `21000` রিটার্ন হয়। `DO UPDATE`, `DO SELECT`, এবং `MERGE` — প্রতিটি-ই নিজস্ব PostgreSQL-native error message বহন করে।

## টিয়ার-২ capabilitie

`SessionHandle` planner-এর আগে একটি সেট extension statement প্রক্রিয়া করে:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL`, এবং প্যারামিটারবিহীন `SELECT func()`—এগুলো `anydb_plpgsql` দ্বারা কম্পাইল ও নির্বাহ করা হয়। বর্তমান হোস্ট কেবল নিয়ন্ত্রণ-প্রবাহ, অ্যাসাইনমেন্ট, `RAISE` এবং এক্সপ্রেশন নির্বাহ করে। ফাংশনের বডিতে অন্তর্নিহিত SQL `0A000` ফেরত দেয়।
- `CREATE TRIGGER`/`DROP TRIGGER` `anydb_trigger`-এর জন্য ডেস্ক্রিপ্টর নিবন্ধন করে। `INSERT`/`UPDATE`/`DELETE`-এর আগে ও পরে, স্টেটমেন্ট-লেভেলের `BEFORE`/`AFTER` ট্রিগার প্রতি ইভেন্টে একবার চালু হয়। সিম্পল ও এক্সটেন্ডেড কোয়েরি প্রোটোকল একই ট্রিগার পথ ভাগ করে। রো-লেভেল ও ট্রানজিশন-টেবিল ট্রিগারের জন্য এখনও এক্সিকিউটরের রো পাইপলাইন প্রয়োজন।
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` একটি `anydb_partition` ডিরেক্টরি তৈরি করে। `partition_for(table, key)` মিলে যাওয়া ভৌত পার্টিশনটি ফেরত দেয়।
- `to_tsvector(...) @@ to_tsquery(...)` সরাসরি `anydb_fts` দ্বারা মূল্যায়ন করা হয়। প্যারামিটারগুলো শীর্ষ-স্তরের কমা অনুসারে বিভক্ত হয়। স্ট্রিংয়ের ভেতরের কমা বিভক্ত হয় না। `LISTEN`/`UNLISTEN`/`NOTIFY` ইঞ্জিনের সেশন-লিসেনিং টেবিলের মাধ্যমে পাঠানো হয়। `take_notification_li()` নোটিফিকেশনগুলো সংগ্রহ করে পৌঁছে দেয়। `NOTIFY` কেবল ট্রানজেকশন কমিট হলেই পৌঁছানো হয়। রোলব্যাক বা স্টেটমেন্ট ব্যর্থ হলে অপেক্ষমান আইটেমগুলো বাতিল হয়। `rls_visible(table, cmd, ...)` `RlsPolicy`/`RlsPlan` ব্যবহার করে রো দৃশ্যমানতা নির্ধারণ করে।

## টপোলজি ও শাটডাউন

`new()` `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` এর মাধ্যমে একটি কোর নির্বাচন করে। `pin_cpu_li` অশূন্য হলে `Placement::PinList` ব্যবহার করা হয়। সীমাবদ্ধ কনটেইনারে CPU বাইন্ডিং প্রত্যাখ্যাত হলে নির্বাচিত কোরটি ধরে রাখা হয় এবং মাত্র একটি সুস্পষ্ট সতর্কতা লগ করা হয়।

`run_topology()` প্রকৃত `N + 1`টি বাইন্ড করা থ্রেড চালু করতে `hio::run_each` ব্যবহার করে। প্রতিটি থ্রেড অভ্যন্তরীণভাবে `pin_verify` কল করে। ইনফ্রা কোর সব ওয়ার্কার কোর থেকে `CoreState` সংগ্রহ করে, `ChangeWatcher` থেকে বিভক্ত রিসিভ এন্ডপয়েন্টগুলো সংশ্লিষ্ট ওয়ার্কার কোরগুলোর কাছে হস্তান্তর করে, বিলিং স্লাইসগুলো চূড়ান্ত করে এবং প্রকৃত ক্লাস্টারে GC সেফ পয়েন্টগুলো এগিয়ে নেয়। প্রতিটি ওয়ার্কার কোর নিজস্ব ইঞ্জিন তৈরি করে এবং কলারের প্রদত্ত ওয়ার্ক লুপ চালায়।

ইনফ্রা কোর ক্রমানুসারে ক্যাটালগ CDC পাইপলাইন, GC সমন্বয় এবং বিলিং চূড়ায়নে একচেটিয়াভাবে দায়ী। ওয়ার্কার কোরসমূহ লেখযোগ্য ব্যবসায়িক অবস্থা শেয়ার করে না। `CdcPipeline` কমিট করা পরিবর্তনগুলোকে সংকীর্ণ `InvalidationKey` এন্ট্রিতে প্রক্ষেপণ করে। `ChangeWatcher` কমিট ক্রমানুসারে প্রতিটি ওয়ার্কার কোরের ক্যাটালগ, org, AutoID এবং পার্টিশন অবৈধকরণ হ্যান্ডলারে এগুলো প্রদান করে। যখন কোনো ওয়ার্কার কোরের রিং কুই পূর্ণ হয়, তখন আপডেটগুলো একক পূর্ণাঙ্গ অবৈধকরণে সমন্বিত হয়ে পুনরুদ্ধারের পর প্রদান করা হয়, কোনো নীরব ক্ষতি ছাড়াই। এমবেডেড সিঙ্গেল-থ্রেডেড অ্যাসেম্বলি এবং `run_topology` একই `ChangeWatcher` এন্ডপয়েন্ট শেয়ার করে।

সিংগলটন স্লট একটি প্রসেস-লেভেল অ্যাটমিক ফ্ল্যাগ। একই প্রসেসে দ্বিতীয় ইনস্ট্যান্স `Error::DuplicateInstance` রিটার্ন করে। প্রথম ইনস্ট্যান্স ড্রপ হওয়ার পর ফ্ল্যাগটি মুক্ত হয়। `shutdown()` কাজ গ্রহণ বন্ধ করে এবং ফ্ল্যাগটি মুক্ত করে। কোনো অবশিষ্ট হ্যান্ডল তৈরি হয় না।
