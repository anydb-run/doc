# anydbd

`anydbd` anydb کا سروس ڈیمن ہے: یہ `N` ورک کورز پر PostgreSQL لسنرز بائنڈ کرتا ہے، جبکہ الگ Infra کور catalog CDC، GC اور بلنگ سنبھالتا ہے، اور بیک وقت Prometheus مینجمنٹ اینڈ پوائنٹ بھی فراہم کرتا ہے۔

یہ ان منظرناموں کے لیے ہے جہاں ایک مشین یا کنٹینر میں کثیر-ٹیننٹ PostgreSQL مطابقت والی سروسز چلانی ہوں۔ ہر ورک کور اپنے الگ `SO_REUSEPORT` لسنر بائنڈ کرتا ہے، کوئی مرکزی شیڈیولر نہیں ہوتا؛ ہر سیشن صرف ایک کور سے تعلق رکھتا ہے۔

حقیقی کلسٹر اسٹارٹ اپ `server::run_topology` کے ذریعے ہوتا ہے: `anydb::run_topology` `N + 1` بائنڈنگ ٹوپولوجی (Infra کور + ورک کورز) قائم کرتا ہے، ہر ورک کور اپنے لسنر بائنڈ کرتا ہے، اور پہلا ورک کور مینجمنٹ اینڈ پوائنٹ بھی سنبھالتا ہے۔ `--mock` کنفیگریشن اب بھی سنگل-تھریڈ `serve` استعمال کرتی ہے، تاکہ تعیّنی ٹیسٹس کو براہِ راست چلایا جا سکے۔

جب ایک ساتھ متعدد انجن فیچرز فعال ہوں، تو ایک ہی ورک کور PostgreSQL لسنر بائنڈ کرنے کے علاوہ `EngineModuleSpi` ڈسکرپٹر کے مطابق باقی انجنز کے ڈیفالٹ پورٹس بھی بائنڈ کرتا ہے (MariaDB `3306`، Oracle `1521`، Valkey `6379`)۔ تمام پروٹوکول ایک ہی `hio` ایونٹ لوپ شیئر کرتے ہیں۔ غیر PostgreSQL انجنز کا پروٹوکول پروسیسنگ ان کی اپنی سروس کریٹس میں بعد میں شامل ہوگا؛ موجودہ اےسینبلمنٹ لسننگ، ورک کورز کی تعداد اور ایگریو شٹ ڈاؤن سنبھالتا ہے۔

`pg` فیچر فعال ہونے پر Wire سروس اور مینجمنٹ اینڈ پوائنٹ دونوں شامل ہوتے ہیں؛ صرف `mariadb`، `oracle` یا `valkey` فعال ہونے پر `serve` متعلقہ انجن کے ڈیفالٹ پورٹ ہی بائنڈ کرتا ہے اور مینجمنٹ اینڈ پوائنٹ دستیاب نہیں ہوتا۔ ہر منفرد فیچر کو آزادانہ کمپائل کیا جا سکتا ہے اور اس سے غیر متعلقہ پروٹوکول اسٹیکس لاں نہیں آتے۔

## حسبِ ضرورت پلگ اِنز

`ServerApp` ڈیفالٹ طور پر موجودہ فیچر کے ذریعے فعال تمام بلٹ اِن ایکسٹینشنز لوڈ کرتا ہے، اور ان پر حسبِ ضرورت ایکسٹینشنز بھی رکھی جا سکتی ہیں۔ بے حالت پلگ اِنز کو `with_auto_plugin` اسٹارٹ اپ پر خودکار طور پر انسٹال کرتا ہے، جبکہ `with_plugin` صرف ایکسٹینشن رجسٹر کر کے `CREATE EXTENSION` کی منتظر رہتا ہے:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "حسبِ ضرورت ایکسٹینشن کی مثال")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

جو پلگ اِنز `Rc`، `Cell` وغیرہ جیسی کور اندر کی حالت رکھتے ہیں، ان کے لیے `with_plugin_factory` یا `with_auto_plugin_factory` استعمال کریں۔ فیکٹری کلوژر کورز کے درمیان منتقل ہوتا ہے، پلگ اِن انسٹنس خود `Send` کی شرط پوری کرنے کے لیے مجبور نہیں، ہر ورک کور اسے دوبارہ بناتا ہے:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

مکمل مثال `examples/custom_plugin.rs` میں موجود ہے۔

غیر مطلوبہ بلٹ اِن ایکسٹینشنز کو `Cargo.toml` میں خارج کیا جا سکتا ہے، جبکہ مطلوبہ انجن فیچرز برقرار رہتے ہیں:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

`pg_trgm`، `pgcrypto`، `uuid_ossp`، `citext`، `unaccent`، `fuzzystrmatch`، `pgvector`، `hstore` میں سے جو فعال ہوں، صرف وہی کمپائل ہو کر شامل ہوں گی؛ غیر فعال ایکسٹینشنز اور ان کی انحصاریں بائنری میں نہیں آئیں گی۔

## تعمیر اور اجرا

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` پروسیس اندر تعیّنی کلسٹر استعمال کرتا ہے، جو ڈیولپمنٹ اور انٹیگریشن ٹیسٹنگ کے لیے موزوں ہے۔ اس پیرامیٹر کے بغیر `--pd-endpoint-li` پڑھا جاتا ہے، جس کے ذریعے PD سے keyspace پارس، اسٹورز کی دریافت اور حقیقی TiKV کلائنٹ کی تشکیل ہوتی ہے۔

پروسیس روکنے کے لیے `SIGTERM` یا `SIGINT` استعمال کریں: سروس نئے کنکشنز لینا بند کر دیتی ہے، غیر مصروف کنکشنز `FATAL 57P01` ملنے پر بند ہو جاتے ہیں؛ ابھی فعال سیشنز زیادہ سے زیادہ `--shutdown-grace-ms` تک انتظار کرتے ہیں، پھر ابورٹ ٹوکن کے ذریعے رول بیک کر کے وسائل بازیافت کیے جاتے ہیں۔

`/metrics` میں `anydb_conn{state="active"|"idle"}` اقدار ہر `ServerStat` سے لی جاتی ہیں اور موجودہ سیشنز مع معطل کنکشنز کی تعداد ظاہر کرتی ہیں، اسٹیٹمنٹ اجرائی کی تعداد نہیں۔

## کمانڈ لائن

- `--config <PATH>`: `.nt` کنفیگ فائل پڑھتا ہے۔
- `--keyspace <NAME>`: API v2 keyspace کا نام، ڈیفالٹ `anydb`۔
- `--keyspace-id <24-BIT>`: صریح keyspace شناختی۔
- `--auto-create-keyspace <true|false>`: keyspace موجود نہ ہو تو PD API v2 کے ذریعے اسے بنایا جاتا ہے، ڈیفالٹ فعال ہے؛ صریح `false` ڈیفالٹ کو اوور رائٹ کر دیتا ہے۔
- `--worker-core-cnt <N>`: SQL ورک کورز کی تعداد؛ اس کے علاوہ 1 Infra کور بھی ہوتا ہے۔
- `--pin-cpu-li <0,2,4>`: صریح CPU بائنڈنگ فہرست۔
- `--default-tenant-timeout <MS>`: `CREATE TENANT` تخلیق کی مدت کا ٹیمپلیٹ؛ ڈیفالٹ `0` کا مطلب کوئی حد نہیں۔
- `--tls-mode <disabled|allow|require>`: ٹرانسپورٹ سیکیوریٹی موڈ؛ صریح `disabled` کو سرٹیفکیٹ جوڑی دوبارہ `allow` میں نہیں بدلتی۔
- `--tls-cert <PATH>` / `--tls-key <PATH>`: سرور کا سرٹیفکیٹ اور پرائیویٹ کی۔
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: پلین ٹیکسٹ اور الگ TLS لسننگ ایڈریسز؛ دونوں بیک وقت فعال ہوتے ہیں۔
- `--admin-listen <ADDR>`: مینجمنٹ اینڈ پوائنٹ کا ایڈریس، ڈیفالٹ `127.0.0.1:9187`۔
- `--pg-port <PORT>`: مقامی ساکٹ فائل نام میں شامل پورٹ۔
- `--uds-dir <DIR>`: مقامی ساکٹ ڈائریکٹری؛ مقرر کرنے پر اضافی طور پر `.s.PGSQL.<port>` پر بھی لسن کیا جاتا ہے۔
- `--shutdown-grace-ms <MS>`: شٹ ڈاؤن کی مہلت، ڈیفالٹ `30000`۔
- `--grpc-compression <none|gzip>` اور `--grpc-gzip-level`، `--grpc-compress-min-byte`، `--grpc-max-decode-byte`: TiKV gRPC کمپریشن۔
- `--autoid-max-entries`، `--autoid-min-step`، `--autoid-max-step`، `--autoid-max-step-i32`، `--autoid-ttl-ms`: AutoID کیش۔
- `--pd-endpoint-li <A,B>`: کاما سے الگ PD ایڈریس۔
- `--mock`: پروسیس اندر تعیّنی کلسٹر استعمال کرتا ہے۔

ترجیح ہمیشہ یہی رہے گی: کمانڈ لائن > `.nt` فائل > داخلی ڈیفالٹ۔

## کنفیگریشن فائل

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

`autoid.max_entries` اور `autoid.max_entry` دونوں دستیاب ہیں، اور دونوں یکساں ہیں۔

`default_tenant_timeout` صرف اس وقت متاثر کرتا ہے جب `CREATE TENANT` میں واضح طور پر حد مقرر نہ کی گئی ہو؛ یہ تخلیق کے مرحلے کا ٹیمپلیٹ ہے، نہ کہ رن ٹائم کی سخت حد۔

## انتظامی انٹرفیس

- `GET /healthz`: دستیابی کی جانچ، `ok` واپس کرتا ہے۔
- `GET /livez`: حیات کی جانچ، `ok` واپس کرتا ہے۔
- `GET /metrics`: Prometheus متن، جس میں کنکشنز کی تعداد، TSO تاخیر، TiKV `slow_score`، CDC تاخیر، بلنگ رائیٹس، paging/bucket ریٹریٹ، قفل کی تحلیل، Region ریٹرائز اور نقل سازی کی تاخیر شامل ہے۔ کنکشنز کی تعداد اور درخواستوں کے شمار ورکرز کے حقیقی وقت کے شماروں سے آتے ہیں، اور دریافت کے فوراً بعد تبدیل ہو جاتے ہیں۔

ہر انتظامی کنکشن کو الگ ٹاسک میں سنبھالا جاتا ہے؛ ریڈ ہیڈرز کے لیے ٹائم آؤٹ موجود ہے، اور ہم وقت کنکشنز کی تعداد کی حد بھی ہے۔ سست کلائنٹس `/metrics`، `/healthz` یا `/livez` کو بلاک نہیں کرتے۔

## نیٹ ورک اور کرنل

لسنر `SO_REUSEPORT` اور `TCP_DEFER_ACCEPT` فعال کرتا ہے، اور کنکشنز کے لیے keep-alive نیز بھرپور کوشش پر مبنی `TCP_USER_TIMEOUT` مقرر کرتا ہے۔ یہ صرف `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` کے sysctl خودکار ٹیوننگ پر انحصار کرتا ہے، `SO_RCVBUF` کو محدود نہیں کرتا، تاکہ رسیو ونڈو کی خودکار ٹیوننگ بند نہ ہو۔
