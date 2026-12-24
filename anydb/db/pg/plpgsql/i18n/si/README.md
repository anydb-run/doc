# anydb_plpgsql

PostgreSQL 19 හි PL/pgSQL සංයෝජකය, අර්ථව්‍යාභාෂකය සහ අසාමාන්‍ය උප-කාන්ඩ්‍රක්ෂණ එන්ජිම.

එය `CREATE FUNCTION`, `CREATE PROCEDURE` සහ නාමරහිත `DO` බ්ලොක් අනුක්‍රමිත මධ්‍යන්‍ය නිරූපණයක් (IR) බවට සංයෝජනය කරයි; එ IR එය අයත් `hio` ප්‍රතිචාරකය මත ධාවනය වේ; විචල්‍ය ස්ලොට් සංයෝජනය අවදි අංකිත වන අතර, ධාවන කාලය `Vec<OwnedDatum>` මගින් ස්ථානාවාඩ් අනුව සෘජුවම කියවනු ලැබේ, නාම සොයා බැලීමක් අවශ්‍ය නොවේ.

## භාවිතය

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

  // කෝර් එකකට cache එකකි; hit වන විට සංයෝජිත IR නැවත භාවිතා කරයි.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// සැබෑ executor prepare/execute TiKV කාන්ඩ්‍රක්ෂණ සහ catalog මත සම්බන්ධ කරයි.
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

## ලක්ෂණ

- විචල්‍ය සහ ප්‍රතිපාදන අගයන්: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, ස්කාලර, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- පාලන ප්‍රවාහය: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, ගතික `EXECUTE ... USING`.
- අසාමාන්‍ය හසුරුවාම: `EXCEPTION` සහිත බ්ලොක් වක් වෙන විට implicit savepoint උසුලයි; අල්ලූ පසු, එම බ්ලොක් තුළ සිදු කරන ලිඛන ක්‍රියා සහ නව pessimistic lock පමණක් rollback කරන අතර, ස්ථානීය විචල්‍ය ආරක්ෂා කෙරේ, කාන්ඩ්‍රක්ෂණය භාවිතා කළ හැකි තත්ත්වයෙන් තබා ගනී (`25P02` තත්ත්වයට ඇතුළත් නොවේ), සහ `GET STACKED DIAGNOSTICS` populate වේ.
- කාන්ඩ්‍රක්ෂණ පාලනය: ඉහළම මට්ටමේ non-atomic `CALL procedure()` පමණක් `COMMIT`/`ROLLBACK` අවසර දෙයි; explicit කාන්ඩ්‍රක්ෂණ, සාමාන්‍ය ශ්‍රිත, trigger සහ `EXCEPTION` බ්ලොක් `2D000` ආපසු දෙයි. `COMMIT` හරහා `FOR rec IN SELECT` cursor චක්‍ර ආරම්භයේදී materialize වේ.
- `LANGUAGE sql` inline analysis: `InlineEligibility` volatility, duplicate evaluation, `STRICT` alignment, `SECURITY DEFINER`, function-level `SET` සහ recursive call cycles පරීක්ෂා කරයි.

## අර්ථමය

- `DECLARE ... CONSTANT` නිලයෙන්ම initial value එකක් තිබිය යුතුය; constant එකකට assignment සංයෝජනය අවදි ප්‍රතික්ෂේප වේ; `NOT NULL` විචල්‍යයකට `NULL` ලිවීම `22004` trigger කරයි.
- `GET CURRENT DIAGNOSTICS` `ROW_COUNT` පමණක් පිළිගනී; `GET STACKED DIAGNOSTICS` exception fields පිළිගනී, සහ active handler නොතිබේ නම් `0Z002` throw කරයි.
- `AND` / `OR` SQL three-valued logic අනුව short-circuit evaluation කරන අතර, එබැවින් `false AND expr` විට `expr` evaluation නොවේ.
- බ්ලොක් වැදෙන විට එහි ප්‍රකාශිත විචල්‍ය ස්ලොට් reset වේ; චක්‍රය තුළ `DECLARE` බ්ලොක් සෑම iteration ආරම්භයේදීම විචල්‍යන් හිස් වේ.
- `END` label එය අයත් බ්ලොක් හෝ චක්‍රයේ label එකට ගැලපිය යුතුය; nested බ්ලොක් semicolon එකකින් අවසන් විය යුතුය.
- `OUT` parameter සහිත `RETURNS SETOF record` ශ්‍රිත `RETURN NEXT;` මගින් rows ආපසු දෙයි; `OUT` parameter සහිත scalar ශ්‍රිත execution අවසානයට ළඟා වූ විට output row ආපසු දෙයි.

## සැලසුම

`PlSqlHost` zero-overhead `!Send` trait එකකි; caller single core තුළ static dispatch මගින් pass කරයි. Interpreter SQL text සහ parameters host ට පමණක් pass කරන අතර, expression තුළ function calls සහ type casts ද host හරහා සිදු වන බැවින්, එම තලය catalog හෝ type I/O ට dependent නොවේ.

`LoweredRoutine` සංයෝජන නිෂ්පාදන `anydb_sql_vm` ට lower කිරීමෙන් පසු frozen entry point එකකි: එය routine නාමය සහ shared VM entry block ගබඩා කරන අතර, `run` invocation core මත PostgreSQL expression semantics අනුව ඵලකාරී වේ. සංයෝජන නිරූපණය දිගටම evolve විය හැක, caller මෙම single signature එකකට පමණක් dependent වේ.

`EXCEPTION` savepoint depth `PlSqlHost::savepoint_depth` මගින් expose කරනු ලැබේ; depth ශුන්‍ය ට වැඩි විට, `TableStore` optimistic `kv_flush` delay කරයි, persisted keys place එකෙන් pop වීම වළක්වමින්.

ශ්‍රිත cache OID හෝ source text hash අනුව index කරන අතර, intrusive linked list මගින් LRU list එක maintain කරයි; lookup, promotion සහ eviction `O(1)` වේ.
