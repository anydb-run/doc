# anydb_plpgsql

PostgreSQL 19 کے PL/pgSQL کمپائلر، انٹرپرٹر اور ایکسپٹیشنل سب ٹرانزیکشن انجن۔

یہ `CREATE FUNCTION`، `CREATE PROCEDURE` اور بے نام `DO` بلاکس کو انڈیکس شدہ درمیانی نمائندگی (IR) میں کمپائل کرتا ہے، اور یہ IR متعلقہ `hio` ری ایکٹر پر چلتا ہے؛ متغیر سلاٹس کو کمپائلیشن کے وقت نمبر دیے جاتے ہیں، اور رن ٹائم پر انہیں `Vec<OwnedDatum>` کے ذریعے براہِ راست انڈیکس کے مطابق پڑھا جاتا ہے، بغیر نام کی تلاش۔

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

  // ہر کور کے لیے ایک کیش؛ میچ ہونے پر پہلے سے کمپائل شدہ IR براہِ راست دوبارہ استعمال کیا جاتا ہے۔
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// حقیقی ایکزیکیوٹر `prepare/execute` کو TiKV کے ٹرانزیکشنز اور ڈائریکٹری سے جوڑتا ہے۔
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

## خصوصیات

- پیرامیٹرز اور ریٹرن ویلیوز: `IN`، `OUT`، `INOUT`، `VARIADIC`، `DEFAULT`، اسکیلر، `RETURNS TABLE`، `RETURNS SETOF`، `RETURN NEXT`، `RETURN QUERY`۔
- کنٹرول فلو: `DECLARE ... BEGIN ... END`، `IF/ELSIF/ELSE`، `CASE`، `LOOP`، `WHILE`، `FOR i IN ...`، `FOR rec IN SELECT ...`، `EXIT`/`CONTINUE`، `RAISE`، ڈائنامک `EXECUTE ... USING`۔
- ایکسپٹیشنز کا انتظام: `EXCEPTION` والے بلاک میں داخل ہوتے وقت ایک ضمنی سیو پوائنٹ پش کیا جاتا ہے؛ ایکسپٹیشن پکڑی جانے کے بعد صرف اسی بلاک میں کیے گئے لکھنے کے آپریشنز اور نئے پیسیمی لسٹک لاکس کو رول بیک کیا جاتا ہے، مقامی متغیرات محفوظ رہتے ہیں، ٹرانزیکشن قابلِ استعمال رہتا ہے (یہ `25P02` حالت میں نہیں جاتا)، نیز `GET STACKED DIAGNOSTICS` بھر دیا جاتا ہے۔
- ٹرانزیکشن کنٹرول: صرف اعلیٰ سطح کے غیر ایٹامک `CALL procedure()` میں `COMMIT`/`ROLLBACK` کی اجازت ہے؛ صریح ٹرانزیکشنز، عام فنکشنز، ٹرگرز اور `EXCEPTION` بلاکس سب `2D000` لوٹاتے ہیں۔ `COMMIT` کے پار موجود `FOR rec IN SELECT` کرسی کو لوپ شروع ہوتے وقت میٹیرلائز کیا جاتا ہے۔
- `LANGUAGE sql` ان لائن تجزیہ: `InlineEligibility` متغیریت، بار بار قدر کے تعین، `STRICT` موافقت، `SECURITY DEFINER`، فنکشن سطح کے `SET` اور اعادتی کال سرکلز کی جانچ کرتا ہے۔

## سیمنٹکس

- `DECLARE ... CONSTANT` کو لازماً ابتدائی قدر ملنی چاہیے؛ مستقل متغیر میں قدر کے تفویض کو کمپائلیشن پر مسترد کیا جاتا ہے؛ `NOT NULL` متغیر میں `NULL` لکھنے سے `22004` ٹرگر ہوتا ہے۔
- `GET CURRENT DIAGNOSTICS` صرف `ROW_COUNT` قبول کرتا ہے؛ `GET STACKED DIAGNOSTICS` ایکسپٹیشن فیلڈس قبول کرتا ہے، اور کوئی فعال پروسیسر موجود نہ ہو تو `0Z002` پھینکتا ہے۔
- `AND` / `OR` SQL کی تین قدری منطق کے مطابق شارٹ سرکٹ ایویلیویشن کرتے ہیں، اس لیے `false AND expr`، `expr` کی قدر کا تعین نہیں کرتا۔
- بلاک میں داخل ہوتے وقت اس کے اعلان کردہ متغیر سلاٹس ری سیٹ ہو جاتے ہیں؛ لوپ کے اندر موجود `DECLARE` بلاک میں ہر تکرار کے آغاز پر متغیرات خالی رہتے ہیں۔
- `END` لیبل کا نام اسی بلاک یا لوپ کے لیبل سے مطابقت رکھنا ضروری ہے؛ نیسٹڈ بلاکس کو لازماً سیکولڈ سے ختم کرنا چاہیے۔
- `OUT` پیرامیٹرز والے `RETURNS SETOF record` فنکشن `RETURN NEXT;` کے ذریعے قطاریں لوٹاتا ہے؛ `OUT` پیرامیٹرز والا اسکیلر فنکشن عمل کی انجام تک پہنچنے پر آؤٹ پٹ قطار لوٹاتا ہے۔

## ڈیزائن

`PlSqlHost` ایک صفر اوور ہیڈ والا `!Send` ٹریٹ ہے؛ کال کرنے والا اسے ایک ہی کور کے اندر اسٹیٹک ڈسپاچ کے ذریعے منتقل کرتا ہے۔ انٹرپرٹر صرف SQL متن اور پیرامیٹرز ہوسٹ کو دیتا ہے، اور ایکسپریشنز میں فنکشن کالس اور ٹائپ کنورژنز بھی ہوسٹ کے ذریعے انجام پاتے ہیں، اس لیے یہ تہہ ڈائریکٹری یا ٹائپ I/O پر انحصار نہیں کرتی۔

`LoweredRoutine` کمپائل شدہ آؤٹ پٹ کو `anydb_sql_vm` تک کم کرنے کے بعد حاصل ہونے والا ایک منجمد انٹری پوائنٹ ہے: یہ روٹین کا نام اور مشترکہ ورجوئل مشین کا انٹری بلاک محفوظ کرتا ہے، اور `run` متعلقہ کور پر PostgreSQL ایکسپریشن سیمینٹکس کے مطابق اجرا کرتا ہے۔ کمپائل شدہ نمائندگی آگے ترقی کرتی رہ سکتی ہے، جبکہ کال کرنے والا صرف اسی واحد سگنیچر پر انحصار کرتا ہے۔

`EXCEPTION` کے سیو پوائنٹس کی ڈیپتھ `PlSqlHost::savepoint_depth` کے ذریعے ظاہر کی جاتی ہے؛ جب ڈیپتھ صفر سے زائد ہو تو `TableStore` اپٹامسٹک `kv_flush` کو ملتوی کر دیتا ہے، تاکہ پہلے سے مستقل بنائے جا چکے کیز مقامی طور پر پاپ نہ ہو سکیں۔

فنکشن کیش کو OID یا ماخذ متن کے ہیش سے انڈیکس کیا جاتا ہے، اور انٹروسیو لنکڈ لسٹ کے ذریعے LRU لسٹ برقرار رکھی جاتی ہے؛ تلاش، اہمیت بڑھانا اور نکالنا سب `O(1)` ہیں۔
