# anydb_parser

PostgreSQL 19 SQL ਫਰੰਟ-ਐੰਡ: ਇੱਕ-ਪਾਸ DFA ਲੈਕਸਰ, ਫਲੈਟ `AstArena`, ਅਤੇ ਰੀਕੁਰਸਿਵ ਡੈਸੈਂਟ ਪਾਰਸਰ।

ਕੁਐਰੀਜ਼, DML, DDL, ਪ੍ਰਿਵਿਲੀਜ਼, ਟ੍ਰਾਂਜ਼ੈਕਸ਼ਨ, ਡਾਇਗਨੋਸਟਿਕ ਬਿਆਨ, ਮਲਟੀ-ਓਰਗ ਐਕਸਟੈਂਸ਼ਨ, ਅਤੇ ਲਾਜ਼ੀਕਲ ਰਿਪਲੀਕੇਸ਼ਨ ਕਮਾਂਡਸ ਨੂੰ ਢੱਕਦਾ ਹੈ, `i8`..`u128` ਤੋਂ ਵਧਾਈਆਂ ਗਈਆਂ ਇੰਟੀਜਰ ਕਿਸਮਾਂ ਅਤੇ `$n` / `:name` ਪੈਰਾਮੀਟਰਾਂ ਨਾਲ।

ਪਹਿਚਾਣਕਾਰੀਆਂ ਅਤੇ ਲਿਟਰਲਸ ਸਰੋਤ ਤੋਂ ਸਿੱਧੇ ਤੌਰ 'ਤੇ ਉਧਾਰੇ ਜਾਂਦੇ ਹਨ; ਕੀਵਰਡਸ ਕੰਪਾਈਲ-ਟਾਈਮ `phf` ਟੇਬਲ ਰਾਹੀਂ ਵਰਗੀਕ੍ਰਿਤ ਕੀਤੇ ਜਾਂਦੇ ਹਨ। ਸਟੇਟਮੈਂਟ, ਪ੍ਰਗਟਾਵਾ, ਅਤੇ ਵਾਕੰਸ਼ ਨੋਡ ਇੱਕ ਲਗਾਤਾਰ ਨੋਡ ਪੂਲ ਵਿੱਚ ਰਹਿੰਦੇ ਹਨ ਜੋ `StmtId`, `ExprAstId`, ਅਤੇ `NodeList` ਰਾਹੀਂ ਸੰਬੋਧਿਤ ਹੁੰਦਾ ਹੈ; ਕੋਈ ਵੀ ਨੋਡ ਵੱਖਰੇ ਤੌਰ 'ਤੇ `Box` ਜਾਂ ਨੈਸਟਡ `Vec` ਨਹੀਂ ਵੰਡਦਾ।

## ਵਰਤੋਂ

ਕੁਏਰੀ ਦਾ ਪਰਸ ਕਰੋ ਅਤੇ CTE ਅਤੇ ਸੈੱਟ ਆਪਰੇਸ਼ਨਾਂ ਦੀ ਜਾਂਚ ਕਰੋ:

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

DML ਦਾ ਪਰਸ ਕਰੋ ਅਤੇ ਖ਼ਿਲਾਫ਼ੀ ਸੰਭਾਲ ਅਤੇ `RETURNING` ਦੀ ਜਾਂਚ ਕਰੋ:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // ਮਲਟੀ-ਰਾਅ VALUES, ON CONFLICT, ਅਤੇ RETURNING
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

ਜਦੋਂ ਸਿਰਫ਼ ਪ੍ਰਗਟਾਵੇ ਪਰਸ ਕਰਨੇ ਹੋਣ ਤਾਂ `parse_expression` ਵਰਤੋਂ ਕਰੋ:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // ਵਿਸਤ੍ਰਿਤ ਟਾਈਪਸ ਅਤੇ ਨਾਮਕ ਪੈਰਾਮੀਟਰ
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

- `SELECT`: `WITH [RECURSIVE]`, ਸੈੱਟ ਆਪਰੇਸ਼ਨ, ਗਰੁੱਪਿੰਗ ਸੈੱਟਸ, ਵਿੰਡੋਜ਼, `ORDER BY`/`LIMIT`/`FETCH`, ਰਾਅ ਲਾਕਿੰਗ, `FROM` ਫੰਕਸ਼ਨ, `WITH ORDINALITY`, ਅਤੇ `ROWS FROM`।
- ਵੈਕਟਰ ਆਪਰੇਟਰ `<->`, `<=>`, `<#>`, `<+>` ਜਨਰਲ ਆਪਰੇਟਰ ਪ੍ਰੀਸੀਡੈਂਸ ਨਾਲ ਪਰਸ ਕੀਤੇ ਜਾਂਦੇ ਹਨ ਅਤੇ ਟਾਰਗਟ ਕਾਲਮਾਂ, `WHERE`, ਅਤੇ `ORDER BY` ਵਿੱਚ ਆ ਸਕਦੇ ਹਨ।
- `INSERT`: ਬਹੁ-ਰੋਅ `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`।
- PG 19 `DO SELECT` syntax gating: `RETURNING` ਦੀ ਘਾਟ, arbitration target ਦੀ ਘਾਟ, ਜਾਂ `RETURNING WITH` alias ਟੱਕਰ – ਸਾਰੇ ਪਾਰਸ ਸਮੇਂ `42601` ਮਿਲਾਉਂਦੇ ਹਨ; ਜਦੋਂ ਸਿਰਫ਼ ਇੱਕ ਪਾਸਾ ਦੁਬਾਰਾ ਲਿਖਿਆ ਜਾਂਦਾ ਹੈ, ਤਾਂ ਖ਼ਾਸ alias ਜੋ ਦੂਜੇ ਪਾਸੇ ਦੇ ਡਿਫੌਲਟ `old`/`new` ਨਾਲ ਟੱਕਰਦਾ ਹੈ, ਉਹ ਵੀ ਗਲਤੀ ਪੈਦਾ ਕਰਦਾ ਹੈ।
- `UPDATE`: `SET` ਅਸਾਈਨਮੈਂਟ, `FROM`, `WHERE CURRENT OF`, `RETURNING`।
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`।
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, join source, `RETURNING`।
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/path/`PROGRAM`, query source, ਅਤੇ ਸਾਰੇ option ਫਾਰਮ।

DDL ਅਤੇ ਹੱਕ:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, ਅਤੇ `SET`/`SHOW`/`RESET` ਰਾਹੀਂ `org` ਵਰਗੇ ਸੈਸ਼ਨ ਪੈਰਾਮੀਟਰ।
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`।
- ਕਾਲਮ constraints, ਟੇਬਲ constraints, primary/foreign keys, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` ਵਾਲਾ `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, ਅਤੇ identity columns।
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, partial indexes, ਅਤੇ access methods ਵਾਲਾ `INDEX`, ਜਿਸ ਵਿੱਚ `hnsw`/`ivfflat` ਲਈ `vector_l2_ops`, `vector_cosine_ops`, ਅਤੇ `vector_ip_ops` operator classes ਸ਼ਾਮਲ ਹਨ।
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (ਕਾਲਮ list ਅਤੇ `WHERE`), `FOR TABLES IN SCHEMA`।
- `CREATE/ALTER/DROP SUBSCRIPTION`: connection string, publication list, `REFRESH`, `ENABLE`/`DISABLE`, ਅਤੇ options।
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`।
- Row-level security: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`।
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`।

Control ਅਤੇ diagnostics:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`।
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`।
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, ਅਤੇ `FORMAT` options ਵਾਲਾ `EXPLAIN`, ਤੇ ਇਸ ਤੋਂ ਇਲਾਵਾ `DO $$ ... $$`।
- Utility statements: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`।

PostgreSQL ਦੇ ਉਹ ਕਥਨ ਜੋ ਵੱਖਰੇ ਤੌਰ 'ਤੇ ਮੋਡਲ ਨਹੀਂ ਕੀਤੇ ਗਏ (ਜਿਵੇਂ `REINDEX`), ਬ੍ਰੈਕੇਟ-ਮੈਚਿੰਗ ਪ੍ਰਮਾਣਿਕਤਾ ਨਿਵਾਰਕ ਬਿਹਾਰ ਤੋਂ ਬਾਅਦ ਅਪਣੇ ਕੀਵਰਡ ਅਤੇ ਸਕੋਪ `Stmt::Generic` ਵਜੋਂ ਰੱਖਦੇ ਹਨ; ਅਜਾਣਿਆ ਸ਼ਬਦ ਜਾਂ ਅੰਕ ਨਾਲ ਸ਼ੁਰੂ ਹੋਣ ਵਾਲੇ ਅਸਮੱਕਥਨ ਗਲਤੀ ਵਜੋਂ ਰੱਦ ਕੀਤੇ ਜਾਂਦੇ ਹਨ।

walsender ਟੈਕਸਟ ਰਿਪਲੀਕੇਸ਼ਨ ਪ੍ਰੋਟੋਕੋਲ ਇੱਕ ਵਿਭਿੰਨ entry point ਦੁਆਰਾ ਪਾਰਸ ਕੀਤਾ ਜਾਂਦਾ ਹੈ ਜੋ SQL lexer ਨੂੰ ਪਾਰ ਕਰਦਾ ਹੈ, ਜਿਸ ਵਿੱਚ `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, ਅਤੇ `START_REPLICATION` ਸ਼ਾਮਲ ਹਨ।

## ਇੰਟਰਫੇਸ

### ਐਂਟਰੀ ਪੁਆਇੰਟ

- `parse`: ਵੱੱਕ `;`-ਤਕਸੀਰ ਆਂ ਕਥਨਾਂ ਦਾ ਵਿਸ਼ਲੇਸ਼ਣ ਕਰਦਾ ਹੈ ਅਤੇ ਇੱਕ `Parsed` ਮੁੜ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ (ਇੱਕ `AstArena` ਸਮੇਤ top-level `StmtId` ਦੀ ਸੂਚੀ)।
- `parse_with`: `ParseOpt` ਅਨੁਸਾਰ ਵੱੱਕ ਕਥਨਾਂ ਦਾ ਵਿਸ਼ਲੇਸ਼ਣ ਕਰਦਾ ਹੈ; ਰਿਕਰਜ਼ਨ ਡੂੰਘਾਈ ਦੀ ਸੀਮਾ ਘਟਾਈ ਜਾ ਸਕਦੀ ਹੈ।
- `parse_expression`: ਇੱਕੋ ਵਿਅੰਜਨ ਦਾ ਵਿਸ਼ਲੇਸ਼ਣ ਕਰਦਾ ਹੈ ਅਤੇ arena ਅਤੇ ਇੱਕ `ExprAstId` ਮੁੜ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ।
- `parse_expression_with`: `ParseOpt` ਅਨੁਸਾਰ ਇੱਕੋ ਵਿਅੰਜਨ ਦਾ ਵਿਸ਼ਲੇਸ਼ਣ ਕਰਦਾ ਹੈ।
- `parse_replication_cmd`: walsender ਰਿਪਲੀਕੇਸ਼ਨ ਕਮਾਂਡ ਦਾ ਵਿਸ਼ਲੇਸ਼ਣ ਕਰਦਾ ਹੈ ਅਤੇ ਇੱਕ `ReplicationCmd` ਮੁੜ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ।
- `Lexer`: ਇੱਕੋ ਸਮੇਂ ਇੱਕ `Token` ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ।
- `lookup`: ਕੰਪਾਈਲ-ਸਮੇਂ ਦੇ ਕੀਵਰਡ ਟੇਬਲ ਦੀ ਪੁੱਛਗਿੱਛ ਕਰਦਾ ਹੈ।

### ਨੋਡ ਖ਼ਾਨੇ

- `AstArena`: ਇੱਕੋ ਨੋਡ ਖ਼ਾਨਾ ਅਤੇ sub-node link ਖ਼ਾਨਾ; `push`, `push_expr`, `push_stmt`, `push_list`।
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ਇੰਡੈਕਸ ਹੈਂਡਲ; `Span` ਇੱਕ ਬਾਈਟ ਰੇਂਜ ਰਿਕਾਰਡ ਕਰਦਾ ਹੈ।
- `NodeList`: ਇੱਕ continuous sub-node ਰੇਂਜ; `list_slice` ਅਤੇ `list_iter` ਕੋਈ allocation ਦੀ ਲੋੜ ਨਹੀਂ।
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, ਅਤੇ `Generic`।

### ਵਿਅੰਜਨ

- `Expr`: ਕਾਲਮ ਰਿਫ਼ਰੈਂਸ, literals, parameters, unary/binary ਓਪਰੇਸ਼ਨ, `IS`-ਪਰਿਵਾਰ predicates, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, casts, subscripts, field selection, function calls, `CASE`, arrays, row constructors, subqueries, `EXISTS`, `COLLATE`, `AT TIME ZONE`, ਅਤੇ `DEFAULT`।
- `TypeName`: Qualified names, type modifiers, array dimensions, ਅਤੇ ਵਿਸ਼ਲੇਸ਼ਿਤ `SqlType`।

### ਪਸ਼ਚਾਨਕ

- `Error`: ਕਿਥਿਗਤਾ, ਸੁਨੇਹਾ, ਲਾਈਨ, ਕਾਲਮ, ਅਤੇ ਬਾਈਟ offset; `sqlstate` `42601`, `54001`, ਜਾਂ `22025` ਮੁੜ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ; `to_pg_diag` online position ਸ਼ਾਮਲ ਕਰਦਾ ਹੈ।
- ਜੇ ਨਸਤ ਕਰਤੱਬ `ParseOpt::max_depth` ਤੋਂ ਵੱਧ ਜਾਂਦਾ ਹੈ (default 192; zero ਮੁੱਲ default ਨੂੰ ਮੁੜ ਪ੍ਰਾਪਤ ਕਰਦਾ ਹੈ), ਤਾਂ `stack depth limit exceeded` ਮੁੜ ਪ੍ਰਦਾਨ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।

## ਰੈਗਰੈਸ਼ਨ gate

ਇੰਟੀਗ੍ਰੇਸ਼ਨ ਟੈਸਟ `tool/pg_manifest.json` ਤੋਂ ਸਾਰੇ Tier-1 ਸੂਟ ਲੋਡ ਕਰਦੇ ਹਨ ਅਤੇ `pg/src/test/regress/sql` ਵਿੱਚ ਹਰ ਬਾਣੀ ਨੂੰ ਅਲੱਗ-ਅਲੱਗ ਪਾਰਸ ਕਰਦੇ ਹਨ।

ਸਿਰਫ਼ ਉਹ ਨਕਸ਼ਾਲੀ ਉਦਾਹਰਨਾਂ ਜੋ `expected` ਵਿੱਚ ਗਲਤੀਆਂ ਵਜੋਂ ਚਿਹਨ੍ਜਿਤ ਹਨ, ਅਤੇ ਉਹ ਫਿਕਸ਼ਰ ਖੰਡ ਜੋ ਕਦੇ ਸਰਵਰ ਨੂੰ ਭੇਜੇ ਨਹੀਂ ਜਾਂਦੇ—ਜਿਵੇਂ psql ਚਰ ਵਸਤਿ ਵਿਸਤਾਰ (`:name`) ਅਤੇ `\p`/`\r` ਕਵਰੀ-ਬੂਫਰ ਕਮਾਂਡ—ਛੱਡ ਦਿੱਤੇ ਜਾਂਦੇ ਹਨ; ਬਾਕੀ ਸਾਰੇ Tier-1 ਬਾਣੀਆਂ ਨੂੰ ਸਿਫ਼ਰ ਬੇਵਜ਼ ਵਿੱਚ ਪਾਰਸ ਕਰਨਾ ਚਾਹੀਦਾ ਹੈ।
