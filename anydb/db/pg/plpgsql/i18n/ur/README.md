# anydb_plpgsql

PostgreSQL 19 کا PL/pgSQL کمپائلر، انٹرپرٹر اور ایکسپٹیشنل سب ٹرانزیکشن انجن۔

یہ `CREATE FUNCTION`، `CREATE PROCEDURE` اور بے نام `DO` بلاکس کو انڈیکس شدہ IR میں کمپائل کرتا ہے اور متعلقہ `hio` ری ایکٹر پر انہیں اجرا کرتا ہے؛ متغیر سلاٹس کمپائل ٹائم پر نمبر دیے جاتے ہیں اور رن ٹائم پر براہِ راست `Vec<OwnedDatum>` کے انڈیکس سے پڑھے جاتے ہیں، بغیر کسی نام کی تلاش کے۔

## استعمال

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

  // ہر کور کے لیے ایک کیش؛ میچ ملنے پر پہلے سے کمپائل شدہ IR براہِ راست دوبارہ استعمال کیا جاتا ہے۔
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// حقیقی ایکزیکیوٹر prepare/execute کو TiKV ٹرانزیکشنز اور ڈائریکٹری سے جوڑتا ہے۔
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

## صلاحیتیں

- پیرامیٹرز اور ریٹرن: `IN`، `OUT`، `INOUT`، `VARIADIC`، `DEFAULT`، اسکیلر، `RETURNS TABLE`، `RETURNS SETOF`، `RETURN NEXT`، `RETURN QUERY`۔
- کنٹرول فلو: `DECLARE ... BEGIN ... END`، `IF/ELSIF/ELSE`، `CASE`، `LOOP`، `WHILE`، `FOR i IN ...`، `FOR rec IN SELECT ...`، `EXIT`/`CONTINUE`، `RAISE`، اور متحرک `EXECUTE ... USING`۔
- ایکسپٹیشنز: `EXCEPTION` والے بلاک میں داخل ہوتے ہی ایک ضمنی سیو پوائنٹ دھکیل دیا جاتا ہے؛ کیچ ہونے کے بعد صرف اسی بلاک کی تحریریں اور نئے پیسیمیٹک قفلز رول بیک کیے جاتے ہیں، مقامی متغیرات برقرار رہتے ہیں، اور ٹرانزیکشن دوبارہ قابلِ استعمال ہو جاتی ہے (`25P02` میں داخل نہیں ہوتی)؛ نیز `GET STACKED DIAGNOSTICS` بھر دیا جاتا ہے۔
- ٹرانزیکشن کنٹرول: صرف اعلیٰ سطح کے غیر ایٹامک `CALL procedure()` میں `COMMIT`/`ROLLBACK` کی اجازت ہے؛ صریح ٹرانزیکشنز، عام فنکشنز، ٹریگرز اور `EXCEPTION` بلاکس کے اندر `2D000` واپس کیا جاتا ہے۔ `COMMIT` کو عبور کرنے والے `FOR rec IN SELECT` کارڈز لوپ میں داخل ہوتے ہی میٹیرلائز ہو چکے ہوتے ہیں۔
- `LANGUAGE sql` ان لائن تجزیہ: `InlineEligibility` متغیریت، بار بار قدر پیدا کرنے، `STRICT` مطابقت، `SECURITY DEFINER`، فنکشن سطح کے `SET` اور ریکورسیو کال سرکلز کی جانچ کرتا ہے۔

## معانی

- `DECLARE ... CONSTANT` کے لیے ابتدائی قدر لازمی ہے؛ مستقلات کو قدر تفویض کرنے کی کوشش کمپائل ٹائم پر مسترد کر دی جاتی ہے؛ `NOT NULL` متغیر میں `NULL` لکھنے پر `22004` رپورٹ ہوتا ہے۔
- `GET CURRENT DIAGNOSTICS` صرف `ROW_COUNT` قبول کرتا ہے؛ `GET STACKED DIAGNOSTICS` ایکسپٹیشنل فیلڈز قبول کرتا ہے، اور فعال پروسیسر نہ ہونے پر `0Z002` رپورٹ کرتا ہے۔
- `AND` / `OR` SQL کی تین قدری منطق کے مطابق شارٹ سرکٹ کرتے ہیں، اس لیے `false AND expr` میں `expr` کی قدر پیدا نہیں کی جاتی۔
- بلاک میں داخل ہوتے ہی اس بلاک میں اعلام کردہ سلاٹس ریزٹ ہو جاتے ہیں؛ لوپ کے اندر موجود `DECLARE` بلاکس ہر تکرار پر خالی متغیرات سے شروع ہوتے ہیں۔
- `END` ٹیگ کا بلاک یا لوپ ٹیگ سے مطابقت رکھنا ضروری ہے، اور نیسٹڈ بلاکس کا اختتام سیمیکولن پر ہونا چاہیے۔
- `OUT` پیرامیٹرز رکھنے والے `RETURNS SETOF record` فنکشنز `RETURN NEXT;` کے ذریعے قطار واپس کرتے ہیں؛ `OUT` پیرامیٹرز رکھنے والے اسکیلر فنکشنز اجرا کے اختتام پر آؤٹ پٹ قطار واپس کرتے ہیں۔

## ڈیزائن

`PlSqlHost` ایک صفر اوور ہیڈ والا `!Send` ٹریٹ ہے؛ کال کرنے والا اسے ایک ہی کور کے اندر اسٹیٹک ڈسپاچ کے ذریعے منتقل کرتا ہے۔ انٹرپرٹر صرف SQL متن اور پیرامیٹرز ہوسٹ کو دیتا ہے؛ ایکسپریشنز میں فنکشن کالز اور ٹائپ کنورژنز بھی ہوسٹ کے ذریعے ہی انجام پاتے ہیں، اس لیے یہاں ڈائریکٹری یا ٹائپ I/O پر انحصار نہیں کیا جاتا۔

`LoweredRoutine` کمپائل شدہ نتیجے کو `anydb_sql_vm` تک محدود کرنے والا ایک منجمد انٹری پوائنٹ ہے: یہ روٹین کا نام اور مشترکہ ورجوئل مشین کا انٹری بلاک محفوظ رکھتا ہے، اور `run` فنکشن PostgreSQL ایکسپریشن معنیات کے مطابق کال کرنے والے کور پر اجرا ہوتا ہے۔ کمپائلیشن کی نمائندگی کو آگے بڑھایا جا سکتا ہے، جبکہ کال کرنے والا صرف اسی سگنیچر پر انحصار کرتا ہے۔

`EXCEPTION` کے سیو پوائنٹس کی ڈیپتھ `PlSqlHost::savepoint_depth` کے ذریعے ظاہر کی جاتی ہے؛ جب ڈیپتھ صفر سے زیادہ ہو تو `TableStore` خوش بینانہ `kv_flush` کو ملتوی کر دیتا ہے، تاکہ ڈسک پر لکھی جا چکی کلیدز مقامی طور پر پاپ نہ ہو سکیں۔

فنکشن کیش کو OID یا ماخذ متن کے ہیش کے مطابق انڈیکس کیا جاتا ہے، اور انٹروسیو لنکڈ لسٹ کے ذریعے LRU برقرار رکھا جاتا ہے؛ تلاش، اپ گریڈ اور اخراج سب `O(1)` ہیں۔
