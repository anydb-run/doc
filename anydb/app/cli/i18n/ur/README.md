# anydb_cli

`anydb` anydb کا متحدہ کمانڈ لائن انٹرفیس ہے: یہ نہ صرف خالص Rust میں تیار کردہ PostgreSQL v3 کا تعاملی کلائنٹ ہے، بلکہ ٹیننٹ، ڈیٹا بیس، رولز، ریپلیکیشن اور بلنگ کے لیے جامع آپریشنل ٹول بھی ہے۔ بائنری کا نام `anydb` ہے، crate کا نام `anydb_cli` ہے، اسے جان بوجھ کر `app/embed` پر منحصر نہیں رکھا گیا، اس لیے اسے ایمبیڈڈ انجن کے ساتھ متوازی طور پر بلڈ کیا جا سکتا ہے۔

پروٹوکول لیئر براہِ راست [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) کی فریم بندی اور TLS ٹرانسمیشن، [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) کے اسٹارٹ اپ پیکیج، SCRAM-SHA-256، `RowDescription` اور `DataRow` کے انکوڈنگ/ڈیکوڈنگ کو دوبارہ استعمال کرتا ہے۔ keyspace اور انسپیکشن کمانڈز PD HTTP API v2 کے ذریعے ایکسیس کی جاتی ہیں، TiKV کلائنٹ رن ٹائم شروع کرنے کی ضرورت نہیں ہوتی۔

## خصوصیات

- سنگل کور `hio` رن ٹائم: کنکشنز، TLS اور PD HTTP درخواستیں سبھی موجودہ کور پر مکمل ہوتی ہیں، تھریڈز کے درمیان کوئی مشترکہ اسٹیٹ نہیں ہے۔
- `clap_args` کمانڈ لائن پارسنگ سنبھالتا ہے اور خودکار `--version` / `--help` کی حمایت کرتا ہے؛ ہر سب کمانڈ کا اپنا الگ مدد کا صفحہ ہے۔
- `serde_nt`، NestedText کنفیگریشن پڑھتا ہے؛ ترجیح کا تسلسل ہمیشہ یہی ہے: کمانڈ لائن > ماحولیاتی متغیرات > `.nt` > ڈیفالٹ قدریں۔
- تصدیق cleartext، MD5 اور SCRAM-SHA-256 (RFC 5802 / 7677) کی حمایت کرتی ہے۔
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` اور `--no-tls` ٹرانسمیشن سیکیورٹی کنٹرول کرتے ہیں؛ `--no-tls` کی ترجیح سب سے زیادہ ہے۔
- نتائج کو یکساں طور پر سیدھی شدہ ٹیبل، CSV یا JSON میں آؤٹ پٹ کیا جاتا ہے؛ JSON میں انٹیجر، فلوٹ اور بولین قدریں اپنی نٹیو قسم برقرار رکھتی ہیں، باقی اسٹرنگ کے طور پر آؤٹ پٹ ہوتی ہیں۔
- جب سرور `42501` واپس کرتا ہے تو پروسیس غیر صفر ایکزٹ کوڈ کے ساتھ ختم ہوتی ہے اور قابلِ عمل HINT پرنٹ کرتی ہے۔

## بلڈ اور رن

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

اسے براہِ راست بھی چلایا جا سکتا ہے:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## عالمی آپشنز

| آپشن | وضاحت |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd کا پتہ، ڈیفالٹ `127.0.0.1` |
| `--port <PORT>` | پورٹ، ڈیفالٹ `5432` |
| `--user <USER>` | لاگ اِن رول، `role@tenant` کی شکل میں لکھا جا سکتا ہے |
| `--password <PASSWORD>` | پاس ورڈ؛ اگر فراہم نہ کیا جائے تو `PGPASSWORD` سے پڑھا جاتا ہے |
| `--database <DATABASE>` | مقصدی ڈیٹا بیس |
| `--tenant <TENANT>` | سیشن کا ٹیننٹ؛ `role@tenant` میں ٹیننٹ پر ترجیح رکھتا ہے |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace پریفکس، ڈیفالٹ `anydb` |
| `--pd <PD>` | PD HTTP پتہ، ڈیفالٹ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`، `allow`، `prefer`، `require`، `verify-ca`، `verify-full` |
| `--no-tls` | لازماً cleartext، `sslmode` کو نظرانداز کریں |
| `--format <FORMAT>` | `table`، `json`، `csv`، ڈیفالٹ `table` |
| `--config <PATH>` | `.nt` کنفیگریشن فائل پڑھیں |

صراحت کے ساتھ دیا گیا `--keyspace-prefix` اسٹارٹ اپ پیرامیٹر `keyspace` کے طور پر anydbd کو بھیجا جاتا ہے، اور اسی وقت `keyspace` / `doctor` سب کمانڈز PD API v2 تک رسائی کے لیے بھی استعمال ہوتا ہے۔

لاگ اِن روٹنگ `pg/server` کے مطابقت ہے:

1. `--tenant` اسٹارٹ اپ پیرامیٹر `tenant` اور `options=-c tenant=...` کے ذریعے منتقل کیا جاتا ہے۔
2. `--user role@tenant` مرکب رول نام کو براہِ راست سرور کو پارس کرنے کے لیے دیتا ہے۔
3. TLS SNI، `--host` استعمال کرتا ہے؛ اگر سرٹیفکیٹ `<tenant>.domain` کے معاہدے کے مطابق اوور رائڈ کیا جائے تو سرور سب سے بائیں لیبل سے ٹیننٹ لیتا ہے۔

## کنفیگریشن فائل

NestedText کنفیگریشن کی مثال:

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

`default_tenant_timeout` صرف اس وقت `statement_timeout` کے طور پر فلیوریکٹو حد فراہم کرتا ہے جب `tenant create` / `tenant set-timeout` میں صراحتاً کوئی ٹائم آؤٹ پیرامیٹر نہ دیا گیا ہو۔ CLI کوئی عالمی سخت حد لاگو نہیں کرتی؛ حتمی حد ٹیننٹ، ڈیٹا بیس، رول اور سیشن کی چاروں سطحوں میں سے غیر صفر اقدار کی کم ترین قدر ہے۔

## سب کمانڈز

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` کو بار بار استعمال کیا جا سکتا ہے۔ تعاملی موڈ میں `;` سے اسٹیٹمنٹ ختم ہوتی ہے، `\q`، `quit`، `exit` سے نکلنا۔ `RowDescription` اور `DataRow` کو براہِ راست پروٹوکول لیئر پارس کرتا ہے؛ ٹیبل موڈ کالمز کی چوڑائی کا حساب کرنے کے لیے سطریں جمع کرتا ہے، CSV / JSON بھی اسی طرح سپورٹڈ ہیں۔

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ڈیفالٹ طور پر صرف لوڈ کرتا ہے؛ اگر موجود نہ ہو تو `--auto-create` شامل کرنے سے `POST /pd/api/v2/keyspaces` چلتا ہے۔ `state`، اگر حالت `ENABLED` نہ ہو تو غیر صفر ایکزٹ کوڈ واپس کرتا ہے۔

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` موجودہ سیشن میں `SET anydb.tenant` اجرا کرتا ہے، پروسیس ختم ہونے کے بعد برقرار نہیں رہتا؛ اگلے کمانڈز کے لیے صراحتاً `--tenant acme` فراہم کریں۔

ٹائم آؤٹ پیرامیٹرز `ms`، `s`، `m`، `h`، `d` سافکسز کی حمایت کرتے ہیں، `CREATE TENANT ... WITH (...)` یا `ALTER TENANT ... SET (...)` تیار کرتے ہیں۔

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

جب `SET` موجودہ ٹیننٹ کی حد سے تجاوز کرے یا ٹیننٹ کے اندر حد `0` سیٹ کرے تو سرور `42501` واپس کرتا ہے؛ CLI اسے جوں کا توں دکھاتا ہے اور قدر کم کرنے یا `TenantAdmin` سے رابطے کی ہدایت دیتا ہے۔ `RESET` سے ذیلی سطحیں دوبارہ ٹیننٹ کی حد ورثے میں لے لیتی ہیں۔

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

رولز `SYS_META_ROLE` (فزیکل ٹیبل 14) میں محفوظ ہوتے ہیں، ٹیننٹ کے لحاظ سے الگ کیے جاتے ہیں؛ ایک ہی نام کا رول دوسرے ٹیننٹس میں نظر نہیں آتا۔ `--conn-limit` اور ٹائم آؤٹ کی حدیں بھی ٹیننٹ کی بالائی حد کے تابع ہیں۔

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync`، `ORDER BY <pk>` کے مطابق keyset پیجنگ کرتا ہے (`WHERE (pk...) > (last_pk...)`)، قطار بہ قطار اسٹریمنگ انداز میں 256 بِٹ تعیّن XOF ہیش (`ihash`) کا حساب لگاتا ہے، اور میموری کا استعمال O(1) رہتا ہے۔ ہر بلاک میں قطاروں کی تعداد اور ہیش کا موازنہ کیا جاتا ہے؛ پہلے اختلاف پر تصدیق شدہ قطاروں کی تعداد ظاہر ہوگی اور غیر صفر ایکزٹ کوڈ واپس کیا جائے گا۔ `--sslmode` / `--no-tls` دونوں سروں پر یکساں طور پر اثر انداز ہوتے ہیں۔

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

صرف پڑھنے والے کیری `pg_stat_tenant_usage`، `pg_stat_database_usage`، `pg_billing_current`، `pg_billing_usage_hourly` اور `pg_billing_usage_daily`۔ جب عالمی فارمیٹ `table` ہو تو `export` خودکار طور پر CSV استعمال کرتا ہے؛ JSON ایکسپورٹ کے لیے `--format json` استعمال کیا جا سکتا ہے۔

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

بالترتیب PD ورژن، API v2 keyspace کی حالت، Region کی تعداد، Store کی فہرست (اگر PD فراہم کرے تو `slow_score` سمیت)، نیز PostgreSQL پورٹ پر واضح متن کی رابطہ صلاحیت اور `SSLRequest` کے جواب کی جانچ کرتا ہے۔ PD، TiKV (Region کی تعداد یا Store کی حالت) یا PostgreSQL کی جانچ ناکام ہونے، یا keyspace موجود نہ ہونے، فعال نہ ہونے، Store آف لائن ہونے، ٹومب اسٹونڈ ہونے یا `slow_score` 1 سے زیادہ ہونے پر غیر صفر ایکزٹ کوڈ واپس کیا جاتا ہے، تاہم تشخیصی نتائج مکمل طور پر ظاہر کیے جاتے ہیں۔

## TLS کی وضاحت

- `disable`: صرف واضح متن کا `StartupMessage` بھیجتا ہے۔
- `allow`: پہلے واضح متن کا `StartupMessage` بھیجتا ہے؛ اگر سرور مسترد کرے (مثلاً `28000`) تو دوبارہ منسلک ہو کر `SSLRequest` کے ذریعے TLS پر اپ گریڈ کرتا ہے۔ libpq کے ہم جنس۔
- `prefer`: پہلے `SSLRequest` بھیجتا ہے؛ اگر سرور قبول کرے تو TLS پر اپ گریڈ کرتا ہے، اور اگر مسترد کرے یا ہینڈ شیک ناکام ہو تو واضح متن پر واپس آ جاتا ہے۔
- `require`: TLS پر اپ گریڈ لازمی ہے، لیکن سرٹیفکیٹ کی تصدیق نہیں کی جاتی (libpq کے معنویات کے ہم جنس)۔
- `verify-ca`: سرٹیفکیٹ چین کی تصدیق کرتا ہے، لیکن ہوسٹ نام کی نہیں؛ `verify-full`: سرٹیفکیٹ چین اور ہوسٹ نام دونوں کی تصدیق کرتا ہے۔ روٹ سرٹیفکیٹ کے لیے پہلے `SSL_CERT_FILE` پڑھا جاتا ہے؛ اگر موجود نہ ہو تو عام سسٹم بنڈلز (Debian، RHEL، Alpine وغیرہ کے پاتھ) تلاش کیے جاتے ہیں، اور آخر میں `SSL_CERT_DIR` ڈائریکٹری پر واپسی کی جاتی ہے۔

## معلوم حدود

- `repl slot-status`، `pg_replication_slots` کا اصل LSN ظاہر کرتا ہے؛ `pgoutput` کے سر تا سر تاخیر اور TiKV کے `ResolvedTs` کے لیے TiKV/CDC رن ٹائم سے براہِ راست رابطہ درکار ہوتا ہے، جبکہ یہ CLI ایسا رابطہ قائم نہیں کرتا۔
- `doctor`، PD، keyspace، مجموعی Region کی تعداد، Store کی صحت (PD کے زیرِ اظہار `slow_score` سمیت) اور PG پورٹ کی قابلِ رسائی حالت بتاتا ہے؛ ہر جدول کی Region تقسیم اور ہاٹ اسپاٹس کے لیے اضافی PD شماریاتی انٹرفیس درکار ہیں۔

## ٹیسٹنگ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

ٹیسٹنگ کا دائرۂ کار:

- `clap_args` کی پارسنگ، `serde_nt` کنفیگریشن کی ترجیحی ترتیب، `--sslmode` / `--no-tls` اور `role@tenant` ٹارگٹ کی فارمیٹنگ۔
- SQL تیار کرنا، مدت کی پارسنگ، JSON/CSV فارمیٹنگ اور ہیش کے بلاکس بنانے کا منطق۔
- `pg/net` لسنر کے ذریعے قائم کردہ ہلکا mock PG Wire ری اسپانڈر: واضح متن اور SCRAM-SHA-256 تصدیق، `shell -c`، `billing current`، `tenant create` DDL کی اصل حالت میں تصدیق، نیز `42501` کی ٹرانسپیرنسی۔
- `sslmode=allow` واضح متن کے `28000` سے مسترد ہونے کے بعد دوبارہ منسلق ہو کر TLS پر اپ گریڈ کرتا ہے؛ `hash_page` میں خرابی کے بعد بھی کنکشن دوبارہ استعمال کیا جا سکتا ہے۔
- PD اور PG ایپوائنٹس کی نقل تیار کرکے تصدیق کی جاتی ہے کہ آف لائن یا زیادہ بوجھ والے Store، غائب Region کی تعداد، اور لازمی TLS کے مسترد ہونے کی صورت میں `doctor` غیر صفر ایکزٹ کوڈ واپس کرتا ہے۔
