# anydb_parser

PostgreSQL 19 SQL ශේෂාංගය: එකවර ස්කෑන්ින් DFA වචන විශ්ලේෂකයක්, සමතලා `AstArena` සහ ප්‍රතිවාදී-අවරෝහණ විශ්ලේෂකයක්.

ප්‍රශ්න කිරීම්, DML, DDL, අවසර, ගනුදෙනු, අනාවරණ ප්‍රකාශ, බහු-ඉජාරා ප්‍රසාරණ සහ තාර්කික පිටපත්කරණ නියෝග වලට ආවරණය කරයි; තවද `i8`..`u128` ප්‍රසාරණ පූර්ණාංක වර්ග සහ `$n` සහ `:name` පරාමිති සපයයි.

නිරූපක සහ අක්ෂරාංශ මූල කේතයෙන් සෘජුවම උපයාගන්නා අතර, විශේෂ වචන පරිවර්තන කාලීන `phf` වගුවෙන් වර්ගීකරණය කෙරේ; ප්‍රකාශ, ප්‍රකාශන සහ උපවාක්‍ය නෝඩ් අඛණ්ඩ නෝඩ ශෛලියක ගබඩා කර, `StmtId`, `ExprAstId` සහ `NodeList` මගින් ලිපිනය කරන අතර, එකක් නෝඩ විසින් `Box` හෝ ඇතුළත් `Vec` නිර්මාණය නොකරයි.

## භාවිතය

ප්‍රශ්න කිරීම විශ්ලේෂණය කර CTE සහ සමූහ ක්‍රියාකාරකම් පරීක්ෂා කිරීම:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // ප්‍රතිවාදී CTE විශ්ලේෂණය කිරීම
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
  // පේළි බහු VALUES, ON CONFLICT සහ RETURNING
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

ප්‍රකාශන පමණක් විශ්ලේෂණය කරන විට `parse_expression` භාවිත කරන්න:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // ප්‍රසාරණ වර්ග සහ නම්ගත පරාමිති
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## ප්‍රකාශ ආවරණය

ප්‍රශ්න කිරීම් සහ දත්ත මෙහෙයුම්:

- `SELECT`: `WITH [RECURSIVE]`, සමූහ ක්‍රියාකාරකම්, සමූහ ක්‍රම, වින්ඩෝ, `ORDER BY`/`LIMIT`/`FETCH`, පේළි අගුල්, `FROM` ශ්‍රිත, `WITH ORDINALITY` සහ `ROWS FROM`.
- වෙක්ටර් ක්‍රියාකාරක `<->`, `<=>`, `<#>`, `<+>` සාමාන්‍ය ක්‍රියාකාර ප්‍රමුඛතාව අනුව විශ්ලේෂණය කෙරෙන අතර, ඉලක්ක තීරු, `WHERE` සහ `ORDER BY` තුළ භාවිත කළ හැක.
- `INSERT`: පේළි බහු `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` වාක්‍ය විධි පාලනය: `RETURNING` නොමැති වීම, තීරණායක ඉලක්කයක් නොමැති වීම හෝ `RETURNING WITH` විශේෂ නාම ගැටුම් වැනි අවස්ථාවලදී විශ්ලේෂණ කාලයේදී `42601` ආපසු ලබා දේ; එක් පැත්තක් පමණක් ප්‍රතිසංස්කරණය කරන විට, පැහැදිලි විශේෂ නාමයක් අනෙක් පැත්තේ පෙරනිමි `old`/`new` සමඟ ගැටුණහොත් එයද දෝෂයක් ලෙස සලකයි.
- `UPDATE`: `SET` අගය නියම කිරීම, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, සම්බන්ධ මූලාශ්‍ර, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/පථ/`PROGRAM`, ප්‍රශ්න කිරීම් මූලාශ්‍ර සහ සියලුම විකල්ප ආකාර.

DDL සහ අවසර:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, සහ `SET`/`SHOW`/`RESET` හි `tenant` වැනි සැසි පරාමිති.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- තීරු සීමා, වගු සීමා, ප්‍රධාන සහ විදේශ යතුරු, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` හි `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, හඳුනාගැනීම් තීරු.
- `INDEX` හි `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, කොටස් දර්ශක සහ ප්‍රවේශ ක්‍රම; `hnsw`/`ivfflat` හි `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` වැනි ක්‍රියාකාර පන්ති ද ඇතුළත්.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (තීරු ලැයිස්තුව සහ `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: සම්බන්ධතා පෙළ, ප්‍රකාශන ලැයිස්තු, `REFRESH`, `ENABLE`/`DISABLE` සහ විකල්ප.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- පේළි මට්ටමේ ආරක්ෂාව: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

පාලන සහ අනාවරණ:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` හි `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` සහ `FORMAT` විකල්ප, තවද `DO $$ ... $$`.
- සැලසුම්කරණ මෙවලම් ප්‍රකාශ: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

එකින් එක නිරූපණය නොකළ PostgreSQL ප්‍රකාශ (උදා. `REINDEX`) වරහන් යුගලය පරීක්ෂාව සාර්ථක වූ පසු `Stmt::Generic` ලෙස වචනය සහ පරාසය ආරක්ෂා කර ගනී; නොදන්නා වචන හෝ අංකයකින් ආරම්භ වන අවලංගු ප්‍රකාශ සෘජුවම දෝෂ ලබා දෙයි.

walsender පිටපත් පෙළ ප්‍රොටෝකෝලය ස්වාධීන ප්‍රවේශයෙන් විශ්ලේෂණය කරන අතර SQL වචන විභේදකය හරහා යනු නැත; එය `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` සහ `START_REPLICATION` ආවරණය කරයි.

## අතුරුමුහුණත්

### ප්‍රවේශ

- `parse`: `;` මඟින් වෙන් කර ඇති ප්‍රකාශ කිහිපයක් විශ්ලේෂණය කර, `Parsed` (`AstArena` සහ ඉහළම මට්ටමේ `StmtId` ලැයිස්තුව) ආපසු ලබා දෙයි.
- `parse_with`: `ParseOpt` අනුව ප්‍රකාශ කිහිපයක් විශ්ලේෂණය කරයි; පුනරාවර්තන ගැඹුරේ උපරිම සීමාව අඩු කළ හැක.
- `parse_expression`: එක් ප්‍රකාශනයක් විශ්ලේෂණය කර, arena සහ `ExprAstId` ආපසු ලබා දෙයි.
- `parse_expression_with`: `ParseOpt` අනුව එක් ප්‍රකාශනයක් විශ්ලේෂණය කරයි.
- `parse_replication_cmd`: එක් walsender පිටපත් අණක් විශ්ලේෂණය කර, `ReplicationCmd` ආපසු ලබා දෙයි.
- `Lexer`: `Token` එකින් එක බිඳු කර නිකුත් කරයි.
- `lookup`: සංකලන කාලීන වචන සටහන් තහඩුව සොයා බලයි.

### නෝඩ් පුල්

- `AstArena`: එක් නෝඩ් පුල් සහ උප-නෝඩ් සබැඳි පුල්; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` දර්ශක හැන්ඩ්ල්; `Span` බයට් පරාසය සටහන් කරයි.
- `NodeList`: අඛණ්ඩ උප-නෝඩ් පරාසයක්, `list_slice` සහ `list_iter` සඳහා වෙන්කර ගැනීමක් අවශ්‍ය නැත.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` සහ `Generic`.

### ප්‍රකාශන

- `Expr`: තීරු යොමු, අක්ෂරාත්මක අගයන්, පරාමිතීන්, ඒකාරී/ද්විඅරී ක්‍රියා, `IS` මාලාවේ ප්‍රඩිකේට්, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, පැහැදිලි පරිවර්තන, දර්ශක, ක්ෂේත්‍ර තේරීම්, ශ්‍රිත කැඳවීම්, `CASE`, ඇරේ, පේළි ගොඩනැගීම, උප-ප්‍රශ්න, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: සීමාකෘත නාම, වර්ග සංශෝධක, ඇරේ මාන සහ විශ්ලේෂණය කළ පසු ලැබෙන `SqlType`.

### රෝගනිරීක්ෂණ

- `Error`: පන්තිය, පණිවිඩය, පේළිය, තීරුව සහ බයට් විස්ථාපනය; `sqlstate` විසින් `42601`, `54001` හෝ `22025` ආපසු ලබා දෙයි, `to_pg_diag` මඟින් අන්තර්ජාල ස්ථානයද ඇතුළත් කරයි.
- සංකීර්ණ ගැඹුර `ParseOpt::max_depth` (පෙරනිමියෙන් 192; ශුන්‍ය අගයකින් පෙරනිමියට ආපසු යයි) ඉක්මවූ විට `stack depth limit exceeded` ආපසු ලබා දෙයි.

## ප්‍රතිවාපන දොර

ඒකාබද්ධ පරීක්ෂණ `tool/pg_manifest.json` තුළ ඇති සියලුම Tier-1 කට්ටල කියවා, `pg/src/test/regress/sql` හි ප්‍රකාශ එකින් එක විශ්ලේෂණය කරයි.

`expected` ලෙස දෝෂ සලකුණු කර ඇති ඍණාත්මක නිදර්ශක, එමෙන්ම psql විචල්‍ය ප්‍රසාරණ (`:name`), `\p`/`\r` ප්‍රශ්න බෆර් වැනි සේවකයාට යවනු නොලබන ශුද්ධිකරණ කොටස් පමණක් නොසලකා හරී; ඉතිරි සියලු Tier-1 ප්‍රකාශ විශ්ලේෂණය කිරීමේදී කිසිදු අසමත් වීමක් නොමැත.
