# anydb_parser

PostgreSQL 19 SQL frontend: a single-pass DFA lexer, a flat `AstArena`, and a recursive-descent parser.

Covers queries, DML, DDL, privilege, transaction, diagnostic statements, multi-organization extensions, and logical replication commands, with support for extended integer types from `i8` to `u128` and `$n` / `:name` parameters.

Identifiers and literals are borrowed directly from the source; keywords are classified via a compile-time `phf` table. Statement, expression, and clause nodes reside in a contiguous node pool, addressed by `StmtId`, `ExprAstId`, and `NodeList`; no individual node allocates a `Box` or a nested `Vec`.

## Usage

Parse a query and inspect CTEs and set operations:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Parse a recursive CTE
  let parsed = parse(
    "WITH RECURSIVE t(n) AS \
     (SELECT 1 UNION ALL SELECT n + 1 FROM t WHERE n < 5) \
     SELECT * FROM t",
  )?;
  let stmt = parsed.stmt(parsed.stmt_li[0]).as_select().unwrap();
  assert!(stmt.with.as_ref().unwrap().recursive);

  let Node::SetExpr(SetExpr::SetOp { all, .. }) = parsed.arena.node(stmt.body) else {
    unreachable!();
  };
  assert!(all);
  Ok(())
}
```

Parse DML and inspect conflict handling and `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Multi-row VALUES, ON CONFLICT, and RETURNING
  let parsed = parse(
    "INSERT INTO t (a, b) VALUES (1, 2), (3, 4) \
     ON CONFLICT (a) DO UPDATE SET b = excluded.b RETURNING *",
  )?;
  let Stmt::Insert(insert) = parsed.stmt(parsed.stmt_li[0]) else {
    unreachable!();
  };
  assert!(insert.on_conflict.is_some());
  assert!(!parsed.arena.list_slice(insert.returning_li).is_empty());
  Ok(())
}
```

Use `parse_expression` when parsing an expression only:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Extended types and named parameters
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Statement Coverage

Queries and data manipulation:

- `SELECT`: `WITH [RECURSIVE]`, set operations, grouping sets, windows, `ORDER BY`/`LIMIT`/`FETCH`, row locking, `FROM` functions, `WITH ORDINALITY`, and `ROWS FROM`.
- Vector operators `<->`, `<=>`, `<#>`, and `<+>` are parsed with generic operator precedence and can appear in target columns, `WHERE`, and `ORDER BY`.
- `INSERT`: multi-row `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` syntax gating: a missing `RETURNING`, a missing arbitration target, or a `RETURNING WITH` alias conflict all return `42601` at the parse stage; an explicit alias that conflicts with the default `old`/`new` on the other side also triggers an error when only one side is rewritten.
- `UPDATE`: `SET` assignment, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, join source, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/path/`PROGRAM`, query data source, and all option forms.

DDL and privileges:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, and session parameters set via `SET`/`SHOW`/`RESET` (e.g., `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Column constraints, table constraints, primary/foreign keys, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` with `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, and identity columns.
- `INDEX` with `UNIQUE`, `CONCURRENTLY`, and `INCLUDE`; partial indexes; and access methods (including the `vector_l2_ops`, `vector_cosine_ops`, and `vector_ip_ops` operator classes for `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (column list and `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: connection string, publication list, `REFRESH`, `ENABLE`/`DISABLE`, and options.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Row-level security: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Control and diagnostics:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` with `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, and `FORMAT` options, as well as `DO $$ ... $$`.
- Utility statements: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL statements not individually modeled (e.g., `REINDEX`) are retained as `Stmt::Generic` with their keyword and scope after passing parenthesis-matching validation; invalid statements starting with an unknown word or a number are rejected as errors.

The walsender text replication protocol is parsed through a dedicated entry point that bypasses the SQL lexer, covering `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, and `START_REPLICATION`.

## Interfaces

### Entry points

- `parse`: parses multiple `;`-delimited statements and returns a `Parsed` (containing an `AstArena` and a top-level `StmtId` list).
- `parse_with`: parses multiple statements according to `ParseOpt`; the recursion depth limit can be lowered.
- `parse_expression`: parses a single expression and returns the arena along with an `ExprAstId`.
- `parse_expression_with`: parses a single expression according to `ParseOpt`.
- `parse_replication_cmd`: parses a walsender replication command and returns a `ReplicationCmd`.
- `Lexer`: emits `Token`s one at a time.
- `lookup`: Queries the compile-time keyword table.

### Node pools

- `AstArena`: a single node pool and a child-node link pool; provides `push`, `push_expr`, `push_stmt`, and `push_list` methods.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` index handles; `Span` records a byte range.
- `NodeList`: a contiguous range of child nodes; `list_slice` and `list_iter` require no memory allocation.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, and `Generic`.

### Expressions

- `Expr`: column references, literals, parameters, unary/binary operators, `IS`-family predicates, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, type conversions, subscripts, field selection, function calls, `CASE`, arrays, row constructors, subqueries, `EXISTS`, `COLLATE`, `AT TIME ZONE`, and `DEFAULT`.
- `TypeName`: qualified names, type modifiers, array dimensions, and the resolved `SqlType`.

### Diagnostics

- `Error`: category, message, line number, column number, and byte offset; `sqlstate` returns `42601`, `54001`, or `22025`; `to_pg_diag` includes location information.
- If the nesting depth exceeds `ParseOpt::max_depth` (default 192; a zero value restores the default), it returns `stack depth limit exceeded`.

## Regression gating

The integration test loads all top-level test suites from `tool/pg_manifest.json` and parses each statement in `pg/src/test/regress/sql` one by one.

Only negative examples marked as errors in `expected` and fixture fragments that are never sent to the server (such as psql variable expansion (`:name`) and `\p`/`\r` query-buffer commands) are skipped. All other top-level statements must parse successfully, with zero failures.
