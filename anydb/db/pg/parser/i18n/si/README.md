# anydb_parser

PostgreSQL 19 SQL ශෙෂාංගය: එක්-පාස් DFA ලෙක්සරයක්, සමතලා `AstArena` එකක් සහ පුනරාවර්තී අවරෝහණ පාර්සරයක්.

ප්‍රශ්න, DML, DDL, විශේෂාධිකාර, ගනුදෙනු, අනාවරණ ප්‍රකාශ, බහු-සංවිධාන විස්තාර සහ තාර්කික ප්‍රතිනකලන අණු අවස්ථා වන අතර, `i8`..`u128` දක්වා විස්තෘත පූර්ණාංක වර්ග සහ `$n` / `:name` පරාමිති ද ඇතුළත් වේ.

නිරූපක සහ අක්ෂරාංශ මූලාශ්‍රයෙන් සෘජුවම ණයට ගනු ලැබේ; කීවර්ඩ් සංග්‍රහ කාලීන `phf` වගුවක් මඟින් වර්ගීකරණය කරනු ලැබේ. ප්‍රකාශ, ප්‍රකාශන සහ උපවාක්‍ය නෝඩ් `StmtId`, `ExprAstId` සහ `NodeList` මඟින් ලක්ෂ්‍ය කෙරෙන අඛණ්ඩ නෝඩ් පොකුරක පිහිටයි; කිසිදු තනි නෝඩයක් `Box` හෝ අන්තර්නිවසි `Vec` එකක් වෙන් කර නොගනී.

## භාවිතය

ප්‍රශ්නයක් විශ්ලේෂණය කර CTE සහ සංඛ්‍යා ක්‍රියා පරීක්ෂා කරන්න:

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

DML විශ්ලේෂණය කර ගැටුම් කළමනාකරණය සහ `RETURNING` පරීක්ෂා කරන්න:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // බහු-පේළි VALUES, ON CONFLICT සහ RETURNING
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

ප්‍රකාශන පමණක් විශ්ලේෂණය කරන විට `parse_expression` භාවිතා කරන්න:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // විස්තෘත වර්ග සහ නම්ගත පරාමිති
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

- `SELECT`: `WITH [RECURSIVE]`, සංඛ්‍යා ක්‍රියා, සමූහීකරණ සැත්, වින්ඩෝ, `ORDER BY`/`LIMIT`/`FETCH`, පේළි අගුළු, `FROM` ශ්‍රිත, `WITH ORDINALITY` සහ `ROWS FROM`.
- වෙක්ටර ක්‍රියාකාරක `<->`, `<=>`, `<#>`, `<+>` සාමාන්‍ය ක්‍රියාකාර ප්‍රමුඛතාව මඟින් විශ්ලේෂණය කරනු ලබන අතර, ඉලක්ක තීරු, `WHERE` සහ `ORDER BY` තුළ ද පෙනී සිටිය හැක.
- `INSERT`: බහු-පෙළ `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` ව්‍යුහ පාලනය: `RETURNING` ඉතිරි නොවීම, අර්බුද ඉලක්කය ඉතිරි නොවීම, හෝ `RETURNING WITH` අලිආස ගැටුම — මේ සියල්ල විශ්ලේෂණ කාලයේදී `42601` ප්‍රතිදාන වේ; එක් පසක් පමණක් නැව්-ලියූ විට, අනෙක් පසේ default `old`/`new` සමඟ ගැටෙන එක්කන් අලිආසයද ව්‍යාකූලතාවක් ඇති කරයි.
- `UPDATE`: `SET` වෙන්කර ඇති කිරීම, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, join මූලාශ්‍රය, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/path/`PROGRAM`, විමසුම් මූලාශ්‍රය, සහ විකල්ප සියලු ආකෘති.

DDL සහ හිමිකම්:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, සහ `org` වැනි සැසි පරාමිතීන් `SET`/`SHOW`/`RESET` මගින්.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- තන්හරි සීමාකරණ, වගු සීමාකරණ, මූලික/බාහිර යතුරු, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` සමඟ `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, සහ identity තන්හරි.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` සහිත `INDEX`, පාර්ෂල් index, සහ ප්‍රවේශ ක්‍රම, `hnsw`/`ivfflat` සඳහා `vector_l2_ops`, `vector_cosine_ops`, සහ `vector_ip_ops` operator වර්ග ඇතුළත්.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (තන්හරි ලැයිස්තුව සහ `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: සම්බන්ධතා නිමාය, publication ලැයිස්තුව, `REFRESH`, `ENABLE`/`DISABLE`, සහ විකල්ප.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- තන්හරි-පෙළ ආරක්ෂණය: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

පාලනය සහ විනිශ්‍ය:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, සහ `FORMAT` විකල්ප සහිත `EXPLAIN`, සහ `DO $$ ... $$`.
- උපකාරී විධාන: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

පුරුටේටුවර්‍ය statements අතර පුද්ගලිකව නිර්මාණය කළ නොමැතිවන (උදා: `REINDEX`) statements bracket-matching validation සාර්ථකව උරාගත් පසු `Stmt::Generic` ලෙස ඒවායේ keywords සහ scope පවත්වා ගනී; නොදන්නා වචනයක් හෝ සංඛ්‍යාවකින් ආරම්භ වන දුෂ්ට statements errors ලෙස ප්‍රතික්ෂේප වේ.

walsender text replication protocol එක SQL lexer bypass කරන dedicated entry point හරහා parse වන අතර, `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, සහ `START_REPLICATION` ආවරණය කරයි.

## Interfaces

### Entry points

- `parse`: `;`-වෙන් කළ statements කිහිපයක් parse කර `Parsed` (`AstArena` එකක් සහ top-level `StmtId` ලැයිස්තුවක්) ආපසු ලබා දේ.
- `parse_with`: `ParseOpt` අනුව statements කිහිපයක් parse කරයි; recursion depth limit අඩු කළ හැක.
- `parse_expression`: expression එකක් parse කර arena සහ `ExprAstId` ආපසු ලබා දේ.
- `parse_expression_with`: `ParseOpt` අනුව expression එකක් parse කරයි.
- `parse_replication_cmd`: walsender replication command එකක් parse කර `ReplicationCmd` ආපසු ලබා දේ.
- `Lexer`: `Token` එකක් එක වරයට emit කරයි.
- `lookup`: compile-time keyword table විමසයි.

### Node pools

- `AstArena`: node pool එකක් සහ sub-node link pool එකක්; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` index handles; `Span` byte range එකක් ලියවල කරයි.
- `NodeList`: contiguous sub-node range එකක්; `list_slice` සහ `list_iter` allocation අවශ්‍ය නොවේ.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, සහ `Generic`.

### Expressions

- `Expr`: column references, literals, parameters, unary/binary operations, `IS`-family predicates, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, casts, subscripts, field selection, function calls, `CASE`, arrays, row constructors, subqueries, `EXISTS`, `COLLATE`, `AT TIME ZONE`, සහ `DEFAULT`.
- `TypeName`: qualified names, type modifiers, array dimensions, සහ parse කළ `SqlType`.

### Diagnostics

- `Error`: Category, message, line, column, සහ byte offset; `sqlstate` `42601`, `54001`, හෝ `22025` ආපසු ලබා දේ; `to_pg_diag` online position ඇතුළත් කරයි.
- nesting depth `ParseOpt::max_depth` (default 192; zero value default restore කරයි) ඉක්මවුවහොත්, `stack depth limit exceeded` ආපසු ලබා දේ.

## Regression gate

සම්බන්ධක පරීක්ෂණ `tool/pg_manifest.json` වලින් Tier-1 දළ මාලාවන් සියල්ල ආරෝපණය කර, `pg/src/test/regress/sql` හි ප්‍රකාශයන් සියල්ල එකින් එක විශ්ලේෂණය කරයි.

`expected` හි දෝෂ ලෙස විශේෂණය කරන සෘණ උදාහරණ පමණක් සහ සේර්වරයට කිසිදු වාරයකත් යැවිය නොලැබෙන fixture ඛණ්ඩ — psql විචල්‍ය විස්තාරණ (`:name`) සහ `\p`/`\r` query-buffer අණ යැයි — වැළකීමට ලක් වේ; ඉතිරි Tier-1 ප්‍රකාශයන් සියල්ල දෝෂ රහිතව විශ්ලේෂණය කළ යුතුය.
