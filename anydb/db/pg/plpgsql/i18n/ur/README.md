# anydb_plpgsql

PostgreSQL 19 کا PL/pgSQL کمپائلر، انٹرپرٹر، اور ایکسپشن سب-ٹرانزیکشن انجن۔

یہ `CREATE FUNCTION`، `CREATE PROCEDURE`، اور اینونیمس `DO` بلاکس کو انڈیکسڈ IR میں کمپائل کرتا ہے، جو مالک `hio` ری ایکٹر پر چلتا ہے؛ ویری ایبل سلاٹس کمپائل ٹائم پر نمبر دیے جاتے ہیں اور رن ٹائم پر براہِ راست انڈیکس کے ذریعے `Vec<OwnedDatum>` کے ذریعے پڑھے جاتے ہیں، بغیر نام کی تلاش کے۔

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

  // ہر کور کے لیے ایک کیش؛ ہٹ پر، کمپائل شدہ IR براہِ راست دوبارہ استعمال ہو جاتا ہے۔
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// حقیقی ایکزیکیوٹر prepare/execute کو TiKV ٹرانزیکشنز اور کیٹلاگ سے جوڑتا ہے۔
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

- پیرامیٹرز اور ریٹرنز: `IN`، `OUT`، `INOUT`، `VARIADIC`، `DEFAULT`، اسکیلرز، `RETURNS TABLE`، `RETURNS SETOF`، `RETURN NEXT`، `RETURN QUERY`۔
- کنٹرول فلو: `DECLARE ... BEGIN ... END`، `IF/ELSIF/ELSE`، `CASE`، `LOOP`، `WHILE`، `FOR i IN ...`، `FOR rec IN SELECT ...`، `EXIT`/`CONTINUE`، `RAISE`، ڈائنامک `EXECUTE ... USING`۔
- ایکسپشنز: `EXCEPTION` والے بلاک میں داخل ہونے پر ایک امپلیسیٹ سیو پوائنٹ پش کیا جاتا ہے؛ کچ کے بعد، صرف اس بلاک میں کیے گئے لکھنے اور نئے پیسمسٹک لاکس رول بیک کیے جاتے ہیں، لوکل ویری ایبلز محفوظ رہتے ہیں، ٹرانزیکشن قابلِ استعمال رہتی ہے (`25P02` میں داخلے کے بغیر)، اور `GET STACKED DIAGNOSTICS` پُر ہوتا ہے۔
- ٹرانزیکشن کنٹرول: صرف ٹاپ لیول نان ایٹامک `CALL procedure()` پر `COMMIT`/`ROLLBACK` کی اجازت ہے؛ ایکسپلیٹ ٹرانزیکشنز، عام فنکشنز، ٹریگرز، اور `EXCEPTION` بلاکس `2D000` واپس دیتے ہیں۔ `FOR rec IN SELECT` کوئرس جو کسی `COMMIT` پر محیط ہو، وہ لوپ کے شروع ہونے پر میٹیرلائزڈ ہو جاتا ہے۔
- `LANGUAGE sql` ان لائن تجزیہ: `InlineEligibility` وولٹیلٹی، دہرا شدہ ری اویلیوشن، `STRICT` الائنمنٹ، `SECURITY DEFINER`، فنکشن لیول `SET`، اور ریکارسیو کال سائیکلز کی جانچ کرتا ہے۔

## سیمنٹکس

- `DECLARE ... CONSTANT` کا ابتدائی قدر ہونا ضروری ہے؛ کانسٹنٹ کو ویلیو دینا کمپائل ٹائم پر مسترد کر دیا جاتا ہے؛ `NOT NULL` متغیر میں `NULL` لکھنے پر `22004` اٹھتا ہے۔
- `GET CURRENT DIAGNOSTICS` صرف `ROW_COUNT` کو قبول کرتا ہے؛ `GET STACKED DIAGNOSTICS` اکسپشن فیلڈز کو قبول کرتا ہے اور جب کوئی ایکٹو ہینڈلر موجود نہ ہو تو `0Z002` اٹھاتا ہے۔
- `AND` / `OR` SQL تھری ویول
- کسی بلاک میں داخل ہوتے ہی اس کے دیے گئے سلاٹس ری سیٹ ہو جاتے ہیں؛ لوپ کے اندر `DECLARE` بلاک ہر دور میں خالی متغیروں کے ساتھ شروع ہوتا ہے۔
- `END` لیبل کو اپنے بلاک یا لوپ کے لیبل سے مماثلت رکھنی ہوگی؛ نیسٹڈ بلاکس کو سیکولن سے اختتام کرنا ہوگا۔
- `OUT` پیرامیٹرز والی `RETURNS SETOF record` فنکشن `RETURN NEXT;` کے ذریعے قطاروں کو واپس کرتی ہے؛ `OUT` پیرامیٹرز والی اسکیلر فنکشن جب عمل کی تکمیل تک پہنچتی ہے تو آؤٹ پٹ قطار واپس کرتی ہے۔

## ڈیزائن

`PlSqlHost` صفر اوور ہیڈ والی `!Send` ٹریٹ ہے؛ کالرز اسے ایک ہی کور کے اندر اسٹیٹک ڈسپچ کے ذریعے منتقل کرتے ہیں۔ انٹرپریٹر ہسٹ کو صرف SQL متن اور پیرامیٹرز دیتا ہے، اور ایکسپریشنز میں فنکشن کالز اور ٹائپ کنورژنز بھی ہسٹ کے ذریعے ہوتے ہیں، اس لیے یہ لیٹر کٹی لوگز یا ٹائپ آئی/آؤ پر منحصر نہیں ہے۔

`LoweredRoutine` مینجڈ آؤٹ پٹ کو `anydb_sql_vm` میں لے جانے کے بعد فریز شدہ اینٹری پوائنٹ ہے: یہ روٹین کا نام اور شیئرڈ ویژول میکانزم کے اینٹری بلاک کو ذخیرہ کرتا ہے، اور `run` کالنگ کور پر پوسٹگری SQL ایکسپریشنز کے اصولوں کے ساتھ چلتا ہے۔ کمپائل رپریزنٹیشن آگے بھی ارتقاء پذیر رہ سکتی ہے، جبکہ کالرز صرف اس ایک سینیچر پر منحصر ہوتے ہیں۔

`EXCEPTION` کے لیے سیو پوائنٹ ڈپتھ `PlSqlHost::savepoint_depth` کے ذریعے ظاہر کی گئی ہے؛ جب ڈپتھ صفر سے زیادہ ہو تو `TableStore` اپٹیمیٹک `kv_flush` کو مؤخر کر دیتی ہے تاکہ پہلے سے محفوظ شدہ keys کو مقامی طور پر خارج کرنا ممکن رہے۔

فنکشن کیش OID یا سورس متن کے ہیش سے انڈیکس کی جاتی ہے اور انٹروسو لنکڈ لسٹ کے ذریعے LRU لسٹ برقرار رکھتی ہے؛ لوک اپس، پراموشنز اور اویکشنز سب `O(1)` ہیں۔
