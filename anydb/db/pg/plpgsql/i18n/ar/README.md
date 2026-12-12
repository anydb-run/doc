# anydb_plpgsql

مُترجِم PL/pgSQL ومُفسِّره ومحرِّك المعاملات الفرعية الاستثنائية في PostgreSQL 19.

يترجم كتل `CREATE FUNCTION` و`CREATE PROCEDURE` و`DO` مجهولة الهوية إلى تمثيل وسيط (IR) مفهرَس، ثم ينفّذه على مكدّس `hio` التابع له؛ تُرقَّم خانات المتغيرات أثناء الترجمة، ويُقرأ محتواها مباشرةً عند التشغيل باستخدام فهرس `Vec<OwnedDatum>` من دون البحث عن الأسماء.

## الاستخدام

```rust
use std::rc::Rc;

use anydb_base::OwnedDatum;
use anydb_plpgsql::{
  CallCfg, FnCache, PlSqlHost, Result, RetKind, SqlOutcome, compile_create, invoke, key_for_oid,
};

fn main() -> Result<()> {
  let src = r#"
    CREATE FUNCTION add(a int, b int) RETURNS int LANGUAGE plpgsql AS $$
    BEGIN
      RETURN a + b;
    END;
    $$;
  "#;
  let func = compile_create(src)?;
  assert_eq!(func.ret, RetKind::Scalar);

  // ذاكرة تخزين مؤقت لكل نواة؛ عند الإصابة يُعاد استخدام الـIR المُترجَم مباشرةً.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// يربط المنفِّذ الحقيقي عمليَّتي prepare/execute بمعاملات TiKV ودليله.
struct MyHost;

impl PlSqlHost for MyHost {
  type Plan = u32;

  fn prepare(&mut self, _sql: &str) -> Result<u32> { Ok(0) }
  fn execute(&mut self, _plan: u32, _param_li: &[OwnedDatum]) -> Result<SqlOutcome> {
    Ok(SqlOutcome::tagged("OK"))
  }
  fn eval_expr(&mut self, _sql: &str, _param_li: &[OwnedDatum]) -> Result<OwnedDatum> {
    Ok(OwnedDatum::Null)
  }
  fn push_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn release_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn rollback_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn savepoint_depth(&self) -> u32 { 0 }
  fn commit(&mut self) -> Result<()> { Ok(()) }
  fn rollback_txn(&mut self) -> Result<()> { Ok(()) }
}
```

## القدرات

- المعلمات والقيم المُرجَعة: `IN` و`OUT` و`INOUT` و`VARIADIC` و`DEFAULT`، والقيم القياسية، و`RETURNS TABLE`، و`RETURNS SETOF`، و`RETURN NEXT`، و`RETURN QUERY`.
- تحكّم التدفق: `DECLARE ... BEGIN ... END`، و`IF/ELSIF/ELSE`، و`CASE`، و`LOOP`، و`WHILE`، و`FOR i IN ...`، و`FOR rec IN SELECT ...`، و`EXIT`/`CONTINUE`، و`RAISE`، و`EXECUTE ... USING` الديناميكية.
- الاستثناءات: عند الدخول إلى كتلة تحتوي على `EXCEPTION`، تُضاف نقطة حفظ ضمنيّة؛ وبعد الالتقاط لا يُسترجع سوى ما كتبته هذه الكتلة وما فرضته من أقفال تشاؤميّة جديدة، بينما تُحتفظ المتغيّرات المحليّة وتبقى المعاملة صالحةً للاستخدام (من دون الدخول في حالة `25P02`)، كما تُملأ بيانات `GET STACKED DIAGNOSTICS`.
- تحكّم المعاملات: يُسمح بـ`COMMIT`/`ROLLBACK` فقط لـ`CALL procedure()` غير الذرّيّة في المستوى الأعلى؛ أما المعاملات الصريحة والدوال العاديّة والمُشغِّلات وكتل `EXCEPTION` فتُرجع `2D000`. ويُجسَّد مؤشِّر `FOR rec IN SELECT` الذي يمتدّ عبر `COMMIT` عند بدء الحلقة.
- التحليل المضمَّن لـ`LANGUAGE sql`: يتحقق `InlineEligibility` من قابلية التغيّر، وإعادة التقييم، وتوافق `STRICT`، و`SECURITY DEFINER`، وإعدادات `SET` على مستوى الدالة، وحلقات الاستدعاء العودي.

## الدلالات

- يجب أن تحمل `DECLARE ... CONSTANT` قيمةً أوليّةً؛ ويُرفض أي تعيين لقيمة ثابتة أثناء الترجمة؛ وعند كتابة `NULL` إلى متغيّر `NOT NULL` يُصدر الخطأ `22004`.
- تقبل `GET CURRENT DIAGNOSTICS` فقط `ROW_COUNT`؛ بينما تقبل `GET STACKED DIAGNOSTICS` حقول الاستثناء، وتُصدر الخطأ `0Z002` عند عدم وجود معالِج نشط.
- تُنفَّذ `AND` / `OR` وفقًا لمنطق SQL ثلاثي القيم مع التقييم القصير؛ لذلك لا تُقيَّم `expr` عند `false AND expr`.
- عند الدخول إلى كتلة تُعاد تهيئة الخانات المُعلَن عنها داخلها؛ أما كتل `DECLARE` الموجودة داخل الحلقات فتبدأ من متغيّرات فارغة مع كل تكرار.
- يجب أن يتطابق وسم `END` مع وسم الكتلة أو الحلقة، ويجب أن تنتهي الكتل المتداخلة بفاصلة منقوطة.
- تُرجع الدالة ذات `RETURNS SETOF record` والبارامترات من نوع `OUT` الصفوف باستخدام `RETURN NEXT;`؛ أما الدالة القياسية ذات البارامترات من نوع `OUT` فتُرجع صف المخرجات عند الوصول إلى نهايتها.

## التصميم

`PlSqlHost` سمة `!Send` عديمة التكلفة، ويمرّرها المستدعي عبر توزيع ثابت داخل النواة الواحدة. لا يمرّر المُفسِّر سوى نص SQL ومعاملاته إلى المضيف، كما تمرّ استدعاءات الدوال وتحويلات الأنواع في التعبيرات عبر المضيف؛ ولذلك لا يعتمد هذا الجزء على الدليل أو عمليات الإدخال/الإخراج للأنواع.

`LoweredRoutine` مخرج مجمّد ناتج عن تقليص ناتج الترجمة إلى `anydb_sql_vm`؛ ويحفظ اسم الروتين وكتلة الدخول الخاصة بالآلة الافتراضية المشتركة، بينما ينفّذ `run` التعبير وفق دلالات PostgreSQL على نواة الاستدعاء. ويمكن أن يستمر تمثيل الترجمة في التطوّر، ولا يعتمد المستدعي إلّا على هذه التوقيعات.

يُكشف عن عمق نقاط الحفظ الخاصة بـ`EXCEPTION` عبر `PlSqlHost::savepoint_depth`؛ وعندما يكون العمق أكبر من صفر، يؤجّل `TableStore` عملية `kv_flush` التفاؤليّة لتجنّب عدم القدرة على التراجع محليًّا عن المفاتيح المُسجَّلة على القرص.

تُفهرَس ذاكرة تخزين الدوال المؤقّتة حسب الـOID أو التجزئة النصّية المصدر، وتُدار باستخدام قائمة مرتبطة اقتحاميّة لتنفيذ LRU؛ وتكون عمليات البحث والترقية والإخراج جميعها من نوع `O(1)`.
