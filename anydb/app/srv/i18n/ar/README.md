# anydbd

`anydbd` هو برنامج الخادم الخلفي (daemon) لـ anydb: يُقرِّن مستمعي PostgreSQL على `N` من أنوية العمل، وتتولى نواة Infra مستقلة مهام CDC للمجلدات (catalog) وحذف البيانات غير المُرجَّعة (GC) والفوترة، مع توفير واجهة إدارة Prometheus في الوقت ذاته.

يستهدف سيناريوهات تتطلب تشغيل خدمات متوافقة مع PostgreSQL متعددة المستأجرين على جهاز واحد أو داخل حاوية. يُقرِّن كل نواة عمل مستمع `SO_REUSEPORT` الخاص بها، ولا يوجد مُجدِّل مركزي؛ وتنتمي كل جلسة إلى نواة واحدة فقط.

يُشغَّل العنقود الحقيقي عبر `server::run_topology`: تنشئ `anydb::run_topology` طوبولوجيا ربط مكوَّنة من `N + 1` (نواة Infra + أنوية العمل)، يُقرِّن كل نواة عمل مستمعها الخاص، وتتحمل نواة العمل الأولى أيضًا واجهة الإدارة. لا يزال وضع `--mock` يستخدم `serve` أحادي الخيط، مخصصًا لتقود الاختبارات الحتمية مباشرةً.

عند تمكين ميزات محركات متعددة في آنٍ واحد، يُقرِّن كل نواة عمل، إضافةً إلى مستمع PostgreSQL، منافذ المحركات الأخرى الافتراضية وفق مُواصفات `EngineModuleSpi` (MariaDB `3306`، Oracle `1521`، Valkey `6379`)، وتتشارك جميع البروتوكولات حلقة أحداث `hio` الواحدة. تُوصَل معالجة بروتوكولات المحركات غير PostgreSQL لاحقًا بواسطة وحدات الخدمة (crate) الخاصة بكلٍّ منها، بينما تتولى التهيئة الحالية الاستماع وعدد أنوية العمل والإغلاق السلس.

تُفعِّل ميزة `pg` خدمة Wire وواجهة الإدارة معًا؛ عند تمكين `mariadb` أو `oracle` أو `valkey` فقط، يُقرِّن `serve` المنفذ الافتراضي للمحرك المقابل وحده، وتكون واجهة الإدارة غير متاحة. يمكن تجميع كل ميزة على حدة دون سَلْق مكدسات بروتوكولات غير ذات صلة.

## الإضافات المخصصة

يُحمِّل `ServerApp` افتراضيًا جميع الامتدادات المدمجة المُمكَّنة ضمن الميزة الحالية، ويمكن طبقة امتدادات مخصصة فوقها. تُثبَّت الإضافات عديمة الحالة تلقائيًا عند الإقلاع عبر `with_auto_plugin`، بينما تسجِّل `with_plugin` الامتداد فقط وتنتظر أمر `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "مثال على إضافة مخصصة")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

لإضافات تحتفظ بحالة داخل النواة مثل `Rc` أو `Cell`، استخدم `with_plugin_factory` أو `with_auto_plugin_factory`؛ تُمرَّر الإغلاقات (closure) الخاصة بالمصنع عبر الأنوية، ولا يُشترط أن تكون مثيلات الإضافات نفسها `Send`، بل يُعاد إنشاؤها بواسطة كل نواة عمل:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

للاطلاع على مثال كامل، انظر `examples/custom_plugin.rs`.

يمكن استبعاد الامتدادات المدمجة غير المطلوبة من `Cargo.toml` مع الاحتفاظ بميزات المحركات اللازمة:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

ما تُمكِّنه من `pg_trgm` و`pgcrypto` و`uuid_ossp` و`citext` و`unaccent` و`fuzzystrmatch` و`pgvector` و`hstore` فقط هو ما يُجمَّع في الملف الثنائي؛ أما الامتدادات غير المُمكَّنة وتبعياتها فلا تدخل فيه.

## البناء والتشغيل

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

يستخدم `--mock` عنقودًا حتميًا داخل العملية، وهو مناسب للتطوير واختبارات التكامل. عند عدم تحديد هذا الخيار، يُقرأ `--pd-endpoint-li`، ثم يُحلَّل keyspace عبر PD وتُكتشَف المخازن (store) ويُبنى عميل TiKV حقيقي.

لإيقاف العملية استخدم `SIGTERM` أو `SIGINT`: تتوقف الخدمة عن قبول الاتصالات الجديدة، وتُغلق الاتصالات الخاملة بعد استلام `FATAL 57P01`؛ أما الجلسات النشطة فتنتظر مدةً أقصاها `--shutdown-grace-ms`، ثم تُرجَع وتُستعاد مواردها عبر رمز الإلغاء عند تجاوز المهلة.

تُستمد قيم `anydb_conn{state="active"|"idle"}` في `/metrics` من كل `ServerStat`، وتعكس عدد الجلسات والاتصالات الموقوفة حاليًا، وليس عدد تنفيذات العبارات.

## سطر الأوامر

- `--config <PATH>`: يقرأ ملف التكوين بصيغة `.nt`.
- `--keyspace <NAME>`: اسم keyspace لواجهة API v2، والافتراضي `anydb`.
- `--keyspace-id <24-BIT>`: معرف keyspace صريح.
- `--auto-create-keyspace <true|false>`: يُنشئ keyspace عبر PD API v2 عند غيابه، مُمكَّن افتراضيًا؛ يُلغي `false` الصريح القيمة الافتراضية.
- `--worker-core-cnt <N>`: عدد أنوية عمل SQL؛ إضافةً إلى نواة Infra واحدة.
- `--pin-cpu-li <0,2,4>`: قائمة صريحة لأنوية المعالجة (CPU) المراد ربطها.
- `--default-tenant-timeout <MS>`: قالب مهلة الإنشاء لأمر `CREATE TENANT`، والافتراضي `0` يعني بلا حد.
- `--tls-mode <disabled|allow|require>`: وضع أمان النقل؛ لا يُحوَّل `disabled` الصريح إلى `allow` بسبب زوج الشهادات.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: شهادة الخادم ومفتاحه الخاص.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: عنوانا الاستماع للنص الصريح وTLS المستقل؛ يُفعَّلان معًا.
- `--admin-listen <ADDR>`: عنوان واجهة الإدارة، والافتراضي `127.0.0.1:9187`.
- `--pg-port <PORT>`: المنفذ المُستخدَم في اسم ملف المقبس (socket) المحلي.
- `--uds-dir <DIR>`: دليل المقابس المحلية؛ عند ضبطه يُستماع أيضًا إلى `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: فترة سماح الإغلاق، والافتراضي `30000`.
- `--grpc-compression <none|gzip>` مع `--grpc-gzip-level` و`--grpc-compress-min-byte` و`--grpc-max-decode-byte`: ضغط gRPC خاص بـ TiKV.
- `--autoid-max-entries` و`--autoid-min-step` و`--autoid-max-step` و`--autoid-max-step-i32` و`--autoid-ttl-ms`: إعدادات التخزين المؤقت لـ AutoID.
- `--pd-endpoint-li <A,B>`: عناوين PD مفصولة بفواصل.
- `--mock`: يستخدم عنقودًا حتميًا داخل العملية.

الأولويات ثابتة: سطر الأوامر > ملف `.nt` > الإعدادات الافتراضية المدمجة.

## ملف التكوين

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

`autoid.max_entries` و`autoid.max_entry` كلاهما متاحان وهما متكافئان.

يؤثر `default_tenant_timeout` فقط على قالب فترة الإنشاء عندما لا يُحدَّد حدٌّ صراحةً في `CREATE TENANT`، ولا يمثّل حدًا أقصى صارمًا أثناء التشغيل.

## واجهة الإدارة

- `GET /healthz`: فحص الجاهزية، ويعيد `ok`.
- `GET /livez`: فحص البقاء، ويعيد `ok`.
- `GET /metrics`: نص Prometheus، ويتضمن عدد الاتصالات، وتأخير TSO، و`slow_score` في TiKV، وتأخير CDC، وعمليات كتابة الفوترة، وتراجع paging/bucket، وتحليل الأقفال، وإعادة محاولة Region، وتأخير النسخ. يُستمد عدد الاتصالات وعدد الطلبات من العدادات اللحظية لنوى العمل، وتتغير فورًا بعد الاستعلام.

تُعالَج كلُّ اتصالٍ في واجهة الإدارة ضمن مهمة مستقلة، مع مهلة زمنية لقراءة رأس الطلب وحدّ أقصى لعدد الاتصالات المتزامنة؛ ولا تؤدي العملاء البطيئة إلى تعطيل `/metrics` أو `/healthz` أو `/livez`.

## الشبكة والنواة

يُفعِّل المستمع `SO_REUSEPORT` و`TCP_DEFER_ACCEPT`، ويضبط keep-alive للاتصالات مع `TCP_USER_TIMEOUT` على أساس أفضل محاولة. يعتمد فقط على الضبط التلقائي عبر sysctl الخاص بـ `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`، ولا يقيّد `SO_RCVBUF`، لتجنّب تعطيل الضبط التلقائي لنافذة الاستقبال.
