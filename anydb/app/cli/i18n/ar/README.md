# anydb_cli

`anydb` هو مدخل سطر الأوامر الموحّد لـ anydb: فهو عميل تفاعلي نقي بلغة Rust مخصّص لـ PostgreSQL v3، وأداة شاملة لتشغيل وإدارة المنظمات والقواعد البيانات والأدوار والنسخ الاحتياطي والفوترة. سُمّي الملف الثنائي `anydb` والحزمة `anydb_cli`، مع تجنّب متعمّد للتبعيات على `app/embed` بما يتيح البناء بالتوازي مع محرك التضمين.

تعتمد طبقة البروتوكول مباشرةً على تنسيق الإطارات ونقل TLS من [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)، وكذلك ترميز وفكّ ترميز حزم الإقلاع و SCRAM-SHA-256 و `RowDescription` و `DataRow` من [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). تُستخدَم أوامر فضاء المفاتيح وفحوصات الصحة عبر PD HTTP API v2 دون الحاجة لتشغيل وقت عمل عميل TiKV.

## ميزات

- تُعالَج الاتصالات و TLS وطلبات PD HTTP جميعها على النواة الحالية في بيئة وقت العمل أحادية النواة `hio`، دون مشاركة حالة بين الخيوط.
- يتولّى `clap_args` تحليل سطر الأوامر ويدعم توفير `--version` / `--help` تلقائيًا؛ ولأمر فرعي لكلّ صفحة مساعدة مستقلة.
- يُستخدَم `serde_nt` لقراءة إعدادات NestedText؛ والأولوية ثابتة: سطر الأوامر > متغيرات البيئة > ملف `.nt` > القيم الافتراضية.
- تدعم المصادقة الصيغة الصريحة (plain) و MD5 و SCRAM-SHA-256 (RFC 5802 / 7677).
- تتحكّم `--sslmode disable|allow|prefer|require|verify-ca|verify-full` و `--no-tls` في أمان النقل؛ حيث تكون أولوية `--no-tls` الأعلى.
- تُستخدَم النتيجة موحّدًا بصيغ جدول محاذٍ أو CSV أو JSON؛ في JSON، تحتفظ الأعداد الصحيحة والعدد العشري والقيم المنطقية بأنواعها الأصلية، بينما تُصدَّر جميع القيم الأخرى كنصوص.
- عندما يعيد الخادم `42501`، تنتهي العملية برمز خروج غير صفري مع طباعة تلميح HINT قابل للتنفيذ.

## البناء والتشغيل

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

يمكنك أيضًا تشغيل الأمر مباشرةً:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## الخيارات العامة

| الخيار | الوصف |
| --- | --- |
| `--host <HOST>` | عنوان PostgreSQL / anydbd، الافتراضي `127.0.0.1` |
| `--port <PORT>` | المنفذ، الافتراضي `5432` |
| `--user <USER>` | دور الدخول، يمكن كتابته بالصيغة `role@org` |
| `--password <PASSWORD>` | كلمة المرور؛ إن لم تُقدَّم، تُقرأ من `PGPASSWORD` |
| `--database <DATABASE>` | قاعدة البيانات المستهدفة |
| `--org <ORG>` | منظمة الجلسة؛ أولويتها أعلى من المنظمة في `role@org` |
| `--keyspace-prefix <PREFIX>` | بادئة فضاء المفاتيح لـ API v2، الافتراضي `anydb` |
| `--pd <PD>` | عنوان PD HTTP، الافتراضي `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | فرض النقل الصريح وتجاهل `sslmode` |
| `--format <FORMAT>` | `table`، `json`، `csv`؛ الافتراضي `table` |
| `--config <PATH>` | يقرأ ملف تكوين بصيغة `.nt` |

يُمرَّر `--keyspace-prefix` المُقدَّم صراحةً كحَجة انطلاق `keyspace` إلى anydbd، كما يُستخدَم من قِبل الأوامر الفرعية `keyspace` / `doctor` للوصول إلى PD API v2.

تتطابق مسارات الدخول مع `pg/server`:

1. يُمرَّر `--org` عبر حَجة الانطلاق `org` و `options=-c org=...`.
2. يُمرَّر `--user role@org` الاسم المركّب للدور مباشرةً إلى الخادم للتحليل.
3. يستخدم TLS SNI حَجة `--host`؛ وعندما تغطي الشهادة توافق `<org>.domain`، يستخرج الخادم المنظمة من العلامة الواقعة في أقصى اليسار.

## ملفات التكوين

مثال على تكوين NestedText:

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

تُستخدَم `default_org_timeout` كقيمة بديلة لـ `statement_timeout` فقط عند عدم تحديد معامل المهلة صراحةً في `org create` / `org set-timeout`. لا يفرض CLI حدًّا صلبًا شاملًا؛ الحدّ الفعلي المعمول به هو أصغر قيمة غير صفرية بين مستويات المنظمة وقاعدة البيانات والدور والجلسة.

## الأوامر الفرعية

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

يمكن استخدام `-c` بشكل متكرر. في الوضع التفاعلي، تنتهي العبارات بـ `;`، ويمكن إنهاء الجلسة عبر `\q` أو `quit` أو `exit`. تُحلَّل `RowDescription` و `DataRow` مباشرةً في طبقة البروتوكول؛ يجمع وضع الجدول الصفوف لحساب عرض الأعمدة؛ كما تُدعم صيغتا CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

يُنفّذ `load` عملية التحميل فقط بشكل افتراضي؛ إن لم يوجد keyspace، يمكن إضافة `--auto-create` لإصدار طلب `POST /pd/api/v2/keyspaces`. عندما لا تكون الحالة `ENABLED`، يعيد `state` رمز خروج غير صفري.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

يُنفّذ `org use` أمر `SET anydb.org` في الجلسة الحالية، لكن هذا الإعداد لا يُحفَظ بعد انتهاء العملية؛ يجب تمرير `--org acme` صراحةً في الأوامر اللاحقة.

يدعم معامل المهلة بادئات `ms` و `s` و `m` و `h` و `d`، وينتج `CREATE ORG ... WITH (...)` أو `ALTER ORG ... SET (...)`.

### `قاعدة البيانات`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

عند تجاوز `SET` حدّ المنظمة الحالي، أو عند ضبط حدّ المنظمة الداخلي على `0`، يعيد الخادم `42501`؛ يعرض CLI هذا الخطأ كما هو ويوصي بتقليل القيمة أو التواصل مع `OrgAdmin`. يعيد `RESET` للمستوى الفرعي توريث حدّ المنظمة.

### `الدور`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

تُخزَّن الأدوار في `SYS_META_ROLE` (الجدول الفيزيائي 14) معزولة حسب المنظمة؛ الدور الحامل لاسم مماثل لا يكون مرئيًا في منظمات أخرى. يخضع `--conn-limit` وحدّ المهلة لقيد حدّ المنظمة أيضًا.

### `النسخ المتماثل`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

يُنفّذ `verify-sync` ترقيم الصفحات بمجموعات المفاتيح عبر `ORDER BY <pk>` (أي `WHERE (pk...) > (last_pk...)`)، محسبًا هاش XOF حتمي 256-بت (`ihash`) بثبيث متدفق لكل صف بذاكرة O(1). يقارن كل كتلة عدد الصفوف مع قيمة الهاش؛ عند رصد أول اختلاف، يطبع عدد الصفوف المُتحقَّق منها ويعيد رمز خروج غير صفري. تُطبَّق `--sslmode` / `--no-tls` على الطرفين معًا.

### `الاستخدام` / `الفواتير`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

استعلامات للقراءة فقط على `pg_stat_org_usage` و`pg_stat_database_usage` و`pg_billing_current` و`pg_billing_usage_hourly` و`pg_billing_usage_daily`. عندما يكون التنسيق العام `table`، يعود `export` تلقائيًا إلى CSV؛ ويمكن التصدير بصيغة JSON عبر `--format json`.

### `الطبيب`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

يتم التحقق بالتتابع من إصدار PD، وحالة مساحة مفاتيح API v2، وعدد المناطق (Regions)، وقائمة المخازن (Stores) (وإذا وفّر PD قيمة `slow_score`، يتم التحقق منها أيضًا)، بالإضافة إلى الاتصال النصي البسيط بمنفذ PostgreSQL واستجابة `SSLRequest`. إذا فشلت عملية الكشف عن PD أو TiKV (عدد المناطق أو حالة المخزن) أو PostgreSQL، أو كانت مساحة المفاتيح مفقودة/معطّلة، أو كان المخزن غير متصل/مُعلَّمًا بالدفن، أو تجاوزت `slow_score` القيمة 1، تُرجع الأداة رمز خروج غير صفري؛ مع ذلك، يظل يتم إنشاء مخرجات تشخيصية كاملة.

## ملاحظات متعلقة بـ TLS

- `disable`: يُرسَل فقط `StartupMessage` بنص بسيط.
- `allow`: يُرسَل أولًا `StartupMessage` بنص بسيط؛ وإذا رفض الخادم ذلك (مثلًا بإرجاع `28000`)، يُعاد الاتصال ويتم الترقية إلى TLS عبر `SSLRequest`. يتوافق هذا مع سلوك libpq.
- `prefer`: يُرسَل أولًا `SSLRequest`؛ وإذا قبله الخادم يتم الترقية إلى TLS، أما إذا رُفض أو فشلت المصافحة فيتم الرجوع إلى اتصال نصي بسيط.
- `require`: يجب الترقية إلى TLS، لكن لا يتم التحقق من الشهادات (يتوافق مع دلالات libpq).
- `verify-ca`: يتحقق من سلسلة الشهادات، لكن لا يتحقق من اسم المضيف؛ `verify-full`: يتحقق من سلسلة الشهادات واسم المضيف معًا. يُقرَأ أولًا شهادة الجذر من `SSL_CERT_FILE`؛ وإذا لم تُعثر عليها، تُجرَّب تباعًا حزم شهادات النظام الشائعة (Debian وRHEL وAlpine ومسارات أخرى)، ثم يُرجَع أخيرًا إلى الدليل `SSL_CERT_DIR`.

## القيود المعروفة

- تُرجِع `repl slot-status` قيمة LSN الخام من `pg_replication_slots`؛ أما التأخير من طرف إلى طرف بين `pgoutput` و`ResolvedTs` في TiKV فيتطلب اتصالًا مباشرًا ببيئة تشغيل TiKV/CDC، وهو اتصال لا تنشئه هذه الواجهة CLI.
- تُبلِّغ `doctor` عن حالة PD ومساحة المفاتيح وإجمالي عدد المناطق وصحة المخازن (بما في ذلك `slow_score` التي يوفّرها PD)، بالإضافة إلى إمكانية الوصول إلى منفذ PG؛ أما توزيع المناطق على مستوى الجداول واكتشاف النقاط الساخنة فيتطلبان واجهات إحصائية إضافية من PD.

## اختبارات

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

نطاق التغطية الاختبارية:

- تحليل `clap_args`، وأولوية تكوين `serde_nt`، و`--sslmode` / `--no-tls`، بالإضافة إلى تنسيق الهدف `role@org`.
- توليد SQL، وتحليل المدة، وتنسيق JSON/CSV، ومنطق تجزئة الهش.
- مُستجيب خفيف لمحاكاة بروتوكول PG Wire مبني على مُستمع `pg/net`: يدعم المصادقة بالنص البسيط وSCRAM-SHA-256، و`shell -c`، و`billing current`، والتحقق من تمرير DDL الخاص بـ `org create`، بالإضافة إلى تمرير `42501`.
- عند رفض الاتصال النصي البسيط بسبب خطأ `28000`، يعيد الاتصال `sslmode=allow` ويترقّى إلى TLS؛ وحتى عند حدوث خطأ `hash_page`، يظل من الممكن إعادة استخدام الاتصال.
- يتم محاكاة نقاط نهاية PD وPG للتحقق مما إذا كانت `doctor` تُرجع رمز خروج غير صفري عندما يكون المخزن غير متصل أو مثقلًا، أو عندما يكون عدد المناطق مفقودًا، أو عندما يُرفض TLS المطلوب.
