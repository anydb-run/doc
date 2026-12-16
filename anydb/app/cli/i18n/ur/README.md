# anydb_cli

`anydb` anydb کے لیے متحدہ کمانڈ لائن نقطۂ آغاز ہے: یہ PostgreSQL v3 کے لیے خالص Rust پر مبنی انٹرایکٹو کلائنٹ بھی ہے اور تنظیموں، ڈیٹا بیسز، رولز، ریپلیکیشن اور بلنگ کے لیے جامع آپریشنز ٹول بھی۔ بائنری کا نام `anydb` ہے، کریٹ کا نام `anydb_cli` ہے، اور جان بوجھ کر `app/embed` پر انحصار سے گریز کیا گیا ہے تاکہ اسے ایمبیڈڈ انجن کے ساتھ متوازی طور پر بنایا جا سکے۔

پروٹوکول لیئر [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) کے فریمنگ اور TLS ٹرانسپورٹ کو براہِ راست دوبارہ استعمال کرتی ہے، جبکہ اسٹارٹ اپ پیکیٹس، SCRAM-SHA-256، `RowDescription` اور `DataRow` کی انکوڈنگ/ڈیکوڈنگ [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) سے لی جاتی ہے۔ کی اسپیس اور ہیلتھ چیک کمانڈز تک PD HTTP API v2 کے ذریعے رسائی حاصل کی جاتی ہے اور ان کے لیے TiKV کلائنٹ رن ٹائم شروع کرنے کی ضرورت نہیں ہوتی۔

## خصوصیات

- ایک سنگل کور `hio` رن ٹائم پر کنکشنز، TLS اور PD HTTP درخواستیں سبھی موجودہ کور پر سنبھالی جاتی ہیں، اور تھریڈز کے درمیان کوئی مشترکہ اسٹیٹ نہیں ہوتا۔
- `clap_args` کمانڈ لائن پارسنگ سنبھالتا ہے اور خودکار `--version` / `--help` کی حمایت کرتا ہے؛ ہر سب کمانڈ کا اپنا مخصوص ہیلپ پیج ہوتا ہے۔
- `serde_nt` NestedText کنفیگریشن پڑھتا ہے؛ ترجیح کا تسلسل مقررہ ہے: کمانڈ لائن > اینوائرنمنٹ ویری ایبلز > `.nt` > ڈیفالٹس۔
- توثیق میں کلئیر ٹیکسٹ، MD5 اور SCRAM-SHA-256 (RFC 5802 / 7677) شامل ہیں۔
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` اور `--no-tls` ٹرانسپورٹ سیکیورٹی کو کنٹرول کرتے ہیں؛ `--no-tls` کو سب سے زیادہ ترجیح حاصل ہے۔
- نتائج یکساں طور پر ہم صف ٹیبلز، CSV یا JSON کی شکل میں آؤٹ پٹ کیے جاتے ہیں؛ JSON میں صحیح اعداد، فلٹنگ پوائنٹ اعداد اور بولینز اپنی اصل اقسام برقرار رکھتے ہیں، جبکہ باقی تمام اقدار اسٹرنگز کے طور پر جاری کی جاتی ہیں۔
- جب سرور سے `42501` واپس آتا ہے تو عمل غیر صفر کوڈ کے ساتھ ختم ہوتا ہے اور ایک قابلِ عمل HINT چھاپتا ہے۔

## بنانا اور چلانا

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

آپ اسے براہِ راست بھی چلا سکتے ہیں:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## عالمی آپشنز

| آپشن | وضاحت |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd کا پتہ، ڈیفالٹ `127.0.0.1` |
| `--port <PORT>` | پورٹ، ڈیفالٹ `5432` |
| `--user <USER>` | لاگ اِن رول، جسے `role@org` کی شکل میں لکھا جا سکتا ہے |
| `--password <PASSWORD>` | پاس ورڈ؛ اگر فراہم نہ کیا جائے تو `PGPASSWORD` پڑھا جاتا ہے |
| `--database <DATABASE>` | ہدفی ڈیٹا بیس |
| `--org <ORG>` | سیشن کا org؛ `role@org` میں موجود org پر فوقیت رکھتا ہے |
| `--keyspace-prefix <PREFIX>` | API v2 کی اسپیس پریفکس، ڈیفالٹ `anydb` |
| `--pd <PD>` | PD HTTP کا پتہ، ڈیفالٹ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | صاف متن کو لازمی بنائیں، `sslmode` کو نظرانداز کرتے ہوئے |
| `--format <FORMAT>` | `table`, `json`, `csv`؛ ڈیفالٹ `table` |
| `--config <PATH>` | ایک `.nt` کنفیگریشن فائل پڑھتا ہے |

صراحتی طور پر فراہم کردہ `--keyspace-prefix` کو anydbd کو `keyspace` اسٹارٹ اپ پیرامیٹر کے طور پر بھیجا جاتا ہے اور اسے بیک وقت `keyspace` / `doctor` سب کمانڈز کے ذریعے PD API v2 تک رسائی کے لیے استعمال کیا جاتا ہے۔

لاگ اِن روٹنگ `pg/server` کے مطابق ہے:

1. `--org` کو `org` اسٹارٹ اپ پیرامیٹر اور `options=-c org=...` کے ذریعے پاس کیا جاتا ہے۔
2. `--user role@org` مرکب رول نام کو براہِ راست سرور کو ریزولوشن کے لیے پاس کرتا ہے۔
3. TLS SNI، `--host` استعمال کرتا ہے؛ جب کوئی سرٹیفکیٹ `<org>.domain` روایت کو اوور رائیٹ کرتا ہے، تو سرور سب سے بائیں والے لیبل سے org کا تعین کرتا ہے۔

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

`default_org_timeout` صرف اس صورت میں `statement_timeout` کے لیے فالبیک کے طور پر کام کرتا ہے جب `org create` / `org set-timeout` میں کوئی ٹائم آؤٹ پیرامیٹر صراحتی طور پر مقرر نہ کیا گیا ہو۔ CLI کوئی عالمی سخت حد عائد نہیں کرتا؛ مؤثر حد org، ڈیٹا بیس، رول اور سیشن کی سطحوں پر موجود سب سے چھوٹی غیر صفر قدر ہوتی ہے۔

## سب کمانڈز

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` کو بار بار استعمال کیا جا سکتا ہے۔ انٹرایکٹو موڈ میں، اسٹیٹمنٹس `;` پر ختم ہوتے ہیں، اور `\q`، `quit`، یا `exit` سیشن ختم کرتے ہیں۔ `RowDescription` اور `DataRow` کو پروٹوکول لیئر براہِ راست پارس کرتا ہے؛ ٹیبل موڈ کالمز کی چوڑائیوں کا حساب لگانے کے لیے قطاریں جمع کرتا ہے؛ CSV / JSON بھی سپورٹ کیے جاتے ہیں۔

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ڈیفالٹ طور پر صرف لوڈ کرتا ہے؛ اگر keyspace موجود نہ ہو، تو `--auto-create` شامل کریں تاکہ `POST /pd/api/v2/keyspaces` درخواست جاری کی جا سکے۔ `state` غیر صفر ایکزٹ کوڈ واپس کرتا ہے جب حالت `ENABLED` نہ ہو۔

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` موجودہ سیشن میں `SET anydb.org` اجرا کرتا ہے اور پروسیس ختم ہونے کے بعد مستقل نہیں رہتا؛ بعد کے کمانڈز کو صراحتی طور پر `--org acme` پاس کرنا چاہیے۔

ٹائم آؤٹ پیرامیٹرز `ms`، `s`، `m`، `h`، اور `d` سافکسز کی حمایت کرتے ہیں، اور `CREATE ORG ... WITH (...)` یا `ALTER ORG ... SET (...)` تیار کرتے ہیں۔

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

جب `SET` موجودہ org کی حد سے تجاوز کرے یا انٹرا-org حد کو `0` پر سیٹ کرے، سرور `42501` واپس کرتا ہے؛ CLI اسے جوں کا توں دکھاتا ہے اور قدر کم کرنے یا `OrgAdmin` سے رابطہ کرنے کی تجویز دیتا ہے۔ `RESET` سے ذیلی تہہ org کی حد دوبارہ ورثے میں لے لیتی ہے۔

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

رولز `SYS_META_ROLE` (فزیکل ٹیبل 14) میں محفوظ ہوتے ہیں اور org کے لحاظ سے الگ ہوتے ہیں؛ ایک ہی نام والا رول دوسرے orgs میں نظر نہیں آتا۔ `--conn-limit` اور ٹائم آؤٹ کی حدود بھی org کی حد کے تحت مقید ہوتی ہیں۔

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync`، `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) کے ذریعے کی سیٹ پیجینیشن انجام دیتا ہے، اور O(1) میموری کے ساتھ قطار بہ قطار 256 بٹس کا تعیناتی XOF ہیش (`ihash`) اسٹریم کرتا ہے۔ ہر بلاک میں قطاروں کی تعداد اور ہیش کا موازنہ کیا جاتا ہے؛ پہلی بے وفائی پر تصدیق شدہ قطاروں کی تعداد ظاہر کی جاتی ہے اور غیر صفر ایکزٹ کوڈ واپس کیا جاتا ہے۔ `--sslmode` / `--no-tls` دونوں سروں پر یکساں طور پر لاگو ہوتے ہیں۔

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`، `pg_stat_database_usage`، `pg_billing_current`، `pg_billing_usage_hourly`، اور `pg_billing_usage_daily` پر صرف پڑھنے والے کویریز۔ `export` جب عالمی فارمیٹ `table` ہو تو خود بخود CSV پر واپس آ جاتا ہے؛ JSON کے طور پر ایکسپورٹ کرنے کے لیے `--format json` استعمال کریں۔

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

یہ ترتیب وار PD ورژن، API v2 کی اسپیس کی حالت، ریجنز کی تعداد، اسٹورز کی فہرست (اگر PD کی جانب سے `slow_score` فراہم کیا گیا ہو تو اسے بھی شامل کرتے ہوئے)، اور پلین ٹیکسٹ کنیکٹیویٹی کے ساتھ PostgreSQL پورٹ پر `SSLRequest` کے جواب کی جانچ کرتا ہے۔ جب PD، TiKV (ریجنز کی تعداد یا اسٹور کی حالت)، یا PostgreSQL پروبز ناکام ہو جائیں، یا کوئی کی اسپیس موجود نہ ہو یا غیر فعال ہو، کوئی اسٹور آف لائن یا ٹومبسٹونڈ ہو، یا `slow_score` کی قدر 1 سے تجاوز کر جائے تو غیر صفر ایکزٹ کوڈ واپس کیا جاتا ہے؛ اس صورت میں بھی مکمل تشخیصی آؤٹ پٹ پیش کیا جاتا ہے۔

## TLS سے متعلق نوٹس

- `disable`: صرف پلین ٹیکسٹ `StartupMessage` بھیجتا ہے۔
- `allow`: پہلے پلین ٹیکسٹ `StartupMessage` بھیجتا ہے؛ اگر سرور اسے مسترد کر دے (مثلاً `28000`)، تو دوبارہ منسلک ہو کر `SSLRequest` کے ذریعے TLS پر اپ گریڈ کرتا ہے۔ یہ libpq کے مطابق ہے۔
- `prefer`: پہلے `SSLRequest` بھیجتا ہے؛ اگر سرور اسے قبول کر لے تو TLS پر اپ گریڈ کرتا ہے، اور اگر مسترد ہو جائے یا ہینڈ شیک ناکام ہو تو پلین ٹیکسٹ پر واپس آ جاتا ہے۔
- `require`: TLS اپ گریڈ لازمی ہے، لیکن سرٹیفکیٹ کی تصدیق نہیں کی جاتی (یہ libpq کے طریقۂ کار کے مطابق ہے)۔
- `verify-ca`: سرٹیفکیٹ چین کی تصدیق کرتا ہے، لیکن ہوسٹ نام کی نہیں؛ `verify-full`: چین اور ہوسٹ نام دونوں کی تصدیق کرتا ہے۔ رُوٹ سرٹیفکیٹ پہلے `SSL_CERT_FILE` سے پڑھا جاتا ہے؛ اگر وہ دستیاب نہ ہو تو عام سسٹم بینڈلز (Debian، RHEL، Alpine، اور دیگر پاتھز) کو ترتیب وار آزمایا جاتا ہے، اور آخر میں `SSL_CERT_DIR` ڈائریکٹری سے فالتھ بیک کیا جاتا ہے۔

## معلوم حدود

- `repl slot-status`، `pg_replication_slots` سے خام LSN آؤٹ پٹ کرتا ہے؛ `pgoutput` اور TiKV کے `ResolvedTs` کے لیے اینڈ ٹو اینڈ لیٹنسی کی جانچ کے لیے TiKV/CDC رن ٹائم سے براہِ راست کنکشن درکار ہوتا ہے، جو یہ CLI قائم نہیں کرتا۔
- `doctor`، PD، کی اسپیس، مجموعی ریجنز کی تعداد، اسٹورز کی صحت (PD کی جانب سے ظاہر کردہ `slow_score` سمیت)، اور PG پورٹ کی دستیابی کی اطلاع دیتا ہے؛ فی ٹیبل ریجنز کی تقسیم اور ہاٹ اسپاٹ کی شناخت کے لیے PD کے اضافی شماریاتی انٹرفیس درکار ہیں۔

## ٹیسٹس

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

ٹیسٹ کوریج:

- `clap_args` پارسنگ، `serde_nt` کنفیگریشن کی ترجیح، `--sslmode` / `--no-tls`، اور `role@org` ٹارگٹ فارمیٹنگ۔
- SQL جنریشن، دورانیے کی پارسنگ، JSON/CSV فارمیٹنگ، اور ہیش چنکنگ کی منطق۔
- `pg/net` لسنر پر مبنی ایک ہلکا پھلکا ماڈل PG Wire رسپانڈر: کلیئر ٹیکسٹ اور SCRAM-SHA-256 تصدیق، `shell -c`، `billing current`، `org create` DDL پاس تھرو تصدیق، اور `42501` پاس تھرو۔
- `sslmode=allow`، پلین ٹیکسٹ کو `28000` کے ساتھ مسترد کیے جانے کے بعد دوبارہ منسلق ہو کر TLS پر اپ گریڈ کرتا ہے؛ `hash_page` ایرر کے بعد بھی کنکشن دوبارہ استعمال کے قابل رہتا ہے۔
- یہ PD اور PG انتہائی نقطوں کی نقل کرتا ہے تاکہ یہ تصدیق کی جا سکے کہ جب کوئی Store آف لائن ہو یا زیادہ بوجھ میں ہو، ریجنز کی تعداد غائب ہو، یا مطلوبہ TLS مسترد ہو جائے تو `doctor` غیر صفر ایکزٹ کوڈ واپس کرتا ہے۔
