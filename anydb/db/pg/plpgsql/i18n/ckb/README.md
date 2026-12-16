# anydb_plpgsql

کۆمپایلەری، تەفسیری، و ئەنجینی ژێر-خولێنەیی نەتەنەواکانی PL/pgSQL ی PostgreSQL 19.

بلاکەکانی `CREATE FUNCTION`، `CREATE PROCEDURE`، و بلاکە بێناوی `DO` بۆ IR-ی ژمێرنراو کۆد دەکات، کە لەسەر ڕیاکتۆری `hio` ی خاوەنەکەی جێبەجێ دەکرێت؛ شانی متغیرەکان لە کاتی کۆدکردن ژمارە پێدەدرێت و لە کاتی کارکردندا ڕاستەوخۆ بە ژمێر لە ڕێگەی `Vec<OwnedDatum>` ڕادەخرێن، بێگە لە گەڕان بە ناو.

## بەکارهێنان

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

  // هەر کۆرێک کێشی خۆی هەیە؛ لە کاتی کەشێوەیی، IR-ی کۆدکراو ڕاستەوخۆ ڕەوانە دەکرێت.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// جێبەجێکەری ڕاستەقینە prepare/execute-ی بە خولێنەکانی TiKV و کاتالۆگەوە دەبەستێت.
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

## تواناکان

- پارامیتەرەکان و گەڕانەوە: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, سکارلەرەکان، `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- ڕەوتی کۆنترۆڵ: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` ی دینامیک.
- نەتەنەواکان: چوونە ناو بلاکێکی `EXCEPTION` یەکێکی savepoint-ی ناڕوودەر بەرێ دەکات؛ دوای گرتنەوە، تەنها نووسینەکان و قفلە پێسیمستیکە نوێیەکانی لەو بلاکەدا ڕاو دەخرێن، متغیرە ناوخۆییەکان هەڵ دەمێننەوە، خولێنە بەکاربەخێی ماوە (بێ چوونە ناو `25P02`ەوە)، و `GET STACKED DIAGNOSTICS` پڕ دەکرێتەوە.
- کۆنتڕۆڵی ترانزاکشن: تەنها `CALL procedure()`-ی ئاست-سەرەوەی نە-ئامۆج `COMMIT`/`ROLLBACK` ڕەچاو دەکات؛ ترانزاکشنە ڕوونەکان، فەنکشنە ئاساییەکان، تریگەرەکان، و بلۆکە `EXCEPTION`ەکان `2D000` دەگەڕێنەوە. ڕەسڵێن `FOR rec IN SELECT` کە `COMMIT` تێدپێت کاتی دەستپێکردنی لووپ دەتوێنرێتەوە.
- شیکاری ڕوونی `LANGUAGE sql`: `InlineEligibility` لیرن، هەژمارکردنی دووبارە، ڕێکخستنی `STRICT`، `SECURITY DEFINER`، `SET`-ی ئاستی فەنکشن، و دەنگە هاوکارییە ڕیکورسیڤەکان دەپڕوێنێتەوە.

## نەرێنما

- `DECLARE ... CONSTANT` دەبێت قەیمێت سەرەتایی هەبێت؛ هەڵگرتن بۆ ڕاستەقینە کاتی کۆمپایلکردن ڕەت دەکرێتەوە؛ نووسینی `NULL` بۆ متغیری `NOT NULL` `22004` ڕادەگرێت.
- `GET CURRENT DIAGNOSTICS` تەنها `ROW_COUNT` ڕەچاو دەکات؛ `GET STACKED DIAGNOSTICS` خانەکانی ئایستێسنشن ڕەچاو دەکات و `0Z002` ڕادەگرێت کاتێک ھیچ ڕێگەدەری چالاک نییە.
- `AND` / `OR` بەپێی لوژیکی سێ-گۆرانی SQL خۆیان دەوەستێنن، بۆیە `false AND expr` `expr` هەژمار ناکات.
- چوونە ناو بلۆکەکە سلاتەکانی دەرکردووی دەستەخڕۆ دەکاتەوە؛ بلۆکی `DECLARE` لەناو لووپدا هەموو ڕۆندەکان لە متغیرە خاڵاوەکانەوە دەست پێدەکات.
- ناسنامەی `END` دەبێت لەگەڵ ناسنامەی بلۆک یان لووپی ڕابگەڕێت؛ بلۆکە نهێنراوەکان دەبێت بە نیشانەی نەڕیخام کۆتایی پێبێت.
- فەنکشنێکی `RETURNS SETOF record` بە پاریامەتەرە `OUT`ەکان ڕیزەکان بە `RETURN NEXT;` دەگەڕێنێتەوە؛ فەنکشنێکی سکیلار بە پاریامەتەرە `OUT`ەکان ڕیزی دەرکردن دەگەڕێنێتەوە کاتێک جێبەجێکردن گەیشتە کۆتایی.

## دیزاین

`PlSqlHost` ترایتێکی `!Send`-ی سەرۆ-بێیە؛ بازنەگرەکان لەناو کۆرێکی یەکەوە بە ڕاوەشاندنی ستاتیکی ڕادەنێرن. ڕوونکەرەوە تەنا ڕوونوسی SQL و پاریامەتەرەکان بۆ هۆست دەدات، و هاوکاریی فەنکشن و گۆڕینە جۆرەکان لە ڕەوتەکاندا هەروەها بەرێوەی هۆست دەڕۆن، بۆیە ئەم ئاستە لە ڕووکارەکان یان I/O-ی جۆرەکان سەرنەکەوتووە.

`LoweredRoutine` خاڵی دەستپێک-سەفتکراوی دوای دابەزاندنی دەرکردنی کۆمپایلکراو بۆ `anydb_sql_vm`-ە: ناوی ڕووتین و بلۆکی دەستپێک-بەشی ڕووماکی هاوبەش دەگرێتەوە، و `run` لەسەر کۆری بازنەگەر جێبەجێدەکات بە نەرێنما-ڕەوتەکانی PostgreSQL. ڕووکاری کۆمپایلکردن دەتوانێت بەردەوام ڕووبدات، لەکاتی بازنەگرەکان تەنا بەم نیشانەیەکی تەنها بەزۆر.

قۆناغی سەیڤپۆنتی بۆ `EXCEPTION` بە `PlSqlHost::savepoint_depth` دەردەکەوێت؛ کاتێک قۆناغ لە سفرەوە گەورەتر بێت، `TableStore` `kv_flush`-ی ئۆپتیمیستی ڕادەخات بۆ ئەوەی ڕۆمکە جێگیرکراوەکان بۆ گەڕانەوەی ناوخۆیی ناتەواو نەبن.

کێشی فەنکشن بە OID یان هەشی ڕوونوسی سەرەکی ڕەوانەی پێدراوە و لیستی LRU-ی بە لیستی پەیوەندیداری تێچوو هەڵیدەکاتەوە؛ گەڕان، بەرزکردنەوە، و ڕاکێشان هەموو `O(1)`-ن.
