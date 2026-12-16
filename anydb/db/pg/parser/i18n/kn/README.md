# anydb_parser

PostgreSQL 19 SQL ಫ್ರಂಟ್‌ಎಂಡ್: ಒಂದೇ ಪಾಸ್‌ದ DFA ಲೆಕ್ಸರ್, ಸಮತಟ್ಟಾದ `AstArena`, ಮತ್ತು ಸುರುಳಿಗಿಳಿವಿಕೆ ಪಾರ್ಸರ್.

ಪ್ರಶ್ನೆಗಳು, DML, DDL, ಅಧಿಕಾರಗಳು, ಸौದ್ಯಗಳು, ವಿಶ್ಲೇಷಣಾ ವಿಧಿಸಂಸ್ಕಾರಗಳು, ಬಹು-ಸಂಸ್ಥಾ ವಿಸ್ತಾರಗಳು, ಮತ್ತು ತಾಂತ್ರಿಕ ಪ್ರತಿಬ್ಬಂತು ಆದೇಶಗಳನ್ನು ಒಳಗೊಂಡಿದೆ; `i8`..`u128` ವಿಸ್ತೃತ ಪೂರ್ಣಾಂಕ ಪ್ರಕಾರಗಳು ಮತ್ತು `$n` / `:name` ಪ್ಯಾರಾಮೀಟರ್‌ಗಳೊಂದಿಗೆ.

ಛೇದಗಳು ಮತ್ತು ಅಕ್ಷರಸಮೂಹಗಳು ಮೂಲದಿಂದ ನೇರವಾಗಿ ಒಳಗೊಳ್ಳಲಾಗುತ್ತವೆ; ಕೀವಾರ್ಡ್‌ಗಳನ್ನು ಸಂಪುಟ-ಸಮಯ `phf` ಕೋಷ್ಟಕದ ಮೂಲಕ ವಿಂಗಡಿಸಲಾಗುತ್ತದೆ. ವಿಧಿಸಂಸ್ಕಾರ, ಅಭಿವ್ಯಕ್ತಿ, ಮತ್ತು ಛೇದ ಗಣಗಳು ನಿರಂತರ ಗಣ ಪೂಲ್‌ನಲ್ಲಿ ಇವುಗಳನ್ನು `StmtId`, `ExprAstId`, ಮತ್ತು `NodeList` ಮೂಲಕ ವಿಳಾಸೀಕರಿಸಲಾಗುತ್ತದೆ; ಪ್ರತ್ಯೇಕ ಗಣವೊಂದು `Box` ಅಥವಾ ಜೋಡಿ `Vec` ಹಂಚಿಕೆಯನ್ನು ಮಾಡುವುದಿಲ್ಲ.

## ಬಳಕೆ

ಒಂದು ಪ್ರಶ್ನೆಯನ್ನು ಪಾರ್ಸ್ ಮಾಡಿ CTEಗಳು ಮತ್ತು ಸೆಟ್‌ ಆಪರೇಷನ್‌ಗಳನ್ನು ಪರಿಶೀಲಿಸಿ:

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

DML ಅನ್ನು ಪಾರ್ಸ್ ಮಾಡಿ ಸಂಘರ್ಷ ನಿರ್ವಹಣೆ ಮತ್ತು `RETURNING` ಅನ್ನು ಪರಿಶೀಲಿಸಿ:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // ಬಹು-ಸಾಲು VALUES, ON CONFLICT, ಮತ್ತು RETURNING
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

ಸೂತ್ರಗಳನ್ನು ಪಾರ್ಸ್ ಮಾಡಲು ಮಾತ್ರ `parse_expression` ಬಳಸಿ:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // ವಿಸ್ತರಿಸಿದ ಪ್ರಕಾರಗಳು ಮತ್ತು ಹೆಸರಿಡಲಾದ ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು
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

- `SELECT`: `WITH [RECURSIVE]`, ಸೆಟ್ ಕಾರ್ಯಾಚರಣೆಗಳು, ಗುಂಪು ಸೆಟ್‌ಗಳು, ವಿಂಡೋಗಳು, `ORDER BY`/`LIMIT`/`FETCH`, ಸಾಲು ಲಾಕಿಂಗ್, `FROM` ಫಂಕ್ಷನ್‌ಗಳು, `WITH ORDINALITY`, ಮತ್ತು `ROWS FROM`.
- ವೆಕ್ಟರ್ ಆಪರೇಟರ್‌ಗಳು `<->`, `<=>`, `<#>`, `<+>` ಸಾಮಾನ್ಯ ಆಪರೇಟರ್ ಪ್ರೊಟಿಕಾಶೆಯಿಂದ ಪಾರ್ಸ್ ಮಾಡಲಾಗುತ್ತವೆ ಮತ್ತು ಗುರಿ ಕಾಲಮ್‌ಗಳಲ್ಲಿ, `WHERE` ಮತ್ತು `ORDER BY` ನಲ್ಲಿ ಕಾಣಿಸಿಕೊಳ್ಳಬಹುದು.
- `INSERT`: ಹಲವು ಸಾಲುಗಳ `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` ಸಿಂಟ್ಯಾಕ್ಸ್ ನಿರ್ಧಾರ: ಕೊರೆಯಿರುವ `RETURNING`, ಕೊರೆಯಿರುವ ಆರ್ಬಿಟ್ರೇಷನ್ ಗುರಿ, ಅಥವಾ `RETURNING WITH` ಆಲಿಯಾಸ್ ಏರಿಕೆ — ಇವು ಎಲ್ಲವೂ ಪಾರ್ಸ್ ಸಮಯದಲ್ಲಿ `42601` ಮರುಪಿಡಿಸುತ್ತವೆ; ಒಂದೇ ಬದಿ ಮಾತ್ರ ಪುನರ್ರಚನೆಗೊಂಡಾಗ, ಇತರ ಬದಿಯ ಡೀಫಾಲ್ಟ್ `old`/`new` ಆಲಿಯಾಸ್‌ನೊಂದಿಗೆ ಏರ್ಪಡುವ ಸ್ಪಷ್ಟ ಆಲಿಯಾಸ್ ಹಾಗೆಯೂ ದೋಷ ಉಂಟುಮಾಡುತ್ತದೆ.
- `UPDATE`: `SET` ನಿಯೋಜನೆ, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, ಜಾಯಿನ್ ಮೂಲ, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/path/`PROGRAM`, ಕ್ವೆರಿ ಮೂಲ, ಮತ್ತು ಎಲ್ಲಾ ಆಯ್ಕೆ ರೂಪಗಳು.

DDL ಮತ್ತು ಅನುಮತಿಗಳು:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, ಮತ್ತು `SET`/`SHOW`/`RESET` ಮೂಲಕ `org` ಮುಂತಾದ ಸೆಶನ್ ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- ಕಾಲಮ್ ನಿರ್ಬಂಧಗಳು, ಟೇಬಲ್ ನಿರ್ಬಂಧಗಳು, ಪ್ರಮುಖ/ಬಾಹ್ಯ ಕೀಗಳು, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` ಸಹಿತ `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, ಮತ್ತು ಐಡೆಂಟಿಟಿ ಕಾಲಮ್‌ಗಳು.
- `INDEX` `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, ಭಾಗೀಯ ಇಂಡೆಕ್ಸ್‌ಗಳು, ಮತ್ತು ಆಕ್ಸೆಸ್ ವಿಧಾನಗಳೊಂದಿಗೆ; ಇದರಲ್ಲಿ `hnsw`/`ivfflat` ಗಾಗಿ `vector_l2_ops`, `vector_cosine_ops`, ಮತ್ತು `vector_ip_ops` ಓಪರೇಟರ್ ಕ್ಲಾಸ್‌ಗಳನ್ನು ಒಳಗೊಂಡಿದೆ.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (ಕಾಲಮ್ ಪಟ್ಟಿ ಮತ್ತು `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: ಸಂಪರ್ಕ ಸ್ಟ್ರಿಂಗ್, ಪಬ್ಲಿಕೇಶನ್ ಪಟ್ಟಿ, `REFRESH`, `ENABLE`/`DISABLE`, ಮತ್ತು ಆಯ್ಕೆಗಳು.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- ಸಾಲು-ಮಟ್ಟದ ಭದ್ರತೆ: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

ನಿಯಂತ್ರಣ ಮತ್ತು ನಿರ್ಣಯನ:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, ಮತ್ತು `FORMAT` ಆಯ್ಕೆಗಳೊಂದಿಗೆ, ಜೊತೆಗೆ `DO $$ ... $$`.
- ಉಪಯೋಗಿ ಹೇಳಿಕೆಗಳು: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-ನಲ್ಲಿ ಪ್ರತ್ಯೇಕವಾಗಿ ಮಾದರಿಯಾಗಿಸಲಾಗದ ಹೇಳಿಕೆಗಳು (ಉದಾ., `REINDEX`) ಬ್ರಾಕೆಟ್-ಮ್ಯಾಚಿಂಗ್ ಮಾನ್ಯತೆ ಪಾಸಾದ ನಂತರವೂ ತಮ್ಮ ಕೀವರ್ಡ್‌ಗಳು ಮತ್ತು ವ್ಯಾಪ್ತಿಯನ್ನು `Stmt::Generic` ಆಗಿ ಉಳಿಸಿಕೊಳ್ಳುತ್ತವೆ; ತಿಳಿಯದ ಅಥವಾ ಸಂಖ್ಯೆಯಿಂದ ಪ್ರಾರಂಭವಾಗುವ ಅಮಾನ್ಯ ಹೇಳಿಕೆಗಳನ್ನು ದೋಷಗಳಾಗಿ ತಿರಸ್ಕರಿಸಲಾಗುತ್ತದೆ.

walsender ಟೆಕ್ಸ್ಟ್ ರಿಪ್ಲಿಕೇಷನ್ ಪ್ರೋಟೋಕಾಲ್ SQL ಲೆಕ್ಸರ್ ಅನ್ನು ದಾಟಿ ಹೋಗುವ ನಿರ್ದಿಷ್ಟ ಪ್ರವೇಶ ಬಿಂದುವಿನ ಮೂಲಕ ಪಾರ್ಸ್ ಮಾಡಲ್ಪಡುತ್ತದೆ; ಇದು `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, ಮತ್ತು `START_REPLICATION` ಅನ್ನು ಒಳಗೊಂಡಿದೆ.

## ಮುಖ್ಯಮಾನಗಳು

### ಪ್ರವೇಶ ಬಿಂದುಗಳು

- `parse`: `;`-ವಿಭಜಿಸಿದ ಹಲವು ಹೇಳಿಕೆಗಳನ್ನು ಪಾರ್ಸ್ ಮಾಡಿ ಒಂದು `Parsed` (ಒಂದು `AstArena` ಮತ್ತು ಟಾಪ್-ಲೆವಲ್ `StmtId`ಗಳ ಪಟ್ಟಿ) ಅನ್ನು ಫಲಿತಗೊಳಿಸುತ್ತದೆ.
- `parse_with`: `ParseOpt` ಪ್ರಕಾರ ಹಲವು ಹೇಳಿಕೆಗಳನ್ನು ಪಾರ್ಸ್ ಮಾಡುತ್ತದೆ; ಪುನರಾವರ್ತನೆ ಆಳ ಮಿತಿಯನ್ನು ಕಡಿಮೆ ಮಾಡಬಹುದು.
- `parse_expression`: ಒಂದು ಅಭಿವ್ಯಕ್ತಿಯನ್ನು ಪಾರ್ಸ್ ಮಾಡಿ ಅರೇನಾ ಮತ್ತು ಒಂದು `ExprAstId` ಅನ್ನು ಫಲಿತಗೊಳಿಸುತ್ತದೆ.
- `parse_expression_with`: `ParseOpt` ಪ್ರಕಾರ ಒಂದು ಅಭಿವ್ಯಕ್ತಿಯನ್ನು ಪಾರ್ಸ್ ಮಾಡುತ್ತದೆ.
- `parse_replication_cmd`: ಒಂದು walsender ರಿಪ್ಲಿಕೇಷನ್ ಆದೇಶವನ್ನು ಪಾರ್ಸ್ ಮಾಡಿ ಒಂದು `ReplicationCmd` ಅನ್ನು ಫಲಿತಗೊಳಿಸುತ್ತದೆ.
- `Lexer`: `Token`ಗಳನ್ನು ಒಂದೊಂದಾಗಿ ಕೊಡುತ್ತದೆ.
- `lookup`: ಕಂಪೈಲ್-ಟೈಮ್ ಕೀವರ್ಡ್ ಪಟ್ಟಿಯನ್ನು ಪರಿಶೀಲಿಸುತ್ತದೆ.

### ನೋಡ್ ಪೂಲ್‌ಗಳು

- `AstArena`: ಒಂದೇ ನೋಡ್ ಪೂಲ್ ಮತ್ತು ಉಪ-ನೋಡ್ ಲಿಂಕ್ ಪೂಲ್; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ಇಂಡೆಕ್ಸ್ ಹ್ಯಾಂಡಲ್‌ಗಳು; `Span` ಒಂದು ಬೈಟ್ ವ್ಯಾಪ್ತಿಯನ್ನು ದಾಖಲಿಸುತ್ತದೆ.
- `NodeList`: ಒಂದು ನಿರಂತರ ಉಪ-ನೋಡ್ ವ್ಯಾಪ್ತಿ; `list_slice` ಮತ್ತು `list_iter` ಗಳಿಗೆ ಯಾವುದೇ ಆಲೋಕೆಶನ್ ಬೇಡ.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, ಮತ್ತು `Generic`.

### ಅಭಿವ್ಯಕ್ತಿಗಳು

- `Expr`: ಕಾಲಮ್ ಸೂಚನೆಗಳು, ಲಿಟರಲ್‌ಗಳು, ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು, ಯುನರಿ/ಬೈನರಿ ಕಾರ್ಯಸೂಚಿಗಳು, `IS`-ಪರಿಸರ ಪರಿಕಲ್ಪನೆಗಳು, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, ಕ್ಯಾಸ್ಟ್‌ಗಳು, ಸಬ್‌ಸ್ಕ್ರಿಪ್ಟ್‌ಗಳು, ಫೀಲ್ಡ್ ಆಯ್ಕೆ, ಫಂಕ್ಷನ್ ಕಾಲ್‌ಗಳು, `CASE`, ಅರೇಗಳು, ಕೋರು ಕಂಸ್ಟ್ರಕ್ಟರ್‌ಗಳು, ಉಪ-ಪ್ರಶ್ನೋತ್ತರಗಳು, `EXISTS`, `COLLATE`, `AT TIME ZONE`, ಮತ್ತು `DEFAULT`.
- `TypeName`: ಕ್ವಾಲಿಫೈಡ್ ಹೆಸರುಗಳು, ಟೈಪ್ ಮೋಡೈಫಯರ್‌ಗಳು, ಅರೇ ಪರಿಮಾಣಗಳು, ಮತ್ತು ಪಾರ್ಸ್ ಮಾಡಿದ `SqlType`.

### ಡಯಾಗ್ನಾಸ್ಟಿಕ್ಸ್

- `Error`: ಶ್ರೇಣಿ, ಸಂದೇಶ, ಸ್ತರ, ಕಾಲಮ್, ಮತ್ತು ಬೈಟ್ ಆಫ್‌ಸೆಟ್; `sqlstate` `42601`, `54001`, ಅಥವಾ `22025` ಅನ್ನು ಫಲಿತಗೊಳಿಸುತ್ತದೆ; `to_pg_diag` ಮೂಲ ಸ್ಥಾನವನ್ನು ಒಳಗೊಳ್ಳುತ್ತದೆ.
- ನಿಸ್ಟಿಂಗ್ ಆಳ `ParseOpt::max_depth` (ಡೀಫಾಲ್ಟ್ 192; ಶೂನ್ಯ ಮೌಲ್ಯವು ಡೀಫಾಲ್ಟ್ ಅನ್ನು ಮರಳಿಸುತ್ತದೆ) ಗೆ ಮೀರಿದರೆ, `stack depth limit exceeded` ಅನ್ನು ಫಲಿತಗೊಳಿಸಲಾಗುತ್ತದೆ.

## ರಿಗ್ರೆಷನ್ ಗೇಟ್

ಸಂಯೋಜನಾ ಪರೀಕ್ಷೆಗಳು `tool/pg_manifest.json`‌ನಿಂದ ಎಲ್ಲಾ Tier-1 ಸೂಟ್‌ಗಳನ್ನು ಲೋಡ್ ಮಾಡಿ, `pg/src/test/regress/sql`‌ನಲ್ಲಿರುವ ಪ್ರತಿ ಹೇಳಿಕೆಯನ್ನೂ ಪ್ರತ್ಯೇಕವಾಗಿ ಪಾರ್ಸ್ ಮಾಡುತ್ತವೆ.

`expected`‌ನಲ್ಲಿ ದೋಷವೆಂದು ಗುರುತಿಸಲಾದ ಋಣಾತ್ಮಕ ಉದಾಹರಣೆಗಳು ಮತ್ತು ಸರ್ವರ್‌ಗೆ ಯಾವಾಗಲೂ ಕಳುಹಿಸಲಾಗುವುದಿಲ್ಲದ ಫ್ಯಾಕ್ಸರ್ ತುಣುಕುಗಳು—ಉದಾಹರಣೆಗೆ psql ವೇರಿಯಬಲ್ ವಿಸ್ತಾರಣೆಗಳು (`:name`) ಮತ್ತು `\p`/`\r` ಕ್ವೆರಿ-ಬಫರ್ ಕಮಾಂಡ್‌ಗಳು—ಹೊರಗಡೆಯಿಸಲ್ಪಡುತ್ತವೆ; ಉಳಿದಿರುವ ಎಲ್ಲಾ Tier-1 ಹೇಳಿಕೆಗಳು ಶೂನ್ಯ ವಿಫಲತೆಗಳೊಂದಿಗೆ ಪಾರ್ಸ್ ಆಗಬೇಕು.
