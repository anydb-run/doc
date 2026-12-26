# anydb_gen

SQL generator for PostgreSQL 19: deparses parsed ASTs and execution plans into valid SQL, and emits client-ready `EXPLAIN` output.

It addresses two needs: system functions and `pg_dump` require stable, reparseable definition text; pgAdmin 4's visual execution plans require strict PostgreSQL JSON fields.

## Deparsing

`deparse_sql` parses and normalizes a statement; `deparse_expr_sql` handles a single expression. Output is fully parenthesized, identifiers are quoted as needed, and built-in functions are qualified with `pg_catalog.` so semantics remain unchanged regardless of `search_path`. Array subqueries are emitted as `ARRAY(SELECT ...)`; `VALUES` as a FROM item is parenthesized. Clauses such as `ON CONFLICT ... WHERE`, `DO SELECT FOR ...`, `RETURNING WITH (OLD AS ..., NEW AS ...)`, `WITH`, target aliases, and `FOR UPDATE/SHARE` are all retained.

```rust
use anydb_gen::deparse_sql;

fn main() -> Result<(), anydb_gen::Error> {
  let sql = deparse_sql(
    "CREATE VIEW public.v AS SELECT a, b + 1 AS c FROM public.t WHERE a IS NOT NULL",
  )?;
  assert!(sql.contains("public"));
  Ok(())
}
```

Definitions for catalogs, constraints, and similar objects are generated from catalog metadata:

- `pg_get_expr`, `pg_get_viewdef`: re-emit stored expressions after parsing.
- `pg_get_indexdef`: supports either the full index or a single column.
- `pg_get_constraintdef`: covers `CHECK`, `NOT NULL`, and `NOT ENFORCED`.
- `pg_get_triggerdef`, `pg_get_functiondef`, `pg_get_ruledef`.
- `pg_get_partkeydef`, `pg_get_partbounddef`.
- `quote_ident`, `quote_literal`, `format_type`.

## Execution Plans

`explain` accepts a `PlanRef`, options, a name table, and a stats table, and outputs Text or JSON. The JSON fields match PostgreSQL 19, including `"Plan"`, `"Node Type"`, `"Actual Total Time"`, `"Shared Hit Blocks"`, and `"Plans"`; pgAdmin 4 can send `FORMAT JSON, ANALYZE` directly to render plans.

`ON CONFLICT` nodes emit the actual `"Conflict Resolution"` value (`NOTHING`, `UPDATE`, `SELECT`, or `SELECT FOR ...`); when a lock strength is specified, `"Conflict Lock Strength"` is included as well.

`MEMORY` reports node memory and planner memory; `SERIALIZE` reports serialization overhead; `SCAN` appends one whole-plan `ScanStats` summary at the plan root, printed as `request_cnt`, `key_scanned`, `byte_read`, and `cache_hit` in text output and as `RequestCount`, `KeyScanned`, `BytesRead`, and `CacheHit` in JSON.

Unsupported combinations return SQLSTATE `0A000` rather than being silently ignored; `FORMAT XML` and `FORMAT YAML` likewise return `0A000` for now.

```rust
use anydb_gen::{ExplainOption, explain};
use anydb_sql_dialect::PgDialect;

fn run(plan: &anydb_plan::PlanRef) -> Result<String, anydb_gen::Error> {
  let option_li = [
    (String::from("analyze"), String::from("true")),
    (String::from("format"), String::from("json")),
  ];
  let option = ExplainOption::from_option_li(&option_li)?;
  explain::<PgDialect>(plan, &option, &(), &(), None)
}
```
