# anydb_plpgsql

مُترجم ومُفسِّر ومُحرّك المعاملة الفرعية للاستثناءات في PL/pgSQL لإصدار PostgreSQL 19.

يُترجم كتل `CREATE FUNCTION` و`CREATE PROCEDURE` وكتل `DO` غير المسماة إلى تمثيل وسيط مُفهرس (indexed IR)، يعمل على مُستجيب `hio` المُلك؛ تُرقَّم فتحات المتغيرات وقت الترجمة وتُقرأ مباشرةً بالفهرس عبر `Vec<OwnedDatum>` وقت التشغيل، دون بحث عن الأسماء.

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

  // كاش واحد لكل نواة؛ عند الإصابة، يُعاد استخدام التمثيل الوسيط المُترجم مباشرةً.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("مُخزَّن");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// يُوصِل المُنفِّذ الحقيقي prepare/execute إلى معاملات TiKV والكتالوج.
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

- المعاملات والقيم المرتجعة: `IN`، `OUT`، `INOUT`، `VARIADIC`، `DEFAULT`، القِيَمية، `RETURNS TABLE`، `RETURNS SETOF`، `RETURN NEXT`، `RETURN QUERY`.
- تدفّق التحكم: `DECLARE ... BEGIN ... END`، `IF/ELSIF/ELSE`، `CASE`، `LOOP`، `WHILE`، `FOR i IN ...`، `FOR rec IN SELECT ...`، `EXIT`/`CONTINUE`، `RAISE`، تنفيذ ديناميكي عبر `EXECUTE ... USING`.
- الاستثناءات: عند دخول كتلة تحمل `EXCEPTION`، تُدفع نقطة حفظ ضمنية؛ بعد الإمساك بالاستثناء، تُرجَع فقط عمليات الكتابة والأقفال التشاؤمية الجديدة المُنشأة في تلك الكتلة، وتُحفظ المتغيرات المحلية، وتبقى المعاملة صالحة للاستخدام (دون الدخول في `25P02`)، وتُملأ بيانات `GET STACKED DIAGNOSTICS`.
- التحكم في المعاملة: لا يسمح بتفيذ `COMMIT`/`ROLLBACK` إلّا عبر `CALL procedure()` غير الذرّي على المستوى الأعلى؛ المعاملات الصريحة، والدوال العادية، والمُشغِّلات، ومقاطع `EXCEPTION` تُعيد `2D000`. مؤشر `FOR rec IN SELECT` يتجاوز `COMMIT` يُحضَّن عند بدء الحلقة.
- التحليل المضمن لـ `LANGUAGE sql`: تتحقق `InlineEligibility` من التقلب، والتقييم المتكرر، ومواءمة `STRICT`، و`SECURITY DEFINER`، و`SET` على مستوى الدالة، ودورات الاستدعاء التراجعي.

## الدلالات

- يجب أن يكون لـ `DECLARE ... CONSTANT` قيمة أولية؛ يُرفض إسناد قيمة إلى ثابت في وقت الترجمة؛ كتابة `NULL` إلى متغيّر `NOT NULL` تُطلق خطأ `22004`.
- يقبل `GET CURRENT DIAGNOSTICS` حقل `ROW_COUNT` فقط؛ يقبل `GET STACKED DIAGNOSTICS` حقول الاستثناء ويطلق `0Z002` عند غياب معالج نشط.
- تتخذ `AND` / `OR` مسار التوقف المبكر وفق منطق القيم الثلاثية في SQL، فـ `false AND expr` لا تقيِّم `expr`.
- الدخول إلى مقطع يعيد تعيين الخانات التي أعلنها؛ مقطع `DECLARE` داخل حلقة يبدأ بمتغيرات فارغة في كل تكرار.
- يجب أن يطابق تسمية `END` تسمية المقطع أو الحلقة التي ينتمي إليها؛ المقاطع المتداخلة يجب أن تنتهي بفصلة.
- دالة `RETURNS SETOF record` بمُخرجات `OUT` تُعيد صفوفًا عبر `RETURN NEXT;`؛ دالة قياسية بمُخرجات `OUT` تُعيد صف المخرجات عند بلوغ نهاية التنفيذ.

## التصميم

تُشكِّل `PlSqlHost` صفة `!Send` بلا أي تكلفة إضافية؛ يمرِّر المُنادون عليها عبر التوجيه الثابت داخل نواة واحدة. المُفسِّر لا يسلّم المضيف إلّا نص SQL والمُعاملات، واستدعاءات الدوال وتحويلات الأنواع في العبارات تمرّ أيضًا عبر المضيف، لذلك لا تعتمد هذه الطبقة على الفهارس أو إدخال/إخراج الأنواع.

`LoweredRoutine` هو نقطة الدخول المجمَّدة بعد خفض المخرجات المُترجَمة إلى `anydb_sql_vm`: يخزّن اسم الروتين ومقطع الدخول من الآلة الافتراضية المشتركة، وتنفَّذ `run` على النواة المُنادية وفق دلالات عبارات PostgreSQL. يمكن أن تتطوَّر تمثيلات الترجمة، في حين يعتمد المُنادون على هذه التوقيع الواحد فقط.

عمق نقطة الحفظ لـ `EXCEPTION` يُعرَض عبر `PlSqlHost::savepoint_depth`؛ عندما يكون العمق أكبر من صفر، تُؤجِّج `TableStore` عملية `kv_flush` التفاؤلية لتجنّب جعل المفاتيح المُثبَّتة سابقًا غير قابلة للإزالة محليًا.

يُفهرَّس مَخزن الدوال حسب OID أو تدرّج نص المصدر، ويُحافظ على قائمة LRU عبر قائمة موصولة مُغترقة؛ البحث والترقية والإزالة كلها `O(1)`.
