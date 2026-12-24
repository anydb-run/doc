# anydb_parser

PostgreSQL 19 SQL ਫਰੰਟ-ਐਂਡ: ਸਿੰਗਲ-ਪਾਸ DFA ਲੈਕਸਰ, ਫਲੈਟ `AstArena` ਅਤੇ ਰਿਕਰਸਿਵ ਡਾਊਨ ਪਾਰਸਰ।

ਕਵਰੇਜ: ਪ੍ਰਸ਼ਨ, DML, DDL, ਅਧਿਕਾਰ, ਲੈਣਦੇਣ, ਵਿਕਰਮ ਕਥਨ, ਬਹੁ-ਸੰਗਠਨ ਵਿਸਥਾਰ ਅਤੇ ਲੌਜੀਕਲ ਰਿਪਲੀਕੇਸ਼ਨ ਕਮਾਂਡਸ; `i8` ਤੋਂ `u128` ਤੱਕ ਦੇ ਵਿਸਥਾਰਿਤ ਪੂਰਨ ਅੰਕ ਤਰ੍ਹਾਂ ਅਤੇ `$n` / `:name` ਪੈਰਾਮੀਟਰ ਦਾ ਸਮਰਥਨ।

ਪਛਾਣਕ ਅਤੇ ਲਿਟਰਲ ਸੋਸ਼ ਸਿੱਧਾ ਸੋਸ ਸਰੋਤ ਤੋਂ ਭਾਜੌਦੇ ਹਨ; ਕੁੰਜੀ ਸ਼ਬਦ ਕੰਪਾਈਲ-ਸਮੇਂ `phf` ਟੇਬਲ ਦੁਆਰਾ ਵਰਗੀਕ੍ਰਿਤ ਹੁੰਦੇ ਹਨ। ਕਥਨ, ਸਮੀਕਰਨ ਅਤੇ ਕਲਾਜ਼ ਨੋਡ ਇੱਕ ਲਗਾਤਾਰ ਨੋਡ ਪੂਲ ਵਿੱਚ ਰਹਿੰਦੇ ਹਨ, `StmtId`, `ExprAstId` ਅਤੇ `NodeList` ਰਾਹੀਂ ਪਤਾ ਕੀਤੇ ਜਾਂਦੇ ਹਨ; ਇੱਕਲਾ ਨੋਡ `Box` ਜਾਂ ਨੈਸਟਿਡ `Vec` ਨਹੀਂ ਵੰਡਦਾ।

## ਵਰਤੋਂ

ਪ੍ਰਸ਼ਨ ਪਾਰਸ ਕਰੋ ਅਤੇ CTE ਅਤੇ ਸੈਟ ਆਪਰੇਸ਼ਨਾਂ ਦੀ ਜਾਂਚ ਕਰੋ:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // ਰਿਕੁਰਸਿਵ CTE ਦਾ ਪਰਸ ਕਰੋ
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

DML ਪਾਰਸ ਕਰੋ ਅਤੇ ਕਨਫਲਿਕਟ ਹੈਂਡਲਿੰਗ ਅਤੇ `RETURNING` ਦੀ ਜਾਂਚ ਕਰੋ:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // ਬਹੁ-ਪੰਜਿਤ VALUES, ON CONFLICT ਅਤੇ RETURNING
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

ਸਿਰਫ਼ ਸਮੀਕਰਨ ਪਾਰਸ ਕਰਨ ਲਈ `parse_expression` ਵਰਤੋਂ:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // ਵਿਸਥਾਰਿਤ ਤਰ੍ਹਾਂ ਅਤੇ ਨਾਮਿਤ ਪੈਰਾਮੀਟਰ
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## ਸਟੇਟਮੈਂਟ ਕਵਰੇਜ

ਕੁਏਰੀਆਂ ਅਤੇ ਡਾਟਾ ਮੈਨੀਪੂਲੇਸ਼ਨ:

- `SELECT`: `WITH [RECURSIVE]`, ਸੈਟ ਆਪਰੇਸ਼ਨਾਂ, ਟੱਬਲ ਸੈੱਟ, ਵਿੰਡੋ, `ORDER BY`/`LIMIT`/`FETCH`, ਰੋਅ ਲਾਕ, `FROM` ਫੰਕਸ਼ਨ, `WITH ORDINALITY` ਅਤੇ `ROWS FROM`।
- ਵੈਕਟਰ ਆਪਰੇਟਰ `<->`, `<=>`, `<#>`, `<+>` ਆਮ ਆਪਰੇਟਰ ਪ੍ਰਾਊਰਾਈਟੀ ਅਨੁਸਾਰ ਪਾਰਸ ਕੀਤੇ ਜਾਂਦੇ ਹਨ, ਟਾਰਗਟ ਕਾਲਮ, `WHERE` ਅਤੇ `ORDER BY` ਵਿੱਚ ਮੌਜੂਦ ਹੋ ਸਕਦੇ ਹਨ।
- `INSERT`: ਬਹੁ-ਰੋਅ `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`।
- PG 19 `DO SELECT` ਸਿੰਟੈਕਸ ਗੇਟਿੰਗ: `RETURNING` ਦੀ ਲੱਕ, ਅੱਡਜੂਸਟਮੈਂਟ ਟਾਰਗਟ ਦੀ ਲੱਕ, ਜਾਂ `RETURNING WITH` ਐਲੀਅਸ ਕਨਫਲਿਕਟ — ਸਾਰੇ ਪਾਰਸਿੰਗ ਪੜਾਅ ਵਿੱਚ `42601` ਮੋੜਦੇ ਹਨ; ਜਦੋਂ ਸਿਰਫ਼ ਇੱਕ ਪਾਸਿ ਰੀਵ੍ਰਾਈਟ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, ਤਾਂ ਦੂਜੇ ਪਾਸੇ ਦੇ ਡੀਫੌਲਟ `old`/`new` ਨਾਲ ਕਨਫਲਿਕਟ ਕਰਨ ਵਾਲਾ ਖੁੱਲ੍ਹਾ ਐਲੀਅਸ ਵੀ ਗਲਤੀ ਦਾ ਕਾਰਣ ਬਣਦਾ ਹੈ।
- `UPDATE`: `SET` ਅਸਾਈਨਮੈਂਟ, `FROM`, `WHERE CURRENT OF`, `RETURNING`।
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`।
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, join source, `RETURNING`।
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/ਪਾਥ/`PROGRAM`, ਪ੍ਰਸ਼ਨ ਡਾਟਾ ਸੋਰਸ, ਅਤੇ ਸਾਰੇ ਚੋਣ ਰੂਪ।

DDL ਅਤੇ ਹੱਕ:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, ਅਤੇ `SET`/`SHOW`/`RESET` ਰਾਹੀਂ ਸੈੱਟ ਕੀਤੇ ਸੈਸ਼ਨ ਪੈਰਾਮੀਟਰ (ਜਿਵੇਂ `org`)।
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`।
- ਕਾਲਮ ਕਨਸਟ੍ਰੇਂਟ, ਟੇਬਲ ਕਨਸਟ੍ਰੇਂਟ, ਪ੍ਰਾਇਮਰੀ ਕੀ/ਫੋਰੀਨ ਕੀ, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` ਵਾਲੇ `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, ਅਤੇ ਪਛਾਣ ਕਾਲਮ।
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` ਵਾਲੇ `INDEX`, ਭਾਗਾਂ ਵਾਲੇ ਇੰਡੈਕਸ, ਅਤੇ ਐਕਸੈਸ ਵਿਧੀਆਂ (ਸ਼ਾਮਿਲ `hnsw`/`ivfflat` ਦੇ `vector_l2_ops`, `vector_cosine_ops` ਅਤੇ `vector_ip_ops` ਆਪਰੇਟਰ ਕਲਾਸ)।
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (ਕਾਲਮ ਥੀ ਲਿਸਟ ਅਤੇ `WHERE`), `FOR TABLES IN SCHEMA`।
- `CREATE/ALTER/DROP SUBSCRIPTION`: ਕਨੈਕਸ਼ਨ ਸਟ੍ਰਿੰਗ, ਪ੍ਰਕਾਸ਼ਨ ਥੀ ਲਿਸਟ, `REFRESH`, `ENABLE`/`DISABLE`, ਅਤੇ ਚੋਣ।
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`।
- Row-level security: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`।
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`।

Control ਅਤੇ diagnostics:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`।
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`।
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ਅਤੇ `FORMAT` ਚੋਣਾਂ ਵਾਲਾ `EXPLAIN`, ਅਤੇ `DO $$ ... $$`।
- ਯੂਟਿਲਿਟੀ ਕਥਨ: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`।

ਵੱਖਰੇ ਤੌਰ 'ਤੇ ਮਾਡਲ ਨਹੀਂ ਕੀਤੇ ਗਏ PostgreSQL ਕਥਨ (ਜਿਵੇਂ `REINDEX`) ਬਰੈਕਟ ਮੈਚਿੰਗ ਜਾਂਚ ਤੋਂ ਪਾਰ ਹੋਣ ਤੋਂ ਬਾਅਦ, ਆਪਣੇ ਕੁੰਜੀ ਸ਼ਬਦ ਅਤੇ ਥੀ ਸਕੋਪ ਨਾਲ `Stmt::Generic` ਰੂਪ ਵਿੱਚ ਰੱਖੇ ਜਾਂਦੇ ਹਨ; ਅਣਜਾਣ ਸ਼ਬਦ ਜਾਂ ਅੰਕ ਨਾਲ ਸ਼ੁਰੂ ਹੋਣ ਵਾਲੇ ਅਮਾਨੂਸ ਕਥਨ ਗਲਤੀ ਵਜੋਂ ਮੰਨੇ ਜਾਂਦੇ ਹਨ।

walsender ਟੈਕਸਟ ਰਿਪਲੀਕੇਸ਼ਨ ਪ੍ਰੋਟੋਕੋਲ ਇੱਕ ਵਿਸ਼ੇਸ਼ ਇੰਟ੍ਰੀ ਪਾਈਂਟ ਰਾਹੀਂ ਪਾਰਸ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, ਜੋ SQL ਲੈਕਸੀਕਲ ਐਨਾਲਾਈਜ਼ਰ ਤੋਂ ਬਿਨਾਂ, `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ਅਤੇ `START_REPLICATION` ਦਾ ਧਿਆਨ ਦਿੱਤੇ ਹਨ।

## ਇੰਟਰਫੇਸ

### ਇੰਟ੍ਰੀ ਪਾਈਂਟ

- `parse`: `;` ਨਾਲ ਵੰਡੇ ਗਏ ਕਈ ਕਥਨ ਪਾਰਸ ਕਰਦਾ ਹੈ, ਇੱਕ `Parsed` ਮੋੜਦਾ ਹੈ (ਇੱਕ `AstArena` ਅਤੇ ਟਾਪ-ਲੈਵਲ `StmtId` ਲਿਸਟ ਸ਼ਾਮਲ)।
- `parse_with`: `ParseOpt` ਅਨੁਸਾਰ ਕਈ ਕਥਨ ਪਾਰਸ ਕਰਦਾ ਹੈ; ਰਿਕਰਸ਼ਨ ਡੈਪਥ ਸੀਮਾ ਘਟਾਈ ਜਾ ਸਕਦੀ ਹੈ।
- `parse_expression`: ਇੱਕਲਾ ਸਮੀਕਰਨ ਪਾਰਸ ਕਰਦਾ ਹੈ, ਏਨਾ ਅਤੇ ਇੱਕ `ExprAstId` ਮੋੜਦਾ ਹੈ।
- `parse_expression_with`: `ParseOpt` ਅਨੁਸਾਰ ਇੱਕਲਾ ਸਮੀਕਰਨ ਪਾਰਸ ਕਰਦਾ ਹੈ।
- `parse_replication_cmd`: walsender ਰਿਪਲੀਕੇਸ਼ਨ ਕਮਾਂਡ ਪਾਰਸ ਕਰਦਾ ਹੈ, ਇੱਕ `ReplicationCmd` ਮੋੜਦਾ ਹੈ।
- `Lexer`: ਇੱਕ-ਇੱਕ ਕਰਕੇ `Token` ਨਿਕਾਸ ਕਰਦਾ ਹੈ।
- `lookup`: ਕੰਪਾਈਲ-ਸਮੇਂ ਦੇ ਕੀਵਰਡ ਟੇਬਲ ਦੀ ਪੁੱਛਗਿੱਛ ਕਰਦਾ ਹੈ।

### ਨੋਡ ਖ਼ਾਨੇ

- `AstArena`: ਇੱਕਲਾ ਨੋਡ ਪੂਲ ਅਤੇ ਸਬ-ਨੋਡ ਲਿੰਕ ਪੂਲ; `push`, `push_expr`, `push_stmt`, `push_list` ਵਿਧੀਆਂ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ।
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ਇੰਡੈਕਸ ਹੈਂਡਲ; `Span` ਬਾਈਟ ਰੇਂਜ ਰਿਕਾਰਡ ਕਰਦਾ ਹੈ।
- `NodeList`: ਲਗਾਤਾਰ ਸਬ-ਨੋਡ ਰੇਂਜ; `list_slice` ਅਤੇ `list_iter` ਬਿਨਾਂ ਮੈਮੋਰੀ ਏਲਾਕਸ਼ਨ ਦੇ।
- `Stmt`：`Select`、`Insert`、`Update`、`Delete`、`Merge`、`Copy`、`Create`、`Alter`、`Drop`、`Grant`、`Truncate`、`Comment`、`Transaction`、`Prepare`、`Execute`、`Deallocate`、`Set`、`Show`、`Reset`、`Explain`、`Do`、`UseOrg`、`Vacuum`、`Analyze`、`Call`、`RefreshMaterializedView`、`Unlisten`、`Discard`、`Listen`、`Notify` ਅਤੇ `Generic`।

### ਵਿਅੰਜਨ

- `Expr`：ਕਾਲਮ ਹਵਾਲਾ, ਲਿਟਰਲ, ਪੈਰਾਮੀਟਰ, ਯੂਨਰੀ/ਬਾਇਨਰੀ ਓਪਰੇਸ਼ਨ, `IS`-ਸ਼੍ਰੇਣੀ ਪ੍ਰੈਡੀਕੇਟ, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, ਟਾਈਪ ਕਨਵਰਜ਼ਨ, ਇੰਡੈਕਸ, ਫੀਲਡ ਚੋਣ, ਫੰਕਸ਼ਨ ਕਾਲ, `CASE`, ਐਰੇ, ਰੋ-ਕੰਸਟ੍ਰਕਟਰ, ਸਬ-ਕਵੇਰੀ, `EXISTS`, `COLLATE`, `AT TIME ZONE` ਅਤੇ `DEFAULT`।
- `TypeName`：ਕੁਆਲੀਫਾਈਡ ਨਾਮ, ਟਾਈਪ ਮੋਡੀਫਾਇਰ, ਐਰੇ ਡਾਇਮੈਨਸ਼ਨ ਅਤੇ ਪਾਰਸ ਕੀਤਾ ਹੋਇਆ `SqlType`।

### ਪਸ਼ਚਾਨਕ

- `Error`：ਸ਼੍ਰੇਣੀ, ਸੁਨੇਹਾ, ਲਾਈਨ ਨੰਬਰ, ਕਾਲਮ ਨੰਬਰ ਅਤੇ ਬਾਈਟ ਆਫਸੈੱਟ; `sqlstate` `42601`, `54001` ਜਾਂ `22025` ਵਾਪਸ ਕਰਦਾ ਹੈ; `to_pg_diag` ਵਿੱਚ ਸਥਾਨ-ਸੰਬੰਧੀ ਜਾਣਕਾਰੀ ਸ਼ਾਮਲ ਹੈ।
- ਜੇ ਨੈਸਟਿੰਗ ਡੂੰਘਾਈ `ParseOpt::max_depth`（ਡਿਫਾਲਟ ਮੁੱਲ 192; ਸਿਫ਼ਰ ਮੁੱਲ ਡਿਫਾਲਟ ਮੁੱਲ ਪੁਨਰਸਥਾਪਤ ਕਰਦਾ ਹੈ） ਤੋਂ ਵੱਧ ਹੋਵੇ, ਤਾਂ `stack depth limit exceeded` ਵਾਪਸ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।

## ਰਿਗ੍ਰੈਸ਼ਨ ਗੇਟ

ਇੰਟੀਗ੍ਰੇਸ਼ਨ ਟੈਸਟ `tool/pg_manifest.json` ਤੋਂ ਸਾਰੇ ਪਹਿਲੇ-ਪੱਧਰੀ ਟੈਸਟ ਸੂਟ ਲੋਡ ਕਰਦਾ ਹੈ ਅਤੇ `pg/src/test/regress/sql` ਵਿੱਚ ਦੀ ਹਰੇਕ ਸਟੇਟਮੈਂਟ ਨੂੰ ਇੱਕ-ਇੱਕ ਕਰਕੇ ਪਾਰਸ ਕਰਦਾ ਹੈ।

ਕੇਵਲ ਉਹਨਾਂ ਨੈਗੇਟਿਵ ਉਦਾਹਰਨਾਂ ਨੂੰ ਸੱਕੜਦੇ ਹੋ ਜੋ `expected` ਵਿੱਚ ਗਲਤ ਵਜੋਂ ਚਿੰਨ੍ਹਿਤ ਹਨ, ਅਤੇ ਉਹਨਾਂ fixture ਟੁਕੜਿਆਂ ਨੂੰ ਵੀ ਜੋ ਕਦੇ ਵੀ ਸਰਵਰ ਨੂੰ ਨਹੀਂ ਭੇਜੇ ਜਾਂਦੇ（ਜਿਵੇਂ psql ਵੇਰੀਏਬਲ ਐਕਸਪੈਨਸ਼ਨ（`:name`）ਅਤੇ `\p`/`\r` ਕਵੇਰੀ ਬਫ਼ਰ ਕਮਾਂਡ）; ਬਾਕੀ ਸਾਰੇ ਪਹਿਲੇ-ਪੱਧਰੀ ਸਟੇਟਮੈਂਟ ਪਾਰਸ ਹੋ ਕੇ ਪਾਸ ਹੋਣੇ ਚਾਹੀਦੇ ਹਨ, ਸਿਫ਼ਰ ਫੇਲ੍ਹ।
