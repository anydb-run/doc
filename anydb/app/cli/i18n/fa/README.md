# anydb_cli

`anydb` نقطه‌ی ورود یکپارچه‌ی خط فرمان anydb است: هم یک کلاینت تعاملی PostgreSQL v3 با پیاده‌سازی کاملاً Rust و هم ابزاری یکپارچه‌ی عملیاتی برای مستأجر، پایگاه، نقش، تکثیر و صورتحساب. نام باینری `anydb` و نام crate `anydb_cli` است که عمداً به `app/embed` وابسته نیست، بنابراین می‌توان آن را به‌صورت موازی با موتور تعبیه‌شده ساخت.

لایه‌ی پروتکل مستقیماً از [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) برای فریم‌بندی و انتقال TLS و از [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) برای بسته‌ی راه‌اندازی، SCRAM-SHA-256، کدگذاری و رمزگشایی `RowDescription` و `DataRow` استفاده می‌کند. دستورات keyspace و بازرسی از طریق PD HTTP API v2 انجام می‌شود و نیازی به راه‌اندازی زمان‌اجرای کلاینت TiKV نیست.

## قابلیت‌ها

- در زمان‌اجرای تک‌هسته‌ی `hio`، اتصال، TLS و درخواست‌های PD HTTP همگی روی هسته‌ی فعلی انجام می‌شوند و هیچ وضعیت مشترک بین‌رشته‌ای وجود ندارد.
- `clap_args` مسئول تجزیه‌ی خط فرمان است و از تولید خودکار `--version` / `--help` پشتیبانی می‌کند؛ هر زیردستور صفحه‌ی راهنمای مستقلی دارد.
- `serde_nt` پیکربندی NestedText را می‌خواند؛ اولویت‌بندی به‌صورت ثابت خط فرمان > متغیرهای محیطی > `.nt` > مقادیر پیش‌فرض است.
- احراز هویت از cleartext، MD5 و SCRAM-SHA-256 (RFC 5802 / 7677) پشتیبانی می‌کند.
- گزینه‌های `--sslmode disable|allow|prefer|require|verify-ca|verify-full` و `--no-tls` امنیت انتقال را کنترل می‌کنند؛ `--no-tls` بالاترین اولویت را دارد.
- نتایج به‌صورت یکدست در قالب جدول هم‌تراز، CSV یا JSON خروجی می‌شوند؛ در JSON اعداد صحیح، اعشاری و مقادیر بولی با نوع اصلی حفظ می‌شوند و بقیه به‌صورت رشته خروجی داده می‌شوند.
- هنگامی که `42501` از سمت سرور بازگردد، فرایند با کد خروج غیرصفر متوقف شده و HINT قابل‌اقدام نمایش داده می‌شود.

## ساخت و اجرا

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

همچنین می‌توان مستقیماً اجرا کرد:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## گزینه‌های سراسری

| گزینه | توضیح |
| --- | --- |
| `--host <HOST>` | آدرس PostgreSQL / anydbd؛ پیش‌فرض `127.0.0.1` |
| `--port <PORT>` | پورت؛ پیش‌فرض `5432` |
| `--user <USER>` | نقش ورود؛ می‌توان آن را به‌شکل `role@tenant` نوشت |
| `--password <PASSWORD>` | رمز عبور؛ اگر داده نشود از `PGPASSWORD` خوانده می‌شود |
| `--database <DATABASE>` | پایگاه داده‌ی هدف |
| `--tenant <TENANT>` | مستأجر جلسه؛ بر مستأجر موجود در `role@tenant` اولویت دارد |
| `--keyspace-prefix <PREFIX>` | پیشوند keyspace برای API v2؛ پیش‌فرض `anydb` |
| `--pd <PD>` | آدرس PD HTTP؛ پیش‌فرض `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`، `allow`، `prefer`، `require`، `verify-ca`، `verify-full` |
| `--no-tls` | اجبار به انتقال متنی ساده و نادیده‌گرفتن `sslmode` |
| `--format <FORMAT>` | `table`، `json`، `csv`؛ پیش‌فرض `table` |
| `--config <PATH>` | خواندن فایل پیکربندی `.nt` |

`--keyspace-prefix` به‌صراحت داده‌شده به‌عنوان پارامتر راه‌اندازی `keyspace` به anydbd ارسال می‌شود و هم‌زمان در دسترس زیردستورهای `keyspace` / `doctor` برای دسترسی به PD API v2 قرار می‌گیرد.

مسیریابی ورود با `pg/server` هم‌تراز است:

1. `--tenant` از طریق پارامتر راه‌اندازی `tenant` و `options=-c tenant=...` منتقل می‌شود.
2. `--user role@tenant` نام ترکیبی نقش را مستقیماً برای تجزیه به سرور می‌سپارد.
3. SNI مربوط به TLS از `--host` استفاده می‌کند؛ هنگامی که گواهی‌ها طبق قرارداد `<tenant>.domain` بازنویسی شوند، سرور با استفاده از چپ‌ترین برچسب مستأجر را شناسایی می‌کند.

## فایل پیکربندی

نمونه‌ی پیکربندی NestedText:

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

`default_tenant_timeout` تنها زمانی که در `tenant create` / `tenant set-timeout` هیچ پارامتر مهلت‌زمانی به‌صراحت داده نشده باشد، به‌عنوان مقدار نهایی `statement_timeout` اعمال می‌شود. CLI هیچ سقف سخت سراسری اعمال نمی‌کند؛ محدودیت نهایی کمترین مقدار غیرصفر از چهار لایه‌ی مستأجر، پایگاه، نقش و جلسه است.

## زیردستورها

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` قابل تکرار است. در حالت تعاملی دستورات با `;` پایان می‌یابند و `\q`، `quit` یا `exit` باعث خروج می‌شود. `RowDescription` و `DataRow` مستقیماً توسط لایه‌ی پروتکل تجزیه می‌شوند؛ حالت جدول سطرهای دریافتی را برای محاسبه‌ی عرض ستون‌ها جمع‌آوری می‌کند و CSV / JSON نیز از این قابلیت پشتیبانی می‌کنند.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` به‌صورت پیش‌فرض فقط بارگذاری می‌کند؛ اگر موردی موجود نباشد با افزودن `--auto-create` از `POST /pd/api/v2/keyspaces` استفاده می‌شود. `state` در صورتی که وضعیت `ENABLED` نباشد کد خروج غیرصفر برمی‌گرداند.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` در جلسه‌ی جاری `SET anydb.tenant` را اجرا می‌کند و پس از پایان فرایند تغییری باقی نمی‌ماند؛ برای دستورات بعدی `--tenant acme` را به‌صراحت ارائه دهید.

پارامترهای مهلت‌زمانی از پسوند `ms`، `s`، `m`، `h` و `d` پشتیبانی می‌کنند و دستورات `CREATE TENANT ... WITH (...)` یا `ALTER TENANT ... SET (...)` تولید می‌کنند.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

هنگامی که `SET` از سقف مستأجر جاری فراتر رود یا سقف داخلی مستأجر را روی `0` تنظیم کند، سرور `42501` برمی‌گرداند؛ CLI آن را بدون تغییر نمایش داده و پیشنهاد می‌کند مقدار را کاهش دهید یا با `TenantAdmin` تماس بگیرید. `RESET` باعث می‌شود لایه‌های زیرین دوباره سقف مستأجر را به ارث ببرند.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

نقش‌ها در `SYS_META_ROLE` (جدول فیزیکی 14) و به‌صورت جداسازی‌شده بر اساس مستأجر ذخیره می‌شوند؛ نقش‌های هم‌نام در مستأجران دیگر قابل مشاهده نیستند. `--conn-limit` و سقف مهلت‌زمانی نیز مشمول محدودیت سقف مستأجر هستند.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

«verify-sync» با استفاده از `ORDER BY <pk>` تقسیم‌بندی کلیدستونی (keyset) انجام می‌دهد (`WHERE (pk...) > (last_pk...)`)، هش XOF قطعی ۲۵۶ بیتی (`ihash`) را به‌صورت جریان‌ای و ردیف‌به‌ردیف محاسبه می‌کند و مصرف حافظه O(1) است. در هر بلوک، تعداد ردیف‌ها و هش‌ها مقایسه می‌شوند؛ در اولین اختلاف، تعداد ردیف‌های تأییدشده نمایش داده شده و کد خروجی غیرصفر برگردانده می‌شود. `--sslmode` / `--no-tls` هم‌زمان روی هر دو انتها اعمال می‌شوند.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

پرس‌وجوهای فقط‌خواندنی روی `pg_stat_tenant_usage`، `pg_stat_database_usage`، `pg_billing_current`، `pg_billing_usage_hourly` و `pg_billing_usage_daily` اجرا می‌شود. هنگامی که فرمت سراسری در `export` برابر `table` باشد، به‌طور خودکار به CSV تغییر می‌کند؛ خروجی JSON با `--format json` قابل دریافت است.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

به‌ترتیب نسخه PD، وضعیت keyspace API v2، تعداد Region، فهرست Store (شامل `slow_score`، در صورت ارائه توسط PD) و همچنین اتصال متنی ساده و پاسخ `SSLRequest` در پورت PostgreSQL بررسی می‌شود. در صورت شکست شناسایی PD، TiKV (تعداد Region یا وضعیت Store) یا PostgreSQL، و نیز نبود keyspace، غیرفعال‌بودن آن، آفلاین‌بودن Store، وجود علامت گور (tombstone) یا بیش از ۱ بودن `slow_score`، کد خروجی غیرصفر برگردانده می‌شود؛ نتایج تشخیص به‌طور کامل نمایش داده خواهد شد.

## توضیحات TLS

- `disable`: فقط `StartupMessage` متنی ساده ارسال می‌کند.
- `allow`: ابتدا `StartupMessage` متنی ساده ارسال می‌شود؛ در صورت رد توسط سرور (مانند کد `28000`)، دوباره اتصال برقرار شده و از طریق `SSLRequest` به TLS ارتقا می‌یابد. رفتار با libpq یکسان است.
- `prefer`: ابتدا `SSLRequest` ارسال می‌شود؛ اگر سرور بپذیرد به TLS ارتقا می‌یابد و در صورت رد یا شکست مذاکره (handshake) به اتصال متنی ساده بازمی‌گردد.
- `require`: ارتقا به TLS الزامی است، اما گواهی‌نامه بررسی نمی‌شود (معنای آن با libpq یکسان است).
- `verify-ca`: زنجیره گواهی‌نامه را بررسی می‌کند، اما نام میزبان را بررسی نمی‌کند؛ `verify-full`: هم زنجیره گواهی‌نامه و هم نام میزبان را بررسی می‌کند. گواهی‌نامه ریشه ابتدا از `SSL_CERT_FILE` خوانده می‌شود؛ در غیر این صورت، مسیرهای رایج بسته‌های سیستمی (Debian، RHEL، Alpine و ...) به‌ترتیب بررسی و در نهایت به دایرکتوری `SSL_CERT_DIR` بازمی‌گردد.

## مرزهای شناخته‌شده

- خروجی `repl slot-status` مقدار LSN خام در `pg_replication_slots` را نشان می‌دهد؛ سنجش تأخیر سراسری `pgoutput` و `ResolvedTs` در TiKV نیازمند اتصال مستقیم به زمان‌بندی اجرای TiKV/CDC است که این CLI چنین اتصالی برقرار نمی‌کند.
- `doctor` وضعیت PD، keyspace، تعداد کل Region، سلامت Store (شامل `slow_score` منتشرشده توسط PD) و دسترس‌پذیری پورت PG را گزارش می‌دهد؛ توزیع Region و نقاط داغ به‌ازای هر جدول نیازمند رابط‌های آماری اضافی PD است.

## آزمایش

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

پوشش آزمایش‌ها:

- تجزیه `clap_args`، اولویت‌بندی پیکربندی `serde_nt`، `--sslmode` / `--no-tls` و قالب‌بندی هدف `role@tenant`.
- تولید SQL، تجزیه مدت‌زمان، قالب‌بندی JSON/CSV و منطق بلوک‌بندی هش.
- پاسخ‌دهنده سبک mock پروتکل PG Wire با استفاده از گوشه‌گیر `pg/net`: احراز هویت متنی ساده و SCRAM-SHA-256، `shell -c`، `billing current`، تأیید بی‌تغییر DDL در `tenant create` و عبور شفاف `42501`.
- در حالت `sslmode=allow`، پس از رد اتصال متنی ساده با کد `28000`، اتصال دوباره برقرار شده و به TLS ارتقا می‌یابد؛ پس از بروز خطا در `hash_page` نیز اتصال همچنان قابل استفاده است.
- نقطه‌های پایانی PD و PG شبیه‌سازی می‌شوند تا تأیید شود در صورت آفلاین‌بودن یا بار بالای Store، نبود تعداد Region، یا رد TLS الزامی، `doctor` کد خروجی غیرصفر برمی‌گرداند.
