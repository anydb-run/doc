# anydb_pg_err

تشخيصات PostgreSQL 19، ودليل SQLSTATE، والبيانات الوصفية المشتركة للأنواع والدوال المدمجة في `db/pg/*`.

## بنية الوحدات

- `pg_err`: حمولة تشخيصات مسار PostgreSQL في `PgDiag`، مرادفة لـ `anydb_base::SqlDiag` المشتركة.
- `pg_err_gen`: ثوابت SQLSTATE مولّدة وأسماء الشروط وقوالب الرسائل، تُعرّض للواجهة الخارجية `SQLSTATE_*` و`lookup_sqlstate` و`lookup_condition` و`lookup_errmsg_sqlstate`.
- `oid`: تُديم `OidMap` معرفات OID الخاصة بـ `pg_type` ومعرفات المصفوفات OID، وهي المصدر الوحيد لأرقام أنواع PostgreSQL في مساحة العمل بأكملها.
- `pg_type`: تُوفّر `PgTypeMeta` بشكل موحد لكل نوع `oid` و`typname` و`typlen` و`typalign` و`typbyval` و`typarray` و`typelem`، كما تُوفّر تعيين أسماء الأنواع الممتدة وتحليل أسماء الأنواع.
- `builtin`: قائمة شاملة بأسماء الدوال المدمجة، تُستخدم للاستعلام المشترك من قِبَل أداة الربط وأداة التحليل العكسي وقاموس `pg_proc`.

## الميزات

الميزات الافتراضية فارغة. لا يُفعَّل `errmsg-lookup` إلّا عندما تحتاج أداة أو اختبار إلى البحث عكسيًا عن قوالب رسائل PostgreSQL عبر SQLSTATE، ولا تُضمِّن صور الإنتاج هذا الجدول افتراضيًا:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## البيانات الوصفية للأنواع

تتشارك `OidMap` و`PgTypeMeta` وحدات `db/pg/proto` و`db/pg/repl` و`db/pg/binder` و`db/pg/deparse` و`db/pg/plpgsql` و`db/pg/sysview`. وتُستمد منها صفوف دليل `pg_type` وقيمة `typlen` في أوصاف الصفوف وإعلانات الأنواع الممتدة للنسخ المنطقي، لتجنّب احتفاظ كل طبقة بجدول أرقام خاصّ بها.

تغطي الأنواع الممتدة `i8` و`u8` و`u16` و`u32` و`u64` و`i128` و`u128` و`vector` و`year` و`set64` و`binary_float` و`binary_double` و`raw` و`blob` و`clob`، وتقع معرفات OID لكلّ من القيم القياسية والمصفوفات أحادية البُعد ضمن النطاق المحجوز الواصل بعد `OidMap::EXT_BASE`.
