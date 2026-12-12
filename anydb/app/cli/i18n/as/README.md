# anydb_cli

`anydb` হৈছে anydb-ৰ একীকৃত কমাণ্ড-লাইন প্ৰৱেশবিন্দু: ই কেৱল সম্পূৰ্ণ Rust-ত ৰূপায়িত PostgreSQL v3 ইণ্টাৰেক্টিভ ক্লায়েণ্টেই নহয়, বৰং টেনেণ্ট, ডেটাবেছ, ৰোল, ৰেপ্লিকেচন আৰু বিলিংৰ বাবেও একক অপাৰেচন-মেইntenance সঁজুলি। বাইনেৰিৰ নাম `anydb` আৰু crate-ৰ নাম `anydb_cli`। ই ইচ্ছাকৃতভাৱে `app/embed`-ৰ ওপৰত নিৰ্ভৰ নকৰে, সেয়েহে ইম্বেডেড ইঞ্জিনৰ সৈতে সমান্তৰালভাৱে বিল্ড কৰিব পাৰি।

প্ৰ’ট’কল স্তৰে পোনপটীয়াকৈ [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)-ৰ ফ্ৰেমিং আৰু TLS ট্ৰান্সমিছন, [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)-ৰ ষ্টাৰ্টআপ পেকেট, SCRAM-SHA-256, `RowDescription` আৰু `DataRow` এনক’ডিং-ডিক’ডিং পুনৰ ব্যৱহাৰ কৰে। keyspace আৰু নিৰীক্ষণ কমাণ্ডসমূহ PD HTTP API v2-ৰ জৰিয়তে অ্যাক্সেছ কৰা হয়; TiKV ক্লায়েণ্ট ৰানটাইম আৰম্ভ কৰাৰ প্ৰয়োজন নাই।

## বৈশিষ্ট্যসমূহ

- একক-ক’ৰ `hio` ৰানটাইমত কানেকচন, TLS আৰু PD HTTP অনুৰোধ সকলো বৰ্তমান ক’ৰটোতে সম্পন্ন হয়; থ্ৰেডৰ মাজত কোনো অৱস্থা শ্বেয়াৰ কৰা নহয়।
- `clap_args`-এ কমাণ্ড-লাইন পাৰ্চিং কৰে আৰু স্বয়ংক্ৰিয় `--version` / `--help` সমৰ্থন কৰে; প্ৰতিটো ছাবকমাণ্ডৰ স্বতন্ত্ৰ সহায়-পৃষ্ঠা আছে।
- `serde_nt`-এ NestedText কনফিগাৰেচন পঢ়ে; অগ্ৰাধিকাৰৰ ক্ৰম স্থিৰভাৱে কমাণ্ড-লাইন > পৰিৱেশ চলক > `.nt` > ডিফল্ট মান।
- প্ৰমাণীকৰণে cleartext, MD5 আৰু SCRAM-SHA-256 (RFC 5802 / 7677) সমৰ্থন কৰে।
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` আৰু `--no-tls`-এ ট্ৰান্সমিছন সুৰক্ষা নিয়ন্ত্ৰণ কৰে; `--no-tls`-ৰ অগ্ৰাধিকাৰ সৰ্বোচ্চ।
- ফলাফল এককভাৱে সজোৱা টেবুল, CSV বা JSON ৰূপত আউটপুট কৰা হয়; JSON-ত পূৰ্ণসংখ্যা, ফ্ল’ট আৰু বুলিয়ন মূল প্ৰকাৰ বজাই ৰাখা হয়, বাকীবোৰ ষ্ট্ৰিং হিচাপে আউটপুট কৰা হয়।
- `42501` ছাৰ্ভাৰে ঘূৰাই পঠিয়ালে, প্ৰক্ৰিয়াটো অশূন্য এক্সিট ক’ডৰে বন্ধ হয় আৰু কাৰ্যকৰী HINT প্ৰিন্ট কৰে।

## বিল্ড আৰু ৰান

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

পোনপটীয়াকৈও ৰান কৰিব পাৰি:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## বিশ্বব্যাপী অপচনসমূহ

| অপচন | বিৱৰণ |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd-ৰ ঠিকনা, ডিফল্ট `127.0.0.1` |
| `--port <PORT>` | প’ৰ্ট, ডিফল্ট `5432` |
| `--user <USER>` | লগইন ৰোল; `role@tenant` ৰূপে লিখিব পাৰি |
| `--password <PASSWORD>` | পাসৱৰ্ড; নিদিয়া হ’লে `PGPASSWORD` পঢ়া হয় |
| `--database <DATABASE>` | লক্ষ্য ডেটাবেছ |
| `--tenant <TENANT>` | ছেশ্যনৰ টেনেণ্ট; `role@tenant`-ত থকা টেনেণ্টতকৈ অগ্ৰাধিকাৰ পায় |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace-ৰ প্ৰিফিক্স, ডিফল্ট `anydb` |
| `--pd <PD>` | PD HTTP ঠিকনা, ডিফল্ট `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | বাধ্যতামূলকভাৱে প্লেইনটেক্স্ট ব্যৱহাৰ কৰে, `sslmode` উপেক্ষা কৰে |
| `--format <FORMAT>` | `table`, `json`, `csv`, ডিফল্ট `table` |
| `--config <PATH>` | `.nt` কনফিগাৰেচন ফাইল পঢ়ে |

স্পষ্টভাৱে দিয়া `--keyspace-prefix`-ক ষ্টাৰ্টআপ পেৰামিটাৰ `keyspace` হিচাপে anydbd-লৈ পঠিয়াই দিয়া হয়; লগতে `keyspace` / `doctor` ছাবকমাণ্ডসমূহে PD API v2 অ্যাক্সেছ কৰিবলৈও ই ব্যৱহাৰ কৰে।

লগইন ৰুটিং `pg/server`-ৰ সৈতে সামঞ্জস্যপূৰ্ণ:

1. `--tenant` ষ্টাৰ্টআপ পেৰামিটাৰ `tenant` আৰু `options=-c tenant=...`-ৰ জৰিয়তে পাঠোৱা হয়।
2. `--user role@tenant`-এ যৌগিক ৰোল-নামটো পোনপটীয়াকৈ ছাৰ্ভাৰক পাৰ্চিং কৰিবলৈ দিয়ে।
3. TLS SNI-ত `--host` ব্যৱহাৰ কৰা হয়; সনদ `<tenant>.domain` নিয়ম অনুসৰি কভাৰ কৰা হ’লে, ছাৰ্ভাৰে আটাইতকৈ বাওঁফালৰ টেগৰ পৰা টেনেণ্টটো নিৰ্ণয় কৰে।

## কনফিগাৰেচন ফাইল

NestedText কনফিগাৰেচনৰ উদাহৰণ:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout` কেৱল `tenant create` / `tenant set-timeout`-ত স্পষ্টভাৱে কোনো টাইমআউট পেৰামিটাৰ নিদিয়া হ’লেহে `statement_timeout`-ৰ বাবে বিকল্প হিচাপে কাম কৰে। CLI-এ কোনো বিশ্বব্যাপী কঠিন সীমা আৰোপ নকৰে; চূড়ান্ত সীমাটো টেনেণ্ট, ডেটাবেছ, ৰোল আৰু ছেশ্যন—এই চাৰি স্তৰৰ মাজৰ অশূন্য ন্যূনতম মান হিচাপে নিৰ্ধাৰিত হয়।

## ছাবকমাণ্ডসমূহ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` বাৰে বাৰে ব্যৱহাৰ কৰিব পাৰি। ইণ্টাৰেক্টিভ মোডত `;`-এ ষ্টেটমেণ্ট শেষ কৰে, আৰু `\q`, `quit`, `exit`-এ বাহিৰ হয়। `RowDescription` আৰু `DataRow` প্ৰ’ট’কল স্তৰে পোনপটীয়াকৈ পাৰ্চিং কৰে; টেবুল মোডে কলামৰ প্ৰস্থ গণনা কৰিবলৈ ৰ’সমূহ সংগ্ৰহ কৰে, আৰু CSV / JSON-ও একেদৰে সমৰ্থন কৰে।

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load`-এ ডিফল্টত কেৱল লোড কৰে; উপস্থিত নাথাকিলে `--auto-create` যোগ কৰি `POST /pd/api/v2/keyspaces` চলোৱা হয়। `state`-এ অৱস্থা `ENABLED` নহ’লে অশূন্য এক্সিট ক’ড ঘূৰাই দিয়ে।

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use`-এ বৰ্তমান ছেশ্যনত `SET anydb.tenant` কাৰ্যকৰী কৰে; প্ৰক্ৰিয়া বন্ধ হোৱাৰ পিছত ই ৰৈ নাথাকে, সেয়েহে পৰৱৰ্তী কমাণ্ডত স্পষ্টভাৱে `--tenant acme` পাঠাব লাগিব।

টাইমআউট পেৰামিটাৰে `ms`, `s`, `m`, `h`, `d` ছাফিক্স সমৰ্থন কৰে আৰু `CREATE TENANT ... WITH (...)` বা `ALTER TENANT ... SET (...)` উৎপন্ন কৰে।

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET`-এ বৰ্তমান টেনেণ্টৰ সীমা অতিক্ৰম কৰিলে বা টেনেণ্টৰ ভিতৰৰ সীমা `0`-লৈ সেট কৰিলে, ছাৰ্ভাৰে `42501` ঘূৰাই দিয়ে; CLI-এ ইয়াক যেনে-তেনে প্ৰদৰ্শন কৰি মান কমাবলৈ বা `TenantAdmin`-ৰ সৈতে যোগাযোগ কৰিবলৈ সূচনা দিয়ে। `RESET`-এ অধঃস্তন স্তৰসমূহক পুনৰ টেনেণ্টৰ সীমা অনুসৰণ কৰায়।

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ৰোলসমূহ `SYS_META_ROLE`-ত (ফিজিকেল টেবুল 14) সংৰক্ষণ কৰা হয় আৰু টেনেণ্ট অনুসৰি বিচ্ছিন্ন থাকে; একে নামৰ ৰোল আন টেনেণ্টত দৃশ্যমান নহয়। `--conn-limit` আৰু টাইমআউটৰ সীমাও টেনেণ্টৰ ঊৰ্ধ্বসীমাৰ অধীনত থাকে।

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync`-এ `ORDER BY <pk>` অনুসৰি keyset পেজিং কৰে (`WHERE (pk...) > (last_pk...)`), প্ৰতিটো শাৰী প্ৰবাহমানভাৱে গণনা কৰি 256-বিটৰ নিশ্চিত XOF হেছ (`ihash`) উৎপন্ন কৰে; মেমৰি ব্যৱহাৰ O(1)। প্ৰতিটো ব্লকত শাৰীৰ সংখ্যা আৰু হেছ তুলনা কৰা হয়; প্ৰথম পাৰ্থক্যত পৰীক্ষা সম্পূৰ্ণ হোৱা শাৰীৰ সংখ্যা আউটপুট কৰি অশূন্য এক্সিট ক'ড ঘূৰাই দিয়ে। `--sslmode` / `--no-tls` দুয়ো প্ৰান্তত একেলগে কাৰ্যকৰী।

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

কেৱল-পঢ়া কুৱেৰী: `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` আৰু `pg_billing_usage_daily`। `export`-এ গ্লোবেল ফৰ্মেট `table` হ'লে স্বয়ংক্ৰিয়ভাৱে CSV-লৈ সলনি কৰে; JSON এক্সপ'ৰ্ট কৰিবলৈ `--format json` ব্যৱহাৰ কৰিব পাৰি।

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

ক্ৰমানুসৰে PD সংস্কৰণ, API v2 keyspace-ৰ অৱস্থা, Region-ৰ সংখ্যা, Store তালিকা (`slow_score`-সহ, যদি PD-এ প্ৰদান কৰে), আৰু PostgreSQL প'ৰ্টৰ প্লেইনটেক্সট সংযোগযোগ্যতা তথা `SSLRequest` প্ৰতিক্ৰিয়া পৰীক্ষা কৰা হয়। PD, TiKV (Region-ৰ সংখ্যা বা Store-ৰ অৱস্থা) অথবা PostgreSQL পৰীক্ষা ব্যৰ্থ হ'লে, অথবা keyspace অনুপস্থিত, সক্ৰিয় নহয়, Store অফলাইন, টোৱাম্বলন হ'লে বা `slow_score` 1-তকৈ বেছি হ'লে অশূন্য এক্সিট ক'ড ঘূৰাই দিয়ে; তথাপি নিৰ্ণয়ফল সম্পূৰ্ণৰূপে আউটপুট কৰা হয়।

## TLS-সম্পৰ্কীয় ব্যাখ্যা

- `disable`: কেৱল প্লেইনটেক্সট `StartupMessage` পঠিয়ায়।
- `allow`: প্ৰথমে প্লেইনটেক্সট `StartupMessage` পঠিয়ায়; ছাৰ্ভাৰে প্ৰত্যাখ্যান কৰিলে (যেনে `28000`), পুনৰ সংযোগ স্থাপন কৰি `SSLRequest`-ৰ জৰিয়তে TLS-লৈ আপগ্ৰেড কৰে। libpq-ৰ সৈতে সামঞ্জস্যপূৰ্ণ।
- `prefer`: প্ৰথমে `SSLRequest` পঠিয়ায়; ছাৰ্ভাৰে গ্ৰহণ কৰিলে TLS-লৈ আপগ্ৰেড কৰে, প্ৰত্যাখ্যান বা হেণ্ডশেক ব্যৰ্থ হ'লে প্লেইনটেক্সটলৈ ঘূৰি যায়।
- `require`: TLS-লৈ আপগ্ৰেড কৰাটো বাধ্যতামূলক, কিন্তু সনদ পৰীক্ষা নকৰে (libpq-ৰ অৰ্থব্যৱস্থাৰ সৈতে সামঞ্জস্যপূৰ্ণ)।
- `verify-ca`: সনদ-শৃংখল পৰীক্ষা কৰে, কিন্তু হোষ্টনেম পৰীক্ষা নকৰে; `verify-full`: সনদ-শৃংখল আৰু হোষ্টনেম—দুয়োটাই পৰীক্ষা কৰে। ৰুট সনদৰ বাবে প্ৰথমে `SSL_CERT_FILE` পঢ়া হয়; সেয়া নথকাৰ ক্ষেত্ৰত ক্ৰমানুসৰে সাধাৰণ ছিষ্টেম বাণ্ডলসমূহ (Debian, RHEL, Alpine আদিৰ পাথ) অনুসন্ধান কৰা হয়; শেষত `SSL_CERT_DIR` ডাইৰেক্টৰীলৈ ঘূৰি যায়।

## জ্ঞাত সীমা

- `repl slot-status`-এ `pg_replication_slots`-ৰ মূল LSN আউটপুট কৰে; `pgoutput`-ৰ এণ্ড-টু-এণ্ড বিলম্ব আৰু TiKV-ৰ `ResolvedTs` পৰীক্ষাৰ বাবে TiKV/CDC ৰানটাইমৰ সৈতে প্ৰত্যক্ষ সংযোগৰ প্ৰয়োজন, কিন্তু এই CLI-এ সেই সংযোগ স্থাপন নকৰে।
- `doctor`-এ PD, keyspace, Region-ৰ মুঠ সংখ্যা, Store-ৰ স্বাস্থ্য (PD-এ প্ৰকাশ কৰা `slow_score`-সহ) আৰু PG প'ৰ্টৰ সংযোগযোগ্যতা প্ৰদান কৰে; প্ৰতিটো টেবুলৰ Region বিতৰণ আৰু হটছপট বিশ্লেষণৰ বাবে অতিৰিক্ত PD পৰিসংখ্যা ইণ্টাৰফেচৰ প্ৰয়োজন।

## পৰীক্ষা

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

পৰীক্ষাৰ পৰিসৰ:

- `clap_args` পাৰ্সিং, `serde_nt` কনফিগাৰেচনৰ অগ্ৰাধিকাৰ, `--sslmode` / `--no-tls` আৰু `role@tenant` লক্ষ্য ফৰ্মেটিং।
- SQL উৎপাদন, সময়-অৱধি বিশ্লেষণ, JSON/CSV ফৰ্মেটিং আৰু হেছ ব্লকিং যুক্তি।
- `pg/net` লিছনাৰ ব্যৱহাৰ কৰি নিৰ্মিত হালকা mock PG Wire ৰেছপন্ডাৰ: প্লেইনটেক্সট আৰু SCRAM-SHA-256 প্ৰমাণীকৰণ, `shell -c`, `billing current`, `tenant create` DDL-ৰ মূল ৰূপৰ পৰীক্ষা, আৰু `42501` পাৰ-থ্ৰু।
- `sslmode=allow`-এ প্লেইনটেক্সট `28000`-ৰ দ্বাৰা প্ৰত্যাখ্যাত হোৱাৰ পিছত পুনৰ সংযোগ স্থাপন কৰি TLS-লৈ আপগ্ৰেড কৰে; `hash_page`-ত ত্ৰুটি হোৱাৰ পিছতো সংযোগ পুনৰ ব্যৱহাৰ কৰিব পাৰি।
- PD আৰু PG এণ্ডপইণ্ট অনুকৰণ কৰি অফলাইন বা অতিভাৰগ্ৰস্ত Store, অনুপস্থিত Region-ৰ সংখ্যা, আৰু বাধ্যতামূলক TLS প্ৰত্যাখ্যাত হোৱাৰ ক্ষেত্ৰত `doctor`-এ অশূন্য এক্সিট ক'ড ঘূৰাই দিয়ে বুলি নিশ্চিত কৰা হয়।
