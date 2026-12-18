# anydb_plpgsql

The PL/pgSQL compiler, interpreter, and exception sub-transaction engine for PostgreSQL 19.

It compiles `CREATE FUNCTION`, `CREATE PROCEDURE`, and anonymous `DO` blocks into an indexed intermediate representation (IR) that runs on the owning `hio` reactor; variable slots are numbered at compile time and read directly by index from `Vec<OwnedDatum>` at runtime, with no name lookup required.

## Usage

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

  // One cache per core; on a hit, reuse the compiled IR directly.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// The actual executor wires prepare/execute to TiKV transactions and the catalog.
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

## Features

- Parameters and return values: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, scalar, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Control flow: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamic `EXECUTE ... USING`.
- Exception handling: entering a block with an `EXCEPTION` clause pushes an implicit savepoint; after a catch, only the writes and new pessimistic locks executed within that block are rolled back, local variables are preserved, the transaction remains usable (it does not enter the `25P02` state), and `GET STACKED DIAGNOSTICS` is populated.
- Transaction control: only a top-level non-atomic `CALL procedure()` permits `COMMIT`/`ROLLBACK`; explicit transactions, ordinary functions, triggers, and `EXCEPTION` blocks all return `2D000`. A `FOR rec IN SELECT` cursor that spans a `COMMIT` is materialized at the start of the loop.
- `LANGUAGE sql` inline analysis: `InlineEligibility` checks volatility, duplicate evaluation, `STRICT` alignment, `SECURITY DEFINER`, function-level `SET`, and recursive call cycles.

## Semantics

- `DECLARE ... CONSTANT` requires an initial value; assignment to a constant is rejected at compile time; writing `NULL` to a `NOT NULL` variable raises `22004`.
- `GET CURRENT DIAGNOSTICS` accepts only `ROW_COUNT`; `GET STACKED DIAGNOSTICS` accepts exception fields and raises `0Z002` when no active handler exists.
- `AND` / `OR` follow SQL three-valued logic with short-circuit evaluation, so `false AND expr` does not evaluate `expr`.
- Entering a block resets its declared variable slots; `DECLARE` blocks inside loops start each iteration with empty variables.
- An `END` label must match the label of its enclosing block or loop; nested blocks must be terminated with a semicolon.
- `RETURNS SETOF record` functions with `OUT` parameters return rows via `RETURN NEXT;`; scalar functions with `OUT` parameters return the output row when execution reaches the end.

## Design

`PlSqlHost` is a zero-overhead `!Send` trait passed by static dispatch within a single core. The interpreter passes only SQL text and parameters to the host, and function calls and type casts in expressions are also routed through the host, so this layer does not depend on the catalog or type I/O.

`LoweredRoutine` is the frozen entry point after lowering compiled output to `anydb_sql_vm`: it stores the routine name and the shared VM's entry block, and `run` executes on the calling core with PostgreSQL expression semantics. The compiled representation may continue to evolve while callers depend only on this single signature.

The savepoint depth of `EXCEPTION` is exposed via `PlSqlHost::savepoint_depth`; when the depth is greater than zero, `TableStore` defers the optimistic `kv_flush` to avoid making persisted keys unavailable for local pop.

The function cache is indexed by OID or source-text hash and maintains an LRU list via an intrusive linked list; lookup, promotion, and eviction are all `O(1)`.
