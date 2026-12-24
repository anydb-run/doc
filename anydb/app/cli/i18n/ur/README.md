# anydb_cli

`anydb`، anydb کے لیے یکساں کمانڈ لائن انٹرفیس ہے: یہ PostgreSQL v3 کے لیے خالص Rust پر مبنی انٹرایکٹو کلائنٹ بھی ہے، اور تنظیموں، ڈیٹا بیسز، رولز، ریپلیکیشن اور بلنگ کے لیے جامع آپریشنل ٹول بھی۔ اس بائنری کا نام `anydb`، crate کا نام `anydb_cli` رکھا گیا ہے، اور جان بوجھ کر `app/embed` پر انحصار سے گریز کیا گیا ہے تاکہ اسے ایمبیڈڈ انجن کے ساتھ متوازی طور پر بلڈ کیا جا سکے۔

پروٹوکول لیئر براہِ راست [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) میں موجود فریم فارمیٹ اور TLS ٹرانسمیشن، نیز [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) میں موجود اسٹارٹ پیکیج، SCRAM-SHA-256، `RowDescription` اور `DataRow` کے انکوڈنگ/ڈیکوڈنگ کو دوبارہ استعمال کرتی ہے۔ کی اسپیس اور ہیلتھ چیکنگ کمانڈز تک PD HTTP API v2 کے ذریعے رسائی حاصل کی جاتی ہے، جس کے لیے TiKV کلائنٹ رن ٹائم شروع کرنے کی ضرورت نہیں ہوتی۔

## خصوصیات

- سنگل کور `hio` رن ٹائم میں کنکشنز، TLS اور PD HTTP درخواستیں سبھی موجودہ کور پر پروسیس ہوتی ہیں، اور تھریڈز کے درمیان کوئی اسٹیٹ مشترکہ نہیں ہوتی۔
- `clap_args` کمانڈ لائن پارسنگ سنبھالتا ہے اور خودکار طور پر `--version` / `--help` فراہم کرتا ہے؛ ہر سب کمانڈ کا اپنا الگ مدد کا صفحہ ہوتا ہے۔
- `serde_nt` NestedText کنفیگریشن پڑھنے کے لیے استعمال ہوتا ہے؛ ترجیح کا تسلسل مقررہ ہے: کمانڈ لائن > ماحولیاتی متغیرات > `.nt` فائل > ڈیفالٹ قدریں۔
- تصدیق میں پلین ٹیکسٹ، MD5 اور SCRAM-SHA-256 (RFC 5802 / 7677) کی حمایت ہے۔
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` اور `--no-tls` ٹرانسمیشن سیکیورٹی کو کنٹرول کرنے کے لیے استعمال ہوتے ہیں؛ ان میں `--no-tls` کی ترجیح سب سے زیادہ ہے۔
- نتائج کو یکساں طور پر متوازی ٹیبل، CSV یا JSON فارمیٹ میں آؤٹ پٹ کیا جاتا ہے؛ JSON میں صحیح اعداد، فلٹ اعداد اور بولین قدریں اپنی اصل قسم برقرار رکھتی ہیں، جبکہ باقی تمام قدریں اسٹرنگ کے طور پر آؤٹ پٹ ہوتی ہیں۔
- جب سرور `42501` واپس کرے تو عمل غیر صفر ایکزٹ کوڈ کے ساتھ ختم ہوگا اور ایک قابلِ عمل HINT پیغام چھپایا جائے گا۔

## بنانا اور چلانا

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

آپ براہِ راست یہ بھی چلا سکتے ہیں:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## عالمی آپشنز

| آپشن | وضاحت |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd کا پتہ، ڈیفالٹ `127.0.0.1` |
| `--port <PORT>` | پورٹ، ڈیفالٹ `5432` |
| `--user <USER>` | لاگ اِن رول؛ اسے `role@org` کی صورت میں لکھا جا سکتا ہے |
| `--password <PASSWORD>` | پاس ورڈ؛ اگر فراہم نہ کیا جائے تو `PGPASSWORD` سے پڑھا جائے گا |
| `--database <DATABASE>` | ہدفی ڈیٹا بیس |
| `--org <ORG>` | سیشن کی تنظیم؛ اس کی ترجیح `role@org` میں موجود تنظیم سے زیادہ ہے |
| `--keyspace-prefix <PREFIX>` | API v2 کی کی اسپیس پریفکس، ڈیفالٹ طور پر `anydb` |
| `--pd <PD>` | PD HTTP کا پتہ، ڈیفالٹ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | پلین ٹیکسٹ ٹرانسمیشن پر زور دینا، `sslmode` کو نظرانداز کرنا |
| `--format <FORMAT>` | `table`، `json`، `csv`؛ ڈیفالٹ طور پر `table` |
| `--config <PATH>` | ایک `.nt` کنفیگریشن فائل پڑھتا ہے |

صرافت کے ساتھ فراہم کردہ `--keyspace-prefix` کو `keyspace` اسٹارٹ پیرامیٹر کے طور پر anydbd تک پہنچایا جائے گا، اور `keyspace` / `doctor` سب کمانڈز اسے PD API v2 تک رسائی کے لیے استعمال کریں گی۔

لاگ اِن روٹنگ `pg/server` کے مطابق ہے:

1. `--org` کو `org` اسٹارٹ پیرامیٹر اور `options=-c org=...` کے ذریعے سرور تک پہنچایا جاتا ہے۔
2. `--user role@org` مرکب رول نام کو براہِ راست سرور کو پارس کرنے کے لیے بھیجتا ہے۔
3. TLS SNI کے لیے `--host` استعمال ہوتا ہے؛ جب سرٹیفکیٹ `<org>.domain` کے طے شدہ نام کو کور کرے تو سرور سب سے بائیں جانب والے لیبل سے org اخذ کرتا ہے۔

## کنفیگریشن فائلیں

NestedText کنفیگریشن کی مثال:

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

`default_org_timeout` صرف اس صورت میں `statement_timeout` کے لیے بیک اپ قدر کے طور پر استعمال ہوتا ہے جب `org create` / `org set-timeout` میں ٹائم آؤٹ پیرامیٹر صراحت کے ساتھ نہ دیا گیا ہو۔ CLI نے کوئی عالمی سخت حد مقرر نہیں کی؛ حقیقی طور پر نافذ حد تنظیم، ڈیٹا بیس، رول اور سیشن کی ہر سطح پر موجود سب سے چھوٹی غیر صفر قدر ہوتی ہے۔

## سب کمانڈز

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` کو بار بار استعمال کیا جا سکتا ہے۔ انٹرایکٹو موڈ میں اسٹیٹمنٹس `;` سے ختم ہوتی ہیں، اور `\q`، `quit` یا `exit` سے سیشن ختم کیا جا سکتا ہے۔ `RowDescription` اور `DataRow` کو پروٹوکول لیئر براہِ راست پارس کرتی ہے؛ ٹیبل موڈ کالمز کی چوڑائی کا حساب لگانے کے لیے قطاریں جمع کرتا ہے؛ CSV / JSON فارمیٹس کی بھی حمایت ہے۔

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ڈیفالٹ طور پر صرف لوڈنگ آپریشن انجام دیتا ہے؛ اگر کی اسپیس موجود نہ ہو تو `--auto-create` شامل کرکے `POST /pd/api/v2/keyspaces` درخواست بھیجی جا سکتی ہے۔ جب حالت `ENABLED` نہ ہو تو `state` غیر صفر ایکزٹ کوڈ واپس کرتا ہے۔

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` موجودہ سیشن میں `SET anydb.org` انجام دیتا ہے، لیکن یہ ترتیب عمل ختم ہونے کے بعد محفوظ نہیں رہتی؛ بعد کی کمانڈز کو صراحت کے ساتھ `--org acme` فراہم کرنا چاہیے۔

ٹائم آؤٹ پیرامیٹرز `ms`، `s`، `m`، `h` اور `d` سافکسز کو سپورٹ کرتے ہیں، اور `CREATE ORG ... WITH (...)` یا `ALTER ORG ... SET (...)` تیار کرتے ہیں۔

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

جب `SET` موجودہ تنظیم کی حد سے تجاوز کرے، یا تنظیم کی اندرونی حد کو `0` پر سیٹ کیا جائے تو سرور `42501` واپس کرتا ہے؛ CLI اس ایرر کو حسبِ منظرنامہ دکھاتا ہے اور قدر کم کرنے یا `OrgAdmin` سے رابطہ کرنے کی تجویز دیتا ہے۔ `RESET` سے ذیلی سطحیں تنظیم کی حد دوبارہ ورثے میں لے لیتی ہیں۔

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

رولز `SYS_META_ROLE` (فزیکل ٹیبل 14) میں محفوظ ہوتے ہیں اور تنظیم کے لحاظ سے الگ کیے جاتے ہیں؛ ایک ہی نام والے رولز دوسری تنظیموں میں نظر نہیں آتے۔ `--conn-limit` اور ٹائم آؤٹ کی حدیں بھی تنظیم کی حد کے تابع ہوتی ہیں۔

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync`، `ORDER BY <pk>` (یعنی `WHERE (pk...) > (last_pk...)`) کے ذریعے کی سیٹ پیجنگ انجام دیتا ہے، اور O(1) میموری میں قطار بہ قطار 256 بٹس کا تعیناتی XOF ہیش (`ihash`) شمار کرتا ہے۔ ہر بلاک میں قطاروں کی تعداد اور ہیش قدر کا موازنہ کیا جاتا ہے؛ پہلی اختلاف کی صورت میں تصدیق شدہ قطاروں کی تعداد آؤٹ پٹ کی جاتی ہے اور غیر صفر ایکزٹ کوڈ واپس کیا جاتا ہے۔ `--sslmode` / `--no-tls` دونوں سروائیوں پر لاگو ہوتے ہیں۔

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`، `pg_stat_database_usage`، `pg_billing_current`، `pg_billing_usage_hourly` اور `pg_billing_usage_daily` پر صرف پڑھنے کی کوئریز۔ جب گلوبل فارمیٹ `table` ہو تو `export` خودکار طور پر CSV پر واپس آجاتا ہے؛ `--format json` استعمال کرنے سے JSON میں ایکسپورٹ کیا جا سکتا ہے۔

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

بالترتیب PD ورژن، API v2 کائیسپیس کی حالت، Region تعداد، Store فہرست (اگر PD نے `slow_score` فراہم کی ہو تو اسے بھی شامل کر کے جانچ کریں)، اور PostgreSQL پورٹ پر پلین ٹیکسٹ کنکشن اور `SSLRequest` کے جواب کی جانچ کریں۔ جب PD، TiKV (Region تعداد یا Store حالت) یا PostgreSQL پراسپکٹ ناکام ہو، یا کائیسپیس موجود نہ ہو/غیر فعال ہو، Store آف لائن/ٹمبڈ ہو، یا `slow_score` 1 سے زیادہ ہو، تو پروگرام غیر صفر ایکسٹ کوڈ واپس کرے گا؛ تاہم مکمل تشخیصی آؤٹ پٹ پھر بھی تیار ہوگی۔

## TLS سے متعلق وضاحتیں

- `disable`: صرف پلین ٹیکسٹ `StartupMessage` بھیجیں۔
- `allow`: پہلے پلین ٹیکسٹ `StartupMessage` بھیجیں؛ اگر سرور انکار کرے (مثلاً `28000` واپس کرے)، تو دوبارہ کنکشن قائم کریں اور `SSLRequest` کے ذریعے TLS پر اپ گریڈ کریں۔ یہ libpq کے برتاؤ کے مطابق ہے۔
- `prefer`: پہلے `SSLRequest` بھیجیں؛ اگر سرور قبول کرے تو TLS پر اپ گریڈ کریں، اگر انکار ہو یا ہینڈ شیک ناکام ہو تو پلین ٹیکسٹ کنکشن پر واپس آ جائیں۔
- `require`: TLS پر اپ گریڈ کرنا لازمی ہے، لیکن سرٹیفکیٹ کی تصدیق نہیں کی جاتی (libpq کے سیمنٹکس کے مطابق)۔
- `verify-ca`: سرٹیفکیٹ چین کی تصدیق کریں، لیکن ہوسٹ نام کی نہیں؛ `verify-full`: سرٹیفکیٹ چین اور ہوسٹ نام دونوں کی تصدیق کریں۔ پہلے `SSL_CERT_FILE` سے روٹ سرٹیفکیٹ پڑھا جاتا ہے؛ اگر وہ نہ ملے تو بالترتیب عام سسٹم سرٹیفکیٹ پیکیجز (Debian، RHEL، Alpine اور دیگر پاتھ) آزمائے جاتے ہیں، اور آخر میں `SSL_CERT_DIR` ڈائریکٹری پر واپس آ جاتے ہیں۔

## معلوم حدود

- `repl slot-status`، `pg_replication_slots` میں موجود خام LSN آؤٹ پٹ کرتا ہے؛ `pgoutput` اور TiKV `ResolvedTs` کے اینڈ ٹو اینڈ تاخیر کا پتا لگانے کے لیے TiKV/CDC رن ٹائم سے براہِ راست کنکشن درکار ہے، جبکہ یہ CLI ایسا کنکشن قائم نہیں کرتا۔
- `doctor`، PD، کائیسپیس، Region کل تعداد، Store صحت کی حالت (PD کے فراہم کردہ `slow_score` سمیت) اور PG پورٹ تک رسائی کی اطلاع دیتا ہے؛ ٹیبل لیول پر Region تقسیم اور ہاٹ اسپاٹ ڈیٹیکشن کے لیے اضافی PD اسٹیٹسٹکس انٹرفیس درکار ہیں۔

## ٹیسٹس

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

ٹیسٹ کی پوشش:

- `clap_args` پارسنگ، `serde_nt` کنفیگریشن پرائیورٹی، `--sslmode` / `--no-tls` اور `role@org` ٹارگٹ فارمیٹ۔
- SQL جنریشن، ڈیوریشن پارسنگ، JSON/CSV فارمیٹنگ اور ہیش چنکنگ منطق۔
- `pg/net` لیسنر پر مبنی ہلکا پھلکا PG Wire سیمیولیٹڈ ریسپونڈر: پلین ٹیکسٹ اور SCRAM-SHA-256 آٹھنٹیکیشن، `shell -c`، `billing current`، `org create` DDL ٹرانسپیرنٹ پاس تھرو ویفرکیشن اور `42501` ٹرانسپیرنٹ پاس تھرو سپورٹ۔
- `sslmode=allow` پلین ٹیکسٹ کنکشن کے `28000` ایرر کی وجہ سے انکار ہونے کے بعد دوبارہ کنکشن قائم کرکے TLS پر اپ گریڈ کرتا ہے؛ `hash_page` ایرر پیش آنے کے باوجود کنکشن دوبارہ استعمال کیا جا سکتا ہے۔
- PD اور PG ایپوائنٹس کو سیمیولیٹ کرکے یہ تصدیق کریں کہ جب Store آف لائن یا اوورلوڈ ہو، Region کاؤنٹ موجود نہ ہو، یا مطلوبہ TLS انکار کر دی جائے تو کیا `doctor` غیر صفر ایکسٹ کوڈ واپس کرتا ہے۔
