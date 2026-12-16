# anydb_plpgsql

PostgreSQL 19 ਦਾ PL/pgSQL ਕੰਪਾਈਲਰ, ਇੰਟਰਪ੍ਰਿਟਰ ਅਤੇ ਐਕਸੈਪਸ਼ਨ ਸਬ-ਟ੍ਰਾਂਜ਼ੈਕਸ਼ਨ ਇੰਜਨ।

ਇਹ `CREATE FUNCTION`, `CREATE PROCEDURE` ਅਤੇ ਅਨੋਨੀਮ `DO` ਬਲਾਕਾਂ ਨੂੰ ਇੰਡੈਕਸਡ IR ਵਿੱਚ ਕੰਪਾਈਲ ਕਰਦਾ ਹੈ, ਜੋ ਆਪਣੇ `hio` ਰੀਐਕਟਰ 'ਤੇ ਚੱਲਦਾ ਹੈ; ਵੇਰੀਏਬਲ ਸਲਾਟਸ ਕੰਪਾਈਲ-ਸਮੇਂ 'ਤੇ ਨੰਬਰ ਕੀਤੇ ਜਾਂਦੇ ਹਨ ਅਤੇ ਰਨਟਾਈਮ 'ਤੇ `Vec<OwnedDatum>` ਰਾਹੀਂ ਸਿੱਧੇ ਇੰਡੈਕਸ ਰਾਹੀਂ ਪੜ੍ਹੇ ਜਾਂਦੇ ਹਨ, ਨਾਮ ਖੋਜ ਤੋਂ ਬਿਨਾਂ।

## ਵਰਤੋਂ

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

  // ਹਰ ਕੋਰ ਲਈ ਇੱਕ ਕੈਸ਼; ਹਿੱਟ 'ਤੇ, ਕੰਪਾਈਲਡ IR ਸਿੱਧਾ ਮੁੜ-ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ।
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// ਅਸਲ ਈਕਜ਼ੀਊਟਰ prepare/execute ਨੂੰ TiKV ਟ੍ਰਾਂਜ਼ੈਕਸ਼ਨਾਂ ਅਤੇ ਕੈਟਲਾਗ ਨਾਲ ਜੋੜਦਾ ਹੈ।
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

## ਕਾਬਿਲਤਾਵਾਂ

- ਪੈਰਾਮੀਟਰ ਅਤੇ ਰਿਟਰਨ: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, ਸਕੇਲਰ, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`।
- ਕੰਟ੍ਰੋਲ ਫਲੋ: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, ਡਾਇਨਾਮਿਕ `EXECUTE ... USING`।
- ਐਕਸੈਪਸ਼ਨ: `EXCEPTION` ਨਾਲ ਇੱਕ ਬਲਾਕ ਵਿੱਚ ਜਾਣਾ ਇੱਕ ਅੰਤਰਰ੍ਰਿਹਿਤ ਸੇਵਪੌਇੰਟ ਢੱਲਦਾ ਹੈ; ਕੈਚ ਤੋਂ ਬਾਅਦ, ਸਿਰਫ਼ ਉਹ ਲੇਖ ਅਤੇ ਨਵੇਂ ਪੈਸੀਮਿਸਟਿਕ ਲਾਕਸ ਹੀ ਰੋਲਬੈਕ ਕੀਤੇ ਜਾਂਦੇ ਹਨ ਜੋ ਉਸ ਬਲਾਕ ਵਿੱਚ ਕੀਤੇ ਗਏ ਸਨ, ਲੋਕਲ ਵੇਰੀਏਬਲਸ ਸੰਭਾਲੇ ਜਾਂਦੇ ਹਨ, ਟ੍ਰਾਂਜ਼ੈਕਸ਼ਨ ਵਰਤੋਂਯੋਗ ਰਹਿੰਦੀ ਹੈ (`25P02` ਵਿੱਚ ਜਾਣ ਤੋਂ ਬਿਨਾਂ), ਅਤੇ `GET STACKED DIAGNOSTICS` ਭਰਿਆ ਜਾਂਦਾ ਹੈ।
- ਟਰਾਂਜ਼ੈਕਸ਼ਨ ਕੰਟਰੋਲ: ਸਿਰਫ਼ ਟਾਪ-ਲੈਵਲ ਨਾਨ-ਐਟੋਮਿਕ `CALL procedure()` ਹੀ `COMMIT`/`ROLLBACK` ਦੀ ਇਜਾਜ਼ਤ ਦਿੰਦਾ ਹੈ; ਵਿਸ਼ੇਸ਼ ਟਰਾਂਜ਼ੈਕਸ਼ਨ, ਆਮ ਫੰਕਸ਼ਨ, ਟਰਿੱਗਰ, ਅਤੇ `EXCEPTION` ਬਲਾਕ `2D000` ਰਿਟਰਨ ਕਰਦੇ ਹਨ। `COMMIT` ਨੂੰ ਪਾਰ ਕਰਦਾ `FOR rec IN SELECT` ਕਰਸਰ ਲੂਪ ਸ਼ੁਰੂ ਹੋਣ 'ਤੇ materialized ਹੁੰਦਾ ਹੈ।
- `LANGUAGE sql` ਇਨਲਾਈਨ ਵਿਸ਼ਲੇਸ਼ਣ: `InlineEligibility` volatility, repeated evaluation, `STRICT` alignment, `SECURITY DEFINER`, function-level `SET`, ਅਤੇ recursive call cycles ਦੀ ਜਾਂਚ ਕਰਦਾ ਹੈ।

## ਅਰਥਸ਼ਾਸਤਰ

- `DECLARE ... CONSTANT` ਦਾ ਕੋਈ ਸ਼ੁਰੂਆਤੀ ਮੁੱਲ ਹੋਣਾ ਲਾਜ਼ਮੀ ਹੈ; constant ਨੂੰ ਕੋਈ ਮੁੱਲ ਦੇਣਾ compile time 'ਤੇ ਰੱਦ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; `NOT NULL` ਭੇਦ ਨੂੰ `NULL` ਲਿਖਣ ਨਾਲ `22004` ਉੱਠਦਾ ਹੈ।
- `GET CURRENT DIAGNOSTICS` ਸਿਰਫ਼ `ROW_COUNT` ਹੀ ਕਬੂਲ ਕਰਦਾ ਹੈ; `GET STACKED DIAGNOSTICS` exception ਖੇਤਰਾਂ ਨੂੰ ਕਬੂਲ ਕਰਦਾ ਹੈ ਅਤੇ ਜਦੋਂ ਕੋਈ active handler ਨਾ ਹੋਵੇ ਤਾਂ `0Z002` ਉੱਠਾਉਂਦਾ ਹੈ।
- `AND` / `OR` SQL ਤਿੰਨ-ਮੁੱਲ logic ਅਨੁਸਾਰ short-circuit ਕਰਦੇ ਹਨ, ਇਸ ਲਈ `false AND expr` ਵਿੱਚ `expr` ਦੀ ਮੁਲਾਂਕਣ ਨਹੀਂ ਹੁੰਦੀ।
- ਕਿਸੇ block ਵਿੱਚ ਦਾਖਲ ਹੋਣ ਨਾਲ ਉਸਦੇ ਦੁਆਰਾ declare ਕੀਤੇ slots reset ਹੁੰਦੇ ਹਨ; loop ਦੇ ਅੰਦਰ `DECLARE` block ਹਰ iteration 'ਤੇ ਖਾਲੀ variables ਨਾਲ ਸ਼ੁਰੂ ਹੁੰਦਾ ਹੈ।
- `END` label ਉਸ block ਜਾਂ loop ਦੇ label ਨਾਲ ਮੇਲ ਖਾਂਦਾ ਹੋਣਾ ਲਾਜ਼ਮੀ ਹੈ; nested blocks ਸਿਰਫ਼ semicolon ਨਾਲ ਖਤਮ ਹੋਣੇ ਚਾਹੀਦੇ ਹਨ
- `OUT` ਪੈਰਾਮੀਟਰਾਂ ਵਾਲਾ `RETURNS SETOF record` ਫੰਕਸ਼ਨ ਕਤਾਰਾਂ ਨੂੰ `RETURN NEXT;` ਰਾਹੀਂ ਵਾਪਸ ਕਰਦਾ ਹੈ; `OUT` ਪੈਰਾਮੀਟਰਾਂ ਵਾਲਾ ਸਕੇਲਰ ਫੰਕਸ਼ਨ ਚਲਾਵੇ ਦੇ ਅੰਤ ਤੱਕ ਪਹੁੰਚਣ ’ਤੇ ਆਉਟਪੁੱਟ ਕਤਾਰ ਵਾਪਸ ਕਰਦਾ ਹੈ।

## ਡਿਜ਼ਾਈਨ

`PlSqlHost` ਇੱਕ ਜ਼ੀਰੋ-ਓਵਰਹੈੱਡ `!Send` ਟ੍ਰੇਟ ਹੈ; ਕਾਲਰ ਇਸਨੂੰ ਇੱਕੋ ਕੋਅਰ ਦੇ ਅੰਦਰ ਸਟੈਟਿਕ ਡਿਸਪੈਚ ਰਾਹੀਂ ਪਾਸ ਕਰਦੇ ਹਨ। ਇੰਟਰਪ੍ਰਿਟਰ ਹੋਸਟ ਨੂੰ ਕੇਵਲ SQL ਟੈਕਸਟ ਅਤੇ ਪੈਰਾਮੀਟਰ ਹੀ ਦਿੰਦਾ ਹੈ, ਅਤੇ ਐਕਸਪ੍ਰੈਸ਼ਨਾਂ ਵਿੱਚ ਫੰਕਸ਼ਨ ਕਾਲ ਅਤੇ ਟਾਈਪ ਰੂਪਾਂਤਰਨ ਵੀ ਹੋਸਟ ਰਾਹੀਂ ਹੀ ਹੁੰਦੇ ਹਨ, ਇਸ ਲਈ ਇਹ ਲੇਅਰ ਕੈਟਲਾਗਾਂ ਜਾਂ ਟਾਈਪ I/O ’ਤੇ ਨਿਰਭਰ ਨਹੀਂ ਕਰਦੀ।

`LoweredRoutine` ਕੰਪਾਈਲਡ ਆਉਟਪੁੱਟ ਨੂੰ `anydb_sql_vm` ਵਿੱਚ ਲੋਅਰ ਕਰਨ ਤੋਂ ਬਾਅਦ ਮਿਲਣ ਵਾਲਾ ਫ੍ਰੀਜ਼ ਕੀਤਾ ਐਂਟਰੀ ਪੁਆਇੰਟ ਹੈ: ਇਹ ਰੂਟੀਨ ਦਾ ਨਾਂ ਅਤੇ ਸਾਂਝੀ ਵਰਚੁਅਲ ਮਸ਼ੀਨ ਦਾ ਐਂਟਰੀ ਬਲਾਕ ਸਟੋਰ ਕਰਦਾ ਹੈ, ਅਤੇ `run` ਕਾਲ ਕਰਨ ਵਾਲੇ ਕੋਅਰ ’ਤੇ PostgreSQL ਐਕਸਪ੍ਰੈਸ਼ਨ ਸੈਮੈਂਟਿਕਸ ਨਾਲ ਚੱਲਦਾ ਹੈ। ਕੰਪਾਈਲੇਸ਼ਨ ਰਿਪ੍ਰੇਜ਼ੈਂਟੇਸ਼ਨ ਅੱਗੇ ਵੀ ਵਿਕਸਿਤ ਹੋ ਸਕਦੀ ਹੈ, ਜਦਕਿ ਕਾਲਰ ਕੇਵਲ ਇਸੇ ਇੱਕ ਸਿਗਨੇਚਰ ’ਤੇ ਨਿਰਭਰ ਰਹਿੰਦੇ ਹਨ।

`EXCEPTION` ਲਈ ਸੇਵਪੁਆਇੰਟ ਡੈਪਥ ਨੂੰ `PlSqlHost::savepoint_depth` ਰਾਹੀਂ ਉਪਲਬਧ ਕਰਵਾਇਆ ਜਾਂਦਾ ਹੈ; ਜਦੋਂ ਡੈਪਥ ਸਿਫ਼ਰ ਤੋਂ ਵੱਧ ਹੁੰਦੀ ਹੈ, ਤਾਂ `TableStore` ਔਪਟਿਮਿਸਟਿਕ `kv_flush` ਨੂੰ ਮੁਲਤਵੀ ਕਰਦਾ ਹੈ, ਤਾਂ ਜੋ ਪਹਿਲਾਂ ਹੀ ਪਰਸਿਸਟ ਕੀਤੀਆਂ ਕੀਜ਼ ਨੂੰ ਸਥਾਨਕ ਤੌਰ ’ਤੇ ਪੋਪ ਕਰਨਾ ਅਸੰਭਵ ਨਾ ਬਣੇ।

ਫੰਕਸ਼ਨ ਕੈਸ਼ ਨੂੰ OID ਜਾਂ ਸੋਰਸ-ਟੈਕਸਟ ਹੈਸ਼ ਦੇ ਆਧਾਰ ’ਤੇ ਇੰਡੈਕਸ ਕੀਤਾ ਜਾਂਦਾ ਹੈ ਅਤੇ ਇਹ ਇੱਕ ਇੰਟਰੂਸਿਵ ਲਿੰਕਡ ਲਿਸਟ ਰਾਹੀਂ LRU ਸੂਚੀ ਬਣਾਈ ਰੱਖਦਾ ਹੈ; ਲੁੱਕਅੱਪ, ਪ੍ਰਮੋਸ਼ਨ ਅਤੇ ਈਵਿਕਸ਼ਨ ਸਾਰੇ `O(1)` ਹਨ।
