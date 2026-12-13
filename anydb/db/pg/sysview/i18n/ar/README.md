# anydb_sysview

الدليل النظامي الافتراضي في PostgreSQL 19: يُركّب `pg_catalog` و`information_schema` في الوقت الفعلي، من دون كتابتهما على القرص أو نسخهما أو انتظار التزامن.

يحل مشكلة تضخم الجداول النظامية في سيناريوهات تعدد المستأجرين: فوجود مليون جدول لا يولّد مليون صف في الدليل المادي، وتبقى الكائنات التي يراها العميل متطابقة دائمًا مع الدليل الحالي.

## الفحص

`VirtualSysTableScan` يُخرج الصفوف كتيار حسب الكتل. تظل الذاكرة ثابتة أثناء التعداد؛ أما الشروط `oid = X` أو `attrelid = X` أو `(relnamespace, relname)` فتُحلَّل إلى استعلام نقطي واحد عن `SYS_META_OID`، من دون اجتياز مساحة الأسماء بأكملها.

```rust
use anydb_base::{DatabaseId, RoleId, TenantId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    TenantId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "tenant_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

`RoleScope` في `SessionAuth` يحدد نطاق الرؤية المادي: أدوار مستوى قاعدة البيانات لا ترى سوى قاعدة البيانات الحالية، ومديرو المستأجرين يرون المستأجر بأكمله، بينما يتجاوز مستخدمو النظام الفائقون حدود المستأجرين. ولا يعتمد عزل المستأجرين على `WHERE` في SQL.

يُولَّد القاموس الثابت أثناء الترجمة: `pg_type` و`pg_proc` و`pg_operator` و`pg_am` و`pg_cast` و`pg_language` و`pg_collation` و`pg_tablespace` وغيرها، ولا يخصص الاستعلام أي ذاكرة كومة.

## تغطية الدليل

- يتضمّن الدليل الأساسي تطوّر أعمدة PG 17/18/19: `pg_constraint.contype = 'n'` و`conenforced` و`conperiod` و`pg_database.datlocale` و`pg_class.relallfrozen` و`pg_class.relrowsecurity` التي تعكس مفتاح أمان صفوف الجدول، و`pg_attribute.attgenerated`، بالإضافة إلى `tableoid` و`xmin` الضمنيّين.
- تُخصَّص معرّفات OID للتسلسلات والقيود والقيم الافتراضية والسياسات والمُشغِّلات من جدول واحد على مستوى اللقطة، وفق ترتيب ثابت: يبدأ بالبذرة FNV-1a ثم يستخدم الاستكشاف الخطي، مع الاحتفاظ أولًا بالمعرّفات المخزَّنة مسبقًا، لضمان عدم تكرار أي OID بين كائنات متعددة.
- تُركَّب `pg_roles` و`pg_user` و`pg_authid` و`pg_db_role_setting` من دليل أدوار المستأجر: تُستمد حدود الاتصال ومدة الصلاحية وعلامات الأذونات من البيانات الوصفية للدور، بينما تُحوَّل حدود المهلة لقاعدة البيانات والدور إلى صفوف إعدادات؛ وإذا لم توفِّر المصدر البيانات الوصفية للدور، يُعاد استخدام دور الجلسة نفسه.
- يعكس `pg_database.datconnlimit` الحد الأقصى لاتصالات قاعدة البيانات، ويُحوَّل `0` (الموروث/غير المحدود) إلى `-1`.
- تغطي عروض المراقبة لوحة تحكم pgAdmin 4 وشجرة الكائنات: `pg_stat_activity` و`pg_stat_gssapi` و`pg_stat_ssl` و`pg_stat_database` و`pg_stat_all_tables` و`pg_statio_all_*` و`pg_statio_all_sequences` و`pg_stat_replication` و`pg_stat_subscription` و`pg_stat_subscription_stats` وغيرها. ويعكس `rolbypassrls` السمة الحقيقية `BYPASSRLS` للدور، مع العودة إلى القيمة `true` للمستخدمين الفائقين.
- مجموعة كاملة من `information_schema`: `tables` و`columns` و`views` و`schemata` و`table_constraints` و`key_column_usage` و`routines` و`parameters` و`triggers` و`sequences` وغيرها.
- يولّد `pg_trigger` صفوف مُشغِّلات داخلية من المفاتيح الخارجية، بينما تُبرز `pg_policy`/`pg_policies` أوامر السياسات ووضع الترخيص أو التقييد وقائمة الأدوار، ويُستنتج `pg_policies.schemaname` من المخطط الذي ينتمي إليه الجدول؛ كما تُركَّب `information_schema.triggers` و`information_schema.sequences` في الوقت الفعلي من أدلة الجداول والتسلسلات.

## عروض الفوترة

`pg_stat_tenant_usage` (9001) وصولًا إلى `pg_billing_current` (9005) هي عروض افتراضية للقراءة فقط، ولا تستهلك أي تخزين لكل مستأجر.

يستخدم `storage_byte_sec` النوع `u128` والتحويل المؤجل: لا تكتب قواعد البيانات الخاملة في صناديق فارغة، وعند القراءة تُضرب السعة المنطقية الحالية بعدد الثواني المنقضية. وتجمع `pg_stat_tenant_usage` كل قواعد البيانات المرئية ضمن المستأجر نفسه في صف واحد؛ كما تُحسب قيمتا `storage_gb_month` و`storage_gib_month` في `pg_billing_current` بناءً على ثواني البايت بعد التحويل.

## دوال النظام

يقيّم `SysFuncEval` الدوال `version()` و`current_database()` و`current_setting()` و`set_config()` و`format_type()` و`pg_get_expr()` و`pg_get_viewdef()` و`pg_get_triggerdef()` و`pg_get_ruledef()` و`pg_get_partkeydef()` و`pg_get_partbounddef()` و`pg_size_pretty()` ودوال الأذونات والوصف وغيرها. وتُستعلم عن واصفات المُشغِّلات والقواعد والأقسام حسب OID عبر الطرق الاختيارية في `MetaSource`، بينما تغطي عمليات البحث عن الفهارس والقيود النطاق المرئي للجلسة (لكن مديري المستأجرين ومستخدمي النظام الفائقين يستطيعون العبور بين قواعد البيانات)، ويُرجَع خطأ «لم يُعثر عليه» عند الغياب. كما تقبل `pg_get_viewdef` معرّف OID للعرض؛ وتبحث `pg_database_size` في قاعدة البيانات المرئية حاليًا، مع احتساب بايتات الفهارس. وتكون تعديلات `set_config` مرئية ضمن الجلسة نفسها.
