# anydb_cli

`anydb` نقطهٔ ورودی یکپارچهٔ خط فرمان anydb است: هم به‌عنوان یک کلاینت تعاملی خالص Rust برای PostgreSQL v3 عمل می‌کند و هم به‌عنوان ابزاری جامع برای مدیریت سازمان‌ها، پایگاه داده‌ها، نقش‌ها، تکثیر و حساب‌داری. نام باینری `anydb` و نام crate `anydb_cli` است و به‌طور عمدی از وابستگی به `app/embed` پرهیز می‌کند تا بتواند همزمان با موتور جاسازی‌شده ساخته شود.

لایهٔ پروتکل مستقیماً قالب فریم و انتقال TLS را از [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) و همچنین کدگذاری/حذف‌کدگذاری بستهٔ شروع، SCRAM-SHA-256، `RowDescription` و `DataRow` را از [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) به کار می‌برد. دستورات کی‌اسپیس و بررسی سلامت از طریق PD HTTP API v2 انجام می‌شوند و نیازی به اجرای رتایم کلاینت TiKV نیست.

## ویژگی‌ها

- در رتایم یک‌هستهٔ `hio`، اتصالات، TLS و درخواست‌های PD HTTP همگی روی هستهٔ جاری پردازش می‌شوند و هیچ وضعیت مشترکی بین رشته‌ها وجود ندارد.
- `clap_args` مسئول تجزیهٔ خط فرمان است و به‌صورت خودکار `--version` / `--help` را فراهم می‌کند؛ هر دستور فرعی صفحهٔ کمک اختصاصی خود را دارد.
- `serde_nt` برای خواندن پیکربندی NestedText استفاده می‌شود؛ اولویت ثابت است: خط فرمان > متغیرهای محیطی > فایل `.nt` > مقدار پیش‌فرض.
- احراز هویت از متن ساده، MD5 و SCRAM-SHA-256 (RFC 5802 / 7677) پشتیبانی می‌کند.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` و `--no-tls` برای کنترل امنیت انتقال به کار می‌روند؛ `--no-tls` بالاترین اولویت را دارد.
- نتایج به‌صورت یکپارچه در قالب جدول ترازشده، CSV یا JSON خروجی می‌شوند؛ در JSON، اعداد صحیح، اعداد اعشاری و مقادیر بولی نوع بومی خود را حفظ می‌کنند و سایر مقادیر به‌صورت رشته خروجی داده می‌شوند.
- هنگامی که سرور `42501` را برمی‌گرداند، فرایند با کد خروجی غیرصفر پایان می‌یابد و یک پیام HINT قابل‌اجرا چاپ می‌شود.

## ساخت و اجرای

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

همچنین می‌توانید مستقیماً اجرا کنید:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## گزینه‌های سراسری

| گزینه | توضیح |
| --- | --- |
| `--host <HOST>` | آدرس PostgreSQL / anydbd، پیش‌فرض `127.0.0.1` |
| `--port <PORT>` | پورت، پیش‌فرض `5432` |
| `--user <USER>` | نقش ورودی، قابل نوشتن به شکل `role@org` |
| `--password <PASSWORD>` | گذرواژه؛ اگر تعیین نشود، از `PGPASSWORD` خوانده می‌شود |
| `--database <DATABASE>` | پایگاه داده‌ی هدف |
| `--org <ORG>` | سازمان جلسه؛ اولویت آن بالاتر از سازمان موجود در `role@org` است |
| `--keyspace-prefix <PREFIX>` | پیشوند کی‌اسپیس API v2، پیش‌فرض `anydb` |
| `--pd <PD>` | آدرس HTTP PD، پیش‌فرض `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | اجبار انتقال متن ساده، نادیده‌گرفتن `sslmode` |
| `--format <FORMAT>` | `table`، `json`، `csv`؛ پیش‌فرض `table` |
| `--config <PATH>` | یک فایل پیکربندی `.nt` را می‌خواند |

`--keyspace-prefix` ارسالی صریح، به‌عنوان پارامتر شروع `keyspace` به anydbd منتقل می‌شود و هم‌زمان توسط دستورات فرعی `keyspace` / `doctor` برای دسترسی به PD API v2 به کار می‌رود.

مسیریابی ورود با `pg/server` یکسان است:

1. `--org` از طریق پارامتر شروع `org` و `options=-c org=...` منتقل می‌شود.
2. `--user role@org` نام نقش ترکیبی را مستقیماً به سرور برای تفسیر می‌فرستد.
3. TLS SNI از `--host` استفاده می‌کند؛ هنگامی که گواهی قرارداد `<org>.domain` را پوشش دهد، سرور org را از برچسب چپ‌ترین برمی‌دارد.

## فایل‌های پیکربندی

نمونه پیکربندی NestedText:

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

`default_org_timeout` تنها زمانی به‌عنوان مقدر جایگزین `statement_timeout` استفاده می‌شود که در `org create` / `org set-timeout` هیچ پارامتر timeout صریحی تعیین نشده باشد. CLI سقف سفت‌وسخت سراسری نمی‌گذارد؛ محدودیت مؤثر، کوچک‌ترین مقدار غیرصفر میان سطوح سازمان، پایگاه داده، نقش و جلسه است.

## زیرفرمان‌ها

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` قابل تکرار است. در حالت تعاملی، دستورها با `;` پایان می‌یابند و `\q`، `quit` یا `exit` جلسه را به اتمام می‌رساند. `RowDescription` و `DataRow` مستقیماً توسط لایهٔ پروتکل تفسیر می‌شوند؛ حالت جدول ردیف‌ها را برای محاسبهٔ عرض ستون‌ها جمع می‌کند؛ فرمت‌های CSV / JSON نیز پشتیبانی می‌شوند.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` به‌صورت پیش‌فرض تنها عملیات بارگذاری را اجرا می‌کند؛ اگر کی‌اسپیس وجود نداشته باشد، می‌توان `--auto-create` را افزود تا درخواست `POST /pd/api/v2/keyspaces` ارسال شود. وقتی حالت `ENABLED` نباشد، `state` کد خروجی غیرصفر برمی‌گرداند.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` دستور `SET anydb.org` را در جلسهٔ جاری اجرا می‌کند، اما این تنظیم پس از پایان فرایند حفظ نمی‌شود؛ دستورات بعدی باید صریحاً `--org acme` را منتقل کنند.

پارامترهای timeout از پسوند `ms`، `s`، `m`، `h` و `d` پشتیبانی می‌کنند و `CREATE ORG ... WITH (...)` یا `ALTER ORG ... SET (...)` تولید می‌کنند.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

وقتی `SET` از سقف سازمان جاری فراتر برود یا سقف درون سازمانی را روی `0` قرار دهد، سرور `42501` را برمی‌گرداند؛ CLI این خطا را به‌همان شکل نمایش می‌دهد و پیشنهاد می‌کند مقدار را کاهش دهید یا با `OrgAdmin` تماس بگیرید. `RESET` باعث می‌شود سطوح زیری مجدداً سقف سازمان را به‌ارث ببرند.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

نقش‌ها در `SYS_META_ROLE` (جدول فیزیکی 14) ذخیره می‌شوند و بر اساس سازمان عایق‌سازی شده‌اند؛ نقش‌های هم‌نام در سازمان‌های دیگر قابل مشاهده نیستند. `--conn-limit` و سقف timeout نیز تابع سقف سازمان هستند.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` از طریق `ORDER BY <pk>` (یعنی `WHERE (pk...) > (last_pk...)`) صفحه‌بندی کلید-مجموعه‌ای را اجرا کرده و با حافظهٔ O(1) به‌صورت ردیفی هَش قطعی XOF 256 بیتی (`ihash`) را محاسبه می‌کند. هر بلوک تعداد ردیف و مقدار هَش را مقایسه می‌کند؛ هنگام اولین اختلاف، تعداد ردیف‌های تأییدشده را چاپ کرده و کد خروجی غیرصفر برمی‌گرداند. `--sslmode` / `--no-tls` بر هر دو طرف اعمال می‌شوند.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

پرس‌وجوهای فقط‌خواندنی از `pg_stat_org_usage`، `pg_stat_database_usage`، `pg_billing_current`، `pg_billing_usage_hourly` و `pg_billing_usage_daily`. هنگامی که قالب سراسری `table` باشد، `export` به‌طور خودکار به CSV بازمی‌گردد؛ با `--format json` می‌توان خروجی را به JSON صادر کرد.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

به‌ترتیب نسخه PD، وضعیت فضای کلیدهای API v2، تعداد Regionها، فهرست Storeها (اگر PD مقدار `slow_score` را ارائه دهد، آن را نیز بررسی کنید) و اتصال متنی پورت PostgreSQL و پاسخ `SSLRequest` را بررسی کنید. اگر تشخیص PD، TiKV (تعداد Regionها یا وضعیت Storeها) یا PostgreSQL با شکست مواجه شود، یا فضای کلید موجود/غیرفعال نباشد، Store آفلاین/محو‌شده باشد، یا `slow_score` از ۱ بیشتر باشد، برنامه کد خروجی غیرصفر بازگردانده می‌شود؛ اما خروجی تشخیصی کامل همچنان تولید خواهد شد.

## توضیحات مربوط به TLS

- `disable`: فقط `StartupMessage` متنی ارسال می‌شود.
- `allow`: ابتدا `StartupMessage` متنی ارسال می‌شود؛ اگر سرور آن را رد کند (برای مثال با بازگرداندن `28000`)، اتصال مجدداً برقرار شده و از طریق `SSLRequest` به TLS ارتقا می‌یابد. رفتار با libpq مطابقت دارد.
- `prefer`: ابتدا `SSLRequest` ارسال می‌شود؛ اگر سرور آن را بپذیرد، به TLS ارتقا می‌یابد، در غیر این صورت (ردشدن یا شکست در دست‌دادن) به اتصال متنی بازمی‌گردد.
- `require`: ارتقا به TLS الزامی است، اما گواهی اعتبارسنجی نمی‌شود (مطابق معنای libpq).
- `verify-ca`: زنجیره گواهی اعتبارسنجی می‌شود، اما نام میزبان بررسی نمی‌شود؛ `verify-full`: هم زنجیره گواهی و هم نام میزبان اعتبارسنجی می‌شوند. ابتدا گواهی‌های ریشه از `SSL_CERT_FILE` خوانده می‌شوند؛ اگر یافت نشوند، به‌ترتیب بسته‌های گواهی متداول سیستم (Debian، RHEL، Alpine و سایر مسیرها) امتحان می‌شوند و در نهایت به دایرکتوری `SSL_CERT_DIR` بازمی‌گردد.

## محدودیت‌های شناخته‌شده

- خروجی `repl slot-status` مقدار LSN خام موجود در `pg_replication_slots` را نشان می‌دهد؛ تأخیر سرتاسری `pgoutput` و `ResolvedTs` در TiKV مستلزم اتصال مستقیم به زمان‌اجرای TiKV/CDC است، درحالی‌که این CLI چنین اتصالی برقرار نمی‌کند.
- `doctor` وضعیت PD، فضای کلید، تعداد کل Regionها، سلامت Storeها (از جمله `slow_score` ارائه‌شده توسط PD) و دسترس‌پذیری پورت PG را گزارش می‌دهد؛ توزیع Regionها در سطح جدول و تشخیص نقاط داغ به رابط‌های آماری اضافی PD نیاز دارد.

## آزمایش‌ها

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

دامنه پوشش آزمایش‌ها:

- تجزیه `clap_args`، اولویت‌بندی پیکربندی `serde_nt`، `--sslmode` / `--no-tls` و قالب هدف `role@org`.
- تولید SQL، تجزیه مدت، قالب‌بندی JSON/CSV و منطق تکه‌تکه‌سازی هش.
- پاسخ‌دهنده سبک شبیه‌ساز PG Wire بر پایه شنونده `pg/net`: پشتیبانی از احراز هویت متنی و SCRAM-SHA-256، `shell -c`، `billing current`، اعتبارسنجی عبور شفاف DDL `org create` و عبور شفاف `42501`.
- در حالت `sslmode=allow`، اگر اتصال متنی به‌دلیل خطای `28000` رد شود، مجدداً اتصال برقرار شده و به TLS ارتقا می‌یابد؛ حتی در صورت وقوع خطای `hash_page`، اتصال قابل بازاستفاده است.
- نقاط پایانی PD و PG را شبیه‌سازی کنید تا بررسی شود آیا `doctor` در شرایط آفلاین‌بودن یا بارگذاری بیش‌ازحد Storeها، فقدان شمارش Regionها، یا ردشدن TLS موردنیاز، کد خروجی غیرصفر بازگردانده می‌کند یا خیر.
