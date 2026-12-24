# anydb_plpgsql

PostgreSQL 19 نىڭ PL/pgSQL تەرجىمە قىلىش ماشىنىسى، ئىجرا قىلىش ماشىنىسى ۋە ئىستىسنا تارماق مۇئامىلە ماتورى.

ئۇ `CREATE FUNCTION`، `CREATE PROCEDURE` ۋە نامسىز `DO` بلوكلىرىنى ئىندېكسلاشقان ئوتتۇرا ھالەت (IR) قىلىپ تەرجىمە قىلىدۇ؛ بۇ IR ئۆزىگە تەۋە `hio` رېئاكتورىدا ئىجرا قىلىنىدۇ؛ ئۆزگەرگۈچى ئورۇنلار تەرجىمە قىلىش مەزگىلىدە نومۇر بېرىلىدۇ، ئىجرا قىلىش مەزگىلىدە `Vec<OwnedDatum>` ئارقىلىق ئىندېكس بويىچە بىۋاسىتە ئوقۇلىدۇ، نام ئىزدەش ھاجەتسىز.

## ئىشلىتىش ئۇسۇلى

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

  // ھەر بىر يادروغا بىر كېش؛ مۇۋەپپەقىيەتلىك تېپىلغاندا تەرجىمە قىلىنىپ بولغان IR بىۋاسىتە قايتا ئىشلىتىلىدۇ.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// ئەمەلىي ئىجرا قىلغۇچى prepare/execute نى TiKV مۇئامىلىسى ۋە كاتالوگىغا ئۇلايدۇ.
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

## ئىقتىدار خۇسۇسىيەتلىرى

- پارامېتىر ۋە قايتۇرۇش قىممىتى: `IN`، `OUT`، `INOUT`، `VARIADIC`، `DEFAULT`، سكالار، `RETURNS TABLE`، `RETURNS SETOF`، `RETURN NEXT`، `RETURN QUERY`.
- كونترول ئېقىمى: `DECLARE ... BEGIN ... END`، `IF/ELSIF/ELSE`، `CASE`، `LOOP`، `WHILE`، `FOR i IN ...`، `FOR rec IN SELECT ...`، `EXIT`/`CONTINUE`، `RAISE`، ھەمدە دىنامىكىلىق `EXECUTE ... USING`.
- ئىستىسنا بىر تەرەپ قىلىش: `EXCEPTION` بار بلوكقا كىرگەندە يوشۇرۇن ساقلاش نۇقتىسى يوللىنىدۇ؛ تۇتۇلغاندىن كېيىن پەقەت شۇ بلوك ئىچىدە ئىجرا قىلىنغان يېزىش مەشغۇلاتلىرى ۋە يېڭى پېئىستىك قۇلۇللارلا قايتۇرۇلىدۇ، يەرلىك ئۆزگەرگۈچىلەر ساقلىنىپ قالىدۇ، مۇئامىلە ئىشلىتىشكە بولىدىغان ھالەتتە قالىدۇ (`25P02` ھالەتكە كىرمەيدۇ) ھەمدە `GET STACKED DIAGNOSTICS` تولدۇرۇلىدۇ.
- مۇئامىلە كونترول قىلىش: پەقەت ئەڭ يۇقىرى قاتلامدىكى ئاتومىك بولمىغان `CALL procedure()` گىلا `COMMIT`/`ROLLBACK` رىغبەت قىلىنىدۇ؛ ئاشكارا مۇئامىلە، ئادەتتىكى فۇنكسىيە، ترىگگېر ۋە `EXCEPTION` بلوكلىرىنىڭ ھەممىسى `2D000` قايتۇرىدۇ. `COMMIT` نى كېسىپ ئۆتىدىغان `FOR rec IN SELECT` كۇرسورى ئايلىنىشنىڭ بېشىدا ماتېرىياللىشىدۇ.
- `LANGUAGE sql` ئىچىگە سىڭدۈرۈپ تەھلىل قىلىش: `InlineEligibility` ئۆزگىرىشچانلىق، قايتا ھېسابلاش، `STRICT` ماسلىشى، `SECURITY DEFINER`، فۇنكسىيە دەرىجىلىك `SET` ۋە رېكۇرسىيەلىك چاقىرىش ھالقىسىنى تەكشۈرىدۇ.

## مەنىسى

- `DECLARE ... CONSTANT` چوقۇم دەسلەپكى قىممەتكە ئىگە بولۇشى كېرەك؛ تۇراقلىق قىممەتكە قىممەت تەييارلاش تەرجىمە قىلىش مەزگىلىدە رەت قىلىنىدۇ؛ `NOT NULL` ئۆزگەرگۈچىگە `NULL` يېزىش `22004` نى قوزغايدۇ.
- `GET CURRENT DIAGNOSTICS` پەقەت `ROW_COUNT` نىلا قوبۇل قىلىدۇ؛ `GET STACKED DIAGNOSTICS` ئىستىسنا مەيدانلىرىنى قوبۇل قىلىدۇ، ئاكتىۋ بولغان بىر تەرەپ قىلغۇچى بولمىسا `0Z002` چىقىرىدۇ.
- `AND` / `OR` SQL نىڭ ئۈچ قىممەتلىك لوگىكىسىغا ئەگىشىپ قىسقا ئايلىنىش ھېسابلاش ئېلىپ بارىدۇ، شۇڭا `false AND expr` دا `expr` ھېسابلىنمايدۇ.
- بلوكقا كىرگەندە ئۇنىڭ ئېلان قىلىنغان ئۆزگەرگۈچى ئورۇنلىرى قايتا قۇرۇلىدۇ؛ ئايلىنىش ئىچىدىكى `DECLARE` بلوكىنىڭ ئۆزگەرگۈچىلىرى ھەر بىر تەكرارلاشنىڭ بېشىدا بوش بولىدۇ.
- `END` بەلگىسى ئۆزى تەۋە بلوك ياكى ئايلىنىشنىڭ بەلگىسىگە ماس كېلىشى كېرەك؛ قاتلاملىق بلوكلار چېكىت بىلەن تۈگىشىشى كېرەك.
- `OUT` پارامېتىرى بار `RETURNS SETOF record` فۇنكسىيەسى `RETURN NEXT;` ئارقىلىق قۇر قايتۇرىدۇ؛ `OUT` پارامېتىرى بار سكالار فۇنكسىيە ئىجرا قىلىنىپ ئاخىرغا يەتكەندە چىقىرىش قۇرىنى قايتۇرىدۇ.

## لايىھە

`PlSqlHost` نۆل خەجىملىك `!Send` trait؛ چاقىرغۇچى تەرەپ بىر يادرو ئىچىدە ستاتىك ھالدا تارقىتىش ئارقىلىق ئۇزىتىدۇ. ئىجرا قىلىش ماشىنىسى پەقەت SQL ماتېرىيالى ۋە پارامېتىرلارنى ھوستقا ئۇزىتىدۇ، ئىپادىلەردىكى فۇنكسىيە چاقىرىشى ۋە تىپ ئۆزگەرتىشمۇ ھوست ئارقىلىق تاماملىنىدۇ، شۇڭا بۇ قاتلام كاتالوگ ياكى تىپ I/O سىغا تايانمايدۇ.

`LoweredRoutine` تەرجىمە قىلىش نەتىجىسىنى `anydb_sql_vm` گە تۆۋەنلىتىپ ھاسىل قىلىنغان مۇزلىتىلغان كىرىش نۇقتىسىدۇر: ئۇ روتىنا نامى ۋە ئورتاق ۋىرتۇئال ماشىنانىڭ كىرىش بلوكىنى ساقلايدۇ، `run` چاقىرۇلغان يادرودا PostgreSQL ئىپادە مەنىسى بويىچە ئىجرا قىلىنىدۇ. تەرجىمە قىلىش ھالىتى داۋاملىق تەرەققىي قىلالايدۇ، چاقىرغۇچى تەرەپ پەقەت مۇشۇ بىرلا ئىمزاغا تايىنىدۇ.

`EXCEPTION` نىڭ ساقلاش نۇقتىسى چوڭقۇرلۇقى `PlSqlHost::savepoint_depth` ئارقىلىق ئاشكارىلىنىدۇ؛ چوڭقۇرلۇق نۆلدىن چوڭ بولغاندا، `TableStore` ئوپتىمىستىك `kv_flush` نى كېچىكتۈرۈپ، ئاللىقاچان مەڭگۈتۈلگەن ئاچقۇچلارنىڭ يەرلىكتە چىقىرىۋېتىلىپ كېتىشىدىن ساقلىنىدۇ.

فۇنكسىيە كېشىسى OID ياكى مەنبە ماتېرىيالى ھېشى بويىچە ئىندېكسلىنىدۇ ۋە ھۇجۇمچان باغلانغان تىزىق ئارقىلىق LRU تىزىقى ساقلىنىدۇ؛ ئىزدەش، ئۈستۈنلۈككە كۆتۈرۈش ۋە چىقىرىۋېتىشنىڭ ھەممىسى `O(1)` دۇر.
