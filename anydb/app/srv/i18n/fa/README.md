# anydbd

`anydbd` دیمون سرویس anydb است: Listener PostgreSQL را روی `N` هستهٔ کاری bind می‌کند؛ هستهٔ مستقل Infra مسئول CDC کاتالوگ، GC و صورتحساب‌دهی است و هم‌زمان endpoint مدیریتی Prometheus را نیز فراهم می‌کند.

این سرویس برای سناریوهایی طراحی شده که نیاز به اجرای سرویس سازگار با PostgreSQL چندباجاره‌دار روی یک ماشین یا کانتینر دارند. هر هستهٔ کاری Listener اختصاصی خود را با `SO_REUSEPORT` bind می‌کند و هیچ هماهنگ‌کنندهٔ مرکزی وجود ندارد؛ هر session فقط به یک هسته تعلق دارد.

راه‌اندازی کلستر واقعی از طریق `server::run_topology` انجام می‌شود: `anydb::run_topology` توپولوژی `N + 1`-باندی (هستهٔ Infra + هسته‌های کاری) ایجاد می‌کند، هر هستهٔ کاری Listener خود را bind می‌کند و اولین هستهٔ کاری هم‌زمان endpoint مدیریتی را نیز اجرا می‌کند. پیکربندی `--mock` همچنان از `serve` تک‌رشته‌ای استفاده می‌کند تا مستقیماً برای تست‌های تعیین‌پذیر قابل اجرا باشد.

هنگام فعال‌سازی هم‌زمان چندین ویژگی موتور، یک هستهٔ کاری علاوه بر bind کردن Listener PostgreSQL، بر اساس دسکریپتور `EngineModuleSpi` پورت پیش‌فرض سایر موتورها را نیز bind می‌کند (

ویژگی `pg` هم‌زمان سرویس Wire و رابط مدیریتی را فعال می‌کند؛ در صورتی که فقط `mariadb`، `oracle` یا `valkey` فعال باشد، `serve` فقط به پورت پیش‌فرض موتور متناظر متصل می‌شود و رابط مدیریتی در دسترس نخواهد بود. هر ویژگی واحد به‌طور مستقل قابل کامپایل است و هیچ پشتهٔ پروتکل غیرمرتبطی را فرا نمی‌خواند.

## افزونه‌های سفارشی

`ServerApp` به‌طور پیش‌فرض تمام گستره‌های داخلیِ فعال در ویژگی فعلی را بارگذاری می‌کند و امکان افزودن گستره‌های سفارشی بر روی آن‌ها نیز وجود دارد. افزونه‌های بدون حالت توسط `with_auto_plugin` هنگام راه‌اندازی به‌طور خودکار نصب می‌شوند؛ در حالی که `with_plugin` فقط گستره را ثبت می‌کند و منتظر `CREATE EXTENSION` می‌ماند:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "نمونه گسترهٔ سفارشی")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

افزونه‌هایی که وضعیت درون‌هسته‌ای مانند `Rc`، `Cell` و… را نگهداری می‌کنند از `with_plugin_factory` یا `with_auto_plugin_factory` استفاده کنند. بستهٔ فابریک بین هسته‌ها منتقل می‌شود؛ خود نمونهٔ افزونه نیازی به `Send` ندارد و در هر هستهٔ کاری از نو ساخته می‌شود:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

نمونهٔ کامل را در `examples/custom_plugin.rs` ببینید.

گستره‌های داخلی غیرضروری را می‌توان در `Cargo.toml` حذف کرد و در عین حال ویژگی‌های موردنیاز موتور را حفظ نمود:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

تنها گستره‌هایی از میان `pg_trgm`، `pgcrypto`، `uuid_ossp`، `citext`، `unaccent`، `fuzzystrmatch`، `pgvector` و `hstore` که فعال‌شده‌اند وارد فایل می‌شوند؛ گستره‌های غیرفعال و وابستگی‌هایشان در باینری حضور نخواهند داشت.

## ساخت و اجرا

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` از خوشهٔ قطعی درون‌فرآیندی استفاده می‌کند و برای توسعه و آزمایش‌های یکپارچه‌سازی مناسب است. در صورت عدم استفاده از این پرچم، مقدار `--pd-endpoint-li` خوانده می‌شود و keyspace از طریق PD تجزیه، storeها کشف و یک کلاینت واقعی TiKV ایجاد می‌شود.

برای متوقف کردن فرآیند از `SIGTERM` یا `SIGINT` استفاده کنید: سرویس دیگر اتصال جدید نمی‌پذیرد، اتالات خالی پس از دریافت `FATAL 57P01` بسته می‌شوند؛ نشست‌های همچنان فعال حداکثر به‌مدت `--shutdown-grace-ms` انتظار می‌کشند و پس از انقضای مهلت، با نشانهٔ لغو، عملیات معکوس شده و منابع بازیابی می‌شود.

مقدار `anydb_conn{state="active"|"idle"}` در `/metrics` از هر `ServerStat` گرفته می‌شود و تعداد نشست‌های جاری و اتالات در حالت توقف را نشان می‌دهد، نه شمارندهٔ اجرای دستورها.

## خط فرمان

- `--config <PATH>`: خواندن فایل پیکربندی `.nt`.
- `--keyspace <NAME>`: نام keyspace در API v2؛ پیش‌فرض `anydb` است.
- `--keyspace-id <24-BIT>`: شناسهٔ صریح keyspace.
- `--auto-create-keyspace <true|false>`: در صورت نبود keyspace، از طریق PD API v2 ایجاد می‌شود؛ پیش‌فرض فعال است و مقدار صریح `false` پیش‌فرض را بازنویسی می‌کند.
- `--worker-core-cnt <N>`: تعداد هسته‌های کاری SQL؛ به‌علاوه ۱ هستهٔ Infra.
- `--pin-cpu-li <0,2,4>`: فهرست صریح پیوند به CPUها.
- `--default-tenant-timeout <MS>`: مهلت پیش‌فرض مرحلهٔ ایجاد در `CREATE TENANT`؛ مقدار `0` به معنای نامحدود است.
- `--tls-mode <disabled|allow|require>`: حالت امنیت انتقال؛ مقدار صریح `disabled` توسط جفت گواهی به `allow` تغییر نخواهد کرد.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: گواهی و کلید خصوصی سمت سرور.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: آدرس‌های گوش‌دادن برای ارتباط متنی و TLS مستقل؛ هر دو به‌طور هم‌زمان فعال می‌شوند.
- `--admin-listen <ADDR>`: آدرس رابط مدیریتی؛ پیش‌فرض `127.0.0.1:9187` است.
- `--pg-port <PORT>`: پورت موجود در نام فایل socket محلی.
- `--uds-dir <DIR>`: دایرکتوری socket محلی؛ پس از تنظیم، گوش‌دادن به `.s.PGSQL.<port>` نیز اضافه می‌شود.
- `--shutdown-grace-ms <MS>`: مهلت موقت خاموش‌سازی؛ پیش‌فرض `30000` است.
- `--grpc-compression <none|gzip>` به‌همراه `--grpc-gzip-level`، `--grpc-compress-min-byte` و `--grpc-max-decode-byte`: فشرده‌سازی gRPC در TiKV.
- `--autoid-max-entries`، `--autoid-min-step`، `--autoid-max-step`، `--autoid-max-step-i32` و `--autoid-ttl-ms`: کش AutoID.
- `--pd-endpoint-li <A,B>`: آدرس‌های PD که با ویرگول از هم جدا شده‌اند.
- `--mock`: از خوشهٔ قطعی درون‌فرآیندی استفاده می‌کند.

اولویت‌بندی به‌طور ثابت است: خط فرمان > فایل `.nt` > پیش‌فرض داخلی.

## فایل پیکربندی

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

هر دو `autoid.max_entries` و `autoid.max_entry` قابل استفاده هستند و معادل یکدیگرند.

`default_tenant_timeout` تنها روی قالب دوره‌ی ایجاد در شرایطی که `CREATE TENANT` سقفی را به‌صورت صریح مشخص نکرده باشد تأثیر می‌گذارد و سقف سختِ زمان اجرا نیست.

## سرور مدیریت

- `GET /healthz`: بررسی آمادگی؛ مقدار بازگشتی `ok` است.
- `GET /livez`: بررسی زنده بودن؛ مقدار بازگشتی `ok` است.
- `GET /metrics`: متن Prometheus، شامل تعداد اتصالات، تأخیر TSO، `slow_score` TiKV، تأخیر CDC، نوسازی تعرفه‌گذاری، بازگشت paging/bucket، رفع قفل، تکرار Region و تأخیر تکثیر. تعداد اتصالات و شمارش درخواست‌ها از شمارنده‌های بلادرنگ هسته‌های کاری می‌آیند و پس از پرس‌وجو فوراً تغییر می‌کنند.

هر اتصال سرور مدیریت در وظیفه‌ای مستقل پردازش می‌شود؛ خواندن سربرک درخواست مهلت زمانی دارد، تعداد درخواست‌های موازی سقف دارد و کاربردهای کند `/metrics`، `/healthz` یا `/livez` را مسدود نمی‌کنند.

## شبکه و کرنل

شنونده‌ها `SO_REUSEPORT` و `TCP_DEFER_ACCEPT` را فعال می‌کنند و برای اتصال‌ها keep-alive و `TCP_USER_TIMEOUT` به‌صورت تلاش حداکثری تنظیم می‌شود. صرفاً به تنظیم خودکار sysctl از طریق `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` تکیه می‌شود و `SO_RCVBUF` محدود نمی‌شود تا تنظیم خودکار پنجره‌ی دریافت غیرفعال نشود.
