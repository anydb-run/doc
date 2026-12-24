# anydb_sysview

الدليل النظامي الافتراضي في PostgreSQL 19: يُركّب `pg_catalog` و`information_schema` في الوقت الفعلي، من دون كتابتهما على القرص أو نسخهما أو انتظار التزامن.

يحلّ هذا تضخّم جداول الأنظمة في سيناريوهات تعدّد المنظمات: فمليون جدول لا يُنتج مليون سطر في الدليل المادي، وتبقى الكائنات التي يراها العميل متّسقة دائمًا مع الدليل الحالي.

## الفحص

`VirtualSysTableScan` يُخرج الصفوف كتيار حسب الكتل. تظل الذاكرة ثابتة أثناء التعداد؛ أما الشروط `oid = X` أو `attrelid = X` أو `(relnamespace, relname)` فتُحلَّل إلى استعلام نقطي واحد عن `SYS_META_OID`، من دون اجتياز مساحة الأسماء بأكملها.

```rust
use anydb_base::{DatabaseId, RoleId, OrgId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    OrgId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "org_a",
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

يحدّد `RoleScope` في `SessionAuth` نطاق الرؤية المادي: أدوار مستوى القاعدة لا تقرأ إلّا القاعدة الحالية، ومديرو المنظمات يقرؤون المنظمة بأكملها، بينما المستخدمون الفائقون على مستوى العناقيد يتجاوزون حدود المنظمات. ولا يعتمد العزل بين المنظمات على عبارة `WHERE` في SQL.

يُولَّد القاموس الثابت أثناء الترجمة: `pg_type` و`pg_proc` و`pg_operator` و`pg_am` و`pg_cast` و`pg_language` و`pg_collation` و`pg_tablespace` وغيرها، ولا يخصص الاستعلام أي ذاكرة كومة.

## تغطية الدليل

- يتضمّن الدليل الأساسي تطوّر أعمدة PG 17/18/19: `pg_constraint.contype = 'n'` و`conenforced` و`conperiod` و`pg_database.datlocale` و`pg_class.relallfrozen` و`pg_class.relrowsecurity` التي تعكس مفتاح أمان صفوف الجدول، و`pg_attribute.attgenerated`، بالإضافة إلى `tableoid` و`xmin` الضمنيّين.
- تُخصَّص معرّفات OID للتسلسلات والقيود والقيم الافتراضية والسياسات والمُشغِّلات من جدول واحد على مستوى اللقطة، وفق ترتيب ثابت: يبدأ بالبذرة FNV-1a ثم يستخدم الاستكشاف الخطي، مع الاحتفاظ أولًا بالمعرّفات المخزَّنة مسبقًا، لضمان عدم تكرار أي OID بين كائنات متعددة.
- تُركَّب `pg_roles` و`pg_user` و`pg_authid` و`pg_db_role_setting` من دليل أدوار المنظمة: تُستمدّ حدّات عدد الاتصالات ومُدّة الصلاحية وأعلام الأذونات من البيانات الوصفية للدور، بينما تُقلى حدّات المهلة الزمنية للقاعدة والدور على شكل صفوف إعدادات على حدة؛ وعند غياب البيانات الوصفية للدور من المصدر، يُعاد الاعتماد على دور الجلسة ذاتها.
- يعكس `pg_database.datconnlimit` الحد الأقصى لاتصالات قاعدة البيانات، ويُحوَّل `0` (الموروث/غير المحدود) إلى `-1`.
- تغطي عروض المراقبة لوحة تحكم pgAdmin 4 وشجرة الكائنات: `pg_stat_activity` و`pg_stat_gssapi` و`pg_stat_ssl` و`pg_stat_database` و`pg_stat_all_tables` و`pg_statio_all_*` و`pg_statio_all_sequences` و`pg_stat_replication` و`pg_stat_subscription` و`pg_stat_subscription_stats` وغيرها. ويعكس `rolbypassrls` السمة الحقيقية `BYPASSRLS` للدور، مع العودة إلى القيمة `true` للمستخدمين الفائقين.
- مجموعة كاملة من `information_schema`: `tables` و`columns` و`views` و`schemata` و`table_constraints` و`key_column_usage` و`routines` و`parameters` و`triggers` و`sequences` وغيرها.
- يولّد `pg_trigger` صفوف مُشغِّلات داخلية من المفاتيح الخارجية، بينما تُبرز `pg_policy`/`pg_policies` أوامر السياسات ووضع الترخيص أو التقييد وقائمة الأدوار، ويُستنتج `pg_policies.schemaname` من المخطط الذي ينتمي إليه الجدول؛ كما تُركَّب `information_schema.triggers` و`information_schema.sequences` في الوقت الفعلي من أدلة الجداول والتسلسلات.

## عروض الفوترة

العروض الافتراضية للقراءة فقط من `pg_stat_org_usage` (9001) إلى `pg_billing_current` (9005) لا تستهلك أيّ تخزين لكلّ منظمة.

يستخدم `storage_byte_sec` النوع `u128` مع الإرجاء: لا تكتب قواعد البيانات الخاملة أيّ بيانات في الحاويات الفارغة، وعند القراءة يُضرب الحجم المنطقي الحالي في عدد الثواني المنقضية. وتُجمّع `pg_stat_org_usage` جميع قواعد البيانات المرئية في المنظمة ذاتها في صفّ واحد؛ بينما يُحسب `storage_gb_month` و`storage_gib_month` في `pg_billing_current` على أساس بايت-الثواني بعد الإرجاء.

## دوال النظام

تُقيّم `SysFuncEval` دوال مثل `version()` و`current_database()` و`current_setting()` و`set_config()` و`format_type()` و`pg_get_expr()` و`pg_get_viewdef()` و`pg_get_triggerdef()` و`pg_get_ruledef()` و`pg_get_partkeydef()` و`pg_get_partbounddef()` و`pg_size_pretty()`، فضلًا عن دوال الأذونات والوصف. وتُستعلم عن واصفات المُشغِّلات والقواعد والتقاسيم حسب المعرّف OID عبر الطرق الاختيارية في `MetaSource`، بينما يغطي البحث عن الفهارس والقيود نطاق الرؤية الخاص بالجلسة (فيستطيع مديرو المنظمات والمستخدمون الفائقون على مستوى العناقيد تجاوز حدود القاعدة الواحدة)، ويُرجع خطأ «لم يُعثر عليه» عند الغياب. كما تقبل `pg_get_viewdef` معرّف العرض OID؛ وتبحث `pg_database_size` في القاعدة المرئية حاليًا مع احتساب بايتات الفهارس. وتبقى التعديلات التي يجريها `set_config` مرئية داخل الجلسة ذاتها.
