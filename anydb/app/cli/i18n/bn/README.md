# anydb_cli

`anydb` হলো anydb-এর একীকৃত কম্যান্ড লাইন এন্ট্রি পয়েন্ট: এটি PostgreSQL v3-এর জন্য পিওর Rust ইন্টারঅ্যাক্টিভ ক্লায়েন্ট এবং অর্গানাইজেশন, ডাটাবেস, রোল, রিপ্লিকেশন ও বিলিং-এর জন্য অপারেশনাল টুল। এই বাইনারিটির নাম `anydb`, ক্রেটের নাম `anydb_cli`, এবং ইমবেড্ডেড ইঞ্জিনের সাথে সমান্তরাল বিল্ডের জন্য `app/embed`-এর উপর নির্ভরতা স্পষ্টভাবে এড়ানো হয়েছে।

প্রোটোকল স্তর সরাসরি [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) থেকে ফ্রেম ফরম্যাট ও TLS ট্রান্সমিশন, এবং [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) থেকে স্টার্টআপ প্যাকেজ, SCRAM-SHA-256, `RowDescription` এবং `DataRow`-এর এনকোডিং/ডিকোডিং ব্যবহার করেছে।

## বৈশিষ্ট্যসমূহ

- সিংগল-কোর `hio` রানটাইমে সংযোগ ও TLS হ্যান্ডশেক উভয়ই বর্তমান কোরে প্রসেস করা হয়; বিভিন্ন থ্রিডের মধ্যে কোনো স্টেয়ার শেয়ার করা হয় না।
- `clap_args` কমান্ড-লাইন পার্সিং সামলে এবং স্বয়ংক্রিয়ভাবে `--version` / `--help` প্রদান করে; প্রতিটি সাবকমান্ডের নিজস্ব হেল্প পেজ রয়েছে।
- `serde_nt` NestedText কনফিগারেশন পড়ার জন্য ব্যবহৃত হয়; প্রায়োরিটি নির্ধারিত: কমান্ড-লাইন > এনভায়রনমেন্ট ভ্যারিয়েবল > `.nt` ফাইল > ডিফল্ট মান।
- প্রমাণীকরণে প্লেইনটেক্সট, MD5 ও SCRAM-SHA-256 (RFC 5802 / 7677) সমর্থিত।
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ও `--no-tls` দিয়ে ট্রান্সপোর্ট নিরাপত্তা নিয়ন্ত্রণ করা হয়; এর মধ্যে `--no-tls`-এর প্রায়োরিটি সর্বোচ্চ।
- ফলাফলসমূহ একনির্ভরভাবে এলাigne টেবিল, CSV বা JSON ফরম্যাটে আউটপুট করা হয়; JSON-এ পূর্ণসংখ্যা, দশমিক ও বুলাইন নিজস্ব টাইপ ধরে রাখে, বাকি সব মান স্ট্রিং রূপে আউটপুট হয়।
- সার্ভার `42501` ফেরত দিলে, প্রসেস নন-জিরো এক্সিট কোডে সমাপ্ত হবে এবং একটি কার্যকরী HINT বার্তা প্রদর্শন করবে।

## বিল্ড ও চালানো

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

সরাসরি চালানোও সম্ভব:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## বৈশ্বিক অপশনসমূহ

- `--host <HOST>`: PostgreSQL / anydbd ঠিকানা, ডিফল্ট `127.0.0.1`
- `--port <PORT>`: পোর্ট, ডিফল্ট `5432`
- `--user <USER>`: লগইন রোল, `role@org` রূপে লেখা যাবে
- `--password <PASSWORD>`: পাসওয়ার্ড; প্রদান না হলে `PGPASSWORD` থেকে পড়া হবে
- `--database <DATABASE>`: লক্ষ্য ডাটাবেস
- `--org <ORG>`: সেশন অর্গানাইজেশন; এর অগ্রাধিকার `role@org`-এর অর্গানাইজেশনের চেয়ে বেশি
- `--keyspace-prefix <PREFIX>`: সব ইঞ্জিনের জন্য শেয়ার্ড কীস্পেস প্রিফিক্স, ডিফল্ট `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: প্লেইনটেক্সট ট্রান্সমিশন বাধ্যতামূলকভাবে ব্যবহার করে, `sslmode` উপেক্ষা করে
- `--format <FORMAT>`: `table`, `json`, `csv`; ডিফল্ট `table`
- `--config <PATH>`: `.nt` কনফিগারেশন ফাইল পড়ে

স্পষ্টভাবে দেওয়া `--keyspace-prefix` কে anydbd-এ `keyspace` স্টার্টআপ প্যারামিটার হিসেবে পাস করা হবে।

লগইন রাউটিং `pg/server`-এর সাথে সামঞ্জস্যপূর্ণ:

1. `--org` `org` স্টার্টআপ প্যারামিটার ও `options=-c org=...` মাধ্যমে পাস করা হয়।
2. `--user role@org` জটিল ভূমিকা-নাম সরাসরি সার্ভারে পাস করে রিজলভ করে।
3. TLS SNI `--host` ব্যবহার করে; যখন সার্টিফিকেট `<org>.domain` কনভেনশন কভার করে, সার্ভার সর্ব-বাম লেবেল থেকে org নিরূপণ করে।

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
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` কেবল `org create` / `org set-timeout`-এ সুস্পষ্ট টাইমআউট প্যারামিটার নির্দিষ্ট না থাকলে `statement_timeout`-এর ফলব্যাক মান হিসেবে ব্যবহৃত হয়। CLI-তে কোনো গ্লোবাল হার্ড লিমিট সেট করা হয় না; প্রকৃত কার্যকর সীমা হলো org, ডেটাবেস, ভূমিকা ও সেশন স্তরের মধ্যে সবচেয়ে ছোট নন-জিরো মান।

## সাবকমান্ডসমূহ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` একাধিকবার ব্যবহার করা যায়। ইন্টারঅ্যাক্টিভ মোডে, স্টেটমেন্ট `;` দিয়ে শেষ হয়, `\q`, `quit` বা `exit` দিয়ে সেশন সমাপ্ত করা যায়। `RowDescription` ও `DataRow` প্রোটোকল স্তর সরাসরি পার্স করে; টেবিল মোডে কলাম-প্রস্থ গণনার জন্য সারি সংগ্রহ করা হয়; CSV / JSON ফরম্যাটও সমর্থিত।

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` বর্তমান সেশনে `SET anydb.org` চালায়, কিন্তু এই সেটিং প্রসেস বন্ধ হলে সংরক্ষিত থাকে না; পরবর্তী কমান্ডে `--org acme` সুস্পষ্টভাবে পাস করতে হবে।

টাইমআউট প্যারামিটার `ms`, `s`, `m`, `h` ও `d` সফিক্স সমর্থন করে, যা `CREATE ORG ... WITH (...)` বা `ALTER ORG ... SET (...)` তৈরি করে।

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` বর্তমান প্রতিষ্ঠানের সীমা অতিক্রম করলে, অথবা প্রতিষ্ঠানের অভ্যন্তরীণ সীমা `0` সেট করলে, সার্ভার `42501` ফেরত দেয়; CLI ত্রুটিটি অপরিবর্তিত প্রদর্শন করে এবং মান কমিয়ে দেওয়ার বা `OrgAdmin`-কে যোগাযোগের পরামর্শ দেয়। `RESET` সাব-স্তরকে প্রতিষ্ঠানের সীমা পুনর্অর্জনে বাধ্য করে।

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ভূমিকাগুলো `SYS_META_ROLE`-এ (ভৌত টেবিল 14) সংরক্ষিত থাকে এবং প্রতিষ্ঠান-নির্ভরভাবে বিচ্ছিন্ন করা হয়; একই নামের ভূমিকা অন্য প্রতিষ্ঠানে দৃশ্যমান নয়। `--conn-limit` ও টাইমআউট সীমাও প্রতিষ্ঠানের সীমায় বদ্ধ।

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` (অর্থাৎ `WHERE (pk...) > (last_pk...)`) দিয়ে কি-সেট পেজিনেশন চালায়, O(1) মেমোরে সারি-প্রতি-সারি স্ট্রিমিং-এ 256-বিট নির্ধারিত XOF হ্যাশ (`ihash`) হিসাব করে। প্রতিটি ব্লকে সারি-সংখ্যা ও হ্যাশ-মানের তুলনা হয়; প্রথম তফাৎ শনাক্তের সময় প্রমাণিত সারি-সংখ্যা আউটপুট হয় এবং নন-জিরো এক্সিট কোড ফেরত দেওয়া হয়। `--sslmode` / `--no-tls` দুই প্রান্তে একসময় প্রয়োগ হয়।

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ও `pg_billing_usage_daily`-এর ওপর রিড-ওনলি কোয়েরি। গ্লোবাল ফরম্যাট `table` হলে `export` স্বয়ংক্রিয়ভাবে CSV-তে ফলব্যবহার করে; `--format json` ব্যবহার করলে JSON-এ রপ্তানি করা যায়।

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

কনফিগার করা কীস্পেস প্রিফিক্স এবং নির্বাচিত ইঞ্জিন (`--engine`) রিপোর্ট করে, এবং `pg` সক্রিয় থাকলে PostgreSQL পোর্টের প্লেইনটেক্সট সংযোগযোগ্যতা ও `SSLRequest` রেসপন্স পরীক্ষা করে। যখন `--engine`-এর মান অবৈধ হয়, PostgreSQL প্রোব ব্যর্থ বা টাইমআউট হয়, অথবা TLS প্রয়োজন কিন্তু প্রত্যাখ্যাত হয়, তখন নন-জিরো এক্সিট কোড রিটার্ন করে; সম্পূর্ণ ডায়াগনস্টিক আউটপুট তবুও তৈরি হবে।

## TLS সংক্রান্ত নির্দেশনা

- `disable`: কেবল প্লেইনটেক্সট `StartupMessage` পাঠানো হয়।
- `allow`: প্রথমে প্লেইনটেক্সট `StartupMessage` পাঠানো হয়; সার্ভার প্রত্যাখ্যান করলে (যেমন `28000` ফেরত দিলে) পুনরায় সংযোগ স্থাপন করে `SSLRequest`-এর মাধ্যমে TLS-তে আপগ্রেড করা হয়। libpq-এর আচরণের সঙ্গে সামঞ্জস্যপূর্ণ।
- `prefer`: প্রথমে `SSLRequest` পাঠানো হয়; সার্ভার গ্রহণ করলে TLS-তে আপগ্রেড করা হয়, প্রত্যাখ্যান বা হ্যান্ডশেক ব্যর্থ হলে প্লেইনটেক্সট সংযোগে ফলব্যবহার করা হয়।
- `require`: TLS-তে আপগ্রেড করা বাধ্যতামূলক, তবে সার্টিফিকেট যাচাই করা হয় না (libpq-এর সিমান্টিক্সের সঙ্গে সামঞ্জস্যপূর্ণ)।
- `verify-ca`: সার্টিফিকেট চেইন যাচাই করা হয়, তবে হোস্টনাম যাচাই করা হয় না; `verify-full`: সার্টিফিকেট চেইন ও হোস্টনাম—উভয়ই যাচাই করা হয়। প্রথমে `SSL_CERT_FILE` থেকে রুট সার্টিফিকেট পড়া হয়; পাওয়া না গেলে ক্রমে সাধারণ সিস্টেম সার্টিফিকেট প্যাকেজগুলো (Debian, RHEL, Alpine এবং অন্যান্য পাথ) পরীক্ষা করা হয়, শেষপর্যন্ত `SSL_CERT_DIR` ডিরেক্টরিতে ফলব্যবহার করা হয়।

## পরিচিত সীমাবদ্ধতা

- `repl slot-status` `pg_replication_slots`-এ থাকা মূল LSN আউটপুট দেয়; `pgoutput` ও রেপ্লিকেশন ওয়াটারমার্কের এন্ড-টু-এন্ড লেটেন্সি সরাসরি সার্ভারের রেপ্লিকেশন রানটাইম কোয়েরি করতে হয়।
- `doctor` নোড রিচেবিলিটি, TLS নেগোশিয়েশন এবং ইঞ্জিন সুইচ কনফিগারেশন পরীক্ষা করে, টেবিল-লেভেল শার্ড বিন্যাসের তথ্য দেয় না।

## পরীক্ষা

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

পরীক্ষার আওতা:

- `clap_args` পার্সিং, `serde_nt` কনফিগারেশনের অগ্রাধিকার, `--sslmode` / `--no-tls` এবং `role@org` টার্গেট ফরম্যাট।
- SQL তৈরি, ডিউরেশন পার্সিং, JSON/CSV ফরম্যাটিং এবং হ্যাশ-ব্লকিং লজিক।
- `pg/net` লিসেনারভিত্তিক হালকা PG Wire অনুকৃত প্রতিক্রিয়াদাতা: প্লেইনটেক্সট ও SCRAM-SHA-256 অথেন্টিকেশন, `shell -c`, `billing current`, `org create` DDL পাস-থ্রু ভেরিফিকেশন এবং `42501` পাস-থ্রু সমর্থন করে।
- `sslmode=allow`-এ প্লেইনটেক্সট সংযোগ `28000` ত্রুটির কারণে প্রত্যাখ্যাত হলে পুনরায় সংযোগ স্থাপন করে TLS-তে আপগ্রেড করা হয়; `hash_page` ত্রুটি ঘটলেও সংযোগটি পুনর্ব্যবহার করা যায়।
- PostgreSQL TCP ও `SSLRequest` এন্ডপয়েন্ট সিমুলেট করে যাচাই করে যে, পোর্টে পৌঁছানো যায় না বা প্রয়োজনীয় TLS প্রত্যাখ্যাত হলে `doctor` নন-জিরো এক্সিট কোড রিটার্ন করে কি না।
