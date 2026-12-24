# anydb_cli

`anydb` হৈছে anydb-ৰ একীকৃত কমাণ্ড-লাইন প্ৰৱেশবিন্দু: ই PostgreSQL v3-ৰ বাবে ব্যৱহাৰ কৰিব পৰা সম্পূৰ্ণ Rust-ভিত্তিক ইণ্টাৰেক্টিভ ক্লায়েণ্ট হোৱাৰ লগতে সংস্থা, ডেটাবেছ, ৰোল, ৰেপ্লিকেচন আৰু বিলিং সম্পৰ্কীয় এক সামগ্ৰিক অপাৰেচন-ৰক্ষণাবেক্ষণ সঁজুলিও। এই বাইনাৰিৰ নাম `anydb`, crate-টোৰ নাম `anydb_cli`, আৰু ইম্বেডেড ইঞ্জিনৰ সৈতে সমান্তৰালভাৱে বিল্ড কৰিব পৰাকৈ ইয়াক ইচ্ছাকৃতভাৱে `app/embed`-ৰ ওপৰত নিৰ্ভৰশীল কৰা হোৱা নাই।

প্ৰ'ট'কল স্তৰে পোনপটীয়াকৈ [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)-ৰ ফ্ৰেম ফৰ্মেট আৰু TLS ট্ৰান্সমিছন, লগতে [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)-ৰ ষ্টাৰ্টআপ পেকেট, SCRAM-SHA-256, `RowDescription` আৰু `DataRow`-ৰ এনক'ডিং/ডিক'ডিং পুনৰ ব্যৱহাৰ কৰে। কী-স্পেচ আৰু হেল্থ-চেক কমাণ্ডসমূহ PD HTTP API v2-ৰ জৰিয়তে অ্যাক্সেছ কৰা হয়; ইয়াৰ বাবে TiKV ক্লায়েণ্ট ৰানটাইম আৰম্ভ কৰাৰ প্ৰয়োজন নাই।

## বৈশিষ্ট্যসমূহ

- একক-ক'ৰ `hio` ৰানটাইমত সংযোগ, TLS আৰু PD HTTP অনুৰোধ সকলো বৰ্তমান ক'ৰটোতে প্ৰক্ৰিয়াকৃত হয়; বিভিন্ন থ্ৰেডৰ মাজত কোনো স্টেট শ্বেয়াৰ কৰা নহয়।
- `clap_args`-এ কমাণ্ড-লাইন পাৰ্চিং কৰে আৰু স্বয়ংক্ৰিয়ভাৱে `--version` / `--help` প্ৰদান কৰিব পাৰে; প্ৰতিটো ছাবকমাণ্ডৰ স্বতন্ত্ৰ সহায়-পৃষ্ঠা আছে।
- `serde_nt`-এ NestedText কনফিগাৰেচন পঢ়ে; অগ্ৰাধিকাৰৰ ক্ৰম স্থিৰভাৱে—কমাণ্ড-লাইন > পৰিৱেশ চলক > `.nt` ফাইল > ডিফ'ল্ট মান।
- প্ৰমাণীকৰণে প্লেইনটেক্সট, MD5 আৰু SCRAM-SHA-256 (RFC 5802 / 7677) সমৰ্থন কৰে।
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` আৰু `--no-tls`-এ ট্ৰান্সমিছন সুৰক্ষা নিয়ন্ত্ৰণ কৰে; ইয়াৰ ভিতৰত `--no-tls`-ৰ অগ্ৰাধিকাৰ সৰ্বোচ্চ।
- ফলাফলসমূহ এককভাৱে সজোৱা টেবুল, CSV বা JSON ফৰ্মেটত আউটপুট কৰা হয়; JSON-ত পূৰ্ণসংখ্যা, ফ্ল'ট আৰু বুলিয়ান মানসমূহ তেওঁলোকৰ মূল টাইপ বজাই ৰাখা হয়, আন সকলো মান ষ্ট্ৰিং ৰূপত আউটপুট কৰা হয়।
- ছাৰ্ভাৰে `42501` ঘূৰাই দিলে, প্ৰক্ৰিয়াটো অশূন্য এক্জিট ক'ডৰে সমাপ্ত হ'ব আৰু কাৰ্যকৰী HINT সূচনা এটা প্ৰিণ্ট কৰিব।

## বিল্ড আৰু ৰান

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

আপুনি পোনপটীয়াকৈ এইবোৰো চলাব পাৰে:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## বিশ্বব্যাপী অপচনসমূহ

| অপচন | বিৱৰণ |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd ঠিকনা, ডিফ'ল্ট `127.0.0.1` |
| `--port <PORT>` | প'ৰ্ট, ডিফ'ল্ট `5432` |
| `--user <USER>` | লগইন কৰিবলগীয়া ৰোল; `role@org` ৰূপত লিখিব পাৰি |
| `--password <PASSWORD>` | পাসৱৰ্ড; প্ৰদান নকৰিলে `PGPASSWORD` পঢ়া হ'ব |
| `--database <DATABASE>` | লক্ষ্য ডেটাবেছ |
| `--org <ORG>` | ছেশ্যনৰ সংস্থা; ইয়াৰ অগ্ৰাধিকাৰ `role@org`-ত থকা সংস্থাতকৈ বেছি |
| `--keyspace-prefix <PREFIX>` | API v2 কী-স্পেচ প্ৰিফিক্স; ডিফ'ল্ট `anydb` |
| `--pd <PD>` | PD HTTP ঠিকনা, ডিফ'ল্ট `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | বাধ্যতামূলকভাৱে প্লেইনটেক্সট ট্ৰান্সমিছন ব্যৱহাৰ কৰিব; `sslmode` উপেক্ষা কৰিব |
| `--format <FORMAT>` | `table`, `json`, `csv`; ডিফ'ল্ট `table` |
| `--config <PATH>` | এটা `.nt` কনফিগাৰেচন ফাইল পঢ়ে |

স্পষ্টভাৱে প্ৰদান কৰা `--keyspace-prefix`-ক `keyspace` ষ্টাৰ্টআপ পেৰামিটাৰ হিচাপে anydbd-লৈ পাঠোৱা হ'ব; লগতে `keyspace` / `doctor` ছাবকমাণ্ডসমূহে PD API v2 অ্যাক্সেছ কৰিবলৈও ইয়াক ব্যৱহাৰ কৰিব।

লগইন ৰুটিং `pg/server`-ৰ সৈতে একে:

1. `--org`-ক `org` ষ্টাৰ্টআপ পেৰামিটাৰ আৰু `options=-c org=...`-ৰ জৰিয়তে পাঠোৱা হয়।
2. `--user role@org`-এ সংযুক্ত ৰোল-নামটো পোনপটীয়াকৈ ছাৰ্ভাৰলৈ পাঠাই পাৰ্চিং কৰায়।
3. TLS SNI-ৰ বাবে `--host` ব্যৱহাৰ কৰা হয়; যেতিয়া সাৰ্টিফিকেটে `<org>.domain` পৰম্পৰা কভাৰ কৰে, ছাৰ্ভাৰে আটাইতকৈ বাওঁফালৰ টেগৰ পৰা org বিশ্লেষণ কৰে।

## কনফিগাৰেচন ফাইলসমূহ

NestedText কনফিগাৰেচনৰ উদাহৰণ:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout`-ক কেৱল `org create` / `org set-timeout`-ত স্পষ্টভাৱে টাইমআউট পেৰামিটাৰ নিদিয়া হ'লেহে `statement_timeout`-ৰ বিকল্প মান হিচাপে ব্যৱহাৰ কৰা হয়। CLI-এ কোনো বিশ্বব্যাপী কঠোৰ সীমা সেট কৰা নাই; প্ৰকৃততে কাৰ্যকৰী সীমা হৈছে org, ডেটাবেছ, ৰোল আৰু ছেশ্যন—এই প্ৰতিটো স্তৰৰ সৰ্বনিম্ন অশূন্য মান।

## ছাবকমেণ্ডসমূহ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` বাৰে বাৰে ব্যৱহাৰ কৰিব পাৰি। ইণ্টাৰেক্টিভ মোডত কথাংশ `;`-ৰে শেষ হয়, আৰু `\q`, `quit` বা `exit`-ৰে ছেশ্যন সমাপ্ত কৰিব পাৰি। `RowDescription` আৰু `DataRow` প্ৰ'ট'কল স্তৰে পোনপটীয়াকৈ পাৰ্চিং কৰে; টেবুল মোডে কলামৰ প্ৰস্থ গণনা কৰিবলৈ ৰোজমূহ সংগ্ৰহ কৰে; CSV / JSON ফৰ্মেটো সমৰ্থিত।

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load`-এ ডিফ'ল্টত কেৱল লোডিং কাৰ্য সম্পন্ন কৰে; keyspace-টো নাথাকিলে `--auto-create` যোগ কৰি `POST /pd/api/v2/keyspaces` অনুৰোধ পঠিয়াব পাৰি। স্টেট `ENABLED` নহ'লে `state`-এ অশূন্য এক্জিট ক'ড ঘূৰাই দিব।

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use`-এ বৰ্তমান ছেশ্যনত `SET anydb.org` সম্পন্ন কৰে, কিন্তু এই সেটিং প্ৰক্ৰিয়া সমাপ্ত হোৱাৰ পিছত সংৰক্ষিত নহয়; পৰৱৰ্তী কমাণ্ডসমূহে স্পষ্টভাৱে `--org acme` প্ৰদান কৰিব লাগিব।

টাইমআউট পেৰামিটাৰে `ms`, `s`, `m`, `h` আৰু `d` ছাফিক্স সমৰ্থন কৰে আৰু `CREATE ORG ... WITH (...)` বা `ALTER ORG ... SET (...)` সৃষ্টি কৰে।

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET`-এ বৰ্তমান সংস্থাৰ সীমা অতিক্ৰম কৰিলে, বা সংস্থাৰ ভিতৰুৱা সীমা `0`-লৈ সেট কৰিলে, ছাৰ্ভাৰে `42501` ঘূৰাই দিয়ে; CLI-এ এই ত্ৰুটিটো যেনেতেই প্ৰদৰ্শন কৰি মান কমাবলৈ বা `OrgAdmin`-ৰ সৈতে যোগাযোগ কৰিবলৈ পৰামৰ্শ দিয়ে। `RESET`-এ অধঃস্তৰসমূহক পুনৰ সংস্থাৰ সীমা অনুসৰণ কৰাব।

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ৰোলসমূহ `SYS_META_ROLE`-ত (ফিজিকেল টেবুল 14) সংৰক্ষিত হয় আৰু সংস্থা অনুসৰি বিচ্ছিন্ন কৰা হয়; একে নামৰ ৰোল আন সংস্থাত দৃশ্যমান নহয়। `--conn-limit` আৰু টাইমআউটৰ সীমাসমূহো সংস্থাৰ সীমাৰ অধীনত থাকে।

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync`-এ `ORDER BY <pk>` (অৰ্থাৎ `WHERE (pk...) > (last_pk...)`) ব্যৱহাৰ কৰি কী-ছেট পেজিং সম্পন্ন কৰে আৰু O(1) মেম'ৰিৰে ৰোজে ৰোজে 256-বিট নিৰ্ধাৰিত XOF হেছ (`ihash`) গণনা কৰে। প্ৰতিটো ব্লকত ৰোৰ সংখ্যা আৰু হেছ মান তুলনা কৰা হয়; প্ৰথম পাৰ্থক্য পোৱাৰ লগে লগে প্ৰমাণিত ৰোৰ সংখ্যা আউটপুট কৰি অশূন্য এক্জিট ক'ড ঘূৰাই দিয়া হয়। `--sslmode` / `--no-tls` দুয়োপ্ৰান্ততে প্ৰয়োগ কৰা হয়।

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` আৰু `pg_billing_usage_daily`-ৰ কেৱল-পঢ়া কুৱেৰী। গ্ল'বেল ফৰ্মেট `table` হ'লে `export`-এ স্বয়ংক্ৰিয়ভাৱে CSV-লৈ ফল'বেক কৰিব; `--format json` ব্যৱহাৰ কৰি JSON-লৈ এক্সপ'ৰ্ট কৰিব পাৰি।

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

ক্ৰমানুসৰি PD সংস্কৰণ, API v2 কী-স্পেচৰ অৱস্থা, Region-ৰ সংখ্যা, Store তালিকা (যদি PD-এ `slow_score` প্ৰদান কৰে, তেন্তে সেয়াও পৰীক্ষা কৰা হ'ব), আৰু PostgreSQL প'ৰ্টৰ প্লেইনটেক্সট সংযোগ তথা `SSLRequest` প্ৰতিক্ৰিয়া পৰীক্ষা কৰা হ'ব। PD, TiKV (Region-ৰ সংখ্যা বা Store-ৰ অৱস্থা) অথবা PostgreSQL অনুসন্ধান বিফল হ'লে, কী-স্পেচ অনুপস্থিত/নিষ্ক্ৰিয় হ'লে, Store অফলাইন/টেবুলাইজড হ'লে, অথবা `slow_score` 1-তকৈ বেছি হ'লে প্ৰগ্ৰামে অশূন্য এক্সিট ক'ড ঘূৰাই দিব; তথাপি সম্পূৰ্ণ ৰোগনিৰ্ণয় আউটপুট তৈয়াৰ কৰা হ'ব।

## TLS-সম্পৰ্কীয় ব্যাখ্যা

- `disable`: কেৱল প্লেইনটেক্সট `StartupMessage` পঠিয়াব।
- `allow`: প্ৰথমে প্লেইনটেক্সট `StartupMessage` পঠিয়াব; ছাৰ্ভাৰে প্ৰত্যাখ্যান কৰিলে (উদাহৰণস্বৰূপে `28000` ঘূৰাই দিলে), পুনৰ সংযোগ স্থাপন কৰি `SSLRequest`-ৰ জৰিয়তে TLS-লৈ আপগ্ৰেড কৰিব। libpq-ৰ আচৰণৰ সৈতে সামঞ্জস্যপূৰ্ণ।
- `prefer`: প্ৰথমে `SSLRequest` পঠিয়াব; ছাৰ্ভাৰে গ্ৰহণ কৰিলে TLS-লৈ আপগ্ৰেড কৰিব, প্ৰত্যাখ্যান কৰিলে অথবা হেণ্ডশেক বিফল হ'লে প্লেইনটেক্সট সংযোগলৈ ফল'বেক কৰিব।
- `require`: TLS-লৈ আপগ্ৰেড কৰাটো বাধ্যতামূলক, কিন্তু ছাৰ্টিফিকেট প্ৰমাণীকৰণ নকৰে (libpq-ৰ অৰ্থব্যৱস্থাৰ সৈতে সামঞ্জস্যপূৰ্ণ)।
- `verify-ca`: ছাৰ্টিফিকেট চেইন প্ৰমাণীকৰণ কৰে, কিন্তু হ'ষ্টনেম প্ৰমাণীকৰণ নকৰে; `verify-full`: ছাৰ্টিফিকেট চেইন আৰু হ'ষ্টনেম—দুয়োটাই প্ৰমাণীকৰণ কৰে। প্ৰথমে `SSL_CERT_FILE`-ৰ পৰা ৰুট ছাৰ্টিফিকেট পঢ়া হয়; সেয়া নাপালে ক্ৰমানুসৰি সাধাৰণ ছিষ্টেম ছাৰ্টিফিকেট পেকেজসমূহ (Debian, RHEL, Alpine আৰু অন্যান্য পাথ) চেষ্টা কৰা হয়, শেষত `SSL_CERT_DIR` ডাইৰেক্টৰীলৈ ফল'বেক কৰা হয়।

## জ্ঞাত সীমাবদ্ধতাসমূহ

- `repl slot-status`-এ `pg_replication_slots`-ৰ মূল LSN আউটপুট কৰে; `pgoutput` আৰু TiKV-ৰ `ResolvedTs`-ৰ এণ্ড-টু-এণ্ড বিলম্ব প্ৰত্যক্ষভাৱে TiKV/CDC ৰানটাইমৰ সৈতে সংযোগ স্থাপন কৰি জানিবলগীয়া, কিন্তু এই CLI-এ এনে সংযোগ স্থাপন নকৰে।
- `doctor`-এ PD, কী-স্পেচ, Region-ৰ মুঠ সংখ্যা, Store-ৰ স্বাস্থ্য অৱস্থা (PD-এ প্ৰদান কৰা `slow_score`-সহ) আৰু PG প'ৰ্টৰ পৌঁছানিযোগ্যতা প্ৰতিবেদন কৰে; টেবুল-স্তৰৰ Region বিতৰণ আৰু হটছপট চিনাক্তকৰণৰ বাবে অতিৰিক্ত PD পৰিসংখ্যা ইণ্টাৰফেচৰ প্ৰয়োজন।

## পৰীক্ষা

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

পৰীক্ষাৰ পৰিসৰ:

- `clap_args` পাৰ্সিং, `serde_nt` কনফিগাৰেচনৰ অগ্ৰাধিকাৰ, `--sslmode` / `--no-tls` আৰু `role@org` লক্ষ্য ফৰ্মেট।
- SQL উৎপাদন, সময়-দৈৰ্ঘ্য বিশ্লেষণ, JSON/CSV ফৰ্মেটিং আৰু হেছ ব্লকিং যুক্তি।
- `pg/net` লিচেনাৰৰ ভিত্তিত নিৰ্মিত লঘু PG Wire অনুকৰণ প্ৰতিক্ৰিয়াকাৰী: প্লেইনটেক্সট আৰু SCRAM-SHA-256 প্ৰমাণীকৰণ, `shell -c`, `billing current`, `org create` DDL পাৰ-থ্ৰু প্ৰমাণীকৰণ আৰু `42501` পাৰ-থ্ৰু সমৰ্থন কৰে।
- `sslmode=allow`-এ প্লেইনটেক্সট সংযোগ `28000` ত্ৰুটিৰ বাবে প্ৰত্যাখ্যান হোৱাৰ পিছত পুনৰ সংযোগ স্থাপন কৰি TLS-লৈ আপগ্ৰেড কৰে; `hash_page` ত্ৰুটি ঘটিলেও সংযোগটো পুনৰ ব্যৱহাৰ কৰিব পাৰি।
- PD আৰু PG এণ্ডপইণ্ট অনুকৰণ কৰি পৰীক্ষা কৰা হয় যে Store অফলাইন বা অতিভাৰিত হ'লে, Region-ৰ সংখ্যা অনুপস্থিত হ'লে, অথবা প্ৰয়োজনীয় TLS প্ৰত্যাখ্যান কৰা হ'লে `doctor`-এ অশূন্য এক্সিট ক'ড ঘূৰাই দিয়ে নে নাই।
