# anydb_usage

বিভিন্ন সংগঠনৰ CPU সময় আৰু storage পৰিৱৰ্তন TiKV-ত batch-ৰ জৰিয়তে লিখা হয়। Foreground request-ই কেৱল delta-টো local queue-ত দিয়া যায়। PostgreSQL আৰু Valkey service-ই `UsageReceiver::into_metered` ব্যৱহাৰ কৰি কেৱল billing details আৰু commit progress লিখে। Login role, network traffic, read/write count আদি diagnostic metric-বোৰ admin-end-ৰ in-memory view-ত ৰখা থাকে।

## user অনুসৰি CPU summary

organization, engine, database instance, UTC ঘণ্টা আৰু database user ID অনুসৰি actual thread CPU nanosecond-বোৰ accumulate কৰা হয়। একাধিক connection, role আৰু node-ই একে user ID ব্যৱহাৰ কৰিলে তালৈত merge কৰা হয়। একে ID-ৰ ভিন্ন organization, ভিন্ন engine বা database instance-বোৰ স্বাধীনভাৱে ৰখা হয়। user ID নথকা request-বোৰ পৃথক ভাগত ৰখা হয়। system request আৰু dedicated admin database-ৰ billing নকৰা হয়।

`TiKvUsageStore::cpu_usage`-ই `UsagePeriod` অনুসৰি এটা database-ৰ পূৰ্ণ hourly interval পঢ়ে, প্ৰাৰম্ভসোঁচ অন্তৰ্ভুক্ত, অন্তপ্ৰান্ত অন্তৰ্ভুক্ত নহয়। একে key range-ত paginated read কৰি সকলো user-ৰ cumulative nanosecond পোৱা যায়; return value-ত `None`-ই unattributed usage বুজায়। database-ৰ total-ই সকলো detail-ৰ sum, পৃথকভাৱে sum ন'ৰখা নো billing নকৰা। unit conversion কেৱল output-ত কৰা হয়; দুডাল 500 nanosecond statement-ৰ মুঠ 1 microsecond।

`cpu_usage`, `storage_usage` আৰু `database_usage` bottom-level reconciliation interface, caller-ই দিয়া interval-ই ব্যৱহাৰ কৰে। bill publication-ত `confirmed_usage` ব্যৱহাৰ কৰি একেলগে persistent progress verify কৰা হয়।

## database সম্পূৰ্ণ reconciliation

`TiKvUsageStore::database_usage`-ই একে TiKV snapshot-ত CPU আৰু capacity দুয়োটা পঢ়ে। CPU-ই কেৱল নিৰ্দিষ্ট interval পঢ়ে। capacity-ই owner আৰু hour অনুসৰি paginated কৰি database-ৰ change history পঢ়ে, period-ৰ আগৰ net change-ৰ পৰা balance restore কৰে। cross-page-ত কেৱল current owner-ৰ computation state আৰু aggregated user reading ৰখা হয়।

উদাহৰণস্বৰূপে, পূৰ্বৰ মাহত 24 byte লিখা হৈছিল, এই মাহৰ প্ৰথম দিনাত কোনো operation নছিল, তথাপিও সৰা দিনটোত 24 byte·day-ৰ usage থাকে। background read-ত এই সময়ৰ computation পূৰণ কৰা হয়; idle database-ৰ বাবে ঘণ্টা ধৰি record লিখিব নালাগে। historical change-বোৰ period-start balance restore কৰাতো ব্যৱহাৰ হয়; carryover record introduce কৰাৰ আগত সম্পূৰ্ণ ৰাখিব লাগে।

return value-ই user ID অনুসৰি `Share` ভাঙে। CPU-ই executor-ৰ, capacity-ই holder-ৰ। unattributed item-বোৰ পৃথক ৰখা। read usage TiKV-ত লিখা নহয়; historical change-ৰ যিমান বেছি, recomputation-ৰ বাবে তিমান বেছি read লাগে।

## refresh

- `UsageCollector::flush_in`-ই next commit-ৰ আগত বাকী সময় ফৰাস্ত কৰে। registered writer idle থাকিলে পৰৱৰ্তী UTC hourly-ৰ বাৰ্তা ৰৈ থাকে; প্ৰতিটো organization-ৰ বাবে পৃথক timer আৰম্ভ নকৰা। একে collector-ৰ সকলো organization-ই একে deadline ব্যৱহাৰ কৰে।
- PostgreSQL-ৰ details আৰু write progress `<prefix>_pg`-ত, Valkey-ৰ `<prefix>_valkey`-ত। প্ৰতিটো target key space-ৰ change key অনুসৰি sorted কৰি chunk-wise submit কৰা হয়। submitted batch retry কৰিলে completed chunk skip কৰা হয়। retry interval-ত configured period আৰু 5 second-ৰ minimum লোৱা হয়; নতুন request-ৰ বাৰ্তা নালাগে।
- mixed deployment-ত, PostgreSQL আৰু Valkey প্ৰতিটো workload-ৰ usage স্বাধীনভাৱে aggregate কৰে। দুয়োটা-ৰ admin-end view share কৰে, commit progress পৃথকভাৱে record কৰে। admin-end view কেৱল monitoring-ৰ বাবে; পুনৰ booking কৰিব নসিব।

queue full হ'লে, PostgreSQL পৰৱৰ্তী metering-ৰ আগত retry কৰে। retry-তো full হ'লে নতুন statement-ই reject কৰা হয়, embedded caller-ই একে task-ৰ ভিতৰত নিজৰ পৰা queue খালি হ'বলৈ বাৰ্তা নকৰিব। Valkey-ই identity বা database সলনি কৰিলে পুৰণি attribution ৰখা, queue-ত space পোৱালৈ থাকি delivery কৰে। wait-ৰ সময় CPU-ত নগণ্ডি। persistence fail হ'লে আৰু pending CPU details-ই threshold পালে, collector-ই queue-ৰ পৰা নতুন data নেওৱা বন্ধ কৰি, পুৰণি batch-ই পুনৰ submit কৰে। PostgreSQL-ই stop কৰিলে `finish_input`-ৰ জৰিয়তে queue-ৰ অবশিষ্ট data নওৱা শেষ কৰি, পিছত final batch submit কৰে। batch retry-ই কেৱল recoverable record handle কৰে; process abnormal exit-ৰ আগত uncommitted memory data উদ্ধাৰ নকৰা।

## কেৱল পৰিৱৰ্তিত storage usage-ই লিখা

প্ৰতিটো process-ই local capacity change স্বাধীনভাৱে accumulate কৰে। CPU-ই default-ত প্ৰতি মিনিটত batch submit কৰে। storage net change-ই 128 MB-ত পালে, minute boundary-ত submit কৰা হয়। আন change-বোৰ পৰৱৰ্তী UTC hour-লৈ থাকে। change নথকা database-ৰ record generation নকৰা। normal exit, explicit flush আৰু capacity pressure-ত আগতীয়াকৈ submit কৰিব পাৰি।

## বহু-নোড পুনৰাবৃত্তি নিৰ্মাৰণ

একে batch-ৰ retry-তহে deduplication কৰা হয়। দুটা node-ই প্ৰতিটো 5 ms consume কৰিলে, number-ই একে হ'লেও 10 ms যোগ কৰিব লাগিব। দুটা node-ই প্ৰতিটো 80 MB বৃদ্ধি কৰিলে, প্ৰতিটোই নিজৰ local-ত থাকি hour-ত submit কৰিব; 128 MB পৰা যাৱা কিনা চাবলৈ cross-node query নকৰা।

দুটা node-ই প্ৰতিটো 128 MB বৃদ্ধি কৰিলে, মুঠ 256 MB বৃদ্ধি হ'ব লাগিব। TiKV-ই একে transaction-ত batch-ই commit progress আৰু changed rows দুয়োটা পঢ়ে, merge কৰি atomic write কৰে। timeout retry-ত পুৰণি batch number-ই reuse কৰা হয়। submitted chunk skip কৰা; conflict-যুক্ত chunk-ই পুনৰ পঢ়া হয়। প্ৰতিটো writer-ৰ পৃথক node ID থাকিব লাগিব; একে business change-ই কেৱল এটা writer-ত দিয়া।

- local estimate-ই session-ই report কৰা net change-ই follow কৰে, collection time অনুসৰি hour-ত allocate কৰা। PostgreSQL-ই row data-ত provisional count; index deletion-ত complete original value size নহয়। Valkey string overwrite-ত write transaction-ই পোৱা old length অনুসৰি net difference compute কৰা হয়; batch-ত একে key-ত পুনৰায় set কৰিলে কেৱল final value-ৰ count কৰা হয়। attribution অৰাজকৃত capacity-ই পৃথক ৰখা। session report-ৰ আগত already offset হোৱা change-বোৰ restore কৰিব নসিব।
- প্ৰতিটো change-ৰ data পোৱা সম্ভাৱ্যত, `StorageBatch::record`-ত holder, commit time, আৰু change-ৰ আগ-পিছৰ byte count দিয়া হয়। source-confirm কৰা minute-ত `advance` call কৰি, পিছত collector-ৰ `flush` call কৰা হয়। একে batch-ৰ change-ত source-ৰ পৰা কেৱল এটা বাছনি কৰা।
- `TiKvUsageStore::storage_usage`-ই period-start capacity আৰু confirmed hourly interval-ৰ পৰা period-end capacity আৰু cumulative byte-millisecond ফৰাস্ত কৰে। query-ই idle period skip কৰি, straight-তে balance আৰু interval-ৰ পৰা compute কৰে। 100 MB বৃদ্ধি কৰি অধঃকৰ time-ত clear কৰিলে, দুটা change-ই দুটা report কৰিছে বুলি ধৰি, 50 MB·hour count কৰা।

## report completeness নিৰ্ণয়

প্ৰতিটো engine-ৰ প্ৰতিটো node-ই একে row commit progress reuse কৰে। service start-ত `register_writer` call কৰি, TiKV-ত এই process-ৰ timestamp register কৰা। workload-ই registration সম্পূৰ্ণ হোৱাৰ পিছতহে business request গ্ৰহণ কৰে। batch sequence number-ই target key space অনুসৰি পৃথকভাৱে increment কৰে; replay-ত আন engine-ৰ processing order-ৰ ওপৰত dependency নহয়। rolling release-ৰ সময়ত, প্ৰতিটো simultaneously active writer-ৰ পৃথক node ID থাকিব লাগিব।

প্ৰতিটো hour-ত, `flush_metered`-ই আগতে queue-ত থকা data-ই handle কৰে; সকলো chunk-ই submit হোৱাৰ পিছতহে progress update কৰে। node-ত usage নাথাকিলেও, এই এক row update কৰা। collector-ই delivered increment অনুসৰি confirm কৰে। close-ৰ পিছত দিয়া CPU-ই close নহোৱা hour-ত allocate কৰা; capacity estimate-ই collection time অনুসৰি book কৰা। deliver নকৰা বা already offset হোৱা change-বোৰ restore কৰিব নসিব।

`source_progress`-ই node ID আৰু status ফৰাস্ত কৰে। hour-ই confirmed interval-ত অন্তৰ্ভুক্ত নহোৱা cutoff value।

- `Starting`-ই node ID register কৰা হৈছে বুলি বুজায়; এই engine-ৰ বিভিন্ন node-ৰ confirmation time-ই verify কৰা যোৱা। এই সময়ত usage লিখিব নসিব। verification fail হ'লে একে node ID-ত retry কৰিব পাৰি; অকামে gap generation নহয়।
- `Active`-ই write অনুমোদিত হৈছে বুলি বুজায়। node disconnect হ'লে progress-ই final confirmation-ৰ position-ত থাকি যায়।
- `Closed` মানে হ'ল যে শাৰ্টডাউন কমিট সম্পূৰ্ণ হ'ল। লিখিব পৰা এণ্ড থাকিলে, বন্ধ হোৱা ন'ডৰ বাৰি নমাটিব লাগে। সকলো বন্ধ হ'লে সৰ্বোচ্চ শেষ প্ৰমাণিত পূৰ্ণ ঘণ্টালৈ পৰ্য্যন্ত পঢ়িব পাৰি।
- `Gap` মানে হ'ল যে অস্বাভাৱিক গ্ৰহণ, শাৰ্টডাউনত ড্ৰেইন সম্পূৰ্ণ নহোৱা, বা ক্ষমতা ৰেকৰ্ডৰ হেৰোৱা। পিছলৈ সংগ্ৰহ চলাই ৰাখিব পাৰি, ৰিষ্টাৰ্টে স্বয়ংক্ৰিয়ভাৱে ঘৰাকি আঁতৰায় নাই।
- `Unknown` মানে হ'ল যে অপ্ৰত্যাৰিত লিখনি আছে। কোনো পঞ্জীয়ন ৰেকৰ্ড নাই বা অজান উৎস থাকিলে, নিশ্চিতকৰণ নকৰা হয়।

`confirmed_usage` একেটা TiKV ছাটশটত সেই ইঞ্জিনৰ সকলো ন'ড আৰু একক ডাটাবেছৰ ব্যৱহাৰ পঢ়ে। নিশ্চিতকৰণ সময় সকলো সক্ৰিয় আৰু প্ৰতিৰিপাৰ্ণ ন'ডৰ ন্যূনতম লৈ হয়। পঞ্জীয়নত থকা ন'ডে এই সময়ত সীমা নিয়মিব পাৰে, কিন্তু এককভাৱে ব্যৱহাৰ শূন্য হ'ল বুলি প্ৰমাণ নকৰে। এটা ন'ডৰ ঘৰাকিয়ে একে ইঞ্জিনৰ সকলো সংগঠনে পিছৰ সময়ছোৱাৰ প্ৰকাশত বাধা সৃষ্টি কৰে। সমস্যা অন্বেষণৰ সময়ত প্ৰথমে ন'ড নং, সময় আৰু মূল বিৱৰণ পৰীক্ষা কৰা, ট্ৰেন্সফাৰ প্ৰগতি ৰখা, আৰু প্ৰভাৱিত সময়ছোৱাৰ চূড়ান্তকৰণ বন্ধ কৰা। ঘৰাকি সংশোধন আৰু পুনৰ নিশ্চিতকৰণ এতিয়াও সংযুক্ত নহ'ল।

এইবাৰ ট্ৰেন্সফাৰ প্ৰগতিৰ বাইনাৰী ফৰমেট সলনি কৰা হ'ল। প্ৰ'ট'টাইপ সংযুক্ত পৰীক্ষাত খালী টেষ্ট কী-স্পেচ ব্যৱহাৰ কৰা হৈছে। পৰান ফৰমেট পঢ়িলে ত্ৰুটি দেখা দিব, প্ৰগতি শাৰী মুছে পুৰনো ব্যাচ পুনৰ চলাব নোৱাৰি।

কমিট নহোৱা মেম'ৰী তথ্য, বহু ন'ডে একেই ঘটনা প্ৰায়ে সংগ্ৰহ কৰা, ৰিষ্টাৰ্টৰ পিছত নতুন ব্যাচ নংৰে পুনৰ চলা — এই সকলোৰে বাবে আপষ্ট্ৰীম কেলিবেৰেশ্যন প্ৰয়োজন। আনুমানিক তথ্যক প্ৰত্যক্ষভাৱে চূড়ান্তকৰণ কৰা নহয়।

## পঢ়াৰ উদাহৰণ

`examples/read_cpu.rs` এ একটা বিশ্বাসযোগ্য বেকএণ্ডে নিশ্চিত হোৱা এটা সময়ছোৱা পঢ়া দেখুৱায়। উদাহৰণটোৱে কেৱল বিদ্যমান কী-স্পেচ পঢ়ে, নতুন সঁজাৰী সৃষ্টি নকৰে। ডাউনষ্ট্ৰীম ব্যৱহাৰকাৰীয়ে অনুমোদিত ৰিড-অনলী বিলিং ইণ্টাৰফেচৰ জৰিয়তে সোধা-বুজা কৰিব লাগিব, TiKV প্ৰমাণপত্ৰ বিতৰণ কৰিব নালাগে।

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

আউটপুটত প্ৰথমে `source` ৰে আৰম্ভ হোৱা ন'ডৰ প্ৰগতিৰ তালিকা দেখুৱায়, তাৰ পিছত প্ৰতিটো শাৰীত ক্ৰমে ডাটাবেছ ইউজাৰ নং আৰু CPU নেন'ছেকেণ্ড দেখুৱায়। ইউজাৰ নং শূন্য মানে অসংযুক্ত। ঘণ্টা নং Unix ইৰণৰ পৰা আৰম্ভ হয়, উদাহৰণত থকা নিশ্চিতকৰণ সময়টো উৎসে প্ৰকৃততে সম্পূৰ্ণ ৰিপৰ্ট কৰা চূড়ান্ত সময়ৰে সলনি কৰিব লাগিব।
