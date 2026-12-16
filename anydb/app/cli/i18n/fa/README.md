# anydb_cli

`anydb` نقطه‌ی ورود یکپارچه‌ی خط فرمان برای anydb است: هم کلاینت تعاملی تمام‌رست برای PostgreSQL v3 و هم ابزار عملیاتی یکپارچه‌ای برای سازمان‌ها، پایگاه‌های داده، نقش‌ها، تکراری‌سازی و صورتحساب است. باینری `anydb` نام دارد، کرایت `anydb_cli` است و عمداً از وابستگی به `app/embed` پرهیز می‌کند تا بتواند به‌صورت موازی با موتورِ تعبیه‌شده ساخته شود.

لایه‌ی پروتکل به‌طور مستقیم از فریم‌بندی و انتقال TLS موجود در [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) و بسته‌های راه‌اندازی، SCRAM-SHA-256، `RowDescription` و کدگذاری/واکشی `DataRow` در [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) استفاده می‌کند. دستورات کلیدفضا و بررسی سلامت از طریق API HTTP نسخه ۲ PD قابل دسترسی‌اند و نیازی به راه‌اندازی رانتایم کلاینت TiKV ندارند.

## ویژگی‌ها

- در رانتایم یک‌هسته‌ای `hio`، اتصالات، TLS و درخواست‌های HTTP PD همگی بر هسته‌ی فعلی مدیریت می‌شوند و هیچ حالت مشترکی میان رشته‌ها وجود ندارد.
- `clap_args` تجزیه‌ی خط فرمان را بر عهده دارد و از `--version` / `--help` خودکار پشتیبانی می‌کند؛ هر زیردستور صفحه‌ی راهنمای اختصاصی خود را دارد.
- `serde_nt` پیکربندی NestedText را می‌خواند؛ اولویت به‌طور ثابت این است: خط فرمان > متغیرهای محیطی > `.nt` > مقادیر پیش‌فرض.
- احراز هویت از متن‌ساده، MD5 و SCRAM-SHA-256 (RFC 5802 / 7677) پشتیبانی می‌کند.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` و `--no-tls` امنیت انتقال را کنترل می‌کنند؛ `--no-tls` بالاترین اولویت را دارد.
- نتایج به‌صورت یکنواخت به‌شکل جدول‌های هم‌تراز، CSV یا JSON خروجی داده می‌شوند؛ در JSON اعداد صحیح، اعداد اعشاری و بولین‌ها نوع بومی خود را حفظ می‌کنند و سایر مقادیر به‌صورت رشته خارج می‌شوند.
- هرگاه سرور `42501` را برگرداند، فرآیند با کدِ غیرصفر پایان می‌یابد و یک HINT قابل‌اجرا چاپ می‌شود.

## ساخت و اجرای

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

همچنین می‌توانید آن را مستقیماً اجرا کنید:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## گزینه‌های سراسری

| گزینه | توضیح |
| --- | --- |
| `--host <HOST>` | آدرس PostgreSQL / anydbd، پیش‌فرض `127.0.0.1` |
| `--port <PORT>` | پورت، پیش‌فرض `5432` |
| `--user <USER>` | نقش ورودی، که می‌تواند به‌صورت `role@org` نوشته شود |
| `--password <PASSWORD>` | رمز عبور؛ اگر وارد نشود، `PGPASSWORD` را می‌خواند |
| `--database <DATABASE>` | پایگاه داده‌ی هدف |
| `--org <ORG>` | سازمان نشست؛ اولویت دارد بر سازمانِ موجود در `role@org` |
| `--keyspace-prefix <PREFIX>` | پیشوند کلیدفضای API نسخه ۲، پیش‌فرض `anydb` |
| `--pd <PD>` | آدرس HTTP PD، پیش‌فرض `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | اتصال را به حالت متن ساده مجبور می‌کند و `sslmode` را نادیده می‌گیرد |
| `--format <FORMAT>` | `table`, `json`, `csv`؛ پیش‌فرض `table` است |
| `--config <PATH>` | یک فایل پیکربندی `.nt` را می‌خواند |

یک `--keyspace-prefix` که به‌صراحت ارائه شود، به‌عنوان پارامتر راه‌اندازی `keyspace` به anydbd ارسال می‌شود و هم‌زمان توسط زیرفرمان‌های `keyspace` / `doctor` برای دسترسی به API v2 پلتفرم PD به‌کار می‌رود.

مسیریابی ورود به سیستم با `pg/server` هماهنگ است:

1. `--org` از طریق پارامتر راه‌اندازی `org` و با استفاده از `options=-c org=...` ارسال می‌شود.
2. `--user role@org` نام ترکیبی نقش را مستقیماً برای شناسایی به سرور ارسال می‌کند.
3. SNI در TLS از `--host` استفاده می‌کند؛ اگر گواهی‌نامه قاعده‌نویسی `<org>.domain` را بر هم بزند، سرور سازمان را از سمت چپ‌ترین برچسب تشخیص می‌دهد.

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

`default_org_timeout` تنها زمانی به‌عنوان مقدار جایگزین برای `statement_timeout` عمل می‌کند که هیچ پارامتر مهلت‌زمانی‌ای در `org create` / `org set-timeout` به‌صراحت مشخص نشده باشد. رابط خط فرمان هیچ سقف کلی و سختی اعمال نمی‌کند؛ محدودیت مؤثر، کوچک‌ترین مقدار غیرصفر در سطوح سازمان، پایگاه داده، نقش و جلسه است.

## زیرفرمان‌ها

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` قابل تکرار است. در حالت تعاملی، دستورها با `;` پایان می‌یابند و `\q`، `quit` یا `exit` جلسه را خاتمه می‌دهند. `RowDescription` و `DataRow` مستقیماً توسط لایه پروتکل تجزیه می‌شوند؛ حالت جدول سطرهای داده را جمع‌آوری می‌کند تا عرض ستون‌ها را محاسبه کند؛ حالت‌های CSV / JSON نیز پشتیبانی می‌شوند.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` به‌طور پیش‌فرض تنها عملیات بارگذاری را انجام می‌دهد؛ اگر فضای کلید موجود نباشد، `--auto-create` را اضافه کنید تا درخواست `POST /pd/api/v2/keyspaces` ارسال شود. `state` هنگامی که وضعیت `ENABLED` نباشد، کد خروج غیرصفری برمی‌گرداند.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` دستور `SET anydb.org` را در جلسه جاری اجرا می‌کند و پس از پایان فرآیند پایدار نمی‌ماند؛ دستورات بعدی باید `--org acme` را به‌صراحت ارائه دهند.

پارامترهای زمان‌بندی از پسوند‌های `ms`، `s`، `m`، `h` و `d` پشتیبانی می‌کنند و دستورات `CREATE ORG ... WITH (...)` یا `ALTER ORG ... SET (...)` را تولید می‌کنند.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

وقتی `SET` از ظرفیت فعلی سازمان فراتر رود یا سقف درون‌سازمانی را بر `0` تنظیم کند، سرور کد `42501` را برمی‌گرداند؛ CLI آن را بدون تغییر نمایش می‌دهد و پیشنهاد می‌کند مقدار را کاهش دهید یا با `OrgAdmin` تماس بگیرید. `RESET` باعث می‌شود لایه فرعی مجدداً سقف سازمان را به ارث ببرد.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

نقش‌ها در `SYS_META_ROLE` (جدول فیزیکی ۱۴) ذخیره می‌شوند و بر اساس سازمان از یکدیگر جدا هستند؛ نقشی با نام مشابه در سازمان‌های دیگر قابل مشاهده نیست. `--conn-limit` و سقف‌های زمان‌بندی نیز محدود به سقف سازمانی هستند.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` با استفاده از `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) صفحه‌بندی مبتنی بر کلید انجام می‌دهد و هَش قطعی ۲۵۶ بیتی XOF (`ihash`) را به‌صورت پویا و ردیف‌به‌ردیف با حافظه O(1) محاسبه می‌کند. هر بلوک تعداد ردیف‌ها و هَش را مقایسه می‌کند؛ اولین تفاوت، تعداد ردیف‌های تأییدشده را نمایش داده و کد خروجی غیرصفر برمی‌گرداند. `--sslmode` / `--no-tls` هم‌زمان روی هر دو سمت اعمال می‌شوند.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

پرس‌وجوهای فقط‌خواندن روی `pg_stat_org_usage`، `pg_stat_database_usage`، `pg_billing_current`، `pg_billing_usage_hourly` و `pg_billing_usage_daily`. وقتی فرمت سراسری `table` باشد، `export` به‌طور خودکار به CSV بازمی‌گردد؛ برای صادرات به‌صورت JSON از `--format json` استفاده کنید.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

به‌ترتیب وضعیت نسخهٔ PD، وضعیت فضای کلیدهای API v2، تعداد مناطق، فهرست ذخیره‌گاه‌ها (از جمله `slow_score` در صورت ارائه‌شدن توسط PD) و اتصال متن ساده به همراه پاسخ `SSLRequest` روی پورت PostgreSQL را بررسی می‌کند. در صورت شکست آزمایش‌های PD، TiKV (تعداد مناطق یا وضعیت ذخیره‌گاه‌ها) یا PostgreSQL، یا در صورت فقدان یا غیرفعال‌بودن فضای کلید، آفلاین یا حذف‌شده‌بودن یک ذخیره‌گاه، یا بیشتر‌بودن `slow_score` از ۱، کد خروجی غیرصفری بازگردانده می‌شود؛ بااین‌حال، خروجی کامل عیب‌یابی همچنان تولید می‌شود.

## یادداشت‌های TLS

- `disable`: تنها یک `StartupMessage` متن ساده ارسال می‌کند.
- `allow`: ابتدا یک `StartupMessage` متن ساده ارسال می‌کند؛ اگر سرور آن را رد کند (مثلاً با کد `28000`)، دوباره متصل شده و از طریق `SSLRequest` به TLS ارتقا می‌یابد. سازگار با libpq.
- `prefer`: ابتدا `SSLRequest` را ارسال می‌کند؛ اگر سرور بپذیرد، به TLS ارتقا می‌یابد و در صورت ردشدن یا شکست دست‌دادن، به متن ساده بازمی‌گردد.
- `require`: ارتقا به TLS اجباری است، اما گواهی‌نامه اعتبارسنجی نمی‌شود (سازگار با معنای libpq).
- `verify-ca`: زنجیرهٔ گواهی‌نامه را اعتبارسنجی می‌کند، اما نام میزبان را بررسی نمی‌کند؛ `verify-full`: هم زنجیره و هم نام میزبان را اعتبارسنجی می‌کند. گواهی‌نامهٔ ریشه ابتدا از `SSL_CERT_FILE` خوانده می‌شود؛ در غیر این صورت، مجموعه‌های سیستمی متداول (Debian، RHEL، Alpine و مسیرهای دیگر) به‌ترتیب بررسی می‌شوند و در نهایت به دایرکتوری `SSL_CERT_DIR` بازمی‌گردد.

## محدودیت‌های شناخته‌شده

- `repl slot-status` مقدار خام LSN را از `pg_replication_slots` نمایش می‌دهد؛ سنجش تأخیر سراسری برای `pgoutput` و `ResolvedTs` در TiKV به اتصال مستقیم به زمان‌اجرای TiKV/CDC نیاز دارد، درحالی‌که این CLI چنین اتصالی برقرار نمی‌کند.
- `doctor` وضعیت PD، فضای کلید، تعداد کل مناطق، سلامت ذخیره‌گاه‌ها (از جمله `slow_score` ارائه‌شده توسط PD) و قابلیت دسترسی به پورت PG را گزارش می‌کند؛ توزیع مناطق به‌ازای هر جدول و تشخیص نقاط داغ به رابط‌های آماری اضافی PD نیاز دارد.

## آزمایش‌ها

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

پوشش آزمایشی:

- تجزیهٔ `clap_args`، اولویت پیکربندی `serde_nt`، گزینه‌های `--sslmode` / `--no-tls` و قالب‌بندی هدف `role@org`.
- تولید SQL، تجزیهٔ مدت‌زمان، قالب‌بندی JSON/CSV و منطق تقسیم‌بندی هش.
- یک پاسخ‌دهندهٔ سبکِ شبیه‌سازی‌شدهٔ PG Wire که روی گوشه‌گیر `pg/net` ساخته شده است: احراز هویت متن ساده و SCRAM-SHA-256، اعتبارسنجی عبوری دستورات DDL مانند `shell -c`، `billing current` و `org create`، و عبور کد `42501`.
- `sslmode=allow` پس از ردشدن اتصال متن ساده با کد `28000` دوباره متصل شده و به TLS ارتقا می‌یابد؛ اتصال پس از وقوع خطای `hash_page` همچنان قابل‌بازاستفاده باقی می‌ماند.
- شبیه‌سازی نقاط پایانی PD و PG برای بررسی اینکه آیا `doctor` در صورت آفلاین یا بیش‌ازحد بارگذاری‌شده بودن یک Store، فقدان تعداد مناطق، یا رد شدن TLS موردنیاز، کد خروجی غیرصفری را بازگرداند یا خیر.
