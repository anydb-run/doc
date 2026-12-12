# anydb_parser

PostgreSQL 19 SQL ਫਰੰਟਐਂਡ: ਇੱਕੋ ਸਕੈਨ ਵਾਲਾ DFA ਟੋਕਨਾਈਜ਼ਰ, ਫਲੈਟ `AstArena` ਅਤੇ ਰਿਕਰਸਿਵ-ਡਿਸੈਂਟ ਪਾਰਸਰ।

ਕਵੇਰੀਆਂ, DML, DDL, ਅਧਿਕਾਰ, ਲੈਣ-ਦੇਣ, ਡਾਇਗਨੋਸਟਿਕ ਸਟੇਟਮੈਂਟ, ਮਲਟੀ-ਟੈਨੈਂਟ ਵਿਸਤਾਰ ਅਤੇ ਲੌਜਿਕਲ ਰਿਪਲੀਕੇਸ਼ਨ ਕਮਾਂਡਾਂ ਨੂੰ ਸੰਭਾਲਦਾ ਹੈ, ਅਤੇ `i8`..`u128` ਵਿਸਤਾਰਿਤ ਪੂਰਨ-ਅੰਕ ਪ੍ਰਕਾਰ, `$n` ਅਤੇ `:name` ਪੈਰਾਮੀਟਰ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ।

ਪਛਾਣਕਰਤਾ ਅਤੇ ਲਿਟਰਲ ਸਿੱਧੇ ਸੋਰਸ ਕੋਡ ਤੋਂ ਲਏ ਜਾਂਦੇ ਹਨ, ਕੀਵਰਡਾਂ ਨੂੰ ਕੰਪਾਈਲ-ਸਮੇਂ `phf` ਟੇਬਲ ਰਾਹੀਂ ਵਰਗੀਕ੍ਰਿਤ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; ਸਟੇਟਮੈਂਟ, ਐਕਸਪ੍ਰੈਸ਼ਨ ਅਤੇ ਕਲਾਜ਼ ਨੋਡ ਲਗਾਤਾਰ ਨੋਡ ਪੂਲ ਵਿੱਚ ਰੱਖੇ ਜਾਂਦੇ ਹਨ ਅਤੇ `StmtId`, `ExprAstId` ਤੇ `NodeList` ਰਾਹੀਂ ਐਡਰੈੱਸ ਕੀਤੇ ਜਾਂਦੇ ਹਨ—ਕੋਈ ਵੀ ਨੋਡ `Box` ਜਾਂ ਨੈਸਟਡ `Vec` ਪੈਦਾ ਨਹੀਂ ਕਰਦਾ।

## ਵਰਤੋਂ

ਕਵੇਰੀ ਪਾਰਸ ਕਰੋ ਅਤੇ CTE ਤੇ ਸੈੱਟ ਓਪਰੇਸ਼ਨਾਂ ਦੀ ਜਾਂਚ ਕਰੋ:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // ਰਿਕਰਸਿਵ CTE ਪਾਰਸ ਕਰੋ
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

DML ਪਾਰਸ ਕਰੋ ਅਤੇ ਟਕਰਾਅ-ਸੰਭਾਲ ਤੇ `RETURNING` ਦੀ ਜਾਂਚ ਕਰੋ:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // ਕਈ-ਪੰਕਤੀ VALUES, ON CONFLICT ਅਤੇ RETURNING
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

ਜਦੋਂ ਸਿਰਫ਼ ਐਕਸਪ੍ਰੈਸ਼ਨ ਪਾਰਸ ਕਰਨੀ ਹੋਵੇ, ਤਾਂ `parse_expression` ਵਰਤੋ:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // ਵਿਸਤਾਰਿਤ ਪ੍ਰਕਾਰ ਅਤੇ ਨਾਮ-ਅਭਿਵਿੱਖਿਤ ਪੈਰਾਮੀਟਰ
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## ਸਟੇਟਮੈਂਟ ਕਵਰੇਜ

ਕਵੇਰੀ ਅਤੇ ਡਾਟਾ ਸੰਚਾਲਨ:

- `SELECT`: `WITH [RECURSIVE]`, ਸੈੱਟ ਓਪਰੇਸ਼ਨ, ਗਰੁੱਪਿੰਗ ਸੈੱਟ, ਵਿੰਡੋ, `ORDER BY`/`LIMIT`/`FETCH`, ਲਾਈਨ ਲਾਕ, `FROM` ਫੰਕਸ਼ਨ, `WITH ORDINALITY` ਅਤੇ `ROWS FROM`।
- ਵੈਕਟਰ ਓਪਰੇਟਰ `<->`, `<=>`, `<#>` ਅਤੇ `<+>` ਆਮ ਓਪਰੇਟਰ ਪ੍ਰਾਥਮਿਕਤਾ ਅਨੁਸਾਰ ਪਾਰਸ ਕੀਤੇ ਜਾਂਦੇ ਹਨ, ਅਤੇ ਟਾਰਗੇਟ ਕਾਲਮ, `WHERE` ਤੇ `ORDER BY` ਵਿੱਚ ਵਰਤੇ ਜਾ ਸਕਦੇ ਹਨ।
- `INSERT`: ਕਈ-ਪੰਕਤੀ `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`।
- PG 19 `DO SELECT` ਸਿੰਟੈਕਸ ਚੈੱਕ: ਜੇ `RETURNING` ਗਾਇਬ ਹੋਵੇ, ਆਰਬਿਟ੍ਰੇਸ਼ਨ ਟਾਰਗੇਟ ਗਾਇਬ ਹੋਵੇ, ਜਾਂ `RETURNING WITH` ਐਲਿਆਸ ਟਕਰਾਏ, ਤਾਂ ਪਾਰਸਿੰਗ ਸਮੇਂ `42601` ਵਾਪਸ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; ਜੇ ਸਿਰਫ਼ ਇੱਕ ਪਾਸੇ ਰੀਰਾਈਟ ਕੀਤਾ ਜਾਵੇ, ਤਾਂ ਸਪਸ਼ਟ ਐਲਿਆਸ ਦਾ ਦੂਜੇ ਪਾਸੇ ਦੇ ਡਿਫਾਲਟ `old`/`new` ਨਾਲ ਨਾਮ-ਟਕਰਾਅ ਵੀ ਤਰੁੱਟੀ ਪੈਦਾ ਕਰਦਾ ਹੈ।
- `UPDATE`: `SET` ਅਸਾਈਨਮੈਂਟ, `FROM`, `WHERE CURRENT OF`, `RETURNING`।
- `DELETE`：`USING`、`WHERE CURRENT OF`、`RETURNING`।
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, ਸਰੋਤ ਜੋੜਨਾ, `RETURNING`।
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/ਪਾਥ/`PROGRAM`, ਕਵੇਰੀ ਸਰੋਤ ਅਤੇ ਸਾਰੇ ਵਿਕਲਪ ਰੂਪ।

DDL ਅਤੇ ਅਧਿਕਾਰ:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, ਅਤੇ `tenant` ਵਰਗੇ ਸੈਸ਼ਨ ਪੈਰਾਮੀਟਰਾਂ ਲਈ `SET`/`SHOW`/`RESET`।
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`।
- ਕਾਲਮ ਬੰਧਨ, ਤਾਲਿਕਾ ਬੰਧਨ, ਮੁੱਖ ਅਤੇ ਬਾਹਰੀ ਕੁੰਜੀਆਂ, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` ਦੇ `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, ਆਇਡੈਂਟਿਟੀ ਕਾਲਮ।
- `INDEX` ਦੇ `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, ਭਾਗਿਕ ਇੰਡੈਕਸ ਅਤੇ ਐਕਸੈਸ ਮੈਥਡ, ਜਿਨ੍ਹਾਂ ਵਿੱਚ `hnsw`/`ivfflat` ਦੇ `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` ਓਪਰੇਟਰ ਕਲਾਸ਼ ਸ਼ਾਮਲ ਹਨ।
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (ਕਾਲਮ ਸੂਚੀ ਅਤੇ `WHERE`), `FOR TABLES IN SCHEMA`।
- `CREATE/ALTER/DROP SUBSCRIPTION`: ਕਨੈਕਸ਼ਨ ਸਟ੍ਰਿੰਗ, ਪਬਲੀਕੇਸ਼ਨ ਸੂਚੀ, `REFRESH`, `ENABLE`/`DISABLE` ਅਤੇ ਵਿਕਲਪ।
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`
- ਰੋ-ਲੈਵਲ ਸੁਰੱਖਿਆ: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`、`CREATE/ALTER/DROP POLICY`।
- `CREATE/DROP TRIGGER`、`CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`।

ਨਿਯੰਤਰਣ ਅਤੇ ਵਿਦਾਨਗੀ:

- `BEGIN`/`START TRANSACTION`、`COMMIT`、`ROLLBACK`、`SAVEPOINT`、`RELEASE`、`ROLLBACK TO`।
- `PREPARE`/`EXECUTE`/`DEALLOCATE`、`SET`/`SHOW`/`RESET`।
- `EXPLAIN` ਦੇ `ANALYZE`、`BUFFERS`、`VERBOSE`、`COSTS`、`SETTINGS`、`WAL`、`TIMING`、`SUMMARY`、`MEMORY`、`SERIALIZE [TEXT|BINARY]`、`TIKV` ਅਤੇ `FORMAT` ਵਿਕਲਪ, ਅਤੇ `DO $$ ... $$`।
- ਢਾਂਚਾਗਤ ਯੂਟਿਲਿਟੀ ਕੁਥਨ: `VACUUM`、`ANALYZE`/`ANALYSE`、`CALL`、`REFRESH MATERIALIZED VIEW [CONCURRENTLY]`、`UNLISTEN`、`DISCARD`।

ਉਹ PostgreSQL ਸਟੇਟਮੈਂਟ ਜਿਨ੍ਹਾਂ ਦਾ ਵੱਖਰੇ-ਵੱਖਰੇ ਮਾਡਲਿੰਗ ਨਹੀਂ ਕੀਤਾ ਗਿਆ (ਜਿਵੇਂ `REINDEX`), ਉਹ ਬਰੈਕੇਟ-ਜੋੜੀ ਜਾਂਚ ਪਾਰ ਕਰਨ ਤੋਂ ਬਾਅਦ `Stmt::Generic` ਵਜੋਂ ਕੀਵਰਡ ਅਤੇ ਰੇਂਜ ਕਾਇਮ ਰੱਖਦੇ ਹਨ; ਅਣਜਾਣ ਸ਼ਬਦਾਂ ਜਾਂ ਅੰਕਾਂ ਨਾਲ ਸ਼ੁਰੂ ਹੋਣ ਵਾਲੇ ਅਮਾਨ ਸਟੇਟਮੈਂਟ ਸਿੱਧੇ ਤੌਰ 'ਤੇ ਤਰੁੱਟੀ ਦਿੰਦੇ ਹਨ।

walsender ਕਾਪੀ ਟੈਕਸਟ ਪ੍ਰੋਟੋਕੋਲ ਨੂੰ ਇੱਕ ਅਲੱਗ ਐਂਟਰੀ ਪੁਆਇੰਟ ਰਾਹੀਂ ਪਾਰਸ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, SQL ਲੈਕਸਰ ਨੂੰ ਛੱਡ ਕੇ, `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ਅਤੇ `START_REPLICATION` ਨੂੰ ਕਵਰ ਕਰਦਾ ਹੈ।

## ਇੰਟਰਫੇਸ

### ਐਂਟਰੀ ਪੁਆਇੰਟ

- `parse`: `;` ਨਾਲ ਵੱਖ ਕੀਤੇ ਕਈ ਸਟੇਟਮੈਂਟ ਪਾਰਸ ਕਰਦਾ ਹੈ, `Parsed` (`AstArena` ਅਤੇ ਟਾਪ-ਲੈਵਲ `StmtId` ਲਿਸਟ) ਵਾਪਸ ਕਰਦਾ ਹੈ।
- `parse_with`: `ParseOpt` ਅਨੁਸਾਰ ਕਈ ਸਟੇਟਮੈਂਟ ਪਾਰਸ ਕਰਦਾ ਹੈ; ਰਿਕਰਸ਼ਨ ਡੂੰਘਾਈ ਦੀ ਉੱਪਰਲੀ ਹੱਦ ਘਟਾਈ ਜਾ ਸਕਦੀ ਹੈ।
- `parse_expression`: ਇੱਕੋ ਐਕਸਪ੍ਰੈਸ਼ਨ ਪਾਰਸ ਕਰਦਾ ਹੈ, arena ਅਤੇ `ExprAstId` ਵਾਪਸ ਕਰਦਾ ਹੈ।
- `parse_expression_with`: `ParseOpt` ਅਨੁਸਾਰ ਇੱਕੋ ਐਕਸਪ੍ਰੈਸ਼ਨ ਪਾਰਸ ਕਰਦਾ ਹੈ।
- `parse_replication_cmd`: ਇੱਕ walsender ਕਾਪੀ ਕਮਾਂਡ ਪਾਰਸ ਕਰਦਾ ਹੈ, `ReplicationCmd` ਵਾਪਸ ਕਰਦਾ ਹੈ।
- `Lexer`: ਇੱਕ-ਇੱਕ ਕਰਕੇ `Token` ਉਤਪਾਦਨ ਕਰਦਾ ਹੈ।
- `lookup`: ਕੰਪਾਈਲ-ਟਾਈਮ ਕੀਵਰਡ ਟੇਬਲ ਵਿੱਚ ਖੋਜ ਕਰਦਾ ਹੈ।

### ਨੋਡ ਪੂਲ

- `AstArena`: ਇੱਕੋ ਨੋਡ ਪੂਲ ਅਤੇ ਉਪ-ਨੋਡ ਲਿੰਕ ਪੂਲ; `push`, `push_expr`, `push_stmt`, `push_list`।
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ਇੰਡੈਕਸ ਹੈਂਡਲ; `Span` ਬਾਈਟ ਰੇਂਜ ਦਰਜ ਕਰਦਾ ਹੈ।
- `NodeList`: ਲਗਾਤਾਰ ਉਪ-ਨੋਡ ਰੇਂਜ, `list_slice` ਅਤੇ `list_iter` ਲਈ ਐਲੋਕੇਸ਼ਨ ਦੀ ਲੋੜ ਨਹੀਂ।
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` ਅਤੇ `Generic`।

### ਐਕਸਪ੍ਰੈਸ਼ਨ

- `Expr`: ਕਾਲਮ ਰੈਫਰੈਂਸ, ਲਿਟਰਲ, ਪੈਰਾਮੀਟਰ, ਯੂਨਰੀ/ਬਾਇਨਰੀ ਓਪਰੇਸ਼ਨ, `IS` ਸੀਰੀਜ਼ ਪ੍ਰੈਡੀਕੇਟ, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, ਕਾਸਟ, ਇੰਡੈਕਸ, ਫੀਲਡ ਸੀਲੈਕਸ਼ਨ, ਫੰਕਸ਼ਨ ਕਾਲ, `CASE`, ਐਰੇ, ਰਾਅ ਕੰਸਟ੍ਰਕਸ਼ਨ, ਸਬਕਵੇਰੀ, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`।
- `TypeName`: ਕੁਆਲੀਫਾਈਡ ਨਾਮ, ਟਾਈਪ ਮੋਡੀਫਾਇਰ, ਐਰੇ ਡਾਇਮੈਂਸ਼ਨ ਅਤੇ ਪਾਰਸ ਕੀਤਾ `SqlType`।

### ਡਾਇਗਨੋਸਟਿਕਸ

- `Error`: ਕੈਟੇਗਰੀ, ਸੁਨੇਹਾ, ਲਾਈਨ, ਕਾਲਮ ਅਤੇ ਬਾਈਟ ਆਫਸੈੱਟ; `sqlstate` ਵਜੋਂ `42601`, `54001` ਜਾਂ `22025` ਵਾਪਸ ਕਰਦਾ ਹੈ, `to_pg_diag` ਨਾਲ ਆਨਲਾਈਨ ਸਥਾਨ ਸ਼ਾਮਲ ਹੁੰਦਾ ਹੈ।
- ਨੈਸਟਿੰਗ ਡੂੰਘਾਈ `ParseOpt::max_depth` (ਡਿਫਾਲਟ 192, ਸਿਫ਼ਰ ਮੁੱਲ ਨਾਲ ਡਿਫਾਲਟ ਮੁੜ ਲਾਗੂ) ਤੋਂ ਵੱਧ ਹੋਣ 'ਤੇ `stack depth limit exceeded` ਵਾਪਸ ਕਰਦਾ ਹੈ।

## ਰਿਗ੍ਰੈਸ਼ਨ ਐਂਟਰੀ ਗੇਟ

ਇੰਟੀਗ੍ਰੇਸ਼ਨ ਟੈਸਟ `tool/pg_manifest.json` ਵਿੱਚਲੇ ਸਾਰੇ Tier-1 ਸੂਟ ਪੜ੍ਹਦਾ ਹੈ ਅਤੇ `pg/src/test/regress/sql` ਦੇ ਸਟੇਟਮੈਂਟਾਂ ਨੂੰ ਇੱਕ-ਇੱਕ ਕਰਕੇ ਪਾਰਸ ਕਰਦਾ ਹੈ।

ਕੇਵਲ `expected` ਵਿੱਚ ਗਲਤੀ ਵਜੋਂ ਚਿੰਨ੍ਹਿਤ ਨੈਗੇਟਿਵ ਕੇਸ, ਅਤੇ psql ਵੇਰੀਏਬਲ ਡੀਸ਼ਰਾਈਨਿੰਗ (`:name`), `\p`/`\r` ਕਵੇਰੀ ਬਫ਼ਰ ਆਦਿ ਜਿਹੇ ਸਰਵਰ ਨੂੰ ਨਾ ਭੇਜੇ ਜਾਣ ਵਾਲੇ ਫਿਕਚਰ ਟੁਕੜੇ ਛੱਡੇ ਜਾਂਦੇ ਹਨ; ਬਾਕੀ ਸਾਰੇ Tier-1 ਸਟੇਟਮੈਂਟਾਂ ਲਈ ਪਾਰਸਿੰਗ ਫੇਲ੍ਹ ਜ਼ੀਰੋ ਹੋਣਾ ਚਾਹੀਦਾ ਹੈ।
