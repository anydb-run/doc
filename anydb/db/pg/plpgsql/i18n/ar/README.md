# anydb_plpgsql

مُترجم PL/pgSQL ومفسّره ومحرك المعاملات الفرعية الاستثنائية في PostgreSQL 19.

يترجم كتل `CREATE FUNCTION` و`CREATE PROCEDURE` وكتل `DO` المجهولة الاسم إلى تمثيل وسيط مُفهرَس (IR)، يعمل هذا التمثيل على مُستجيب `hio` التابع له؛ تُرقَّم خانات المتغيرات أثناء الترجمة، ثم تُقرأ مباشرةً عبر الفهرس باستخدام `Vec<OwnedDatum>` وقت التشغيل، من دون الحاجة إلى البحث بالاسم.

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

  // ذاكرة تخزين مؤقت لكل نواة؛ عند الإصابة يُعاد استخدام الـIR المُترجم مباشرةً.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("مُخزَّن");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// يربط المُنفِّذ الفعلي عمليتي prepare/execute بمعاملات TiKV ودليله.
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

## الميزات الوظيفية

- المعلمات والقيم المُعادة: `IN` و`OUT` و`INOUT` و`VARIADIC` و`DEFAULT` والقيم القياسية و`RETURNS TABLE` و`RETURNS SETOF` و`RETURN NEXT` و`RETURN QUERY`.
- تدفّق التحكم: `DECLARE ... BEGIN ... END`، `IF/ELSIF/ELSE`، `CASE`، `LOOP`، `WHILE`، `FOR i IN ...`، `FOR rec IN SELECT ...`، `EXIT`/`CONTINUE`، `RAISE`، تنفيذ ديناميكي عبر `EXECUTE ... USING`.
- معالجة الاستثناءات: عند الدخول إلى كتلة تحتوي على `EXCEPTION`، تُدفع نقطة حفظ ضمنية؛ وبعد الالتقاط، لا يُسترد سوى عمليات الكتابة والأقفال التشاؤمية الجديدة التي نُفِّذت داخل تلك الكتلة، مع الاحتفاظ بالمتغيرات المحلية وإبقاء المعاملة متاحة (من دون الدخول في حالة `25P02`)، كما تُملأ حقول `GET STACKED DIAGNOSTICS`.
- التحكم في المعاملات: لا يُسمح بـ`COMMIT`/`ROLLBACK` إلا في `CALL procedure()` غير الذري على المستوى الأعلى؛ أما المعاملات الصريحة والدوال العادية والمُشغِّلات وكتل `EXCEPTION` فجميعها تُرجع `2D000`. ويُجسَّد مؤشر `FOR rec IN SELECT` الذي يمتد عبر `COMMIT` عند بداية كل دورة.
- التحليل المضمَّن لـ`LANGUAGE sql`: تتحقق `InlineEligibility` من التغيّرية، وإعادة التقييم، وتوافق `STRICT`، و`SECURITY DEFINER`، وإعدادات `SET` على مستوى الدالة، وحلقات الاستدعاءات العودية.

## الدلالات

- يجب أن يكون لـ`DECLARE ... CONSTANT` قيمة أولية؛ ويُرفض أي تعيين لقيمة ثابتة أثناء الترجمة؛ كما يؤدي كتابة `NULL` إلى متغير `NOT NULL` إلى إطلاق `22004`.
- تقبل `GET CURRENT DIAGNOSTICS` فقط `ROW_COUNT`؛ بينما تقبل `GET STACKED DIAGNOSTICS` حقول الاستثناء، وتُطلِق `0Z002` عند عدم وجود مُعالج نشط.
- يتبع `AND` / `OR` منطق SQL ثلاثي القيم في التقييم المختصر، ولذلك لا تُقيَّم `expr` عند كتابة `false AND expr`.
- تُعاد تهيئة خانات المتغيرات المُعلنة عند الدخول إلى الكتلة؛ وتكون المتغيرات في كتل `DECLARE` داخل الحلقات فارغة عند بداية كل تكرار.
- يجب أن يتطابق وسم `END` مع وسم الكتلة أو الحلقة التي ينتمي إليها؛ كما يجب أن تنتهي الكتل المتداخلة بفاصلة منقوطة.
- تُرجع الدالة ذات `RETURNS SETOF record` والبارامترات من نوع `OUT` صفوفًا باستخدام `RETURN NEXT;`؛ أما الدالة القياسية ذات البارامترات من نوع `OUT` فتُرجع صف المخرجات عند وصول التنفيذ إلى نهايتها.

## التصميم

`PlSqlHost` سمة `!Send` عديمة التكلفة؛ وينقلها المستدعي عبر التوزيع الثابت داخل النواة الواحدة. ولا يمرر المفسّر إلى المضيف سوى نص SQL ومعلماته، كما تُنفَّذ استدعاءات الدوال وتحويلات الأنواع ضمن التعبيرات عبر المضيف، ولذلك لا تعتمد هذه الطبقة على الدليل أو عمليات الإدخال والإخراج للأنواع.

`LoweredRoutine` نقطة دخول مجمَّدة بعد خفض مخرجات الترجمة إلى `anydb_sql_vm`؛ وتخزن اسم الروتين وكتلة الدخول الخاصة بالآلة الافتراضية المشتركة، بينما ينفّذ `run` على نواة الاستدعاء وفق دلالات تعبيرات PostgreSQL. ويمكن لتمثيل الترجمة أن يستمر في التطور، في حين يعتمد المستدعي فقط على هذا التوقيع الوحيد.

يُكشف عن عمق نقاط حفظ `EXCEPTION` عبر `PlSqlHost::savepoint_depth`؛ وعندما يكون العمق أكبر من الصفر، تؤجّل `TableStore` عملية `kv_flush` التفاؤلية، لتجنّب جعل المفاتيح المُثبَّتة مسبقًا غير قابلة للإزالة محليًا.

تُفهرَس ذاكرة تخزين الدوال المؤقتة حسب OID أو تجزئة النص المصدري، وتُحافظ على قائمة LRU باستخدام قائمة مرتبطة اقتحامية؛ ولذلك تكون عمليات البحث والترقية والإزاحة جميعها من فئة `O(1)`.
