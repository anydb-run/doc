# anydb_plpgsql

PostgreSQL 19's PL/pgSQL compiler, interpreter, and exception sub-transaction engine.

It compiles `CREATE FUNCTION`, `CREATE PROCEDURE`, and anonymous `DO` blocks into indexed IR, which runs on the owning `hio` reactor; variable slots are numbered at compile time and read directly by index via `Vec<OwnedDatum>` at runtime, with no name lookup.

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

  // One cache per core; on a hit, the compiled IR is reused directly.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// The real executor wires prepare/execute to TiKV transactions and the catalog.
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

## Capabilities

- Parameters and returns: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, scalars, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Control flow: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamic `EXECUTE ... USING`.
- Exceptions: entering a block with `EXCEPTION` pushes an implicit savepoint; after a catch, only writes and new pessimistic locks made in that block are rolled back, local variables are preserved, the transaction remains usable (without entering `25P02`), and `GET STACKED DIAGNOSTICS` is populated.
- Transaction control: only top-level non-atomic `CALL procedure()` permits `COMMIT`/`ROLLBACK`; explicit transactions, ordinary functions, triggers, and `EXCEPTION` blocks return `2D000`. A `FOR rec IN SELECT` cursor that spans a `COMMIT` is materialized when the loop begins.
- `LANGUAGE sql` inline analysis: `InlineEligibility` checks volatility, repeated evaluation, `STRICT` alignment, `SECURITY DEFINER`, function-level `SET`, and recursive call cycles.

## Semantics

- `DECLARE ... CONSTANT` must have an initial value; assignment to a constant is rejected at compile time; writing `NULL` to a `NOT NULL` variable raises `22004`.
- `GET CURRENT DIAGNOSTICS` accepts only `ROW_COUNT`; `GET STACKED DIAGNOSTICS` accepts exception fields and raises `0Z002` when no active handler exists.
- `AND` / `OR` short-circuit per SQL three-valued logic, so `false AND expr` does not evaluate `expr`.
- Entering a block resets the slots it declared; a `DECLARE` block inside a loop starts with empty variables on each iteration.
- An `END` label must match the label of its block or loop; nested blocks must terminate with a semicolon.
- A `RETURNS SETOF record` function with `OUT` parameters returns rows via `RETURN NEXT;`; a scalar function with `OUT` parameters returns the output row when execution reaches the end.

## Design

`PlSqlHost` is a zero-overhead `!Send` trait; callers pass it via static dispatch within a single core. The interpreter hands only SQL text and parameters to the host, and function calls and type conversions in expressions also go through the host, so this layer does not depend on catalogs or type I/O.

`LoweredRoutine` is the frozen entry point after lowering compiled output into `anydb_sql_vm`: it stores the routine name and the entry block of the shared virtual machine, and `run` executes on the calling core with PostgreSQL expression semantics. The compilation representation can continue to evolve, while callers depend only on this one signature.

The savepoint depth for `EXCEPTION` is exposed via `PlSqlHost::savepoint_depth`; when the depth is greater than zero, `TableStore` defers optimistic `kv_flush` to avoid making already-persisted keys impossible to pop locally.

The function cache is indexed by OID or source-text hash and maintains an LRU list via an intrusive linked list; lookups, promotions, and evictions are all `O(1)`.
