# anydb_parser

PostgreSQL 19 SQL ඉදිරි දාරය: එක පාර DFA ශබ්දාංග විශ්ලේෂකය, පතල `AstArena` සහ ප්‍රතිවාදී පහත බැසීමේ විශ්ලේෂකය.

ප්‍රශ්න, DML, DDL, අවසර, ගනුදෙනු, විනිශ්චය ප්‍රකාශ, බහු සංවිධාන ප්‍රසාරණ සහ තාර්කික පිටපත්කරණ නියෝග ආවරණය කරයි; `i8` සිට `u128` දක්වා විස්තෘත පූර්ණ සංඛ්‍යා වර්ග සහ `$n` / `:name` පරාමිති සඳහා සහාය ලබා දේ.

නිරූපක සහ අක්ෂරාංග මූලාශ්‍ර කේතයෙන් සෘජුවම ණයට ගනු ලැබේ; විශේෂ වචන පරිවර්තන කාලීන `phf` වගුවක් මඟින් වර්ගීකරණය කෙරේ. ප්‍රකාශ, ප්‍රකාශන සහ උපවාක්‍ය නෝඩ් එක් සන්නිහිත නෝඩ් පවුලක පදිංචි වන අතර `StmtId`, `ExprAstId` සහ `NodeList` මඟින් ලිපිනය කෙරේ; තනි නෝඩ් එකකට `Box` හෝ ඇතුළත් `Vec` වෙන් කර නොදේ.

## භාවිතය

ප්‍රශ්නය විශ්ලේෂණය කර CTE සහ සමූහ ක්‍රියා පරීක්ෂා කිරීම:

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

DML විශ්ලේෂණය කර ගැටුම් කළමනාකරණය සහ `RETURNING` පරීක්ෂා කිරීම:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // බහු පේළි VALUES, ON CONFLICT සහ RETURNING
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

ප්‍රකාශන පමණක් විශ්ලේෂණය කිරීමට `parse_expression` භාවිතා කිරීම:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // විස්තෘත වර්ග සහ නාමගත පරාමිති
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## ප්‍රකාශ ව්‍යාප්තිය

ප්‍රශ්න සහ දත්ත ක්‍රියාකාරීත්වය:

- `SELECT`: `WITH [RECURSIVE]`, සමූහ ක්‍රියා, සමූහ කිරීමේ කට්ටල, වින්ඩෝ, `ORDER BY`/`LIMIT`/`FETCH`, පේළි අගුලු, `FROM` ශ්‍රිත, `WITH ORDINALITY` සහ `ROWS FROM`.
- වෙක්ටර් ක්‍රියාකාරක `<->`, `<=>`, `<#>`, `<+>` සාමාන්‍ය ක්‍රියාකාරක ප්‍රමුඛතාවය අනුව විශ්ලේෂණය කෙරේ; ඉලක්ක තීරු, `WHERE` සහ `ORDER BY` තුළ පෙනී සිටිය හැක.
- `INSERT`: බහු-පෙළ `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` වාක්‍ය විද්‍යා දළ: `RETURNING` නොමැති වීම, තීරණාත්මක ඉලක්කය නොමැති වීම, හෝ `RETURNING WITH` විකල්ප නාම ගැටුම - සියල්ල විශ්ලේෂණ අදියරේදී `42601` ආපසු ලබා දේ; එක් පැත්තක් පමණක් ප්‍රතිලේඛනය කරන විට, අනෙක් පැත්තේ දෛර්ගික `old`/`new` සමඟ ගැටෙන පැහැදිලි විකල්ප නාම ද දෝෂයක් ඇති කරයි.
- `UPDATE`: `SET` වෙන්කර ඇති කිරීම, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, join මූලාශ්‍රය, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/පථ/`PROGRAM`, ප්‍රශ්න දත්ත මූලාශ්‍ර, සහ සියලුම විකල්ප ආකාර.

DDL සහ හිමිකම්:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, සහ `SET`/`SHOW`/`RESET` මඟින් සකසන සැසි පරාමිති (උදා. `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- තීරු සීමා, වගු සීමා, ප්‍රධාන යතුර/බාහිර යතුර, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` සහිත `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, සහ අනන්‍යතා තීරු.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` සහිත `INDEX`, කොටස් දර්ශක, සහ ප්‍රවේශ ක්‍රම (`hnsw`/`ivfflat` සඳහා `vector_l2_ops`, `vector_cosine_ops` සහ `vector_ip_ops` ක්‍රියාකාරක පන්ති ඇතුළුව).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (තීරු ලැයිස්තු සහ `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: සම්බන්ධතා පෙළ, ප්‍රකාශන ලැයිස්තු, `REFRESH`, `ENABLE`/`DISABLE`, සහ විකල්ප.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- තන්හරි-පෙළ ආරක්ෂණය: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

පාලනය සහ විනිශ්‍ය:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` සහ `FORMAT` විකල්ප සහිත `EXPLAIN`, සහ `DO $$ ... $$`.
- ප්‍රායෝගික ප්‍රකාශ: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

හිතරුවෙන් ආකෘතිගත නොකරන PostgreSQL ප්‍රකාශ (උදා. `REINDEX`) කූපුරු ගැළපීමෙන් සත්‍යාපනය කළ පසු, ඒවායේ විශේෂ වචනය සහ ක්ෂේත්‍රය `Stmt::Generic` ලෙස සංරක්ෂණය කෙරේ; නොදන්නා වචනයකින් හෝ සංඛ්‍යාවකින් ආරම්භ වන අවලංගු ප්‍රකාශ දෝෂයක් ලෙස ප්‍රතික්ෂේප කෙරේ.

walsender පාඨ පිටපත්කරණ ප්‍රොටෝකෝලය විශේෂ ප්‍රවේශ ලක්ෂ්‍යයක් මඟින් විශ්ලේෂණය කෙරෙන අතර, එය SQL ශබ්දාංග විශ්ලේෂකය වටා ගනී; `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` සහ `START_REPLICATION` ආවරණය කරයි.

## Interfaces

### ප්‍රවේශ ලක්ෂ්‍ය

- `parse`: `;` මඟින් වෙන් කරන ලද ප්‍රකාශ කිහිපයක් විශ්ලේෂණය කර, `AstArena` සහ ඉහළම මට්ටමේ `StmtId` ලැයිස්තුවක් ඇතුළත් `Parsed` වස්තුවක් ආපසු ලබා දේ.
- `parse_with`: `ParseOpt` අනුව ප්‍රකාශ කිහිපයක් විශ්ලේෂණය කරයි; ප්‍රතිවාදී ගැඹුරු සීමාව අඩු කළ හැක.
- `parse_expression`: තනි ප්‍රකාශනයක් විශ්ලේෂණය කර, arena එකක් සහ `ExprAstId` එකක් ආපසු ලබා දේ.
- `parse_expression_with`: `ParseOpt` අනුව තනි ප්‍රකාශනයක් විශ්ලේෂණය කරයි.
- `parse_replication_cmd`: walsender පිටපත්කරණ නියෝග විශ්ලේෂණය කර, `ReplicationCmd` එකක් ආපසු ලබා දේ.
- `Lexer`: `Token` එකින් එක නිකුත් කරයි.
- `lookup`: compile-time keyword table විමසයි.

### Node pools

- `AstArena`: තනි නෝඩ් පවුලක් සහ උපනෝඩ් සබැඳි පවුලක්; `push`, `push_expr`, `push_stmt`, `push_list` ක්‍රම සපයයි.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` දර්ශක හැන්ඩල්; `Span` බයට් පරාසය සටහන් කරයි.
- `NodeList`: සන්නිහිත උපනෝඩ් පරාසය; `list_slice` සහ `list_iter` සඳහා මතක වෙන් කිරීමක් අවශ්‍ය නැත.
- `Stmt`：`Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` සහ `Generic`.

### Expressions

- `Expr`：තීරු යොවිතල, අකාරානුගත අගු, පරාමිතී, එකා/ද්විභාභ ආකාර, `IS` ප්‍රධානි ප්‍රකාශ, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, ආකාර පරිවර්තන, අංකිත, ක්ෂේත්‍ර තෝරාගැනීම, ශ්‍රිත ආයාචන, `CASE`, සන්පාත, පේළි නිර්මාපක, උපප්‍රශ්න, `EXISTS`, `COLLATE`, `AT TIME ZONE` සහ `DEFAULT`.
- `TypeName`：සීමිත නාම, ආකාර විශේෂක, සන්පාත මාන සහ විශ්ලේෂණය කරූ `SqlType`.

### Diagnostics

- `Error`：වර්ග, පණිවිඩ, පේළි අංක, තීරු අංක සහ බයිට විස්ථාපනය; `sqlstate` ආපසු ලබා දෙන්නේ `42601`, `54001` හෝ `22025`; `to_pg_diag` ඇතුළත් කරන්නේ ස්ථාන තොරතුරු.
- අතඃඛයාන ගැඹුර `ParseOpt::max_depth`（පෙරනිමි අගය 192; ශුන්‍ය අගය පෙරනිමි අගයට යළි ප්‍රතිස්ථාපනය） ඉක්මවූ විට `stack depth limit exceeded` ආපසු ලබා දේ.

## ප්‍රතිවර්තන පාලක

ඒකාබද්ධ පරීක්ෂණ `tool/pg_manifest.json` වෙතින් ඉතම ප්‍රථම මට්ටමේ සියලු පරීක්ෂණ කණ්ඩායම් භාරගෙන, `pg/src/test/regress/sql` තුළ ඇති එක එක ප්‍රකාශය විශ්ලේෂණය කරයි.

`expected` තුළ දෝෂ ලෙස සලකුන් යොදා ඇති ඍණ උදාහරණ සහ කිසි විටෙක සර්වරයට යවනු නොලැබෙන fixture කොටස්（psql විචල්‍ය ප්‍රසාරණ（`:name`）සහ `\p`/`\r` ප්‍රශ්න බුෆර් අණු මෙන්） පමණක් හැරහැරිය යුතුය; ඉතිරි සියලු ප්‍රථම මට්ටමේ ප්‍රකාශ විශ්ලේෂණය සාර්ථක විය යුතු අතර ශුන්‍ය අසාර්ථකතා.
