# anydb_cli

`anydb` হলো anydb-এর একীভূত কমান্ড-লাইন প্রবেশপথ: এটি শুধুমাত্র নিখুঁত Rust-এ বাস্তবায়িত PostgreSQL v3 ইন্টারঅ্যাকটিভ ক্লায়েন্ট মাত্র নয়, বরং টেন্যান্ট, ডেটাবেস, রোল, রিপ্লিকেশন ও বিলিংয়ের জন্যও একক অপারেটিংস টুল। বাইনারির নাম `anydb`, crate-এর নাম `anydb_cli`; ইচ্ছাকৃতভাবে `app/embed`-এর ওপর নির্ভরতা নেই, তাই এটি এমবেডেড ইঞ্জিনের সাথে সমান্তরালভাবে বিল্ড করা যায়।

প্রোটোকল স্তরটি সরাসরি [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)-এর ফ্রেমিং ও TLS ট্রান্সমিশন এবং [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)-এর স্টার্টআপ প্যাকেট, SCRAM-SHA-256, `RowDescription` ও `DataRow` এনকোডিং/ডিকোডিং পুনর্ব্যবহার করে। keyspace ও পরিদর্শন কমান্ডগুলো PD HTTP API v2-এর মাধ্যমে অ্যাক্সেস করা হয়; TiKV ক্লায়েন্ট রানটাইম চালু করার প্রয়োজন নেই।

## বৈশিষ্ট্য

- একক-কোর `hio` রানটাইমে কানেকশন, TLS ও PD HTTP অনুরোধ—সবই বর্তমান কোরে সম্পন্ন হয়; কোনো ক্রস-থ্রেড শেয়ার্ড স্টেট নেই।
- `clap_args` কমান্ড-লাইন পার্সিংয়ের দায়িত্বে থাকে এবং স্বয়ংক্রিয় `--version` / `--help` সমর্থন করে; প্রতিটি সাবকমান্ডের আলাদা হেল্প পেজ আছে।
- `serde_nt` NestedText কনফিগারেশন পড়ে; অগ্রাধিকার ক্রম নির্দিষ্ট: কমান্ড-লাইন > পরিবেশ চলক > `.nt` > ডিফল্ট মান।
- অথেনটিকেশনে cleartext, MD5 ও SCRAM-SHA-256 (RFC 5802 / 7677) সমর্থিত।
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` এবং `--no-tls` ট্রান্সমিশন নিরাপত্তা নিয়ন্ত্রণ করে; `--no-tls`-এর অগ্রাধিকার সর্বোচ্চ।
- ফলাফল সর্বদা অ্যালাইনড টেবিল, CSV বা JSON আকারে আউটপুট হয়; JSON-এ পূর্ণসংখ্যা, ভরতি ও বুলিয়ান মানের মূল প্রকার বজায় থাকে, বাকিগুলো স্ট্রিং হিসেবে আউটপুট হয়।
- `42501` সার্ভার থেকে ফেরত এলে, প্রসেসটি শূন্য-নন এক্সিট কোডসহ সমাপ্ত হয় এবং কার্যকর HINT প্রদর্শন করে।

## বিল্ড ও চালাத

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

সরাসরি চালানোও সম্ভব:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## সার্বজনীন অপশন

| অপশন | বিবরণ |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd ঠিকানা, ডিফল্ট `127.0.0.1` |
| `--port <PORT>` | পোর্ট, ডিফল্ট `5432` |
| `--user <USER>` | লগইন রোল; `role@tenant` আকারে লেখা যায় |
| `--password <PASSWORD>` | পাসওয়ার্ড; দেওয়া না থাকলে `PGPASSWORD` থেকে পড়া হয় |
| `--database <DATABASE>` | লক্ষ্য ডেটাবেস |
| `--tenant <TENANT>` | সেশনের টেন্যান্ট; `role@tenant`-এর টেন্যান্টের চেয়ে অগ্রাধিকার পায় |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace প্রিফিক্স, ডিফল্ট `anydb` |
| `--pd <PD>` | PD HTTP ঠিকানা, ডিফল্ট `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`、`allow`、`prefer`、`require`、`verify-ca`、`verify-full` |
| `--no-tls` | জোরপূর্বক প্লেনটেক্সট, `sslmode` উপেক্ষা করে |
| `--format <FORMAT>` | `table`、`json`、`csv`, ডিফল্ট `table` |
| `--config <PATH>` | `.nt` কনফিগারেশন ফাইল পড়ে |

স্পষ্টভাবে দেওয়া `--keyspace-prefix` স্টার্টআপ প্যারামিটার `keyspace` হিসেবে anydbd-তে পাঠানো হয় এবং একই সাথে `keyspace` / `doctor` সাবকমান্ডের পক্ষে PD API v2 অ্যাক্সেসের ব্যবস্থা করে।

লগইন রুটিং `pg/server`-এর সাথে সজ্জিত:

1. `--tenant` স্টার্টআপ প্যারামিটার `tenant` ও `options=-c tenant=...`-এর মাধ্যমে পাঠানো হয়।
2. `--user role@tenant` কম্পজিট রোলনামটি সরাসরি সার্ভারে পার্স করার জন্য প্রদান করে।
3. TLS SNI-তে `--host` ব্যবহৃত হয়; সার্টিফিকেট `<tenant>.domain` কৌতুকের সাথে ওভাররাইট হলে সার্ভার বাম দিকের প্রথম লেবেল থেকে টেন্যান্ট শনাক্ত করে।

## কনফিগারেশন ফাইল

NestedText কনফিগারেশনের উদাহরণ:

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

`default_tenant_timeout` কেবল `tenant create` / `tenant set-timeout`-এ স্পষ্টভাবে কোনো টাইমআউট প্যারামিটার না দিলেই `statement_timeout`-এর ফলব্যাক হিসেবে ব্যবহৃত হয়। CLI কোনো সার্বজনীন হার্ড আপার লিমিট আরোপ করে না; চূড়ান্ত সীমাটি টেন্যান্ট, ডেটাবেস, রোল ও সেশন—এই চার স্তরের মধ্যে শূন্য-নন মানগুলোর সর্বনিম্ন থেকে নেওয়া হয়।

## উপ-কমান্ড

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` বারবার ব্যবহার করা যায়। ইন্টারেক্টিভ মোডে `;` দিয়ে স্টেটমেন্ট শেষ করা হয়, `\q`、`quit`、`exit` দিয়ে বের হওয়া যায়। `RowDescription` ও `DataRow` সরাসরি প্রোটোকল স্তরে বিশ্লেষিত হয়; টেবিল মোডে কলামের প্রস্থ গণনা করতে সারিগুলো সংগ্রহ করা হয়; CSV / JSON-ও সমর্থিত।

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ডিফল্টতে শুধু লোড করে; অনুপস্থিত হলে `--auto-create` যোগ করে `POST /pd/api/v2/keyspaces`-এ যায়। `state`-এর অবস্থা `ENABLED` না হলে শূন্য-নন এক্সিট কোড ফেরত দেয়।

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` বর্তমান সেশনে `SET anydb.tenant` নির্বাহ করে; প্রসেস বন্ধ হওয়ার পর এটি সংরক্ষিত থাকে না; পরবর্তী কমান্ডে স্পষ্টভাবে `--tenant acme` পাঠান।

টাইমআউট প্যারামিটারে `ms`、`s`、`m`、`h`、`d` সাপফিক্স সমর্থিত; এগুলো `CREATE TENANT ... WITH (...)` বা `ALTER TENANT ... SET (...)` তৈরি করে।

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` বর্তমান টেন্যান্টের সীমা অতিক্রম করলে অথবা টেন্যান্টের অভ্যন্তরীণ সীমা `0`-এ সেট করলে সার্ভার `42501` ফেরত দেয়; CLI এটি যেমন-তেমনভাবে প্রদর্শন করে এবং মান কমানো বা `TenantAdmin`-এর সঙ্গে যোগাযোগ করার পরামর্শ দেয়। `RESET` উপ-স্তরকে টেন্যান্টের সীমা পুনরায় অনুসরণ করায়।

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

রোলগুলো `SYS_META_ROLE`-এ (ফিজিক্যাল টেবিল 14) সংরক্ষিত থাকে এবং টেন্যান্ট অনুযায়ী বিচ্ছিন্ন থাকে; একই নামের রোল অন্য টেন্যান্টে দৃশ্যমান হয় না। `--conn-limit` ও টাইমআউটের সীমাও টেন্যান্টের সর্বোচ্চ সীমার অধীন।

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync`-এ `ORDER BY <pk>` অনুসারে keyset পেজিং করা হয় (`WHERE (pk...) > (last_pk...)`) এবং লাইন অনুসারে স্ট্রিমিংভাবে 256-বিটের নির্ধারক XOF হ্যাশ (`ihash`) গণনা করা হয়; মেমোরি ব্যবহার O(1)। প্রতি ব্লকের লাইনসংখ্যা ও হ্যাশ তুলনা করা হয়; প্রথম পার্থক্যের জায়গায় পরীক্ষিত লাইনসংখ্যা আউটপুট করে অশূন্য এক্সিট কোড ফেরত দেওয়া হয়। `--sslmode` / `--no-tls` উভয় প্রান্তেই একই সঙ্গে কার্যকর হয়।

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

শুধু-পড়া কোয়েরির মাধ্যমে `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` এবং `pg_billing_usage_daily` ডেটা পাওয়া যায়। `export`-এর গ্লোবাল ফরম্যাট `table` হলে এটি স্বয়ংক্রিয়ভাবে CSV ব্যবহার করে; `--format json` দিয়ে JSON-এ এক্সপোর্ট করা যায়।

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

ক্রমানুসারে PD সংস্করণ, API v2 keyspace-এর অবস্থা, Region-এর সংখ্যা, Store তালিকা (`slow_score`-সহ, যদি PD তা সরবরাহ করে) এবং PostgreSQL পোর্টের প্লেইনটেক্সট সংযোগযোগ্যতা ও `SSLRequest` প্রতিক্রিয়া পরীক্ষা করা হয়। PD, TiKV (Region-এর সংখ্যা বা Store-এর অবস্থা) অথবা PostgreSQL পরীক্ষা ব্যর্থ হলে, অথবা keyspace অনুপস্থিত, সক্রিয় নয়, Store অফলাইন, টম্বস্টোনযুক্ত অথবা `slow_score` 1-এর বেশি হলে অশূন্য এক্সিট কোড ফেরত দেওয়া হয়; তবু সম্পূর্ণ নির্ণয়ফল আউটপুট করা হয়।

## TLS ব্যাখ্যা

- `disable`: শুধু প্লেইনটেক্সট `StartupMessage` পাঠানো হয়।
- `allow`: প্রথমে প্লেইনটেক্সট `StartupMessage` পাঠানো হয়; সার্ভার প্রত্যাখ্যান করলে (যেমন `28000`) পুনরায় সংযোগ স্থাপন করে `SSLRequest`-এর মাধ্যমে TLS-তে আপগ্রেড করা হয়। এটি libpq-এর সঙ্গে সামঞ্জস্যপূর্ণ।
- `prefer`: প্রথমে `SSLRequest` পাঠানো হয়; সার্ভার গ্রহণ করলে TLS-তে আপগ্রেড করা হয়, আর প্রত্যাখ্যান বা হ্যান্ডশেক ব্যর্থ হলে প্লেইনটেক্সটে ফিরে আসা হয়।
- `require`: TLS-তে আপগ্রেড করা বাধ্যতামূলক, তবে সনদ যাচাই করা হয় না (libpq-এর সিমান্টিকের সঙ্গে সামঞ্জস্যপূর্ণ)।
- `verify-ca`: সনদ-শৃঙ্খল যাচাই করে, তবে হোস্টনাম যাচাই করে না; `verify-full`: সনদ-শৃঙ্খল ও হোস্টনাম—উভয়ই যাচাই করে। রুট সনদের জন্য প্রথমে `SSL_CERT_FILE` পড়া হয়; সেটি না থাকলে সাধারণ সিস্টেম বান্ডলগুলো (Debian, RHEL, Alpine ইত্যাদির পাথ) পর্যায়ক্রমে খোঁজা হয়; শেষে `SSL_CERT_DIR` ডিরেক্টরি ব্যবহার করা হয়।

## জ্ঞাত সীমাবদ্ধতা

- `repl slot-status` আউটপুটে `pg_replication_slots`-এর মূল LSN দেখানো হয়; `pgoutput`-এর প্রান্ত-থেকে-প্রান্ত বিলম্ব ও TiKV-এর `ResolvedTs` পরীক্ষার জন্য TiKV/CDC রানটাইমের সঙ্গে সরাসরি সংযোগ প্রয়োজন, কিন্তু এই CLI সেই সংযোগ স্থাপন করে না।
- `doctor` PD, keyspace ও Region-এর মোট সংখ্যা, Store-এর স্বাস্থ্য (PD-এর প্রকাশিত `slow_score`-সহ) এবং PG পোর্টের সংযোগযোগ্যতা সম্পর্কে তথ্য দেয়; প্রতি টেবিলের Region বণ্টন ও হটস্পট জানতে অতিরিক্ত PD পরিসংখ্যান ইন্টারফেস প্রয়োজন।

## পরীক্ষা

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

পরীক্ষার পরিসর:

- `clap_args` পার্সিং, `serde_nt` কনফিগারেশনের অগ্রাধিকার, `--sslmode` / `--no-tls` এবং `role@tenant` টার্গেটের ফরম্যাটিং।
- SQL তৈরি, সময়ব্যবধান বিশ্লেষণ, JSON/CSV ফরম্যাটিং এবং হ্যাশ ব্লকিং লজিক।
- `pg/net` লিসেনার ব্যবহার করে তৈরি একটি হালকা mock PG Wire রেসপন্ডার: প্লেইনটেক্সট ও SCRAM-SHA-256 অথেন্টিকেশন, `shell -c`, `billing current`, `tenant create` DDL-এর হুবহু যাচাই এবং `42501` পাস-থ্রু।
- `sslmode=allow`-এ প্লেইনটেক্সট `28000` দিয়ে প্রত্যাখ্যাত হলে পুনরায় সংযোগ স্থাপন করে TLS-তে আপগ্রেড করা হয়; `hash_page`-এ ত্রুটি ঘটলেও সংযোগটি পুনর্ব্যবহার করা যায়।
- PD ও PG এন্ডপয়েন্ট সিমুলেট করে যাচাই করা হয় যে অফলাইন বা অতিরিক্ত লোডযুক্ত Store, অনুপস্থিত Region-এর সংখ্যা, অথবা বাধ্যতামূলক TLS প্রত্যাখ্যানের ক্ষেত্রে `doctor` অশূন্য এক্সিট কোড ফেরত দেয়।
