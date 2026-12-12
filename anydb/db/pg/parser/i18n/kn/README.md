# anydb_parser

PostgreSQL 19 SQL ಫ್ರಂಟ್‌ಎಂಡ್: ಏಕ-ಸ್ಕ್ಯಾನ್ DFA ಟೋಕನೈಸರ್, ಸಮತಟ್ಟಾದ `AstArena` ಮತ್ತು ರಿಕರ್ಸಿವ್ ಡಿಸೆಂಟ್ ಪಾರ್ಸರ್.

ಕ್ವೆರೀಗಳು, DML, DDL, ಅನುಮತಿಗಳು, ಟ್ರಾನ್ಸಾಕ್ಷನ್‌ಗಳು, ಡಯಾಗ್ನೋಸ್ಟಿಕ್ ಸ್ಟೇಟಮೆಂಟ್‌ಗಳು, ಮಲ್ಟಿ-ಟೆನೆಂಟ್ ವಿಸ್ತರಣೆಗಳು ಮತ್ತು ಲಾಜಿಕಲ್ ರೆಪ್ಲಿಕೇಶನ್ ಕಮಾಂಡ್‌ಗಳನ್ನು ಒಳಗೊಂಡಿದ್ದು, `i8`..`u128` ವಿಸ್ತೃತ ಪೂರ್ಣಾಂಕ ಪ್ರಕಾರಗಳು, `$n` ಮತ್ತು `:name` ಪ್ಯಾರಾಮೀಟರ್‌ಗಳನ್ನು ಒದಗಿಸುತ್ತದೆ.

ಐಡೆಂಟಿಫೈಯರ್‌ಗಳು ಮತ್ತು ಲಿಟರಲ್‌ಗಳನ್ನು ಮೂಲ ಕೋಡ್‌ನಿಂದ ನೇರವಾಗಿ ಬೋರೋ ಮಾಡಲಾಗುತ್ತದೆ; ಕೀ‌ವರ್ಡ್‌ಗಳನ್ನು ಕಂಪೈಲ್‌ಟೈಮ್ `phf` ಕೋಷ್ಟಕದ ಮೂಲಕ ವರ್ಗೀಕರಿಸಲಾಗುತ್ತದೆ. ಸ್ಟೇಟಮೆಂಟ್‌, ಎಕ್ಸ್‌ಪ್ರೆಶನ್ ಮತ್ತು ಕ್ಲಾಸ್ ನೋಡ್‌ಗಳನ್ನು ಸತತ ನೋಡ್ ಪೂಲ್‌ನಲ್ಲಿಡಲಾಗಿದೆ, `StmtId`, `ExprAstId` ಮತ್ತು `NodeList` ಮೂಲಕ ವಿಳಾಸಗೊಳಿಸಲಾಗುತ್ತದೆ; ಒಂದೇ ನೋಡ್ `Box` ಅಥವಾ ನೆಸ್ಟೆಡ್ `Vec` ಅನ್ನು ಉಂಟುಮಾಡುವುದಿಲ್ಲ.

## ಬಳಕೆ

ಕ್ವೆರಿಯನ್ನು ಪಾರ್ಸ್ ಮಾಡಿ CTE ಮತ್ತು ಸೆಟ್ ಆಪರೇಶನ್‌ಗಳನ್ನು ಪರಿಶೀಲಿಸಿ:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // ರಿಕರ್ಸಿವ್ CTE ಅನ್ನು ಪಾರ್ಸ್ ಮಾಡಿ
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

DML ಅನ್ನು ಪಾರ್ಸ್ ಮಾಡಿ ಕನ್ಫ್ಲಿಕ್ಟ್ ಹ್ಯಾಂಡ್ಲಿಂಗ್ ಮತ್ತು `RETURNING` ಅನ್ನು ಪರಿಶೀಲಿಸಿ:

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

ಎಕ್ಸ್‌ಪ್ರೆಶನ್‌ಗಳನ್ನು ಮಾತ್ರ ಪಾರ್ಸ್ ಮಾಡುವಾಗ `parse_expression` ಬಳಸಿ:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // ವಿಸ್ತೃತ ಪ್ರಕಾರಗಳು ಮತ್ತು ನಾಮಿತ ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## ಸ್ಟೇಟಮೆಂಟ್ ವ್ಯಾಪ್ತಿ

ಕ್ವೆರೀ ಮತ್ತು ಡೇಟಾ ಮ್ಯಾನಿಪುಲೇಶನ್:

- `SELECT`: `WITH [RECURSIVE]`, ಸೆಟ್ ಆಪರೇಶನ್‌ಗಳು, ಗ್ರೂಪ್ ಸೆಟ್‌ಗಳು, ವಿಂಡೋಗಳು, `ORDER BY`/`LIMIT`/`FETCH`, ರೋ-ಲಾಕ್, `FROM` ಫಂಕ್ಷನ್‌ಗಳು, `WITH ORDINALITY` ಮತ್ತು `ROWS FROM`.
- ವೆಕ್ಟರ್ ಆಪರೇಟರ್‌ಗಳಾದ `<->`, `<=>`, `<#>`, `<+>` ಅನ್ನು ಸಾಮಾನ್ಯ ಆಪರೇಟರ್ ಪ್ರಾಥಮಿಕತೆಯ ಪ್ರಕಾರ ಪಾರ್ಸ್ ಮಾಡಲಾಗುತ್ತದೆ; ಅವುಗಳನ್ನು ಟಾರ್ಗೆಟ್ ಕಾಲಮ್, `WHERE` ಮತ್ತು `ORDER BY` ನಲ್ಲಿ ಬಳಸಬಹುದು.
- `INSERT`: ಬಹು-ಸಾಲು `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` ಸಿಂಟ್ಯಾಕ್ಸ್ ಗೇಟ್‌ಕೀಪಿಂಗ್: `RETURNING` ಇಲ್ಲದಿದ್ದರೆ, ಆರ್ಬಿಟ್ರೇಶನ್ ಟಾರ್ಗೆಟ್ ಇಲ್ಲದಿದ್ದರೆ ಅಥವಾ `RETURNING WITH` ಅಲಿಯಾಸ್ ದೊಂಕಿ ಹೊಂದಿದ್ದರೆ, ಪಾರ್ಸಿಂಗ್ ಹಂತದಲ್ಲೇ `42601` ಕಾಣಿಸುತ್ತದೆ; ಒಂದು ಪಕ್ಷವನ್ನು ಮಾತ್ರ ಪುನರ್‌ರಚಿಸಿದಾಗ, ಸ್ಪಷ್ಟ ಅಲಿಯಾಸ್ ಮತ್ತು ಇನ್ನೊಂದು ಪಕ್ಷದ ಡೀಫಾಲ್ಟ್ `old`/`new` ಒಂದೇ ಹೆಸರನ್ನು ಹೊಂದಿದ್ದರೂ ಅದೇ ರೀತಿ ದೋಷ ಉಂಟಾಗುತ್ತದೆ.
- `UPDATE`: `SET` ಅಸೈನ್‌ಮೆಂಟ್‌ಗಳು, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, ಜಾಯಿಂಟ್ ಮೂಲಗಳು, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/ಪಾತ್/`PROGRAM`, ಕ್ವೆರೀ ಮೂಲ ಮತ್ತು ಎಲ್ಲ ಆಯ್ಕೆ ರೂಪಗಳು.

DDL ಮತ್ತು ಅನುಮತಿಗಳು:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, ಹಾಗೂ `SET`/`SHOW`/`RESET` ನ `tenant` ಸೇರಿದಂತೆ ಸೆಶನ್ ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- ಕಾಲಮ್ ನಿರ್ಬಂಧಗಳು, ಟೇಬಲ್ ನಿರ್ಬಂಧಗಳು, ಪ್ರೈಮರಿ ಮತ್ತು ಫಾರೆನ್ ಕೀಗಳು, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` ನ `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, ಐಡೆಂಟಿಟಿ ಕಾಲಮ್‌ಗಳು.
- `INDEX` ನ `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, ಭಾಗಶಃ ಇಂಡೆಕ್ಸ್‌ಗಳು ಮತ್ತು ಆಕ್ಸೆಸ್ ವಿಧಾನಗಳು, `hnsw`/`ivfflat` ನ `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` ಆಪರೇಟರ್ ವರ್ಗಗಳು ಸೇರಿವೆ.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (ಕಾಲಮ್ ಪಟ್ಟಿ ಮತ್ತು `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: ಕನೆಕ್ಷನ್ ಸ್ಟ್ರಿಂಗ್‌ಗಳು, ಪಬ್ಲಿಕೇಶನ್ ಪಟ್ಟಿಗಳು, `REFRESH`, `ENABLE`/`DISABLE` ಮತ್ತು ಆಯ್ಕೆಗಳು.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- ರೋ-ಲೆವೆಲ್ ಸೆಕ್ಯುರಾಟಿ: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

ನಿಯಂತ್ರಣ ಮತ್ತು ಡಯಾಗ್ನೋಸ್ಟಿಕ್ಸ್:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` ನ `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ಮತ್ತು `FORMAT` ಆಯ್ಕೆಗಳು, ಹಾಗೆಯೇ `DO $$ ... $$`.
- ಸ್ಟ್ರಕ್ಚರ್ಡ್ ಟೂಲ್ ಸ್ಟೇಟಮೆಂಟ್‌ಗಳು: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

ಒಂದೊಂದಾಗಿ ಮಾದರಿಗೊಳಿಸಲಾಗದ PostgreSQL ಹೇಳಿಕೆಗಳು (ಉದಾ. `REINDEX`) ಕವಚ ಜೋಡಿ ಪರಿಶೀಲನೆಯಲ್ಲಿ ಯಶಸ್ವಿಯಾದ ನಂತರ `Stmt::Generic` ಮೂಲಕ ಕೀವರ್ಡ್‌ಗಳು ಮತ್ತು ವ್ಯಾಪ್ತಿಯನ್ನು ಉಳಿಸಿಕೊಳ್ಳುತ್ತವೆ; ಅಜ್ಞಾತ ಪದಗಳಿಂದ ಅಥವಾ ಸಂಖ್ಯೆಗಳಿಂದ ಆರಂಭವಾಗುವ ಅಕ್ರಮ ಹೇಳಿಕೆಗಳು ನೇರವಾಗಿ ದೋಷವನ್ನು ವರದಿ ಮಾಡುತ್ತವೆ.

walsender ನಕಲು ಪಠ್ಯ ಪ್ರೋಟೋಕಾಲ್ ಸ್ವತಂತ್ರ ಪ್ರವೇಶಬಿಂದುವಿನಿಂದ ವಿಶ್ಲೇಷಿಸಲ್ಪಡುತ್ತದೆ, SQL ಟೋಕನೈಸರ್ ಮೂಲಕ ಹಾದುಹೋಗುವುದಿಲ್ಲ; `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ಮತ್ತು `START_REPLICATION` ಅನ್ನು ಮರುಬರೆಯುತ್ತದೆ.

## ಇಂಟರ್ಫೇಸ್

### ಪ್ರವೇಶಬಿಂದುಗಳು

- `parse`: `;` ಮೂಲಕ ವಿಭಜಿಸಲಾದ ಹಲವಾರು ಹೇಳಿಕೆಗಳನ್ನು ವಿಶ್ಲೇಷಿಸಿ, `Parsed` ಅನ್ನು (`AstArena` ಮತ್ತು ಅತ್ಯುನ್ನತ ಮಟ್ಟದ `StmtId` ಪಟ್ಟಿ) ಹಿಂತಿರುಗಿಸುತ್ತದೆ.
- `parse_with`: `ParseOpt` ಪ್ರಕಾರ ಹಲವಾರು ಹೇಳಿಕೆಗಳನ್ನು ವಿಶ್ಲೇಷಿಸುತ್ತದೆ; ಪುನರಾವರ್ತನಾ ಆಳದ ಗರಿಷ್ಠ ಮಿತಿಯನ್ನು ಕಡಿಮೆ ಮಾಡಬಹುದು.
- `parse_expression`: ಒಂದೇ ಅಭಿವ್ಯಕ್ತಿಯನ್ನು ವಿಶ್ಲೇಷಿಸಿ, arena ಮತ್ತು `ExprAstId` ಅನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ.
- `parse_expression_with`: `ParseOpt` ಪ್ರಕಾರ ಒಂದೇ ಅಭಿವ್ಯಕ್ತಿಯನ್ನು ವಿಶ್ಲೇಷಿಸುತ್ತದೆ.
- `parse_replication_cmd`: ಒಂದು walsender ನಕಲು ಆದೇಶವನ್ನು ವಿಶ್ಲೇಷಿಸಿ, `ReplicationCmd` ಅನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ.
- `Lexer`: ಒಂದೊಂದಾಗಿ `Token` ಗಳನ್ನು ಉತ್ಪಾದಿಸುತ್ತದೆ.
- `lookup`: ಕಂಪೈಲ್-ಸಮಯದ ಕೀವರ್ಡ್ ಪಟ್ಟಿಯನ್ನು ಹುಡುಕುತ್ತದೆ.

### ನೋಡ್ ಪೂಲ್

- `AstArena`: ಏಕೈಕ ನೋಡ್ ಪೂಲ್ ಮತ್ತು ಮಗ-ನೋಡ್ ಲಿಂಕ್ ಪೂಲ್; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ಸೂಚ್ಯಂಕ ಹ್ಯಾಂಡಲ್‌ಗಳು; `Span` ಬೈಟ್ ವ್ಯಾಪ್ತಿಯನ್ನು ದಾಖಲಿಸುತ್ತದೆ.
- `NodeList`: ಸತತ ಮಗ-ನೋಡ್ ವ್ಯಾಪ್ತಿ, `list_slice`, `list_iter` ಗೆ ವಿಭಜನೆ ಅಗತ್ಯವಿಲ್ಲ.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` ಮತ್ತು `Generic`.

### ಅಭಿವ್ಯಕ್ತಿಗಳು

- `Expr`: ಕಾಲಮ್ ಉಲ್ಲೇಖಗಳು, ಲಿಟರಲ್‌ಗಳು, ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು, ಏಕಾರಿ/ದ್ವಿಆರಿ ಕಾರ್ಯಾಚರಣೆಗಳು, `IS` ಸರಣಿ ಪ್ರೆಡಿಕೇಟ್‌ಗಳು, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, ಬಲವಂತ ಪರಿವರ್ತನೆ, ಸೂಚ್ಯಂಕ, ಫೀಲ್ಡ್ ಆಯ್
- `TypeName`: ನಿರ್ದಿಷ್ಟ ಹೆಸರು, ಪ್ರಕಾರ ಶೋಧನೆಗಳು, ಅರೇ ಅಯಾಮಗಳು ಮತ್ತು ವಿಶ್ಲೇಷಿಸಿದ `SqlType`.

### ರೋಗನಿರ್ಣಯ

- `Error`: ವರ್ಗ, ಸಂದೇಶ, ಸಾಲು, ಕಾಲಂ ಮತ್ತು ಬೈಟ್ ಆಫ್‌ಸೆಟ್; `sqlstate` `42601`, `54001` ಅಥವಾ `22025` ಅನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ; `to_pg_diag` ಸಾಲು ಸ್ಥಾನವನ್ನು ಒಳಗೊಂಡಿರುತ್ತದೆ.
- ನೆಸ್ಟಿಂಗ್ ಆಳವು `ParseOpt::max_depth` (ಡೀಫಾಲ್ಟ್ 192, ಶೂನ್ಯ ಮೌಲ್ಯವು ಡೀಫಾಲ್ಟ್‌ಗೆ ಮರಳಿಸುತ್ತದೆ) ಮೀರಿದರೆ `stack depth limit exceeded` ಅನ್ನು ಹಿಂತಿರುಗಿಸಲಾಗುತ್ತದೆ.

## ರಿಗ್ರೆಶನ್ ಗೇಟ್

ಏಕೀಕೃತ ಪರೀಕ್ಷೆಗಳು `tool/pg_manifest.json` ನಲ್ಲಿರುವ ಎಲ್ಲಾ Tier-1 ಸೂಟ್‌ಗಳನ್ನು ಓದಿ, `pg/src/test/regress/sql` ನಲ್ಲಿರುವ ಹೇಳಿಕೆಗಳನ್ನು ಒಂದೊಂದಾಗಿ ವಿಶ್ಲೇಷಿಸುತ್ತವೆ.

`expected` ದೋಷ ಎಂದು ಗುರುತಿಸಲಾದ ಋಣಾತ್ಮಕ ಉದಾಹರಣೆಗಳನ್ನೂ, psql ವೇರಿಯಬಲ್ ವಿಸ್ತರಣೆ (`:name`) ಮತ್ತು `\p`/`\r` ಕ್ವೆರಿ ಬಫರ್‌ಗಳಂತಹ ಸರ್ವರ್‌ಗೆ ಕಳುಹಿಸಲಾಗದ ಫಿಕ್ಚರ್ ಭಾಗಗಳನ್ನೂ ಮಾತ್ರ ಪಾರ್ಗಮಿಸಲಾಗುತ್ತದೆ; ಉಳಿದ ಎಲ್ಲಾ Tier-1 ಹೇಳಿಕೆಗಳಿಗೆ ಶೂನ್ಯ ವಿಶ್ಲೇಷಣೆ ವಿಫಲತೆ.
