# anydb_parser

PostgreSQL 19 SQL ಫ್ರಂಟೆಂಡ್: ಏಕ-ಪಾಸ್ DFA ಲೆಕ್ಸರ್, ಸಮತಟ್ಟಾದ `AstArena` ಮತ್ತು ರಿಕರ್ಸಿವ್ ಡಿಸೆಂಟ್ ಪಾರ್ಸರ್.

ಕ್ವೆರಿಗಳು, DML, DDL, ಅನುಮತಿಗಳು, ಟ್ರಾನ್ಸಾಕ್ಷನ್‌ಗಳು, ಡಯಾಗ್ನೋಸ್ಟಿಕ್ ಸ್ಟೇಟ್‌ಮೆಂಟ್‌ಗಳು, ಬಹು-ಸಂಸ್ಥೆ ವಿಸ್ತರಣೆಗಳು ಮತ್ತು ಲಾಜಿಕಲ್ ರೆಪ್ಲಿಕೇಷನ್ ಕಮಾಂಡ್‌ಗಳನ್ನು ಒಳಗೊಂಡಿದೆ; `i8` ನಿಂದ `u128` ವರೆಗಿನ ವಿಸ್ತೃತ ಪೂರ್ಣಾಂಕ ಟೈಪ್‌ಗಳು ಮತ್ತು `$n` / `:name` ಪ್ಯಾರಾಮೀಟರ್‌ಗಳನ್ನು ಬೆಂಬಲಿಸುತ್ತದೆ.

ಸೂಚಕಗಳು ಮತ್ತು ಲಿಟರಲ್‌ಗಳು ಮೂಲ ಕೋಡಿನಿಂದ ನೇರವಾಗಿ ಉಪಯೋಗಿಸಲ್ಪಡುತ್ತವೆ; ಮೀಮಾನ್ಸಿಕ ಪದಗಳು ಸಂಕಲನ-ಕಾಲ `phf` ಪಟ್ಟಿ ಮೂಲಕ ವರ್ಗೀಕರಿಸಲ್ಪಡುತ್ತವೆ. ಹೇಳಿಕೆ, ಅಭಿವ್ಯಕ್ತಿ ಮತ್ತು ಕ್ಲಾಸು ನೋಡ್‌ಗಳು ಒಂದು ಸಮೀಕರಣ ನೋಡ್ ಪೂಲಿನಲ್ಲಿ ಇರುತ್ತವೆ, `StmtId`, `ExprAstId` ಮತ್ತು `NodeList` ಮೂಲಕ ನಿರ್ಧಾರಿಸಲ್ಪಡುತ್ತವೆ; ಒಂದೇ ನೋಡ್‌ಗೆ `Box` ಅಥವಾ ಪೀನಪ್ರಳಯ `Vec` ನಿರ್ದೇಶಿಸಲ್ಪಡುವುದಿಲ್ಲ.

## ಬಳಕೆ

ಕ್ವೆರಿಯನ್ನು ವಿಶ್ಲೇಷಿಸಿ CTE ಮತ್ತು ಸೆಟ್ ಆಪರೇಷನ್‌ಗಳನ್ನು ಪರಿಶೀಲಿಸಿ:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // ರೆಕುರ್ಸಿವ್ CTE ಅನ್ನು ಪಾರ್ಸ್ ಮಾಡಿ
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

DML ಅನ್ನು ವಿಶ್ಲೇಷಿಸಿ ಕನ್ಫ್ಲಿಕ್ಟ್ ಹ್ಯಾಂಡ್ಲಿಂಗ್ ಮತ್ತು `RETURNING` ಅನ್ನು ಪರಿಶೀಲಿಸಿ:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // ಬಹು-ಸಾಲು VALUES, ON CONFLICT ಮತ್ತು RETURNING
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

ಅಭಿವ್ಯಕ್ತಿಯನ್ನು ಮಾತ್ರ ವಿಶ್ಲೇಷಿಸುವಾಗ `parse_expression` ಬಳಸಿ:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // ವಿಸ್ತೃತ ಟೈಪ್‌ಗಳು ಮತ್ತು ನಾಮಕರಣ ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## ಸ್ಟೇಟ್‌ಮೆಂಟ್ ಆವೃತ್ತಿ

ಕ್ವೆರೀಗಳು ಮತ್ತು ಡೇಟಾ ನಿರ್ವಹನೆ:

- `SELECT`: `WITH [RECURSIVE]`, ಸೆಟ್ ಆಪರೇಷನ್‌ಗಳು, ಗ್ರೂಪ್ ಸೆಟ್‌ಗಳು, ವಿಂಡೋಗಳು, `ORDER BY`/`LIMIT`/`FETCH`, ಕಂಚ್ ಲಾಕ್‌ಗಳು, `FROM` ಫಂಕ್ಷನ್‌ಗಳು, `WITH ORDINALITY` ಮತ್ತು `ROWS FROM`.
- ವೆಕ್ಟರ್ ಆಪರೇಟರ್‌ಗಳು `<->`, `<=>`, `<#>`, `<+>` ಸಾಮಾನ್ಯ ಆಪರೇಟರ್ ಪ್ರಿಯಾರಿಟಿ ಪ್ರಕಾರ ವಿಶ್ಲೇಷಿಸಲ್ಪಡುತ್ತವೆ; ಉದ್ದೇಶಿತ ಕಾಲಂ, `WHERE` ಮತ್ತು `ORDER BY` ನಲ್ಲಿ ಕಾಣಬಹುದು.
- `INSERT`: ಹಲವು ಸಾಲುಗಳ `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` ಸಿಂಟ್ಯಾಕ್ಸ್ ಗೇಟಿಂಗ್: `RETURNING` ಕ್ಷಯ, ಅರ್ಬಿಟ್ರೇಷನ್ ಗುರಿ ಕ್ಷಯ, ಅಥವಾ `RETURNING WITH` ಅಲಿಯಾಸ್ ಕನ್ಫ್ಲಿಕ್ಟ್ – ಇವೆಲ್ಲವೂ ವಿಶ್ಲೇಷಣೆ ಹಂತದಲ್ಲಿ `42601` ವಾಪಸ್ ನೀಡುತ್ತವೆ; ಒಂದು ಪಥವನ್ನು ಮಾತ್ರ ಪುನರ್‌ಲಿಖಿಸುವಾಗ, ಇತರ ಪಥದ ಡಿಫಾಲ್ಟ್ `old`/`new` ಗೆ ವಿರುದ್ಧವಾದ ಸ್ಪಷ್ಟ ಅಲಿಯಾಸ್‌ಗಳು ಸಹ ದೋಷವನ್ನು ಉಂಟುಮಾಡುತ್ತವೆ.
- `UPDATE`: `SET` ನಿಯೋಜನೆ, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, ಜಾಯಿನ್ ಮೂಲ, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/ಪಥ/`PROGRAM`, ಕ್ವೆರಿ ಡೇಟಾ ಸ್ರೋತಗಳು, ಮತ್ತು ಎಲ್ಲಾ ಆಯ್ಕೆ ಸ್ವರೂಪಗಳು.

DDL ಮತ್ತು ಅನುಮತಿಗಳು:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, ಮತ್ತು `SET`/`SHOW`/`RESET` ಮೂಲಕ ಹೊಂದಿಸಲಾದ ಸೆಷನ್ ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು (ಉದಾ. `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- ಕಾಲಂ ವಿನಿಯಮಗಳು, ಟೇಬಲ್ ವಿನಿಯಮಗಳು, ಪ್ರಮುಖ-ಕೀ/ಬಾಹ್ಯ-ಕೀ, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` ಸಹಿತ `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, ಮತ್ತು ಸೂಚಕ ಕಾಲಂಗಳು.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` ಸಹಿತ `INDEX`, ಭಾಗಶಃ ಫಂಗ್‌ಗಳು, ಮತ್ತು ಆಕ್ಸೆಸ್ ವಿಧಾನಗಳು (`hnsw`/`ivfflat` ನ `vector_l2_ops`, `vector_cosine_ops` ಮತ್ತು `vector_ip_ops` ಆಪರೇಟರ್ ವರ್ಗಗಳನ್ನೊಳಗೊಂಡು).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (ಕಾಲಂ ಪಟ್ಟಿ ಮತ್ತು `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: ಸಂಪರ್ಕ ಸ್ಟ್ರಿಂಗ್, ಪ್ರಕಟಣೆ ಪಟ್ಟಿ, `REFRESH`, `ENABLE`/`DISABLE`, ಮತ್ತು ಆಯ್ಕೆಗಳು.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- ಸಾಲು-ಮಟ್ಟದ ಭದ್ರತೆ: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

ನಿಯಂತ್ರಣ ಮತ್ತು ನಿರ್ಣಯನ:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ಮತ್ತು `FORMAT` ಆಯ್ಕೆಗಳಿರುವ `EXPLAIN`, ಮತ್ತು `DO $$ ... $$`.
- ಬಳಸಿಕೊಳ್ಳಬಹುದಾದ ಹೇಳಿಕೆಗಳು: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

ಪ್ರತ್ಯೇಕವಾಗಿ ಮಾಡೆಲ್ ಮಾಡಲ್ಪಟ್ಟಿಲ್ಲದ PostgreSQL ಹೇಳಿಕೆಗಳು (ಉದಾ. `REINDEX`) ಬ್ರ್ಯಾಕೆಟ್ ಮುಖಾಂತರ ಪರಿಶೀಲನೆಯನ್ನು ಸಾಧಿಸಿದ ನಂತರ, ಅವುಗಳ ಮೀಮಾನ್ಸಿಕ ಪದ ಮತ್ತು ವ್ಯಾಪ್ತಿ ಸಹಿತ `Stmt::Generic` ಆಗಿ ಉಳಿಸಲ್ಪಡುತ್ತವೆ; ಅಜ್ಞಾತ ಪದ ಅಥವಾ ಸಂಖ್ಯೆಯಿಂದ ಪ್ರಾರಂಭವಾಗುವ ಅಮಾನ್ಯ ಹೇಳಿಕೆಗಳನ್ನು ದೋಷವಾಗಿ ನಿರಾಕರಿಸಲಾಗುತ್ತದೆ.

walsender ಪಠ್ಯ ರೆಪ್ಲಿಕೇಷನ್ ಪ್ರೋಟೋಕಾಲ್ ನಿರ್ದಿಷ್ಟ ಇನ್‌ಪುಟ್ ಪಾಯಿಂಟ್ ಮೂಲಕ ವಿಶ್ಲೇಷಿಸಲ್ಪಡುತ್ತದೆ, ಇದು SQL ಲೆಕ್ಸಿಕಲ್ ವಿಶ್ಲೇಷಕವನ್ನು ದಾಟುತ್ತದೆ ಮತ್ತು `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ಮತ್ತು `START_REPLICATION` ಅನ್ನು ಒಳಗೊಳ್ಳುತ್ತದೆ.

## ಮುಖ್ಯಮಾನಗಳು

### ಇನ್‌ಪುಟ್ ಪಾಯಿಂಟ್‌ಗಳು

- `parse`: `;` ಇಂದ ಪ್ರತ್ಯೇಕಿತ ಹಲವಾರು ಹೇಳಿಕೆಗಳನ್ನು ವಿಶ್ಲೇಷಿಸಿ, ಒಂದು `Parsed` (ಒಂದು `AstArena` ಮತ್ತು ಟಾಪ್-ಲೆವೆಲ್ `StmtId` ಪಟ್ಟಿಯೊಂದಿಗೆ) ವಾಪಸ್ ನೀಡುತ್ತದೆ.
- `parse_with`: `ParseOpt` ಆಧಾರದ ಮೇಲೆ ಹಲವಾರು ಹೇಳಿಕೆಗಳನ್ನು ವಿಶ್ಲೇಷಿಸುತ್ತದೆ; ಪುನರಾವರ್ತಿತೆ ಆಳ ಮಿತಿವನ್ನು ಕಡಿಮೆ ಮಾಡಬಹುದು.
- `parse_expression`: ಒಂದು ಅಭಿವ್ಯಕ್ತಿಯನ್ನು ವಿಶ್ಲೇಷಿಸಿ, ಅರ್‌ನಾ ಮತ್ತು ಒಂದು `ExprAstId` ವಾಪಸ್ ನೀಡುತ್ತದೆ.
- `parse_expression_with`: `ParseOpt` ಆಧಾರದ ಮೇಲೆ ಒಂದು ಅಭಿವ್ಯಕ್ತಿಯನ್ನು ವಿಶ್ಲೇಷಿಸುತ್ತದೆ.
- `parse_replication_cmd`: walsender ರೆಪ್ಲಿಕೇಷನ್ ಕಮಾಂಡ್‌ಗಳನ್ನು ವಿಶ್ಲೇಷಿಸಿ, ಒಂದು `ReplicationCmd` ವಾಪಸ್ ನೀಡುತ್ತದೆ.
- `Lexer`: ಒಂದೊಂದಾಗಿ `Token` ಅನ್ನು ನಿರ್ಗಮಿಸುತ್ತದೆ.
- `lookup`: ಕಂಪೈಲ್-ಟೈಮ್ ಕೀವರ್ಡ್ ಪಟ್ಟಿಯನ್ನು ಪರಿಶೀಲಿಸುತ್ತದೆ.

### ನೋಡ್ ಪೂಲ್‌ಗಳು

- `AstArena`: ಏಕ ನೋಡ್ ಪೂಲ್ ಮತ್ತು ಕಿರಿಯ-ನೋಡ್ ಲಿಂಕ್ ಪೂಲ್; `push`, `push_expr`, `push_stmt`, `push_list` ವಿಧಿಗಳನ್ನು ಒದಗಿಸುತ್ತದೆ.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ಇಂಡೆಕ್ಸ್ ಹ್ಯಾಂಡಲ್‌ಗಳು; `Span` ಬೈಟ್ ವ್ಯಾಪ್ತಿಯನ್ನು ದಾಖಲಿಸುತ್ತದೆ.
- `NodeList`: ಸಮೀಕರಣ ಕಿರಿಯ-ನೋಡ್ ವ್ಯಾಪ್ತಿ; `list_slice` ಮತ್ತು `list_iter` ಗೆ ಮೆಮರಿ ಅಲೋಕೇಶನ್ ಅಗತ್ಯವಿಲ್ಲ.
- `Stmt`:`Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` ಮತ್ತು `Generic`.

### ಅಭಿವ್ಯಕ್ತಿಗಳು

- `Expr`:ಕಾಲಮ್ ಉಲ್ಲೇಖಗಳು, ಲಿಟರಲ್‌ಗಳು, ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು, ಏಕ/ದ್ವಿ ಪಾರಾಪೇಟಿಕ್ ಕಾರ್ಯಾಚರಣೆಗಳು, `IS` ಕುಟುಂಬದ ಪ್ರೆಡಿಕೇಟ್‌ಗಳು, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, ವಿಧ ರೂಪಾಂತರಗಳು, ಸೂಚ್ಯಂಕಗಳು, ಅಂಶ ಆಯ್ಕೆಗಳು, ಫಂಕ್ಷನ್ ಕರೆಗಳು, `CASE`, ಆರೇಗಳು, ಸಾಲು ನಿರ್ಮಾಣಕಾರಗಳು, ಉಪ-ಕ್ವೆರಿಗಳು, `EXISTS`, `COLLATE`, `AT TIME ZONE` ಮತ್ತು `DEFAULT`.
- `TypeName`:ಕ್ವಾಲಿಫೈಡ್ ಹೆಸರುಗಳು, ವಿಧ ಸಂಶೋಧಕಗಳು, ಆರೇ ಆಯಾಮಗಳು ಮತ್ತು ಪಾರ್ಸ್ ಮಾಡಿದ `SqlType`.

### ಡಯಾಗ್ನಾಸ್ಟಿಕ್ಸ್

- `Error`:ವರ್ಗ, ಸಂದೇಶ, ಸಾಲು ಸಂಖ್ಯೆ, ಕಾಲಮ್ ಸಂಖ್ಯೆ ಮತ್ತು ಬೈಟ್ ಆಫ್‌ಸೆಟ್; `sqlstate` `42601`, `54001` ಅಥವಾ `22025` ಅನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ; `to_pg_diag` ಸ್ಥಾನ ಮಾಹಿತಿಯನ್ನು ಒಳಗೊಂಡಿರುತ್ತದೆ.
- ಸುತ್ತುಳಿದ ಆಳ `ParseOpt::max_depth` (ಡೀಫಾಲ್ಟ್ ಮೌಲ್ಯ 192; ಶೂನ್ಯ ಮೌಲ್ಯ ಡೀಫಾಲ್ಟ್‌ಗೆ ಮರಳುತ್ತದೆ) ಅನ್ನು ಮೀರಿದರೆ, `stack depth limit exceeded` ಅನ್ನು ಹಿಂತಿರುಗಿಸಲಾಗುತ್ತದೆ.

## ರಿಗ್ರೆಸ್ಷನ್ ಗೇಟ್

ಏಕೀಕರಣ ಪರೀಕ್ಷೆಯು `tool/pg_manifest.json` ನಿಂದ ಎಲ್ಲಾ ಪ್ರಥಮ ಹಂತದ ಪರೀಕ್ಷಾ ಸೆಟ್‌ಗಳನ್ನು ಲೋಡ್ ಮಾಡಿ, `pg/src/test/regress/sql` ನಲ್ಲಿನ ಪ್ರತಿ ಹೇಳಿಕೆಯನ್ನು ಒಂದೊಂದಾಗಿ ವಿಶ್ಲೇಷಿಸುತ್ತದೆ.  ಕಾರಣ: ಅನುವಾದ ಕಾಣೆಯಾಗಿದೆ

ಮಾತ್ರ `expected` ನಲ್ಲಿ ದೋಷವೆಂದು ಗುರುತಿಸಲಾದ ನಕಾರಾತ್ಮಕ ಉದಾಹರಣೆಗಳನ್ನು ಮತ್ತು ಸರ್ವರ್‌ಗೆ ಎಂದಿಗೂ ಕಳುಹಿಸಲಾಗದ ಫಿಕ್ಸಚರ್ ತುಂಡುಗಳನ್ನು (ಉದಾ: psql ಚರ ವಿಸ್ತರಣೆ (`:name`) ಮತ್ತು `\p`/`\r` ಕ್ವೆರಿ ಬಫರ್ ಆದೇಶಗಳು) ಅಳಿವಿಸಿ; ಉಳಿದ ಎಲ್ಲಾ ಪ್ರಥಮ ಹಂತದ ಹೇಳಿಕೆಗಳು ಯಾವುದೇ ಫೇಲ್ ಇಲ್ಲದೆ ವಿಶ್ಲೇಷಣೆಯಲ್ಲಿ ಯಶಸ್ವಿಯಾಗಬೇಕು.  ಕಾರಣ: ಅನುವಾದ ಕಾಣೆಯಾಗಿದೆ
