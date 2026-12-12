# anydb_plpgsql

کۆمپایلەر، لێکدەرەوە و بزوێنەری ژێر-مامەڵەی هەڵدانەوەی PL/pgSQL لە PostgreSQL 19.

ئەمە `CREATE FUNCTION` و `CREATE PROCEDURE` و بلۆکە بێ‌ناوی `DO` کۆمپایل دەکات بۆ IRی هەستنیشاندراو و لەسەر ڕیاکتۆری `hio`ی سەر بە خۆی جێبەجێیان دەکات؛ خانەکانی گۆڕاو لە کاتی کۆمپایلکردندا ژمارەدار دەکرێن و لە کاتی جێبەجێکردندا بە ڕاستەوخۆ بە نیشاندەری `Vec<OwnedDatum>` دەخوێندرێنەوە، بێ ئەوەی گەڕان بە ناو ناوەکاندا بکرێت.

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

  // بۆ هەر ناوکێک کاشێک هەیە؛ دوای دۆزینەوە لە کاشدا، IRی کۆمپایلکراو ڕاستەوخۆ دووبارە بەکار دەهێنرێتەوە.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// جێبەجێکەری ڕاستەقینە prepare/execute بە مامەڵە و کاتەلۆگی TiKVەوە دەبەستێتەوە.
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

- پارامەتر و گەڕاندنەوە: `IN`، `OUT`، `INOUT`، `VARIADIC`، `DEFAULT`، سکالەر، `RETURNS TABLE`، `RETURNS SETOF`، `RETURN NEXT`، `RETURN QUERY`.
- ڕەوتی کۆنترۆڵ: `DECLARE ... BEGIN ... END`، `IF/ELSIF/ELSE`، `CASE`، `LOOP`، `WHILE`، `FOR i IN ...`، `FOR rec IN SELECT ...`، `EXIT`/`CONTINUE`، `RAISE`، و `EXECUTE ... USING`ی دینامیکی.
- هەڵدانەوە: کاتێک بلۆکێکی `EXCEPTION`دار دەکرێتەوە، خاڵێکی پاراستنی شاراوە زیاد دەکرێت؛ دوای گرتنی هەڵدانەوە، تەنها ئەو نووسینانە و قوفڵە پێشگیرانە نوێیانەی بلۆکەکە پاشەکشە دەکرێن، گۆڕاوە ناوخۆییەکان دەمێننەوە و مامەڵەکە دووبارە بەکارهێنان‌پذیر دەبێتەوە (بێ ئەوەی بچێتە دۆخی `25P02`)، هەروەها `GET STACKED DIAGNOSTICS` پڕ دەکرێتەوە.
- کۆنترۆڵی مامەڵە: تەنها `CALL procedure()`ی ئاستی سەرەوەی نا-ئەتۆمی ڕێگەی بە `COMMIT`/`ROLLBACK` دەدات؛ لە مامەڵەی ڕوون، فانکشنی ئاسایی، تریگەر و ناو بلۆکی `EXCEPTION`دا، گەڕاندنەوە `2D000` دەدات. کورسێکی `FOR rec IN SELECT` کە لە `COMMIT`ێکدا تێدەپەڕێت، کاتێک دەچێتە ناو لووپەکەوە پێشتر ماددی کراوە.
- شیکاری ناوخۆیی `LANGUAGE sql`: `InlineEligibility` گۆڕاویی، دووبارە هەڵسەنگاندن، هاوتایی `STRICT`، `SECURITY DEFINER`، `SET`ی ئاستی فانکشن و بازنەی بانگکردنی ڕیکەرسیڤ دەپشکنێت.

## مانا

- `DECLARE ... CONSTANT` دەبێت بە بەهای سەرەتایی بێت؛ دانانی بەها بەسەر کۆنستانتدا لە کاتی کۆمپایلکردندا ڕەت دەکرێتەوە؛ نووسینی `NULL` بۆ گۆڕاوێکی `NOT NULL` هەڵەی `22004` دەدات.
- `GET CURRENT DIAGNOSTICS` تەنها `ROW_COUNT` قبوڵ دەکات؛ `GET STACKED DIAGNOSTICS` مەیدانەکانی هەڵدانەوە قبوڵ دەکات و کاتێک پرۆسێسەرێکی چالاک نییە هەڵەی `0Z002` دەدات.
- `AND` / `OR` بەپێی لۆژیکی سێ‌بەهای SQL کورت‌ڕەوت دەکەن؛ بۆیە `false AND expr` هەرگیز `expr` هەڵناستێنێت.
- کاتێک بلۆکێک دەکرێتەوە، خانە دیاریکراوەکانی ئەو بلۆکە دەنوێنرێنەوە؛ بلۆکە `DECLARE`دارەکانی ناو لووپەکە هەر جارێک لە گۆڕاوی بەتاڵەوە دەست پێ دەکەن.
- تیپی `END` دەبێت لەگەڵ تیپی بلۆک یان لووپەکە یەکسان بێت، و بلۆکە ناوچەپاڵکراوەکان دەبێت بە خاڵ‌وێڵە کۆتاییان بێت.
- فانکشنێکی `RETURNS SETOF record` کە پارامەتری `OUT`ی هەیە، بە `RETURN NEXT;` ڕیز دەگەڕێنێتەوە؛ فانکشنێکی سکالەر کە پارامەتری `OUT`ی هەیە، کاتێک دەگاتە کۆتایی جێبەجێکردن ڕیزی دەرچوون دەگەڕێنێتەوە.

## دیزاین

`PlSqlHost` traitێکی `!Send`ی بێ‌تێچووە و لای بانگکەر بە دابەشکردنی ستاتیکی لەسەر یەک ناوک پێشکەش دەکرێت. لێکدەرەوە تەنها دەقی SQL و پارامەتەرەکان دەسپێرێت بە میزبان؛ بانگکردنی فانکشن و گۆڕینی جۆر لە ناو دەربڕینەکاندا هەر بە میزباندا تێدەپەڕن، بۆیە لێرە پشت بە کاتەلۆگ و I/Oی جۆر ناکات.

`LoweredRoutine` خاڵی دەستپێکی جێگیرکراوەی بەرهەمی کۆمپایلکردنە کە بۆ `anydb_sql_vm` کەم‌ڕەهەند کراوە: ناوی ڕووتین و بلۆکی دەستپێکی مەشینی مەجازیی هاوبەش دەپارێزێت، و `run` بەپێی مانای دەربڕینی PostgreSQL لەسەر ناوکی بانگکەر جێبەجێ دەکرێت. نوێنەرایەتیی کۆمپایلکردن دەتوانێت بەردەوام پەرە بسەنێت و لای بانگکەر تەنها پشت بەم یەک واژۆیە دەبەستێت.

قووڵایی خاڵە پارێزراوەکانی `EXCEPTION` لە ڕێگەی `PlSqlHost::savepoint_depth`ەوە ئاشکرا دەکرێت؛ `TableStore` کاتێک قووڵایی لە سفر زیاترە، `kv_flush`ی ئومێدخوازانە دوا دەخات، بۆ ئەوەی کلیلە دیسک‌نوسراوەکان نەکرێنە دەرەوە بە شێوەی ناوخۆیی.

کاشی فانکشنەکان بە OID یان هاشی دەقی سەرچاوە هەستنیشاندەکرێن و بە زنجیرەی پێچاوپێچکراوی ناوخۆیی LRU بەڕێوە دەبرێت؛ دۆزینەوە، بەرزکردنەوە و لابردن هەموویان `O(1)`ن.
