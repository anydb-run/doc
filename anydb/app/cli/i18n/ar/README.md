# anydb_cli

`anydb` هو نقطة الدخول الموحدة لسطر الأوامر في anydb: فهو عميل تفاعلي لـ PostgreSQL v3 مكتوب بالكامل بلغة Rust، وأداة شاملة لعمليات تشغيل كلٍّ من المستأجرين وقواعد البيانات والأدوار والتPLICATION والفوترة. يُسمى الملف الثنائي `anydb` واسم crate هو `anydb_cli`، وقد صُمم عمدًا دون الاعتماد على `app/embed` ليُبنى بالتوازي مع المحرك المدمج.

تعيد طبقة البروتوكول استخدام تقسيم الإطارات ونقل TLS من [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)، وحزم بدء التشغيل وSCRAM-SHA-256 وترميز/فك ترميز `RowDescription` و`DataRow` من [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) مباشرة. يُوصول إلى keyspace وأوامر الفحص الدوري عبر PD HTTP API v2 دون الحاجة إلى تشغيل بيئة وقت تشغيل عميل TiKV.

## الميزات

- بيئة تشغيل `hio` أحادية النواة؛ فالالاتصالات وTLS وطلبات PD HTTP تُنجز جميعها على النواة الحالية دون أي حالة مشتركة بين الخيوط.
- تتولى `clap_args` تحليل سطر الأوامر، وتُدعم تلقائيًا `--version` / `--help`؛ ولكل أمر فرعي صفحة مساعدة مستقلة.
- تقرأ `serde_nt` إعدادات NestedText؛ وتكون الأولوية ثابتة: سطر الأوامر > متغيرات البيئة > `.nt` > القيم الافتراضية.
- تدعم المصادقة cleartext وMD5 وSCRAM-SHA-256 (RFC 5802 / 7677).
- يتحكم `--sslmode disable|allow|prefer|require|verify-ca|verify-full` و`--no-tls` في أمان النقل؛ وتتمتع `--no-tls` بأعلى أولوية.
- تُخرَج النتائج بشكل موحد كجدول محاذاة أو CSV أو JSON؛ وفي JSON تُحتفظ بالأنواع الأصلية للأعداد الصحيحة والأعداد العشرية والقيم المنطقية، بينما تُخرَج بقية القيم كسلاسل نصية.
- عند إرجاع الخادم الكود `42501`، تخرج العملية برمز غير صفري وتُطبع HINT قابلة للتنفيذ.

## البناء والتشغيل

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

يمكن أيضًا تشغيلها مباشرةً:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## الخيارات العامة

| الخيار | الوصف |
| --- | --- |
| `--host <HOST>` | عنوان PostgreSQL / anydbd، والافتراضي `127.0.0.1` |
| `--port <PORT>` | المنفذ، والافتراضي `5432` |
| `--user <USER>` | دور تسجيل الدخول، ويمكن كتابته بصيغة `role@tenant` |
| `--password <PASSWORD>` | كلمة المرور؛ عند عدم تقديمها تُقرأ من `PGPASSWORD` |
| `--database <DATABASE>` | قاعدة البيانات المستهدفة |
| `--tenant <TENANT>` | مستأجر الجلسة؛ ذو أولوية على المستأجر في `role@tenant` |
| `--keyspace-prefix <PREFIX>` | بادئة keyspace لـ API v2، والافتراضية `anydb` |
| `--pd <PD>` | عنوان PD HTTP، والافتراضي `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable` أو `allow` أو `prefer` أو `require` أو `verify-ca` أو `verify-full` |
| `--no-tls` | يفرض النقل بنص عادي ويتجاهل `sslmode` |
| `--format <FORMAT>` | `table` أو `json` أو `csv`، والافتراضي `table` |
| `--config <PATH>` | يقرأ ملف إعدادات `.nt` |

تُرسل قيمة `--keyspace-prefix` المحددة صراحةً إلى anydbd كمعامل بدء تشغيل باسم `keyspace`، وتُستخدم في آنٍ واحد من قبل الأمرين الفرعيين `keyspace` / `doctor` للوصول إلى PD API v2.

يتوافق توجيه تسجيل الدخول مع `pg/server`:

1. يُمرَّر `--tenant` عبر معامل بدء التشغيل `tenant` و`options=-c tenant=...`.
2. تُسلَّم القيمة المركَّبة `--user role@tenant` مباشرةً إلى الخادم لتحليلها.
3. يستخدم TLS SNI قيمة `--host`؛ وعند تغطية الشهادات وفق اتفاقية `<tenant>.domain`، يستخرج الخادم المستأجر من أقصى تسمية يسرى.

## ملفات الإعدادات

مثال على إعداد NestedText:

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

لا تُستخدَم `default_tenant_timeout` إلا عندما لا يُحدَّد أي معامل مهلة صراحةً في `tenant create` / `tenant set-timeout`، فتعمل كقيمة احتياطية لـ `statement_timeout`. لا تفرض واجهة سطر الأوامر أي حدّ أقصى صلبًا عالميًا؛ بل يُحدَّد القيد النهائي بأخذ أصغر قيمة غير صفرية من المستويات الأربعة: المستأجر وقاعدة البيانات والدور والجلسة.

## الأوامر الفرعية

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

يمكن تكرار `-c`. في الوضع التفاعلي تُنهي الجملة بـ `;`، وتُستخدم `\q` أو `quit` أو `exit` للخروج. تُحلَّل `RowDescription` و`DataRow` مباشرةً من قبل طبقة البروتوكول، بينما يجمع الوضع الجدولي الصفوف لحساب عرض الأعمدة؛ ويدعم CSV / JSON ذلك أيضًا.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

يقوم `load` بالتحميل فقط افتراضيًا؛ وعند الغياب يُضاف `--auto-create` لتنفيذ `POST /pd/api/v2/keyspaces`. ويُرجع `state` رمز خروج غير صفري إذا لم تكن الحالة `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

ينفذ `tenant use` الأمر `SET anydb.tenant` في الجلسة الحالية ولا يُحتفظ به بعد انتهاء العملية؛ لذا يُرجى تمرير `--tenant acme` صراحةً في الأوامر اللاحقة.

تدعم معاملات المهلة اللواحق `ms` و`s` و`m` و`h` و`d`، وتُنشئ `CREATE TENANT ... WITH (...)` أو `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

عندما يتجاوز `SET` الحد الأقصى للمستأجر الحالي أو يُعيَّن الحد الأقصى داخل المستأجر إلى `0`، يُرجع الخادم `42501`؛ وتعرضه واجهة سطر الأوامر كما هي مع تنبيه إلى خفض القيمة أو الاتصال بـ `TenantAdmin`. أما `RESET` فيجعل الطبقات الفرعية تعيد وراثة حدّ المستأجر الأقصى.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

تُخزَّن الأدوار في `SYS_META_ROLE` (الجدول الفيزيائي 14) وتُعزَل حسب المستأجر؛ فالأدوار ذات الاسم نفسه غير مرئية في مستأجرين آخرين. كما يخضع `--conn-limit` وحدود المهلة لسقف المستأجر نفسه.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

ينفذ `verify-sync` ترقيم صفحات keyset وفق `ORDER BY <pk>` (باستخدام `WHERE (pk...) > (last_pk...)`)، ويحسب بالتدفق لكل صف هاش XOF حتميًا بحجم 256 بت (`ihash`)، مع استهلاك ذاكرة O(1). يُقارَن في كل كتلة عدد الصفوف والهاش، وعند أول اختلاف تُطبع عدد الصفوف المُتحقق منها وتُرجَع نتيجة خروج غير صفرية. يسري `--sslmode` / `--no-tls` على الطرفين معًا.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

استعلامات للقراءة فقط على `pg_stat_tenant_usage` و`pg_stat_database_usage` و`pg_billing_current` و`pg_billing_usage_hourly` و`pg_billing_usage_daily`. عند تعيين الصيغة العامة على `table`، يتحول `export` تلقائيًا إلى CSV، ويمكن تصدير JSON باستخدام `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

يتحقق بالتتابع من إصدار PD، وحالة keyspace لواجهة API v2، وعدد المناطق، وقائمة المخازن (بما فيها `slow_score` إذا وفّره PD)، وقابلية الاتصال النصية الصريحة بمنفذ PostgreSQL واستجابة `SSLRequest`. تُرجَع نتيجة خروج غير صفرية عند فشل كشف PD أو TiKV (عدد المناطق أو حالة المخزن) أو PostgreSQL، أو عند غياب keyspace أو تعطيله، أو خروج مخزن عن التشغيل، أو كونه tombstone، أو تجاوز `slow_score` القيمة 1، مع إخراج نتائج التشخيص كاملةً رغم ذلك.

## ملاحظات TLS

- `disable`: يرسل `StartupMessage` نصًا صريحًا فقط.
- `allow`: يُرسَل أولًا `StartupMessage` نصًا صريحًا؛ وعند رفض الخادم (مثل `28000`) يُعاد الاتصال ويُترقّى إلى TLS عبر `SSLRequest`. يتوافق مع libpq.
- `prefer`: يُرسَل أولًا `SSLRequest`؛ يُترقّى إلى TLS إذا قبله الخادم، ويُعاد إلى النص الصريح في حال الرفض أو فشل المصافحة.
- `require`: يجب ترقية TLS، لكن دون التحقق من الشهادات (بمعنى متوافق مع libpq).
- `verify-ca`: يتحقق من سلسلة الشهادات دون التحقق من اسم المضيف؛ أما `verify-full` فيتحقق من سلسلة الشهادات واسم المضيف معًا. تُقرأ الشهادة الجذرية أولًا من `SSL_CERT_FILE`، وإلا فَيُسْتكشف تباعًا حزم الشهادات الشائعة في الأنظمة (مسارات Debian وRHEL وAlpine وغيرها)، وأخيرًا يُعاد إلى دليل `SSL_CERT_DIR`.

## حدود معروفة

- تُخرج `repl slot-status` قيمة LSN الخام من `pg_replication_slots`؛ أما تأخير `pgoutput` من طرف إلى طرف و`ResolvedTs` في TiKV فيتطلبان اتصالًا مباشرًا بوقت تشغيل TiKV/CDC، ولا تُنشئ هذه الأداة السطرية ذلك الاتصال.
- يُقدّم `doctor` معلومات عن PD وkeyspace وإجمالي عدد المناطق وصحة المخازن (بما فيها `slow_score` التي يعرضها PD) وقابلية الوصول إلى منفذ PG؛ أما توزيع المناطق لكل جدول ونقاط الازدحام فيتطلبان واجهات إحصائية إضافية من PD.

## الاختبار

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

تغطية الاختبارات:

- تحليل `clap_args`، وأولوية تكوين `serde_nt`، و`--sslmode` / `--no-tls`، وتنسيق الهدف `role@tenant`.
- توليد SQL، وتحليل المدد الزمنية، وتنسيق JSON/CSV، ومنطق تجزئة الهاش.
- مُجيب محاكى خفيف لبروتوكول PG Wire مبني على مُستمع `pg/net`: مصادقة cleartext وSCRAM-SHA-256، وأوامر `shell -c` و`billing current` و`tenant create` مع التحقق من DDL كما هي، بالإضافة إلى تمرير `42501` دون تعديل.
- عند استخدام `sslmode=allow`، يُعاد الاتصال وتُترقّى TLS بعد رفض النص الصريح بالرمز `28000`؛ كما يمكن إعادة استخدام الاتصال بعد خطأ في `hash_page`.
- تُحاكى نقاط نهاية PD وPG للتحقق من أن `doctor` تُرجع نتيجة خروج غير صفرية عند وجود مخزن غير متصل أو مثقل، أو غياب عدد المناطق، أو رفض TLS الإلزامي.
