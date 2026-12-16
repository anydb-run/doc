# anydb_cli

`anydb` হৈছে anydb-ৰ একীকৃত কমাণ্ড-লাইন প্ৰৱেশবিন্দু: ই PostgreSQL v3-ৰ বাবে এক বিশুদ্ধ-Rust ইণ্টাৰেক্টিভ ক্লায়েণ্ট হোৱাৰ লগতে সংস্থা, ডেটাবেছ, ৰোল, ৰেপ্লিকেচন আৰু বিলিংৰ বাবে এক-স্টপ অপাৰেশ্যন সঁজুলি। বাইনাৰীটোৰ নাম `anydb`, ক্ৰেটটোৰ নাম `anydb_cli`, আৰু ই ইচ্ছাকৃতভাৱে `app/embed`-ৰ ওপৰত নিৰ্ভৰ নকৰে, যাতে ই ইম্বেডেড ইঞ্জিনৰ সৈতে সমান্তৰালভাৱে বিল্ড কৰিব পৰা যায়।

প্ৰ'ট'কল স্তৰটোৱে পোনপটীয়াকৈ [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)-ৰ ফ্ৰেমিং আৰু TLS ট্ৰান্সপ'ৰ্ট পুনৰ ব্যৱহাৰ কৰে, আৰু [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)-ৰ ষ্টাৰ্টআপ পেকেট, SCRAM-SHA-256, `RowDescription`, আৰু `DataRow` এনক'ডিং/ডিক'ডিং পুনৰ ব্যৱহাৰ কৰে। Keyspace আৰু হেল্থ-চেক কমাণ্ডসমূহ PD HTTP API v2-ৰ জৰিয়তে অ্যাক্সেছ কৰা হয় আৰু TiKV ক্লায়েণ্ট ৰানটাইম আৰম্ভ কৰাৰ প্ৰয়োজন নহয়।

## বৈশিষ্ট্যসমূহ

- একক-ক'ৰৰ `hio` ৰানটাইমত কানেকচন, TLS, আৰু PD HTTP অনুৰোধ সকলো বৰ্তমান ক'ৰতে পৰিচালিত হয়; থ্ৰেডসমূহৰ মাজত কোনো শ্বেয়াৰ্ড ষ্টেট নাথাকে।
- `clap_args`-এ কমাণ্ড-লাইন পাৰ্চিং পৰিচালনা কৰে আৰু স্বয়ংক্ৰিয়ভাৱে `--version` / `--help` সমৰ্থন কৰে; প্ৰতিটো ছাবকমাণ্ডৰ নিজস্ব পৃথক সহায়-পৃষ্ঠা আছে।
- `serde_nt`-এ NestedText কনফিগাৰেচন পঢ়ে; অগ্ৰাধিকাৰৰ ক্ৰম নিশ্চিতভাৱে কমাণ্ড লাইন > পৰিৱেশ চলকসমূহ > `.nt` > ডিফ'ল্ট।
- অথেণ্টিকেচনে ক্লিয়াৰটেক্সট, MD5, আৰু SCRAM-SHA-256 (RFC 5802 / 7677) সমৰ্থন কৰে।
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` আৰু `--no-tls`-এ ট্ৰান্সপ'ৰ্ট সুৰক্ষা নিয়ন্ত্ৰণ কৰে; `--no-tls`-ৰ অগ্ৰাধিকাৰ আটাইতকৈ বেছি।
- ফলাফলসমূহ একেধৰণে সজোৱা টেবুল, CSV, বা JSON হিচাপে আউটপুট কৰা হয়; JSON-ত পূৰ্ণসংখ্যা, ফ্ল'টিং-পইণ্ট সংখ্যা, আৰু বুলিয়েনসমূহে নিজৰ নেটিভ টাইপ অক্ষুণ্ণ ৰাখে, আনহাতে আন সকলো মান ষ্ট্ৰিং হিচাপে প্ৰকাশ কৰা হয়।
- ছাৰ্ভাৰে `42501` ঘূৰাই দিলে, প্ৰক্ৰিয়াটো অশূন্য ক'ডৰে সৈতে বন্ধ হয় আৰু এক কাৰ্যকৰী HINT মুদ্ৰণ কৰে।

## বিল্ড আৰু ৰান

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

আপুনি ইয়াক পোনপটীয়াকৈও ৰান কৰিব পাৰে:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## বিশ্বব্যাপী অপচনসমূহ

| অপচন | বিৱৰণ |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd ঠিকনা, ডিফ'ল্ট `127.0.0.1` |
| `--port <PORT>` | প'ৰ্ট, ডিফ'ল্ট `5432` |
| `--user <USER>` | লগইন ৰোল, যাক `role@org` হিচাপে লিখিব পাৰি |
| `--password <PASSWORD>` | পাছৱৰ্ড; নিদিয়া হ'লে `PGPASSWORD` পঢ়ে |
| `--database <DATABASE>` | লক্ষ্য ডেটাবেছ |
| `--org <ORG>` | ছেশ্যনৰ org; `role@org`-ত থকা org-তকৈ অগ্ৰাধিকাৰ পায় |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace প্ৰিফিক্স, ডিফ'ল্ট `anydb` |
| `--pd <PD>` | PD HTTP ঠিকনা, ডিফ'ল্ট `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | ক্লিয়াৰটেক্সট ব্যৱহাৰ কৰিবলৈ বাধ্য কৰে, `sslmode` উপেক্ষা কৰি |
| `--format <FORMAT>` | `table`, `json`, `csv`; ডিফল্ট `table` |
| `--config <PATH>` | এটা `.nt` কনফিগাৰেচন ফাইল পঢ়ে |

স্পষ্টভাৱে প্ৰদান কৰা `--keyspace-prefix`-ক anydbd-লৈ `keyspace` ষ্টাৰ্টআপ পেৰামিটাৰ হিচাপে পঠিয়াই দিয়া হয়, আৰু একে সময়তে `keyspace` / `doctor` ছাবকমেণ্ডসমূহে PD API v2 অক্ষেস কৰিবলৈ ইয়াক ব্যৱহাৰ কৰে।

লগইন ৰুটিং `pg/server`-ৰ সৈতে সামঞ্জস্যপূৰ্ণ:

1. `--org`-ক `org` ষ্টাৰ্টআপ পেৰামিটাৰ আৰু `options=-c org=...` ৰ জৰিয়তে পাঠোৱা হয়।
2. `--user role@org`-এ সমন্বিত ৰোল নামটো সমাধানৰ বাবে পোনপটীয়াকৈ ছাৰ্ভাৰলৈ পাঠায়।
3. TLS SNI-এ `--host` ব্যৱহাৰ কৰে; যেতিয়া কোনো সনদে `<org>.domain` পৰম্পৰা অতিক্ৰম কৰে, ছাৰ্ভাৰে সৰ্ববাম লেবেলৰ পৰা org নিৰ্ণয় কৰে।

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

`default_org_timeout`-এ কেৱল `org create` / `org set-timeout`-ত স্পষ্টভাৱে কোনো টাইমআউট পেৰামিটাৰ নিদিয়া হ'লেহে `statement_timeout`-ৰ বাবে ফলবেক হিচাপে কাম কৰে। CLI-এ কোনো বিশ্বব্যাপী কঠিন সীমা আৰোপ নকৰে; প্ৰভাৱশালী সীমাটো হ'ল org, ডেটাবেছ, ৰোল আৰু ছেছন স্তৰসমূহৰ মাজৰ সৰ্বনিম্ন অশূন্য মান।

## ছাবকমেণ্ডসমূহ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` বাৰে বাৰে ব্যৱহাৰ কৰিব পাৰি। ইণ্টাৰেক্টিভ মোডত, স্তৰবৃত্তিসমূহ `;`-ত সমাপ্ত হয়, আৰু `\q`, `quit` বা `exit`-এ ছেছনটো সমাপ্ত কৰে। `RowDescription` আৰু `DataRow` প্ৰ'ট'কল স্তৰে পোনপটীয়াকৈ পাৰ্স কৰে; টেবুল মোডে কলামৰ প্ৰস্থ গণনা কৰিবলৈ ৰ'সমূহ সংগ্ৰহ কৰে; CSV / JSON-ও সমৰ্থিত।

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load`-এ ডিফল্টত কেৱল লোড কৰে; keyspace-টো অনুপস্থিত হ'লে `POST /pd/api/v2/keyspaces` অনুৰোধ পঠিয়াবলৈ `--auto-create` যোগ কৰক। অৱস্থা `ENABLED` নহ'লে `state`-এ অশূন্য এক্সিট ক'ড ঘূৰাই দিয়ে।

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use`-এ বৰ্তমানৰ ছেছনত `SET anydb.org` কাৰ্যকৰী কৰে আৰু প্ৰক্ৰিয়াটো বন্ধ হোৱাৰ পিছত ইয়াক স্থায়ী কৰি নৰাখে; পৰৱৰ্তী কমেণ্ডসমূহে স্পষ্টভাৱে `--org acme` পাঠাব লাগিব।

টাইমআউট পেৰামিটাৰসমূহে `ms`, `s`, `m`, `h`, আৰু `d` প্ৰত্যয় সমৰ্থন কৰে, আৰু `CREATE ORG ... WITH (...)` বা `ALTER ORG ... SET (...)` উৎপন্ন কৰে।

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

যেতিয়া `SET`-এ বৰ্তমানৰ org সীমা অতিক্ৰম কৰে বা intra-org সীমা `0`-লৈ সেট কৰে, ছাৰ্ভাৰে `42501` ঘূৰাই দিয়ে; CLI-য়ে ইয়াক যেনেকৈ আছে সেইদৰেই প্ৰদৰ্শন কৰে আৰু মানটো কমাবলৈ বা `OrgAdmin`-ৰ সৈতে যোগাযোগ কৰিবলৈ পৰামৰ্শ দিয়ে। `RESET`-এ উপ-স্তৰটোক org সীমা পুনৰ উত্তৰাধিকাৰসূত্ৰে ল’বলৈ বাধ্য কৰায়।

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ৰ’লসমূহ `SYS_META_ROLE`-ত (ভৌতিক টেবুল 14) সঞ্চিত হয় আৰু org অনুসৰি পৃথক কৰা থাকে; একে নামৰ ৰ’ল এটা অন্য org-ত অদৃশ্য হয়। `--conn-limit` আৰু টাইমআউটৰ সীমাসমূহো org-ৰ সৰ্বোচ্চ সীমাৰ দ্বাৰা সীমাবদ্ধ হয়।

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync`-এ `ORDER BY <pk>`-ৰ জৰিয়তে কী-ছেট পেজিনেচন সম্পন্ন কৰে (`WHERE (pk...) > (last_pk...)`), আৰু O(1) মেমৰি ব্যৱহাৰ কৰি প্ৰতিটো শাৰী প্ৰবাহমানভাৱে হেচ কৰি 256-বিটৰ নিৰ্ধাৰিত XOF হেচ (`ihash`) সৃষ্টি কৰে। প্ৰতিটো ব্লকত শাৰীৰ সংখ্যা আৰু হেচ তুলনা কৰা হয়; প্ৰথম বিচ্ছেদ ঘটিলে সনাক্ত কৰা শাৰীৰ সংখ্যা প্ৰদৰ্শন কৰি অশূন্য এক্সিট ক’ড ঘূৰাই দিয়ে। `--sslmode` / `--no-tls` দুয়ো প্ৰান্ততে একে সময়তে প্ৰযোজ্য হয়।

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, আৰু `pg_billing_usage_daily`-ৰ বিৰুদ্ধে কেৱল-পঢ়া কুৱেৰীসমূহ। গ্ল’বেল ফৰ্মেট `table` হ’লে `export`-এ স্বয়ংক্ৰিয়ভাৱে CSV-লৈ ফেলবেক কৰে; JSON ৰূপত এক্সপ’ৰ্ট কৰিবলৈ `--format json` ব্যৱহাৰ কৰক।

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

ক্ৰমানুসৰে PD সংস্কৰণ, API v2 keyspace অৱস্থা, Region সংখ্যা, Store তালিকা (PD-এ প্ৰদান কৰিলে `slow_score`-সহ), আৰু PostgreSQL প'ৰ্টত plaintext সংযোগ লগতে `SSLRequest` প্ৰতিক্ৰিয়া পৰীক্ষা কৰে। PD, TiKV (Region সংখ্যা বা Store অৱস্থা), বা PostgreSQL probes ব্যৰ্থ হ'লে, keyspace অনুপস্থিত বা নিষ্ক্ৰিয় হ'লে, Store offline বা tombstoned হ'লে, বা `slow_score` 1-তকৈ অধিক হ'লে অশূন্য exit code ঘূৰাই দিয়া হয়; তথাপি সম্পূৰ্ণ diagnostic output প্ৰদান কৰা হয়।

## TLS টোকা

- `disable`: কেৱল plaintext `StartupMessage` পঠিয়ায়।
- `allow`: প্ৰথমে plaintext `StartupMessage` পঠিয়ায়; যদি ছাৰ্ভাৰে ইয়াক প্ৰত্যাখ্যান কৰে (যেনে, `28000`), তেন্তে পুনৰ সংযোগ স্থাপন কৰি `SSLRequest`-ৰ জৰিয়তে TLS-লৈ আপগ্ৰেড কৰে। libpq-ৰ সৈতে সামঞ্জস্যপূৰ্ণ।
- `prefer`: প্ৰথমে `SSLRequest` পঠিয়ায়; ছাৰ্ভাৰে গ্ৰহণ কৰিলে TLS-লৈ আপগ্ৰেড কৰে, প্ৰত্যাখ্যান কৰিলে বা handshake ব্যৰ্থ হ'লে plaintext-লৈ ফেলবেক কৰে।
- `require`: TLS আপগ্ৰেড বাধ্যতামূলক, কিন্তু certificate validation কৰা নহয় (libpq-ৰ semantics-ৰ সৈতে সামঞ্জস্যপূৰ্ণ)।
- `verify-ca`: certificate chain-টো validation কৰে, কিন্তু hostname-টো নহয়; `verify-full`: chain আৰু hostname—দুয়োটাই validation কৰে। root certificate প্ৰথমে `SSL_CERT_FILE`-ৰ পৰা পঢ়া হয়; নহ'লে সাধাৰণ system bundles (Debian, RHEL, Alpine আৰু অন্যান্য paths) ক্ৰমানুসৰি পৰীক্ষা কৰা হয়, আৰু শেষত `SSL_CERT_DIR` directory-লৈ fallback কৰা হয়।

## জ্ঞাত সীমাবদ্ধতাসমূহ

- `repl slot-status`-এ `pg_replication_slots`-ৰ পৰা raw LSN আউটপুট কৰে; `pgoutput` আৰু TiKV `ResolvedTs`-ৰ end-to-end latency-ৰ বাবে TiKV/CDC runtime-লৈ প্ৰত্যক্ষ সংযোগৰ প্ৰয়োজন, যিটো এই CLI-এ স্থাপন নকৰে।
- `doctor`-এ PD, keyspace, মুঠ Region সংখ্যা, Store স্বাস্থ্য (PD-এ প্ৰকাশ কৰা `slow_score`-সহ), আৰু PG প'ৰ্টৰ প্ৰাপ্যতা প্ৰতিবেদন কৰে; প্ৰতি-table Region-ৰ বিতৰণ আৰু hotspot detection-ৰ বাবে অতিৰিক্ত PD statistics interfacesৰ প্ৰয়োজন।

## পৰীক্ষা

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

পৰীক্ষাৰ coverage:

- `clap_args` parsing, `serde_nt` configuration-ৰ অগ্ৰাধিকাৰ, `--sslmode` / `--no-tls`, আৰু `role@org` target formatting।
- SQL generation, duration parsing, JSON/CSV formatting, আৰু hash chunking logic।
- `pg/net` listener-ৰ ওপৰত নিৰ্মিত এটা হালুকা mock PG Wire responder: cleartext আৰু SCRAM-SHA-256 authentication, `shell -c`, `billing current`, `org create` DDL pass-through validation, আৰু `42501` passthrough।
- `sslmode=allow`-এ plaintext-ক `28000`-ৰ সৈতে প্ৰত্যাখ্যান কৰাৰ পিছত পুনৰ সংযোগ স্থাপন কৰি TLS-লৈ আপগ্ৰেড কৰে; `hash_page` ত্ৰুটিৰ পিছতো সংযোগটো পুনৰ ব্যৱহাৰযোগ্য হৈ থাকে।
- Simulates PD আৰু PG এণ্ডপইণ্টসমূহ যেহেতু `doctor`-এ কোনো Store অফলাইন বা অতিভিৰত থাকিলে, Region-ৰ সংখ্যা অনুপস্থিত থাকিলে, বা প্ৰয়োজনীয় TLS প্ৰত্যাখ্যান কৰিলে অশূন্য এক্জিট কোড ঘূৰাই দিয়ে নে নাই সেয়া পৰীক্ষা কৰিব।
