# anydb_plpgsql

PostgreSQL 19 ਦਾ PL/pgSQL ਕੰਪਾਇਲਰ, ਇੰਟਰਪ੍ਰਿਟਰ ਅਤੇ ਐਕਸੈਪਸ਼ਨ ਸਬ-ਟ੍ਰਾਂਜੈਕਸ਼ਨ ਇੰਜਣ।

ਇਹ `CREATE FUNCTION`, `CREATE PROCEDURE` ਅਤੇ ਗੁਪਤ `DO` ਬਲਾਕਾਂ ਨੂੰ ਇੰਡੈਕਸ ਕੀਤੇ ਮੱਧਵਰਤੀ ਨਿਰੂਪਣ (IR) ਵਿੱਚ ਕੰਪਾਇਲ ਕਰਦਾ ਹੈ; ਇਹ IR ਸੰਬੰਧਿਤ `hio` ਰਿਐਕਟਰ ਉੱਤੇ ਚੱਲਦਾ ਹੈ; ਵੇਰੀਏਬਲ ਸਲਾਟਾਂ ਨੂੰ ਕੰਪਾਇਲ ਸਮੇਂ ਨੰਬਰ ਦਿੱਤੇ ਜਾਂਦੇ ਹਨ, ਅਤੇ ਰਨਟਾਈਮ ਉੱਤੇ ਉਨ੍ਹਾਂ ਨੂੰ `Vec<OwnedDatum>` ਰਾਹੀਂ ਸਿੱਧਾ ਇੰਡੈਕਸ ਅਨੁਸਾਰ ਪੜ੍ਹਿਆ ਜਾਂਦਾ ਹੈ, ਨਾਂ ਲੱਭਣ ਦੀ ਲੋੜ ਨਹੀਂ ਹੁੰਦੀ।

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

  // ਹਰ ਕੋਰ ਲਈ ਇੱਕ ਕੈਸ਼; ਮਿਲਣ ਉੱਤੇ ਪਹਿਲਾਂ ਤੋਂ ਕੰਪਾਇਲ ਕੀਤੇ IR ਨੂੰ ਸਿੱਧਾ ਮੁੜ ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ।
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// ਅਸਲ ਇੰਜੀਨ ਟੀਮ TiKV ਟ੍ਰਾਂਜੈਕਸ਼ਨਾਂ ਅਤੇ ਡਾਇਰੈਕਟਰੀ ਨਾਲ prepare/execute ਨੂੰ ਜੋੜਦੀ ਹੈ।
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

## ਵਿਸ਼ੇਸ਼ਤਾਵਾਂ

- ਪੈਰਾਮੀਟਰ ਅਤੇ ਰਿਟਰਨ ਮੁੱਲ: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, ਸਕੇਲਰ, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`।
- ਕੰਟ੍ਰੋਲ ਫਲੋ: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, ਡਾਇਨਾਮਿਕ `EXECUTE ... USING`।
- ਐਕਸੈਪਸ਼ਨ ਹੈਂਡਲਿੰਗ: `EXCEPTION` ਵਾਲੇ ਬਲਾਕ ਵਿੱਚ ਦਾਖ਼ਲ ਹੋਣ ਉੱਤੇ ਇੱਕ ਅੰਤਰਨਿਹਿਤ ਸੇਵਪੁਆਇੰਟ ਪੁਸ਼ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; ਫੜਨ ਤੋਂ ਬਾਅਦ, ਕੇਵਲ ਉਸ ਬਲਾਕ ਵਿੱਚ ਕੀਤੇ ਗਏ ਲਿਖਣ-ਕਾਰਜ ਅਤੇ ਨਵੇਂ ਪੈਸੀਵਿਸਟਿਕ ਲੌਕ ਹੀ ਰੋਲਬੈਕ ਹੁੰਦੇ ਹਨ, ਲੋਕਲ ਵੇਰੀਏਬਲ ਬਰਕਰਾਰ ਰਹਿੰਦੇ ਹਨ, ਟ੍ਰਾਂਜੈਕਸ਼ਨ ਉਪਲਬਧ ਰਹਿੰਦੀ ਹੈ (ਇਹ `25P02` ਸਥਿਤੀ ਵਿੱਚ ਨਹੀਂ ਜਾਂਦੀ), ਅਤੇ `GET STACKED DIAGNOSTICS` ਭਰਿਆ ਜਾਂਦਾ ਹੈ।
- ਟ੍ਰਾਂਜੈਕਸ਼ਨ ਨਿਯੰਤਰਣ: ਕੇਵਲ ਟਾਪ-ਲੈਵਲ ਗੈਰ-ਐਟਾਮਿਕ `CALL procedure()` ਹੀ `COMMIT`/`ROLLBACK` ਦੀ ਆਗਿਆ ਦਿੰਦਾ ਹੈ; ਐਕਸਪਲਿਸਿਟ ਟ੍ਰਾਂਜੈਕਸ਼ਨਾਂ, ਆਮ ਫੰਕਸ਼ਨਾਂ, ਟ੍ਰਿਗਰਾਂ ਅਤੇ `EXCEPTION` ਬਲਾਕਾਂ ਤੋਂ `2D000` ਵਾਪਸ ਆਉਂਦਾ ਹੈ। `COMMIT` ਨੂੰ ਪਾਰ ਕਰਨ ਵਾਲਾ `FOR rec IN SELECT` ਕਰਸਰ ਲੂਪ ਸ਼ੁਰੂ ਹੋਣ ਉੱਤੇ ਮੈਟਰੀਅਲਾਈਜ਼ ਹੋ ਜਾਂਦਾ ਹੈ।
- `LANGUAGE sql` ਇੰਲਾਈਨ ਵਿਸ਼ਲੇਸ਼ਣ: `InlineEligibility` ਵਿਭਿੰਨਤਾ, ਦੁਹਰਾ ਮੁੱਲ-ਨਿਰਧਾਰਣ, `STRICT` ਅਲਾਈਨਮੈਂਟ, `SECURITY DEFINER`, ਫੰਕਸ਼ਨ-ਲੈਵਲ `SET` ਅਤੇ ਰਿਕਰਸਿਵ ਕਾਲ ਚੱਕਰਾਂ ਦੀ ਜਾਂਚ ਕਰਦੀ ਹੈ।

## ਅਰਥਸ਼ਾਸਤਰ

- `DECLARE ... CONSTANT` ਦਾ ਮੁੱਲ ਪਹਿਲਾਂ ਤੋਂ ਨਿਰਧਾਰਤ ਹੋਣਾ ਲਾਜ਼ਮੀ ਹੈ; ਕੌਂਸਟੈਂਟ ਨੂੰ ਮੁੜ ਅਸਾਈਨ ਕਰਨਾ ਕੰਪਾਇਲ ਸਮੇਂ ਰੱਦ ਕਰ ਦਿੱਤਾ ਜਾਂਦਾ ਹੈ; `NOT NULL` ਵੇਰੀਏਬਲ ਵਿੱਚ `NULL` ਲਿਖਣ ਨਾਲ `22004` ਟ੍ਰਿਗਰ ਹੁੰਦਾ ਹੈ।
- `GET CURRENT DIAGNOSTICS` ਕੇਵਲ `ROW_COUNT` ਸਵੀਕਾਰ ਕਰਦਾ ਹੈ; `GET STACKED DIAGNOSTICS` ਐਕਸੈਪਸ਼ਨ ਫੀਲਡਾਂ ਸਵੀਕਾਰ ਕਰਦਾ ਹੈ, ਅਤੇ ਕੋਈ ਸਰਗਰਮ ਪ੍ਰੋਸੈਸਰ ਨਾ ਹੋਣ ਉੱਤੇ `0Z002` ਥਰੋ ਕਰਦਾ ਹੈ।
- `AND` / `OR` SQL ਦੇ ਤਿੰਨ-ਮੁੱਲ ਤਰਕ ਅਨੁਸਾਰ ਸ਼ਾਰਟ-ਸਰਕਿਟ ਮੁੱਲ-ਨਿਰਧਾਰਣ ਕਰਦੇ ਹਨ, ਇਸ ਲਈ `false AND expr` ਵਿੱਚ `expr` ਦਾ ਮੁੱਲ ਨਹੀਂ ਨਿਰਧਾਰਤ ਕੀਤਾ ਜਾਂਦਾ।
- ਬਲਾਕ ਵਿੱਚ ਦਾਖ਼ਲ ਹੋਣ ਉੱਤੇ ਉਸ ਵਿੱਚ ਘੋਸ਼ਿਤ ਵੇਰੀਏਬਲ ਸਲਾਟ ਰੀਸੈੱਟ ਹੋ ਜਾਂਦੇ ਹਨ; ਲੂਪ ਅੰਦਰਲੇ `DECLARE` ਬਲਾਕਾਂ ਦੇ ਵੇਰੀਏਬਲ ਹਰ ਇਟਰੇਸ਼ਨ ਦੀ ਸ਼ੁਰੂਆਤ ਵਿੱਚ ਖਾਲੀ ਹੁੰਦੇ ਹਨ।
- `END` ਲੇਬਲ ਨੂੰ ਆਪਣੇ ਬਲਾਕ ਜਾਂ ਲੂਪ ਦੇ ਲੇਬਲ ਨਾਲ ਮੇਲ ਖਾਣਾ ਲਾਜ਼ਮੀ ਹੈ; ਨੈਸਟ ਕੀਤੇ ਬਲਾਕਾਂ ਨੂੰ ਸੈਮੀਕੋਲਨ ਨਾਲ ਸਮਾਪਤ ਕਰਨਾ ਲਾਜ਼ਮੀ ਹੈ।
- `OUT` ਪੈਰਾਮੀਟਰਾਂ ਵਾਲਾ `RETURNS SETOF record` ਫੰਕਸ਼ਨ `RETURN NEXT;` ਰਾਹੀਂ ਰੋਅ ਵਾਪਸ ਕਰਦਾ ਹੈ; `OUT` ਪੈਰਾਮੀਟਰਾਂ ਵਾਲਾ ਸਕੇਲਰ ਫੰਕਸ਼ਨ ਆਪਣੇ ਅੰਤ ਤੱਕ ਪਹੁੰਚਣ ਉੱਤੇ ਆਉਟਪੁੱਟ ਰੋਅ ਵਾਪਸ ਕਰਦਾ ਹੈ।

## ਡਿਜ਼ਾਈਨ

`PlSqlHost` ਇੱਕ ਜ਼ੀਰੋ-ਓਵਰਹੈੱਡ `!Send` ਟ੍ਰੇਟ ਹੈ; ਕਾਲਰ ਇਸਨੂੰ ਇੱਕੋ ਕੋਰ ਅੰਦਰ ਸਟੈਟਿਕ ਡਿਸਪੈਚ ਰਾਹੀਂ ਪਾਸ ਕਰਦਾ ਹੈ। ਇੰਟਰਪ੍ਰਿਟਰ ਕੇਵਲ SQL ਟੈਕਸਟ ਅਤੇ ਪੈਰਾਮੀਟਰ ਹੋਸਟ ਨੂੰ ਪਾਸ ਕਰਦਾ ਹੈ; ਐਕਸਪ੍ਰੈਸ਼ਨਾਂ ਵਿੱਚ ਫੰਕਸ਼ਨ ਕਾਲਾਂ ਅਤੇ ਟਾਈਪ ਕਨਵਰਜ਼ਨ ਵੀ ਹੋਸਟ ਰਾਹੀਂ ਹੀ ਹੁੰਦੇ ਹਨ, ਇਸ ਲਈ ਇਹ ਪਰਤ ਡਾਇਰੈਕਟਰੀ ਜਾਂ ਟਾਈਪ I/O ਉੱਤੇ ਨਿਰਭਰ ਨਹੀਂ ਕਰਦੀ।

`LoweredRoutine` ਕੰਪਾਇਲ ਕੀਤੇ ਆਉਟਪੁੱਟ ਨੂੰ `anydb_sql_vm` ਤੱਕ ਲੋਅਰ ਕਰਨ ਤੋਂ ਬਾਅਦ ਮਿਲਣ ਵਾਲਾ ਫ੍ਰੀਜ਼ ਕੀਤਾ ਐਂਟਰੀ-ਪੁਆਇੰਟ ਹੈ: ਇਹ ਰੂਟੀਨ ਦਾ ਨਾਂ ਅਤੇ ਸਾਂਝੇ ਵਰਚੁਅਲ ਮਸ਼ੀਨ ਦਾ ਐਂਟਰੀ ਬਲਾਕ ਸਟੋਰ ਕਰਦਾ ਹੈ, ਅਤੇ `run` ਕਾਲ ਕਰਨ ਵਾਲੇ ਕੋਰ ਉੱਤੇ PostgreSQL ਐਕਸਪ੍ਰੈਸ਼ਨ ਸੈਮੈਂਟਿਕਸ ਨਾਲ ਨਿਰਧਾਰਣ ਕਰਦਾ ਹੈ। ਕੰਪਾਇਲ ਨਿਰੂਪਣ ਅੱਗੇ ਵਿਕਸਿਤ ਹੋ ਸਕਦਾ ਹੈ, ਜਦਕਿ ਕਾਲਰ ਕੇਵਲ ਇਸ ਇੱਕੋ ਸਿਗਨੇਚਰ ਉੱਤੇ ਨਿਰਭਰ ਰਹਿੰਦਾ ਹੈ।

`EXCEPTION` ਦੇ ਸੇਵਪੁਆਇੰਟ ਡੂੰਘਾਈ ਨੂੰ `PlSqlHost::savepoint_depth` ਰਾਹੀਂ ਉਜਾਗਰ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; ਜਦੋਂ ਡੂੰਘਾਈ ਸਿਫ਼ਰ ਤੋਂ ਵੱਧ ਹੋਵੇ, `TableStore` ਓਪਟਿਮਿਸਟਿਕ `kv_flush` ਨੂੰ ਮੁਲਤਵੀ ਕਰਦਾ ਹੈ, ਤਾਂ ਜੋ ਪਹਿਲਾਂ ਹੀ ਪਰਸਿਸਟ ਕੀਤੀਆਂ ਕੀਜ਼ ਨੂੰ ਲੋਕਲ ਤੌਰ ਉੱਤੇ ਪੁੱਲ ਕਰਨਾ ਅਸੰਭਵ ਨਾ ਬਣੇ।

ਫੰਕਸ਼ਨ ਕੈਸ਼ OID ਜਾਂ ਸੋਰਸ-ਟੈਕਸਟ ਹੈਸ਼ ਦੁਆਰਾ ਇੰਡੈਕਸ ਕੀਤਾ ਜਾਂਦਾ ਹੈ ਅਤੇ ਇੰਟਰੂਸਿਵ ਲਿੰਕਡ ਲਿਸਟ ਰਾਹੀਂ LRU ਸੂਚੀ ਰੱਖਦਾ ਹੈ; ਲੱਭਣ, ਉੱਚਾਈ ਅਤੇ ਹਟਾਉਣ—ਸਾਰੇ `O(1)` ਹਨ।
