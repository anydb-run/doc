# anydb_cli

`anydb` হলো anydb-এর একীভূত কমান্ড-লাইন প্রবেশবিন্দু: এটি PostgreSQL v3-এর জন্য একটি pure-Rust ইন্টারেক্টিভ ক্লায়েন্ট হিসেবেও কাজ করে এবং সংস্থা, ডেটাবেস, রোল, রেপ্লিকেশন ও বিলিং সংক্রান্ত সব অপারেশনের জন্য একটি একক সমাধানও। বাইনারিটির নাম `anydb`, ক্রেটটির নাম `anydb_cli`, এবং এটি ইচ্ছাকৃতভাবে `app/embed`-এর ওপর নির্ভরতা এড়িয়ে চলে, যাতে এটিকে এম্বেডেড ইঞ্জিনের সঙ্গে সমান্তরালে বিল্ড করা যায়।

প্রোটোকল লেয়ারটি সরাসরি [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)-এর ফ্রেমিং ও TLS ট্রান্সপোর্ট এবং [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)-এর স্টার্টআপ প্যাকেট, SCRAM-SHA-256, `RowDescription` ও `DataRow` এনকোডিং/ডিকোডিং পুনঃব্যবহার করে। Keyspace ও হেল্থ-চেক কমান্ডগুলো PD HTTP API v2-এর মাধ্যমে অ্যাক্সেস করা হয় এবং এগুলোর জন্য TiKV ক্লায়েন্ট রানটাইম চালু করার প্রয়োজন হয় না।

## বৈশিষ্ট্যসমূহ

- একক-কোর `hio` রানটাইমে কানেকশন, TLS এবং PD HTTP অনুরোধ—সবই বর্তমান কোরে পরিচালিত হয়; থ্রেডগুলোর মধ্যে কোনো শেয়ার্ড স্টেট থাকে না।
- `clap_args` কমান্ড-লাইন পার্সিং পরিচালনা করে এবং স্বয়ংক্রিয়ভাবে `--version` / `--help` সমর্থন করে; প্রতিটি সাবকমান্ডের নিজস্ব আলাদা সহায়তা পৃষ্ঠা রয়েছে।
- `serde_nt` NestedText কনফিগারেশন পড়ে; অগ্রাধিকারের ক্রম নির্দিষ্টভাবে কমান্ড লাইন > পরিবেশ চলক > `.nt` > ডিফল্ট।
- অথেন্টিকেশনে cleartext, MD5 এবং SCRAM-SHA-256 (RFC 5802 / 7677) সমর্থিত।
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` এবং `--no-tls` ট্রান্সপোর্ট সুরক্ষা নিয়ন্ত্রণ করে; `--no-tls`-এর অগ্রাধিকার সর্বোচ্চ।
- ফলাফলগুলো একইভাবে সারিবদ্ধ টেবিল, CSV বা JSON আকারে আউটপুট করা হয়; JSON-এ পূর্ণসংখ্যা, ভাসমান-বিন্দু সংখ্যা ও বুলিয়ান তাদের ন্যাটিভ টাইপ বজায় রাখে, আর বাকি সব মান স্ট্রিং আকারে প্রকাশিত হয়।
- সার্ভার যখন `42501` ফেরত পাঠায়, তখন প্রক্রিয়াটি অশূন্য কোডসহ বেরিয়ে যায় এবং একটি কার্যকর HINT প্রদর্শন করে।

## বিল্ড ও চালানো

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

আপনি এটি সরাসরিও চালাতে পারেন:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## বৈশ্বিক অপশনসমূহ

| অপশন | বিবরণ |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd ঠিকানা, ডিফল্ট `127.0.0.1` |
| `--port <PORT>` | পোর্ট, ডিফল্ট `5432` |
| `--user <USER>` | লগইন রোল; এটি `role@org` আকারে লেখা যেতে পারে |
| `--password <PASSWORD>` | পাসওয়ার্ড; প্রদান না করলে `PGPASSWORD` থেকে পড়া হয় |
| `--database <DATABASE>` | লক্ষ্য ডেটাবেস |
| `--org <ORG>` | সেশনের সংস্থা; `role@org`-এ থাকা সংস্থার তুলনায় অগ্রাধিকার পাবে |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace প্রিফিক্স, ডিফল্ট `anydb` |
| `--pd <PD>` | PD HTTP ঠিকানা, ডিফল্ট `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | `sslmode` উপেক্ষা করে ক্লিয়ারটেক্সট ব্যবহার বাধ্যতামূলক করে |
| `--format <FORMAT>` | `table`, `json`, `csv`; ডিফল্ট `table` |
| `--config <PATH>` | একটি `.nt` কনফিগারেশন ফাইল পড়ে |

স্পষ্টভাবে প্রদত্ত `--keyspace-prefix` কোনো anydbd-কে `keyspace` স্টার্টআপ প্যারামিটার হিসেবে পাঠানো হয় এবং একই সঙ্গে `keyspace` / `doctor` সাবকমান্ডগুলো PD API v2-এ অ্যাক্সেস করার জন্য এটি ব্যবহার করে।

লগইন রাউটিং `pg/server`-এর সঙ্গে সমন্বিত:

1. `--org`-কে `org` স্টার্টআপ প্যারামিটার এবং `options=-c org=...`-এর মাধ্যমে পাঠানো হয়।
2. `--user role@org` সমন্বিত রোল নামটি সরাসরি সার্ভারে রেজোলিউশনের জন্য পাঠায়।
3. TLS SNI `--host` ব্যবহার করে; যখন কোনো সার্টিফিকেট `<org>.domain` প্রথাকে অতিক্রম করে, সার্ভার বামদিকের সর্বোচ্চ লেবেল থেকে org নির্ণয় করে।

## কনফিগারেশন ফাইলসমূহ

NestedText কনফিগারেশনের উদাহরণ:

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

`default_org_timeout` শুধু `org create` / `org set-timeout`-এ কোনো টাইমআউট প্যারামিটার স্পষ্টভাবে নির্দিষ্ট না থাকলেই `statement_timeout`-এর জন্য ফলব্যাক হিসেবে কাজ করে। CLI কোনো বৈশ্বিক কঠোর সীমা আরোপ করে না; কার্যকর সীমা হলো org, ডেটাবেস, রোল এবং সেশন—এই চারটি স্তরের সবচেয়ে ছোট অশূন্য মান।

## সাবকমান্ডসমূহ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` বারবার ব্যবহারযোগ্য। ইন্টারেক্টিভ মোডে স্টেটমেন্টগুলো `;`-এ শেষ হয়, আর `\q`, `quit` বা `exit` সেশন সমাপ্ত করে। `RowDescription` এবং `DataRow` সরাসরি প্রোটোকল লেয়ার দ্বারা পার্স করা হয়; টেবিল মোড কলামের প্রস্থ গণনা করার জন্য সারিগুলো সংগ্রহ করে; CSV / JSON-ও সমর্থিত।

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ডিফল্টভাবে শুধু লোড করে; keyspace-টি অনুপস্থিত থাকলে `POST /pd/api/v2/keyspaces` অনুরোধ পাঠানোর জন্য `--auto-create` যোগ করুন। অবস্থা `ENABLED` না হলে `state` অশূন্য এক্সিট কোড ফেরত দেয়।

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` বর্তমান সেশনে `SET anydb.org` নির্বাহ করে এবং প্রসেস বন্ধ হওয়ার পর সেটি স্থায়ী থাকে না; পরবর্তী কমান্ডগুলোতে স্পষ্টভাবে `--org acme` পাঠাতে হবে।

টাইমআউট প্যারামিটারগুলো `ms`, `s`, `m`, `h`, এবং `d` সার্পিক্স সমর্থন করে, যা `CREATE ORG ... WITH (...)` অথবা `ALTER ORG ... SET (...)` তৈরি করে।

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

যখন `SET` বর্তমান org-এর সীমা অতিক্রম করে অথবা intra-org সীমা `0`-এ সেট করে, সার্ভার `42501` ফেরত দেয়; CLI এটি যেমন আছে তেমনই প্রদর্শন করে এবং মান কমানোর অথবা `OrgAdmin`-এর সঙ্গে যোগাযোগ করার পরামর্শ দেয়। `RESET` করলে চাইল্ড লেয়ারটি org-এর সীমা পুনরায় গ্রহণ করে।

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

রোলগুলো `SYS_META_ROLE`-এ (ফিজিক্যাল টেবিল 14) সংরক্ষিত থাকে এবং org অনুসারে পৃথক করা থাকে; একই নামের রোল অন্য org-গুলোতে অদৃশ্য থাকে। `--conn-limit` এবং টাইমআউটের সীমাগুলোও একইভাবে org-এর সর্বোচ্চ সীমার মধ্যে সীমাবদ্ধ থাকে।

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>`-এর মাধ্যমে কীসেট পেজিনেশন সম্পন্ন করে (`WHERE (pk...) > (last_pk...)`), এবং O(1) মেমোরিতে সারি সারি স্ট্রিমিংভাবে 256-বিটের নির্ধারক XOF হ্যাশ (`ihash`) গণনা করে। প্রতিটি ব্লকে সারির সংখ্যা এবং হ্যাশ তুলনা করা হয়; প্রথম বৈপরীত্যে সত্যাপিত সারির সংখ্যা প্রদর্শন করে এবং শূন্য-ছাড়া এক্সিট কোড ফেরত দেয়। `--sslmode` / `--no-tls` একই সঙ্গে উভয় প্রান্তে প্রযোজ্য।

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, এবং `pg_billing_usage_daily`-এর বিরুদ্ধে কেবল-পড়া কোয়েরি। গ্লোবাল ফরম্যাট `table` হলে `export` স্বয়ংক্রিয়ভাবে CSV-তে ফেরে; JSON হিসেবে এক্সপোর্ট করতে `--format json` ব্যবহার করুন।

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

ক্রমানুসারে PD সংস্করণ, API v2 কি-স্পেসের স্থিতি, রিজিয়নের সংখ্যা, স্টোরের তালিকা (PD প্রদান করলে `slow_score`-সহ), এবং PostgreSQL পোর্টে প্লেইনটেক্সট সংযোগসহ `SSLRequest` প্রতিক্রিয়া পরীক্ষা করে। PD, TiKV (রিজিয়নের সংখ্যা বা স্টোরের স্থিতি), বা PostgreSQL প্রোব ব্যর্থ হলে, কি-স্পেস অনুপস্থিত বা অক্ষম হলে, স্টোর অফলাইন বা টম্বস্টোনড হলে, অথবা `slow_score` 1-এর বেশি হলে শূন্যের বাইরে একটি এক্সিট কোড ফেরত দেওয়া হয়; তবে সম্পূর্ণ ডায়াগনস্টিক আউটপুট তবুও উৎপন্ন হয়।

## TLS-সংক্রান্ত নোট

- `disable`: কেবল প্লেইনটেক্সট `StartupMessage` পাঠায়।
- `allow`: প্রথমে একটি প্লেইনটেক্সট `StartupMessage` পাঠায়; সার্ভার তা প্রত্যাখ্যান করলে (যেমন, `28000`), পুনরায় সংযোগ স্থাপন করে এবং `SSLRequest`-এর মাধ্যমে TLS-তে আপগ্রেড করে। libpq-এর সঙ্গে সামঞ্জস্যপূর্ণ।
- `prefer`: প্রথমে `SSLRequest` পাঠায়; সার্ভার গ্রহণ করলে TLS-তে আপগ্রেড করে, প্রত্যাখ্যান বা হ্যান্ডশেক ব্যর্থ হলে প্লেইনটেক্সটে ফিরে আসে।
- `require`: TLS আপগ্রেড বাধ্যতামূলক, তবে সার্টিফিকেট যাচাই করা হয় না (libpq-এর সেমান্টিক্সের সঙ্গে সামঞ্জস্যপূর্ণ)।
- `verify-ca`: সার্টিফিকেট চেইন যাচাই করে, তবে হোস্টনাম যাচাই করে না; `verify-full`: চেইন ও হোস্টনাম—উভয়ই যাচাই করে। রুট সার্টিফিকেট প্রথমে `SSL_CERT_FILE` থেকে পড়া হয়; না হলে সাধারণ সিস্টেম বান্ডল (Debian, RHEL, Alpine, এবং অন্যান্য পাথ) ক্রমানুসারে পরীক্ষা করা হয়, শেষ ফলব্যাক হিসেবে `SSL_CERT_DIR` ডিরেক্টরি ব্যবহৃত হয়।

## জ্ঞাত সীমাবদ্ধতা

- `repl slot-status`-এ `pg_replication_slots` থেকে প্রাপ্ত র AW LSN প্রদর্শিত হয়; `pgoutput` এবং TiKV `ResolvedTs`-এর এন্ড-টু-এন্ড লেটেন্সির জন্য TiKV/CDC রানটাইমের সঙ্গে সরাসরি সংযোগ প্রয়োজন, যা এই CLI স্থাপন করে না।
- `doctor` PD, কি-স্পেস, মোট রিজিয়নের সংখ্যা, স্টোরের স্বাস্থ্য (PD দ্বারা প্রকাশিত `slow_score`-সহ), এবং PG পোর্টের পৌঁছানো যায় কি না—তা রিপোর্ট করে; প্রতি-টেবিল রিজিয়ন বণ্টন এবং হটস্পট শনাক্তকরণের জন্য অতিরিক্ত PD পরিসংখ্যান ইন্টারফেস প্রয়োজন।

## পরীক্ষা

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

পরীক্ষার আওতা:

- `clap_args` পার্সিং, `serde_nt` কনফিগারেশনের অগ্রাধিকার, `--sslmode` / `--no-tls`, এবং `role@org` টার্গেট ফর্ম্যাটিং।
- SQL জেনারেশন, সময়কাল পার্সিং, JSON/CSV ফর্ম্যাটিং, এবং হ্যাশ চাঙ্কিং লজিক।
- `pg/net` লিসেনারের ওপর নির্মিত একটি হালকা মক PG Wire রেসপন্ডার: ক্লিয়ারটেক্সট ও SCRAM-SHA-256 অথেনটিকেশন, `shell -c`, `billing current`, `org create` DDL পাস-থ্রু যাচাই, এবং `42501` পাসথ্রু।
- `sslmode=allow` প্লেইনটেক্সট `28000` দিয়ে প্রত্যাখ্যাত হওয়ার পর পুনরায় সংযোগ স্থাপন করে এবং TLS-তে আপগ্রেড করে; `hash_page` ত্রুটির পরেও সংযোগটি পুনর্ব্যবহারযোগ্য থাকে।
- এটি PD এবং PG এন্ডপয়েন্টগুলো সিমুলেট করে যাচাই করে যে কোনো Store অফলাইন বা অতিরিক্ত চাপে থাকলে, Region-এর সংখ্যা অনুপস্থিত থাকলে, অথবা প্রয়োজনীয় TLS প্রত্যাখ্যান করা হলে `doctor` একটি শূন্যেতর বের হওয়ার কোড ফেরত দেয়।
