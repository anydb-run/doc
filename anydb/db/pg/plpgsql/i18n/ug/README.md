# anydb_plpgsql

PostgreSQL 19 نىڭ PL/pgSQL تەرجىمە قىلغۇچىسى، ئىجرا قىلغۇچىسى ۋە ئىستىسنا تارماق مەشغۇلات ماتورى.

ئۇ `CREATE FUNCTION`، `CREATE PROCEDURE` ۋە نامسىز `DO` بلوكلىرىنى ئىندېكسلىنىدىغان IR غا تەرجىمە قىلىپ، ئۇلارنى تەۋەككىل `hio` رېئاكسىيە توپىدا ئىجرا قىلىدۇ؛ ئۆزگەرگۈچى ئورۇنلار تەرجىمە قىلىش باسقۇچىدا نومۇر بېرىلىدۇ، ئىجرا ۋاقتىدا ئىسىم ئىزدەش ئېلىپ بېرىلمىغان ھالدا، بىۋاسىتە `Vec<OwnedDatum>` ئىندېكسى ئارقىلىق ئوقۇلىدۇ.

## ئىشلىتىش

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

  // ھەر بىر يادروغا بىر كېش؛ مۇۋەپپەقىيەتلىك تېپىلغاندىن كېيىن تەرجىمە قىلىنىپ بولغان IR بىۋاسىتە قايتا ئىشلىتىلىدۇ.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// ھەقىقىي ئىجرا قىلغۇچى prepare/execute نى TiKV مەشغۇلاتى ۋە كاتالوگىغا ئۇلايدۇ.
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

## ئىقتىدارلىرى

- پارامېتىر ۋە قايتۇرما قىممەت: `IN`، `OUT`، `INOUT`، `VARIADIC`، `DEFAULT`، سكالار، `RETURNS TABLE`، `RETURNS SETOF`، `RETURN NEXT`، `RETURN QUERY`.
- كونترول ئېقىمى: `DECLARE ... BEGIN ... END`، `IF/ELSIF/ELSE`، `CASE`، `LOOP`، `WHILE`، `FOR i IN ...`، `FOR rec IN SELECT ...`، `EXIT`/`CONTINUE`، `RAISE`، ھەمدە دىنامىكىلىق `EXECUTE ... USING`.
- ئىستىسنا: `EXCEPTION` بار بلوكقا كىرگەندە يوشۇرۇن ساقلاش نۇقتىسى قوشۇلىدۇ؛ تۇتۇۋېلىنغاندىن كېيىن پەقەت شۇ بلوك يازغان مەلۇمات ۋە يېڭى پېئىستىك قۇلۇللا ئارقا قايتۇرۇلىدۇ، يەرلىك ئۆزگەرگۈچىلەر ساقلىنىپ قالىدۇ ۋە مەشغۇلات قايتا ئىشلىتىلىشكە بولىدۇ (`25P02` غا كىرمەيدۇ)، شۇنداقلا `GET STACKED DIAGNOSTICS` تولدۇرۇلىدۇ.
- مەشغۇلات كونتروللىقى: پەقەت ئەڭ يۇقىرى قاتلامدىكى ئاتومىك بولمىغان `CALL procedure()` لا `COMMIT`/`ROLLBACK` قىلىشقا يول قويىدۇ؛ ئاشكارا مەشغۇلات، ئادەتتىكى فۇنكسىيە، ترىگگېر ۋە `EXCEPTION` بلوكى ئىچىدىن قايتقاندا `2D000` قايتۇرۇلىدۇ. `COMMIT` نى كېسىپ ئۆتىدىغان `FOR rec IN SELECT` كۇرسورى ئايلىنىشقا كىرگەندە ئاللىقاچان ماددىيلاشتۇرۇلغان بولىدۇ.
- `LANGUAGE sql` ئىچىگە سىڭدۈرۈپ تەھلىل قىلىش: `InlineEligibility` ئۆزگىرىشچانلىق، قايتا ھېسابلاش، `STRICT` ماسلىقى، `SECURITY DEFINER`، فۇنكسىيە دەرىجىلىك `SET` ۋە تەكرار چاقىرىش ھالقىسىنى تەكشۈرىدۇ.

## مەنىسى

- `DECLARE ... CONSTANT` چوقۇم دەسلەپكى قىممەت بىلەن بېرىلىشى كېرەك؛ ثابتقا قىممەت تەڭشەش تەرجىمە قىلىش باسقۇچىدىلا رەت قىلىنىدۇ؛ `NOT NULL` ئۆزگەرگۈچىگە `NULL` يازغاندا `22004` خاتالىقى چىقىرىلىدۇ.
- `GET CURRENT DIAGNOSTICS` پەقەت `ROW_COUNT` نىلا قوبۇل قىلىدۇ؛ `GET STACKED DIAGNOSTICS` ئىستىسنا مەيدانلىرىنى قوبۇل قىلىدۇ، ئەمما پائال بولغان بىرەر تۇتقۇچ بولمىسا `0Z002` خاتالىقى چىقىرىلىدۇ.
- `AND` / `OR` SQL نىڭ ئۈچ قىممەتلىك لوگىكىسى بويىچە قىسقا يولغا ئۆتىدۇ، شۇڭا `false AND expr` بولغاندا `expr` ھېسابلانمايدۇ.
- بلوكقا كىرگەندە شۇ بلوكتا ئېلان قىلىنغان ئورۇنلار قايتا قۇرۇلىدۇ؛ ئايلىنىش ئىچىدىكى `DECLARE` بلوكى ھەر بىر تەكرارلاشتا بوش ئۆزگەرگۈچىلەر بىلەن باشلىنىدۇ.
- `END` بەلگىسى بلوك ياكى ئايلىنىش بەلگىسى بىلەن ماس بولۇشى كېرەك، قاتلاملىق بلوكلار چوقۇم نۇقتىلىق ئۇچۇر بىلەن تۈگەيدۇ.
- `OUT` پارامېتىرى بار `RETURNS SETOF record` فۇنكسىيەسى `RETURN NEXT;` ئارقىلىق قۇر قايتۇرىدۇ؛ `OUT` پارامېتىرى بار سكالار فۇنكسىيە ئىجرا ئاخىرلاشقاندا چىقىرىش قۇرىنى قايتۇرىدۇ.

## لايىھە

`PlSqlHost` بولسا ھېچقانداق قوشۇمچە تەننەرخى يوق `!Send` trait؛ چاقىرغۇچى تەرەپ ئۇنى بىر يادرو ئىچىدە تۇراقلىق تارقىتىش ئارقىلىق يەتكۈزىدۇ. ئىجرا قىلغۇچى پەقەت SQL ماتېرىالى ۋە پارامېتىرلارنى ھوستقا تاپشۇرىدۇ، ئىپادىلەردىكى فۇنكسىيە چاقىرىشى ۋە تىپ ئايلاندۇرۇشمۇ ھوست ئارقىلىق ئىجرا قىلىنىدۇ، شۇڭا بۇ يەردە كاتالوگ ۋە تىپ I/O سىغا تايانمايدۇ.

`LoweredRoutine` تەرجىمە قىلىش نەتىجىسىنى `anydb_sql_vm` غا تۆۋەنلىتىپ، مۇزلىتىلغان كىرىش نۇقتىسىغا ئايلاندۇرىدۇ: ئۇ روتىتنىڭ ئىسمى ۋە ئورتاق ۋىرچۇئال ماشىنىنىڭ كىرىش بلوكىنى ساقلايدۇ، `run` بولسا PostgreSQL ئىپادە مەنىسى بويىچە چاقىرغۇچى يادرودا ئىجرا قىلىنىدۇ. تەرجىمە قىلىش نەتىجىسىنى داۋاملىق تەرەققىي قىلدۇرغىلى بولىدۇ، چاقىرغۇچى تەرەپ پەقەت مۇشۇ بىرلا ئىمزاغا تايىنىدۇ.

`EXCEPTION` نىڭ ساقلاش نۇقتىسى چوڭقۇرلۇقى `PlSqlHost::savepoint_depth` ئارقىلىق ئاشكارىلىنىدۇ؛ `TableStore` چوڭقۇرلۇق نۆلدىن چوڭ بولغاندا ئۈمىدۋار `kv_flush` نى كېچىكتۈرىدۇ، بۇ ئارقىلىق ئاللىقاچان دىسكىغا يېزىلغان ئاچقۇچلارنى يەرلىك ھالدا چىقىرىۋەتكىلى بولمايدىغان ئەھۋالدىن ساقلىنىدۇ.

فۇنكسىيە كېشىسى OID ياكى مەنبە ماتېرىيالىنىڭ خاشى بويىچە ئىندېكسلىنىدۇ ۋە ھۇجۇمچان باغلىنىشلىق تىزىم ئارقىلىق LRU باشقۇرۇلىدۇ؛ ئىزدەش، ئورنىنى يۇقىرى كۆتۈرۈش ۋە چىقىرىۋېتىشنىڭ ھەممىسى `O(1)` بولىدۇ.
