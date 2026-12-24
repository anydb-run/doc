# anydb_pg_plpgsql

The PL/pgSQL compiler, interpreter, and exception sub-transaction engine for PostgreSQL 19.

It compiles `CREATE FUNCTION`, `CREATE PROCEDURE`, and anonymous `DO` blocks into an indexed intermediate representation (IR) that runs on the owning `hio` reactor; variable slots are numbered at compile time and read directly by index from `Vec<OwnedDatum>` at runtime, with no name lookup required.

## Usage

```rust
use anydb_base::OwnedDatum;
use anydb_pg_plpgsql::{CallCfg, compile_create, invoke_async, RetKind};
use anydb_sql_vm::RoutineHostSpi;

async fn run_example<H: RoutineHostSpi>(host: &mut H) -> Result<(), Box<dyn std::error::Error>> {
  let src = r#"
    CREATE FUNCTION add(a int, b int) RETURNS int LANGUAGE plpgsql AS $$
    BEGIN
      RETURN a + b;
    END;
    $$;
  "#;
  let func = compile_create(src)?;
  assert_eq!(func.ret, RetKind::Scalar);

  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke_async(&func, host, &args, CallCfg::nested()).await?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}
```

`RoutineHostSpi` receives prepared statements, cursors, savepoint boundaries and typed `HostOp` operations through `eval_host_op` and `exec_host_op`; the sample host above stands in for the session executor that wires those operations to storage and the catalog.

## Features

- Parameters and return values: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, scalar, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Control flow: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamic `EXECUTE ... USING`.
- Exception handling: entering a block with an `EXCEPTION` clause pushes an implicit savepoint; after a catch, only the writes and new pessimistic locks executed within that block are rolled back, local variables are preserved, the transaction remains usable (it does not enter the `25P02` state), and `GET STACKED DIAGNOSTICS` is populated.
- Transaction control: only a top-level non-atomic `CALL procedure()` permits `COMMIT`/`ROLLBACK`; explicit transactions, ordinary functions, triggers, and `EXCEPTION` blocks all return `2D000`. A `FOR rec IN SELECT` cursor that spans a `COMMIT` is materialized at the start of the loop.
- Routine entry points: `invoke_async`, `invoke_do_async` and `invoke_trigger_async` bind arguments, trigger records and `CallCfg` transaction mode before running the shared VM.

## Semantics

- `DECLARE ... CONSTANT` requires an initial value; assignment to a constant is rejected at compile time; writing `NULL` to a `NOT NULL` variable raises `22004`.
- `GET CURRENT DIAGNOSTICS` accepts only `ROW_COUNT`; `GET STACKED DIAGNOSTICS` accepts exception fields and raises `0Z002` when no active handler exists.
- `AND` / `OR` follow SQL three-valued logic with short-circuit evaluation, so `false AND expr` does not evaluate `expr`.
- Entering a block resets its declared variable slots; `DECLARE` blocks inside loops start each iteration with empty variables.
- An `END` label must match the label of its enclosing block or loop; nested blocks must be terminated with a semicolon.
- `RETURNS SETOF record` functions with `OUT` parameters return rows via `RETURN NEXT;`; scalar functions with `OUT` parameters return the output row when execution reaches the end.

## Design

Execution delegates asynchronously to `anydb_sql_vm::RoutineVm` and `RoutineHostSpi`, a `!Send` RPITIT trait dispatched statically within a single `hio` core. The host implements `eval_host_op` and `exec_host_op` for typed `HostOp` operations and owns statement, cursor and savepoint state, so this crate stays independent of the catalog and type I/O.

`CompiledFunction` is the immutable entry point: it stores the declared parameters, result shape and lowered `RoutineBlock`. `invoke_async` binds arguments and `CallCfg`, runs the block on the calling core with PostgreSQL expression semantics and projects the VM output into `CallResult`.

Compiled routines can be retained per core by the caller and invoked repeatedly; the crate itself does not own a function cache.
