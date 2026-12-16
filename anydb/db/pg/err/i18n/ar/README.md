# anydb_pg_err

بيانات تشخيص PostgreSQL 19، ومجلد SQLSTATE، والبيانات الوصفية المشتركة للأنواع والدوال المدمجة ضمن `db/pg/*`.

## بنية الوحدات

- `pg_err`: تُعدّ `PgDiag` حمولة التشخيص لاتصالات PostgreSQL، وهي مرادفة لـ `anydb_base::SqlDiag` المشتركة.
- `pg_err_gen`: ثوابت SQLSTATE المولَّدة، وأسماء الحالات، وقوالب الرسائل؛ وتُعرّض `SQLSTATE_*` و`lookup_sqlstate` و`lookup_condition` و`lookup_errmsg_sqlstate`.
- `oid`: تحافظ `OidMap` على المعرّفات (OIDs) ومعرّفات المصفوفات من `pg_type`، وتعمل كمصدر وحيد لأرقام أنواع PostgreSQL عبر مساحة العمل بأكملها.
- `pg_type`: تُوفّر `PgTypeMeta` بشكل موحد لكل نوع حقول `oid` و`typname` و`typlen` و`typalign` و`typbyval` و`typarray` و`typelem`، كما تُقدّم خرائط أسماء الأنواع الموسَّعة وحلّ أسماء الأنواع.
- `builtin`: سجلّ شامل لأسماء الدوال المدمجة، مشترك بين المربِّط ومحرِّر الشيفرة وقاموس `pg_proc`.

## الميزات

لا تُفعَّل أي ميزات افتراضيًا. يُفعَّل `errmsg-lookup` فقط عندما تحتاج أداة أو اختبار إلى البحث العكسي عن قوالب رسائل PostgreSQL عبر SQLSTATE؛ ولا تحتوي صور الإنتاج على هذا الجدول افتراضيًا:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## البيانات الوصفية للأنواع

تتشارك `OidMap` و`PgTypeMeta` الوحدات `db/pg/proto` و`db/pg/repl` و`db/pg/binder` و`db/pg/deparse` و`db/pg/plpgsql` و`db/pg/sysview`. وتُستمدّ قيم `typlen` في صفوف دليل `pg_type` وأوصاف الصفوف، فضلًا عن إعلانات الأنواع الموسَّعة للتكرار المنطقي، من هذا المصدر تفاديًا لحمل كل طبقة جدولها العددي الخاص.

تشمل الأنواع الموسَّعة `i8` و`u8` و`u16` و`u32` و`u64` و`i128` و`u128` و`vector` و`year` و`set64` و`binary_float` و`binary_double` و`raw` و`blob` و`clob`. وتقع معرّفات OIDs لكلٍّ من القيم الأحادية والمصفوفات أحادية البعد ضمن النطاق المحجوز التالي لـ `OidMap::EXT_BASE`.
