# anydb_plpgsql

PostgreSQL 19 ਦਾ PL/pgSQL ਕੰਪਾਇਲਰ, ਇੰਟਰਪ੍ਰਿਟਰ ਅਤੇ ਐਕਸੈਪਸ਼ਨ ਸਬ-ਟ੍ਰਾਂਜੈਕਸ਼ਨ ਇੰਜਣ।

ਇਹ `CREATE FUNCTION`, `CREATE PROCEDURE` ਅਤੇ ਗੁਪਤ `DO` ਬਲਾਕਾਂ ਨੂੰ ਇੰਡੈਕਸ ਵਾਲੇ IR ਵਿੱਚ ਕੰਪਾਇਲ ਕਰਦਾ ਹੈ ਅਤੇ ਸੰਬੰਧਿਤ `hio` ਰੀਐਕਟਰ ਉੱਤੇ ਨਿਭਾਉਂਦਾ ਹੈ; ਵੇਰੀਏਬਲ ਸਲਾਟਾਂ ਨੂੰ ਕੰਪਾਇਲ ਸਮੇਂ ਨੰਬਰ ਦਿੱਤੇ ਜਾਂਦੇ ਹਨ ਅਤੇ ਰਨਟਾਈਮ ਉੱਤੇ ਸਿੱਧੇ `Vec<OwnedDatum>` ਇੰਡੈਕਸ ਰਾਹੀਂ ਪੜ੍ਹੇ ਜਾਂਦੇ ਹਨ, ਨਾਂ ਲੱਭਣ ਦੀ ਲੋੜ ਨਹੀਂ ਪੈਂਦੀ।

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

  // ਹਰ ਕੋਰ ਲਈ ਇੱਕ ਕੈਸ਼; ਹਿੱਟ ਹੋਣ ’ਤੇ ਪਹਿਲਾਂ ਤੋਂ ਕੰਪਾਇਲ ਕੀਤਾ IR ਸਿੱਧਾ ਮੁੜ ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ।
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// ਅਸਲ ਇੰਜੀਨ `prepare/execute` ਨੂੰ TiKV ਟ੍ਰਾਂਜੈਕਸ਼ਨ ਅਤੇ ਡਾਇਰੈਕਟਰੀ ਨਾਲ ਜੋੜਦਾ ਹੈ।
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

## ਸਮਰੱਥਾਵਾਂ

- ਪੈਰਾਮੀਟਰ ਅਤੇ ਰਿਟਰਨ: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, ਸਕੇਲਰ, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`।
- ਕੰਟਰੋਲ ਫਲੋ: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, ਡਾਇਨਾਮਿਕ `EXECUTE ... USING`।
- ਐਕਸੈਪਸ਼ਨ: `EXCEPTION` ਵਾਲੇ ਬਲਾਕ ਵਿੱਚ ਦਾਖ਼ਲ ਹੋਣ ’ਤੇ ਇੱਕ ਗੁਪਤ ਸੇਵਪੁਆਇੰਟ ਪੁਸ਼ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; ਕੈਚ ਕਰਨ ਤੋਂ ਬਾਅਦ ਸਿਰਫ਼ ਉਸ ਬਲਾਕ ਵਿੱਚ ਕੀਤੇ ਲਿਖਤਾਂ ਅਤੇ ਨਵੇਂ ਪੈਸੀਮਿਸਟਿਕ ਲੌਕਾਂ ਨੂੰ ਰੋਲਬੈਕ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, ਲੋਕਲ ਵੇਰੀਏਬਲ ਬਰਕਰਾਰ ਰਹਿੰਦੇ ਹਨ ਅਤੇ ਟ੍ਰਾਂਜੈਕਸ਼ਨ ਮੁੜ ਵਰਤੋਗਯੋਗ ਹੋ ਜਾਂਦੀ ਹੈ (`25P02` ਵਿੱਚ ਨਹੀਂ ਜਾਂਦੀ), ਨਾਲ ਹੀ `GET STACKED DIAGNOSTICS` ਭਰਿਆ ਜਾਂਦਾ ਹੈ।
- ਟ੍ਰਾਂਜੈਕਸ਼ਨ ਕੰਟਰੋਲ: ਸਿਰਫ਼ ਟਾਪ-ਲੈਵਲ ਗੈਰ-ਐਟਾਮਿਕ `CALL procedure()` ਹੀ `COMMIT`/`ROLLBACK` ਦੀ ਆਗਿਆ ਦਿੰਦਾ ਹੈ; ਐਕਸਪਲਿਸਿਟ ਟ੍ਰਾਂਜੈਕਸ਼ਨਾਂ, ਆਮ ਫੰਕਸ਼ਨਾਂ, ਟ੍ਰਿਗਰਾਂ ਅਤੇ `EXCEPTION` ਬਲਾਕਾਂ ਅੰਦਰੋਂ ਰਿਟਰਨ ਕਰਨ ’ਤੇ `2D000` ਮਿਲਦਾ ਹੈ। `COMMIT` ਨੂੰ ਪਾਰ ਕਰਨ ਵਾਲਾ `FOR rec IN SELECT` ਕਰਸਰ ਲੂਪ ਵਿੱਚ ਦਾਖ਼ਲ ਹੋਣ ਵੇਲੇ ਪਹਿਲਾਂ ਹੀ ਮੈਟਰੀਅਲਾਈਜ਼ ਹੋ ਚੁੱਕਾ ਹੁੰਦਾ ਹੈ।
- `LANGUAGE sql` ਇਨਲਾਈਨ ਵਿਸ਼ਲੇਸ਼ਣ: `InlineEligibility` ਵਿਭਿੰਨਤਾ, ਦੁਹਰੀ ਗਣਨਾ, `STRICT` ਅਲਾਈਨਮੈਂਟ, `SECURITY DEFINER`, ਫੰਕਸ਼ਨ-ਲੈਵਲ `SET` ਅਤੇ ਰਿਕਰਸਿਵ ਕਾਲ ਲੂਪਾਂ ਦੀ ਜਾਂਚ ਕਰਦਾ ਹੈ।

## ਸਿਧਾਂਤ

- `DECLARE ... CONSTANT` ਲਈ ਆਰੰਭਿਕ ਮੁੱਲ ਲਾਜ਼ਮੀ ਹੈ; ਕੌਂਸਟੈਂਟ ਨੂੰ ਮੁੱਲ ਦੇਣ ਦੀ ਕੋਸ਼ਿਸ਼ ਕੰਪਾਇਲ ਸਮੇਂ ਰੱਦ ਕਰ ਦਿੱਤੀ ਜਾਂਦੀ ਹੈ; `NOT NULL` ਵੇਰੀਏਬਲ ਵਿੱਚ `NULL` ਲਿਖਣ ’ਤੇ `22004` ਮਿਲਦਾ ਹੈ।
- `GET CURRENT DIAGNOSTICS` ਸਿਰਫ਼ `ROW_COUNT` ਸਵੀਕਾਰ ਕਰਦਾ ਹੈ; `GET STACKED DIAGNOSTICS` ਐਕਸੈਪਸ਼ਨ ਫੀਲਡਾਂ ਸਵੀਕਾਰ ਕਰਦਾ ਹੈ ਅਤੇ ਕੋਈ ਸਰਗਰਮ ਪ੍ਰੋਸੈਸਰ ਨਾ ਹੋਣ ’ਤੇ `0Z002` ਮਿਲਦਾ ਹੈ।
- `AND` / `OR` SQL ਦੇ ਤਿੰਨ-ਮੁੱਲ ਤਰਕ ਅਨੁਸਾਰ ਸ਼ਾਰਟ-ਸਰਕਿਟ ਹੁੰਦੇ ਹਨ, ਇਸ ਲਈ `false AND expr` ਵਿੱਚ `expr` ਦਾ ਮੁੱਲ ਨਹੀਂ ਲਿਆ ਜਾਂਦਾ।
- ਬਲਾਕ ਵਿੱਚ ਦਾਖ਼ਲ ਹੋਣ ’ਤੇ ਉਸ ਬਲਾਕ ਵਿੱਚ ਘੋਸ਼ਿਤ ਸਲਾਟ ਰੀਸੈੱਟ ਹੋ ਜਾਂਦੇ ਹਨ; ਲੂਪ ਅੰਦਰਲੇ `DECLARE` ਬਲਾਕ ਦਾ ਹਰ ਇਟਰੇਸ਼ਨ ਖਾਲੀ ਵੇਰੀਏਬਲਾਂ ਨਾਲ ਸ਼ੁਰੂ ਹੁੰਦਾ ਹੈ।
- `END` ਲੇਬਲ ਬਲਾਕ ਜਾਂ ਲੂਪ ਦੇ ਲੇਬਲ ਨਾਲ ਮੇਲ ਖਾਣਾ ਲਾਜ਼ਮੀ ਹੈ ਅਤੇ ਨੈਸਟ ਕੀਤੇ ਬਲਾਕਾਂ ਨੂੰ ਸੈਮੀਕੋਲਨ ਨਾਲ ਸਮਾਪਤ ਕਰਨਾ ਲਾਜ਼ਮੀ ਹੈ।
- `OUT` ਪੈਰਾਮੀਟਰਾਂ ਵਾਲਾ `RETURNS SETOF record` ਫੰਕਸ਼ਨ `RETURN NEXT;` ਰਾਹੀਂ ਰੋਅ ਵਾਪਸ ਕਰਦਾ ਹੈ; `OUT` ਪੈਰਾਮੀਟਰਾਂ ਵਾਲਾ ਸਕੇਲਰ ਫੰਕਸ਼ਨ ਅੰਤ ਤੱਕ ਪਹੁੰਚਣ ’ਤੇ ਆਉਟਪੁੱਟ ਰੋਅ ਵਾਪਸ ਕਰਦਾ ਹੈ।

## ਡਿਜ਼ਾਈਨ

`PlSqlHost` ਇੱਕ ਜ਼ੀਰੋ-ਓਵਰਹੈੱਡ `!Send` ਟ੍ਰੇਟ ਹੈ; ਕਾਲਰ ਇਸਨੂੰ ਇੱਕੋ ਕੋਰ ਅੰਦਰ ਸਟੈਟਿਕ ਡਿਸਪੈਚ ਰਾਹੀਂ ਪਾਸ ਕਰਦਾ ਹੈ। ਇੰਟਰਪ੍ਰਿਟਰ ਸਿਰਫ਼ SQL ਟੈਕਸਟ ਅਤੇ ਪੈਰਾਮੀਟਰ ਹੋਸਟ ਨੂੰ ਦਿੰਦਾ ਹੈ; ਐਕਸਪ੍ਰੈਸ਼ਨਾਂ ਵਿੱਚ ਫੰਕਸ਼ਨ ਕਾਲਾਂ ਅਤੇ ਟਾਈਪ ਕਨਵਰਜ਼ਨ ਵੀ ਹੋਸਟ ਰਾਹੀਂ ਹੀ ਚੱਲਦੇ ਹਨ, ਇਸ ਲਈ ਇੱਥੇ ਡਾਇਰੈਕਟਰੀ ਜਾਂ ਟਾਈਪ I/O ਉੱਤੇ ਨਿਰਭਰਤਾ ਨਹੀਂ ਹੈ।

`LoweredRoutine` ਕੰਪਾਇਲ ਆਉਟਪੁੱਟ ਨੂੰ `anydb_sql_vm` ਤੱਕ ਘਟਾਉਣ ਵਾਲਾ ਇੱਕ ਫ੍ਰੀਜ਼ ਕੀਤਾ ਐਂਟਰੀ ਪੁਆਇੰਟ ਹੈ: ਇਹ ਰੂਟੀਨ ਦਾ ਨਾਂ ਅਤੇ ਸਾਂਝੇ ਵਰਚੁਅਲ ਮਸ਼ੀਨ ਦਾ ਐਂਟਰੀ ਬਲਾਕ ਸੰਭਾਲਦਾ ਹੈ, ਅਤੇ `run` PostgreSQL ਐਕਸਪ੍ਰੈਸ਼ਨ ਸਿਧਾਂਤ ਅਨੁਸਾਰ ਕਾਲ ਕਰਨ ਵਾਲੇ ਕੋਰ ਉੱਤੇ ਨਿਭਾਉਂਦਾ ਹੈ। ਕੰਪਾਇਲ ਰਿਪ੍ਰੇਜ਼ੈਂਟੇਸ਼ਨ ਨੂੰ ਅੱਗੇ ਵਿਕਸਿਤ ਕੀਤਾ ਜਾ ਸਕਦਾ ਹੈ; ਕਾਲਰ ਸਿਰਫ਼ ਇਸੇ ਸਿਗਨੇਚਰ ਉੱਤੇ ਨਿਰਭਰ ਕਰਦਾ ਹੈ।

`EXCEPTION` ਦੇ ਸੇਵਪੁਆਇੰਟ ਡੂੰਘਾਈ ਨੂੰ `PlSqlHost::savepoint_depth` ਰਾਹੀਂ ਉਜਾਗਰ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; ਡੂੰਘਾਈ ਸਿਫ਼ਰ ਤੋਂ ਵੱਧ ਹੋਣ ’ਤੇ `TableStore` ਆਪਟੀਮਿਸਟਿਕ `kv_flush` ਨੂੰ ਮੁਲਤਵੀ ਕਰਦਾ ਹੈ, ਤਾਂ ਜੋ ਪਹਿਲਾਂ ਹੀ ਡਿਸਕ ਉੱਤੇ ਲਿਖੇ ਕੀਜ਼ ਸਥਾਨਕ ਤੌਰ ’ਤੇ ਪੁੱਲ ਨਾ ਹੋ ਸਕਣ।

ਫੰਕਸ਼ਨ ਕੈਸ਼ ਨੂੰ OID ਜਾਂ ਸੋਰਸ-ਟੈਕਸਟ ਹੈਸ਼ ਦੇ ਆਧਾਰ ’ਤੇ ਇੰਡੈਕਸ ਕੀਤਾ ਜਾਂਦਾ ਹੈ ਅਤੇ ਇੰਟਰੂਸਿਵ ਲਿੰਕਡ ਲਿਸਟ ਰਾਹੀਂ LRU ਸੰਭਾਲਿਆ ਜਾਂਦਾ ਹੈ; ਲੱਭਣਾ, ਅੱਪਗ੍ਰੇਡ ਕਰਨਾ ਅਤੇ ਐਵਿਕਟ ਕਰਨਾ ਸਾਰੇ `O(1)` ਹਨ।
