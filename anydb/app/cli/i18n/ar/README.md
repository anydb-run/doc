# anydb_cli

`anydb` هي نقطة الدخول الموحدة لسطر الأوامر لـ anydb: فهي عميل تفاعلي مكتوب بلغة Rust خالصة لـ PostgreSQL v3، وأداة تشغيل شاملة للمنظمات وقواعد البيانات والأدوار والتكرار والفوترة. يُسمّى الملف التنفيذي `anydb`، ويُسمّى المكوّن `anydb_cli`، ويتجنّب عمدًا الاعتماد على `app/embed` ليتم بناؤه بالتوازي مع المحرك المدمج.

تعيد طبقة البروتوكول استخدام التغليف ونقل TLS مباشرةً من [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)، وحزم بدء التشغيل وSCRAM-SHA-256 وتشفير/فكّ تشفير `RowDescription` و`DataRow` من [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). تُستخدَم أوامر مساحة المفاتيح وفحوصات الحالة عبر واجهة PD HTTP API v2 ولا تتطلب بدء تشغيل بيئة عميل TiKV.

## الميزات

- في بيئة تشغيل `hio` أحادية النواة، تُعالَج الاتصالات وTLS وطلبات PD HTTP جميعها على النواة الحالية، دون أي حالة مشتركة بين الخيوط.
- تعتمِد `clap_args` على تحليل سطر الأوامر وتدعم تلقائيًا `--version` / `--help`؛ ولكل أمر فرعي صفحة مساعدة مخصصة.
- تقرأ `serde_nt` إعدادات NestedText؛ والأولوية ثابتة كالتالي: سطر الأوامر > متغيرات البيئة > `.nt` > القيم الافتراضية.
- تدعم المصادقة النص الصريح وMD5 وSCRAM-SHA-256 (RFC 5802 / 7677).
- يتحكم `--sslmode disable|allow|prefer|require|verify-ca|verify-full` و`--no-tls` في أمان النقل؛ وتتمتع `--no-tls` بأعلى أولوية.
- تُعرض النتائج بشكل موحد على شكل جداول مُحاذية أو CSV أو JSON؛ وفي JSON، تحتفظ الأعداد الصحيحة والأعداد العشرية والقيم المنطقية بأنواعها الأصلية، بينما تُصدر جميع القيم الأخرى كنصوص.
- عندما يُرجِع الخادم `42501`، تُنهِي العملية برمز غير صفري وتُطبع تلميحًا قابلًا للتنفيذ.

## البناء والتشغيل

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

يمكنك أيضًا تشغيله مباشرةً:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## الخيارات العامة

| الخيار | الوصف |
| --- | --- |
| `--host <HOST>` | عنوان PostgreSQL / anydbd، الافتراضي `127.0.0.1` |
| `--port <PORT>` | المنفذ، الافتراضي `5432` |
| `--user <USER>` | دور تسجيل الدخول، ويمكن كتابته على شكل `role@org` |
| `--password <PASSWORD>` | كلمة المرور؛ إن لم تُقدَّم، تُقرأ من `PGPASSWORD` |
| `--database <DATABASE>` | قاعدة البيانات المستهدفة |
| `--org <ORG>` | منظمة الجلسة؛ لها الأولوية على المنظمة في `role@org` |
| `--keyspace-prefix <PREFIX>` | بادئة مساحة المفاتيح لـ API v2، الافتراضي `anydb` |
| `--pd <PD>` | عنوان PD HTTP، الافتراضي `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | فرض استخدام النص العادي مع تجاهل `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`؛ القيمة الافتراضية `table` |
| `--config <PATH>` | يقرأ ملف تكوين بصيغة `.nt` |

يُرسَل `--keyspace-prefix` المُحدَّد صراحةً إلى anydbd كمعامل بدء تشغيل باسم `keyspace`، ويستخدم في الوقت نفسه بواسطة الأوامر الفرعية `keyspace` / `doctor` للوصول إلى واجهة برمجة تطبيقات PD الإصدار 2.

تتوافق توجيهات تسجيل الدخول مع `pg/server`:

1. تُمرَّر `--org` عبر معامل بدء التشغيل `org` و`options=-c org=...`.
2. تُنقل `--user role@org` اسم الدور المركَّب مباشرةً إلى الخادم للتحليل.
3. يستخدم TLS SNI المعلمة `--host`؛ وعندما تتجاوز الشهادة اتفاقية `<org>.domain`، يستخرج الخادم اسم المنظمة من أول تسمية.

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

تُستخدم `default_org_timeout` كخيار احتياطي لـ `statement_timeout` فقط عندما لا تُحدَّد أي معاملات مهلة صراحةً في `org create` / `org set-timeout`. لا تفرض واجهة سطر الأوامر حدًّا أقصى شاملًا؛ بل يُحدَّد الحدُّ الفعلي بأصغر قيمة غير صفرية عبر طبقات المنظمة وقاعدة البيانات والدور والجلسة.

## الأوامر الفرعية

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

يمكن تكرار `-c`. في الوضع التفاعلي، تنتهي الجمل بعلامة `;`، وتُنهي الجلسات الأوامر `\q` أو `quit` أو `exit`. تُحلَّل `RowDescription` و`DataRow` مباشرةً بواسطة طبقة البروتوكول؛ ويجمع وضع الجدول الصفوف لحساب عرض الأعمدة؛ كما يُدعم CSV وJSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

يُنفّذ `load` تحميلًا فقط افتراضيًا؛ وإذا كانت مساحة المفاتيح غير موجودة، أضف `--auto-create` لإصدار طلب `POST /pd/api/v2/keyspaces`. يُرجع `state` رمزَ خروج غير صفري عندما لا تكون الحالة `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

ينفّذ `org use` الأمر `SET anydb.org` في الجلسة الحالية ولا يُحافَظ عليه بعد انتهاء العملية؛ ويجب على الأوامر اللاحقة تمرير `--org acme` صراحةً.

تدعم معلمات المهلة الزمنية اللاحقات `ms` و`s` و`m` و`h` و`d`، وتُنشئ `CREATE ORG ... WITH (...)` أو `ALTER ORG ... SET (...)`.

### `قاعدة البيانات`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

عندما يتجاوز `SET` الحد الأقصى الحالي للمنظمة أو يُعيّن حدًا داخليًا للمنظمة إلى `0`، يُرجع الخادم `42501`؛ وتُظهر واجهة سطر الأوامر هذا الرقم كما هو، وتقترح خفض القيمة أو التواصل مع `OrgAdmin`. أما `RESET` فيجعل الطبقة الفرعية تعيد استيعاب حد المنظمة.

### `الدور`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

تُخزَّن الأدوار في `SYS_META_ROLE` (الجدول الفيزيائي 14) وتكون معزولة حسب المنظمة؛ فالدور الذي يحمل نفس الاسم يكون غير مرئي في المنظمات الأخرى. كما أن `--conn-limit` وحدود المهلة الزمنية تُقيَّد أيضًا بسقف المنظمة.

### `النسخ المتماثل`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

يُنفِّذ `verify-sync` تقسيمًا حسب مجموعة المفاتيح عبر `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`)، ويحسب تدفقًا من هاشات XOF حتمية بحجم 256 بت (`ihash`) بشكل متدفق لكل صف مع استخدام ذاكرة ثابتة (O(1)). تقارن كل كتلة عدد الصفوف والهاش؛ وعند أول اختلاف، تُخرج عدد الصفوف التي تم التحقق منها وتُرجع رمز خروج غير صفري. تُطبَّق الخيارات `--sslmode` / `--no-tls` على كلا الطرفين في الوقت نفسه.

### `الاستخدام` / `الفواتير`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

استعلامات للقراءة فقط ضد `pg_stat_org_usage` و`pg_stat_database_usage` و`pg_billing_current` و`pg_billing_usage_hourly` و`pg_billing_usage_daily`. يُحوَّل `export` تلقائيًا إلى CSV عندما يكون التنسيق العام `table`؛ استخدم `--format json` لتصدير البيانات بتنسيق JSON.

### `الطبيب`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

يتحقق تباعًا من إصدار PD، وحالة مساحة المفاتيح لواجهة برمجة التطبيقات v2، وعدد المناطق، وقائمة المخازن (بما في ذلك `slow_score` إذا وفّره PD)، واتصال النص العادي مع استجابة `SSLRequest` على منفذ PostgreSQL. يُرجَع رمز خروج غير صفري عند فشل اختبارات PD أو TiKV (عدد المناطق أو حالة المخزن) أو PostgreSQL، أو عند غياب مساحة مفاتيح أو تعطيلها، أو كون مخزن غير متصل أو محذوف، أو تجاوز `slow_score` للقيمة 1؛ مع استمرار إنتاج المخرجات التشخيصية الكاملة.

## ملاحظات TLS

- `disable`: يرسل رسالة `StartupMessage` بنص عادي فقط.
- `allow`: يرسل `StartupMessage` بنص عادي أولًا؛ إذا رفضها الخادم (مثلًا `28000`)، يعيد الاتصال ويرتقي إلى TLS عبر `SSLRequest`. متّسق مع libpq.
- `prefer`: يرسل `SSLRequest` أولًا؛ يرتقي إلى TLS إذا قبله الخادم، ويعود إلى النص العادي عند الرفض أو فشل المصافحة.
- `require`: الترقية إلى TLS إلزامية، لكن لا يتم التحقق من الشهادة (متّسق مع دلالات libpq).
- `verify-ca`: يتحقق من سلسلة الشهادات دون التحقق من اسم المضيف؛ `verify-full`: يتحقق من السلسلة واسم المضيف معًا. تُقرأ الشهادة الجذرية أولًا من `SSL_CERT_FILE`؛ وإلا، تُفحص حزم النظام الشائعة (Debian وRHEL وAlpine ومسارات أخرى) تباعًا، مع ملاذ أخير إلى دليل `SSL_CERT_DIR`.

## قيود معروفة

- يُخرج `repl slot-status` قيمة LSN الخام من `pg_replication_slots`؛ يتطلب التأخير الشامل لـ`pgoutput` و`ResolvedTs` في TiKV اتصالًا مباشرًا ببيئة تشغيل TiKV/CDC، وهو ما لا ينشئه هذا الواجهة السطحية.
- يُبلغ `doctor` عن حالة PD، ومساحة المفاتيح، وإجمالي عدد المناطق، وصحة المخازن (بما في ذلك `slow_score` المكشوف من PD)، وإمكانية الوصول إلى منفذ PG؛ يتطلب توزيع المناطق لكل جدول واكتشاف النقاط الساخنة واجهات إحصائية إضافية من PD.

## اختبارات

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

تغطية الاختبارات:

- تحليل `clap_args`، وأولوية تكوين `serde_nt`، و`--sslmode` / `--no-tls`، وتنسيق الهدف `role@org`.
- توليد SQL، وتحليل المدد الزمنية، وتنسيق JSON/CSV، ومنطق تقسيم التجزئة.
- مستجيب وهمي خفيف لبروتوكول PG Wire مبني على مستمع `pg/net`: مصادقة النص العادي وSCRAM-SHA-256، و`shell -c`، و`billing current`، والتحقق من تمرير DDL لـ`org create`، وتمرير `42501`.
- يعيد `sslmode=allow` الاتصال ويرتقي إلى TLS بعد رفض النص العادي برمز `28000`؛ يظل الاتصال قابلًا لإعادة الاستخدام بعد خطأ `hash_page`.
- يحاكي نقاط نهاية PD وPG للتحقق من أن الأمر `doctor` يُرجع رمز خروج غير صفري عندما يكون المستودع غير متصل بالإنترنت أو مثقلاً بالحمل، أو عند فقدان عدد المناطق، أو رفض بروتوكول TLS المطلوب.
