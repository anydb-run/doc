# anydb_plpgsql

کۆمپایلەر، لێکدەرەوە و ئەنجینی ژێر-مامەڵەی هەڵەکانی PL/pgSQL لە PostgreSQL 19.

ئەو `CREATE FUNCTION`، `CREATE PROCEDURE` و بلۆکە بێ‌ناوی `DO` کۆمپایل دەکات بۆ نوێنەرایەتیی ناوەندیی ئیندێکس‌کراو (IR)، کە لەسەر ڕیاکتەری `hio`ی پەیوەست جێبەجێ دەکرێت؛ شوێنی گۆڕاوەکان لە کاتی کۆمپایلکردندا ژمارەدار دەکرێن و لە کاتی جێبەجێکردندا بە ڕاستەوخۆ و بەپێی ئیندێکس لە `Vec<OwnedDatum>`ەوە دەخوێندرێنەوە، بێ پێویست بە گەڕان بە ناو.

## شێوازی بەکارهێنان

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

  // هەر کۆرێک کاشێکی خۆی هەیە؛ لە کاتی تێگەیشتندا IRی کۆمپایل‌کراو بە ڕاستەوخۆ دووبارە بەکار دەهێنرێتەوە.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// جێبەجێکەری ڕاستەقینە `prepare/execute` بە مامەڵە و دایرێکتۆری TiKVەوە دەبەستێتەوە.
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

## تایبەتمەندییەکان

- پارامەتر و بەهای گەڕاوە: `IN`، `OUT`، `INOUT`، `VARIADIC`، `DEFAULT`، سکالەر، `RETURNS TABLE`، `RETURNS SETOF`، `RETURN NEXT`، `RETURN QUERY`.
- ڕەوتی کۆنترۆڵ: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` ی دینامیک.
- بەڕێوەبردنی هەڵە: کاتێک دەچیتە ناو بلۆکێکی هەبوونی `EXCEPTION`، خاڵی گەشی شاراوە دەنێردرێتەوە؛ دوای گرتن، تەنها ئەو کردارە نووسینانە و قوفڵە پێشگیرانە نوێیانەی لەو بلۆکەدا جێبەجێ کراون پاشگەز دەکرێنەوە، گۆڕاوە ناوخۆییەکان دەمێننەوە و مامەڵەکە بەردەوام بەکارهێنراو دەمێنێتەوە (ناتگاتە دۆخی `25P02`)، هەروەها `GET STACKED DIAGNOSTICS` پڕ دەکرێتەوە.
- کۆنترۆڵی مامەڵە: تەنها `CALL procedure()`ی ئاستی سەرەوەی ناتۆکمە ڕێگەی بە `COMMIT`/`ROLLBACK` دەدات؛ مامەڵەی ڕوون، فانکشنی ئاسایی، تریگەر و بلۆکی `EXCEPTION` هەموویان `2D000` دەگەڕێنەوە. کورسێکی `FOR rec IN SELECT` کە بەردەوامیی `COMMIT` هەیە، لە سەرەتای هەر دوورگەیەکدا ماددی دەکرێت.
- شیکاریی ناوخۆیی `LANGUAGE sql`: `InlineEligibility` گۆڕاوەیی، هەڵسەنگاندنی دووبارە، هاوتەریببوونی `STRICT`، `SECURITY DEFINER`، `SET`ی ئاستی فانکشن و بازنەی بانگکردنی ڕیکورسیڤ دەپشکنێت.

## نەرێنما

- `DECLARE ... CONSTANT` دەبێت بەهای سەرەتایی هەبێت؛ دانانی بەها بۆ ثابت لە کاتی کۆمپایلکردندا ڕەت دەکرێتەوە؛ نووسینی `NULL` بۆ گۆڕاوێکی `NOT NULL` هەڵەی `22004` دروست دەکات.
- `GET CURRENT DIAGNOSTICS` تەنها `ROW_COUNT` قبوڵ دەکات؛ `GET STACKED DIAGNOSTICS` مەیدانەکانی هەڵە قبوڵ دەکات و کاتێک پرۆسێسەرێکی چالاک نییە، `0Z002` دەخاتەڕوو.
- `AND` / `OR` پەیڕەوی لۆژیکی سێ‌بەهای SQL لە کورتکردنەوەی جێبەجێکردندا دەکەن، بۆیە `false AND expr` هەڵسەنگاندنی `expr` ناکات.
- کاتێک دەچیتە ناو بلۆکێک، شوێنی گۆڕاوە ڕاگەیەنراوەکانی ئەو بلۆکە دەنوێنرێتەوە؛ لە بلۆکەکانی `DECLARE`ی ناو دوورگەدا، گۆڕاوەکان لە سەرەتای هەر دوورگەیەکدا بەتاڵن.
- تاجی `END` دەبێت لەگەڵ تاجی بلۆک یان دوورگەکەی خۆی بگونجێت؛ بلۆکە ناوچەپاڵەکان دەبێت بە خاڵ‌وێڵە کۆتایی بگەن.
- فانکشنێکی `RETURNS SETOF record` کە پارامەتری `OUT`ی هەیە، بە `RETURN NEXT;` ڕیز دەگەڕێنێتەوە؛ فانکشنێکی سکالەری کە پارامەتری `OUT`ی هەیە، کاتێک جێبەجێکردن دەگاتە کۆتایی، ڕیزی دەرچوون دەگەڕێنێتەوە.

## دیزاین

`PlSqlHost` traitێکی `!Send`ی بێ‌تێچووە؛ لایەنی بانگکەر بە دابەشکردنی ستاتیکی لەسەر یەک کۆر پەیوەندی پێوە دەکات. لێکدەرەوە تەنها دەقی SQL و پارامەتەرەکان دەنێرێت بۆ میواندار؛ بانگکردنی فانکشن و گۆڕینی جۆر لە ناو دەربڕینەکاندا هەر بەهۆی میواندارەوە ئەنجام دەدرێت، بۆیە ئەم چینە پشت بە دایرێکتۆر یان I/Oی جۆر نابەستێت.

`LoweredRoutine` خاڵی دەستپێکی جێگیرکراوە دوای نزمکردنەوەی دەرئەنجامی کۆمپایل بۆ `anydb_sql_vm`: ناوی ڕووتین و بلۆکی دەستپێکی ڤیرتوواڵی هاوبەش هەڵدەگرتێت، و `run` لەسەر کۆری بانگکراو بە مانای دەربڕینی PostgreSQL جێبەجێ دەکرێت. نوێنەرایەتیی کۆمپایلکراو دەتوانێت بەردەوام پەرە بسەنێت، لە کاتێکدا لایەنی بانگکەر تەنها پشت بەم واژۆیە تاکە دەبەستێت.

قووڵایی خاڵە گەشەکانی `EXCEPTION` بە `PlSqlHost::savepoint_depth` ئاشکرا دەکرێت؛ کاتێک قووڵایی لە سفر زیاترە، `TableStore` `kv_flush`ی ئومێدخوازانە دوا دەخات، بۆ ئەوەی ئەو کلیلانەی پێشتر هەڵگیراون نەکرێنەوە لە ناوخۆ.

کاشی فانکشنەکان بە OID یان هاشی دەقی سەرچاوە ئیندێکس دەکرێت و بە زنجیرەی پێچاوپێچکردنی ناوخۆیی لیستی LRU ڕادەگیرێت؛ گەڕان، بەرزکردنەوە و دەرکردن هەموویان `O(1)`ن.
