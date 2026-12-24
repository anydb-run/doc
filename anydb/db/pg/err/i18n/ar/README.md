# anydb_pg_err

معلومات تشخيصية لـPostgreSQL 19، وفهرس SQLSTATE، والبيانات الوصفية للأنواع المشتركة والدوال المدمجة في `db/pg/*`.

## بنية الوحدات

- `pg_err`: تُعدّ `PgDiag` الحمولة التشخيصية لاتصال PostgreSQL، وتعرف أيضاً بالاسم المستعار المشترك `anydb_base::SqlDiag`.
- `pg_err_gen`: ثوابت SQLSTATE وأسماء الشروط وقوالب الرسائل المولّدة؛ يوفّر `SQLSTATE_*` و`lookup_sqlstate` و`lookup_condition` و`lookup_errmsg_sqlstate`.
- `oid`: تُحافظ `OidMap` على معرّفات OID ومعرفات المصفوفات المستمدة من `pg_type`، بوصفها المصدر الوحيد لأرقام أنواع PostgreSQL في مساحة العمل بأكملها.
- `pg_type`: توفّر `PgTypeMeta` بشكل موحد لكل نوع القيم `oid` و`typname` و`typlen` و`typalign` و`typbyval` و`typarray` و`typelem`، مع توفير تعيين أسماء الأنواع الممتدة وتحليل أسماء الأنواع.
- `builtin`: سجلّ كامل لأسماء الدوال المدمجة، تشاركه أداة الربط ومُحلِّل العكس وقاموس `pg_proc`.

## الميزات

لا تُفعَّل أي ميزة افتراضياً. لا يُفعَّل `errmsg-lookup` إلا عندما تحتاج الأداة أو الاختبار إلى البحث العكسي عن قوالب رسائل PostgreSQL عبر SQLSTATE؛ ولا تتضمن صور الإنتاج هذا الجدول افتراضياً:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## البيانات الوصفية للأنواع

تشارك `db/pg/proto` و`db/pg/repl` و`db/pg/binder` و`db/pg/deparse` و`db/pg/plpgsql` و`db/pg/sysview` في `OidMap` و`PgTypeMeta`. وتُستمد قيم `typlen` في صفوف دليل `pg_type` وأوصاف الصفوف، فضلاً عن إعلانات الأنواع الممتدة للنسخ المنطقي، من هذا المصدر لتجنّب احتفاظ كل طبقة بجدول قيم خاص بها.

تشمل الأنواع الممتدة `i8` و`u8` و`u16` و`u32` و`u64` و`i128` و`u128` و`vector` و`year` و`set64` و`binary_float` و`binary_double` و`raw` و`blob` و`clob`. تقع معرّفات OID للقيم الأولية والمصفوفات أحادية البعد ضمن النطاق المحجوز اللاحق لـ`OidMap::EXT_BASE`.
