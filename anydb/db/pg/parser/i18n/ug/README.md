# anydb_parser

PostgreSQL 19 SQL ئالدى كىرگۈزۈش يۈزى: بىر قېتىملىق DFA لېكسىم، تەك `AstArena` ۋە رېكۇرسىپلىق چۈشۈش ئانالىزلىغۇچ.

سوئال، DML، DDL، ھوقۇق، ئامىل، دىئاگنوز بۇيرۇقلىرى، كۆپ تەشكىلاتلىق كېڭەيتىمىلەر ۋە لوگىك رېپلىكاسىيە بۇيرۇقلىرىنى قاپلايدۇ؛ `i8`..`u128` دائىرىسىدىكى كېڭەيتىلگەن پۈتۈن سان تۈرلىرى ۋە `$n` / `:name` پارامېتىرلىرىنى ئۆز ئىچىگە ئالىدۇ.

كۆرۈنمەسلەر ۋە قىممەتلەر مەنبەدىن بىۋاسىتە قاراتىلىدۇ؛ ئالتەك سۆزلەر تىلىق ۋاقتى `phf` جەدىۋىلى ئارقىلىق تۈرلەندۈرۈلىدۇ. بۇيرۇق، ئىپادە ۋە بەلگە تۈۋەنلىرى ئۈزلۈكسىز تۈۋەن بويلاشتا ئورنىق ئالىدۇ، `StmtId`، `ExprAstId` ۋە `NodeList` ئارقىلىق مەنزىللىنىدۇ؛ ھەر قانداق تۈۋەن ئايرىمچە `Box` ياكى كىرەك `Vec` سىرتىلىمايدۇ.

## قۇللاش

سوئالنى تاللاپ، CTE ۋە تولۇقلاش ئوپېراتسىيىلىرىنى تەكشۈرۈش:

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

DML نى تاللاپ، قاتنىشىشنى بىر تەرەپ قىلىش ۋە `RETURNING` نى تەكشۈرۈش:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // كۆپ قاتارلىق VALUES، ON CONFLICT ۋە RETURNING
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

پەقەت ئىپادىلەرنى تاللاش مۇۋاپىقى `parse_expression` نى ئىشلىتىڭ:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // كېڭەيتىلگەن تۈرلەر ۋە ئاتالغان پارامېتىرلار
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## بۇيرۇق قاپلاش

سوئاللار ۋە سانلىق مەلۇمات مەنپىلەشتۈرۈش:

- `SELECT`: `WITH [RECURSIVE]`، تولۇقلاش ئوپېراتسىيىلىرى، گۇرۇپپىلاش توپلىملىرى، پەنجرىلەر، `ORDER BY`/`LIMIT`/`FETCH`، قاتار قۇلۇپلاش، `FROM` فۇنكسىيەلىرى، `WITH ORDINALITY` ۋە `ROWS FROM`.
- ۋېكتور ئوپېراتۇرلىرى `<->`، `<=>`، `<#>`، `<+>` ئاددىي ئوپېراتور ئۈستۈنلۈكى بىلەن تاللىنىدۇ ۋە نىشان قىسقۇچلاردا، `WHERE` ۋە `ORDER BY` دا كۆرۈنۈشى مۇمكىن.
- `INSERT`: كۆپ قۇرلۇق `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` سىنتاكسىس قىلىپلاشتۇرۇشى: `RETURNING` نىڭ يوقلۇقى، ھۆكۈم مەقسىتىنىڭ يوقلۇقى، ياكى `RETURNING WITH` ئالماشتۇرما ئىسمىنىڭ زىچرىشى ھەممىسى تەھلىل ۋاقتىدا `42601` كۆرسىتىدۇ؛ پەقەت بىر تەرەپ يېزىپ ئۆزگەرتىلگەندە، باشقا تەرەپتەكى كەچۈرۈلگەن `old`/`new` بىلەن ئۇچرىشىدىغان ئېنىق ئالماشتۇرما ئىسمىمۇ خاتالىق كەلتۈرۈپ چىقىرىدۇ.
- `UPDATE`: `SET` تەڭشىگۈچىسى، `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, بىرىكتۈرۈش مەنبەسى، `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/يول/`PROGRAM`, سۆزلەشمە مەنبەسى، ۋە بارلىق تاللاش شەكلىلىرى.

DDL ۋە ھوقۇقلار:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, ۋە `SET`/`SHOW`/`RESET` ئارقىلىق `org` قاتارلىق سەسس پارامېتىرلىرى.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- كۆندەك چەكلىمىلىرى، جەدۋەل چەكلىمىلىرى، ئاساسلىق/تاشقى ئاچقۇچلار، `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` بىلەن `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, ۋە كىملىك كۆندەكلىرى.
- `INDEX` بىلەن `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, قىسىم ئىندېكسلار ۋە ئېرىشىش ئۇسۇللىرى، شۇنىڭدەك `hnsw`/`ivfflat` ئۈچۈن `vector_l2_ops`, `vector_cosine_ops` ۋە `vector_ip_ops` ئوپېراتور سىنىپلىرى.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (ئىستون تىزىملىكى ۋە `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: ئۇلىنىش قېتىقماتى، نەشر تىزىملىكى، `REFRESH`, `ENABLE`/`DISABLE` ۋە تاللاشلار.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- قۇر سەۋىيەلىك بىخەتەرلىك: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

كونترول ۋە دىئاگنوستىكا:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` بىلەن `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ۋە `FORMAT` تاللاشلىرى، شۇنداقلا `DO $$ ... $$`.
- پايدىلىنىش بايانلىرى: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL بۇيۇرۇملىرى ئايرىم-ئايرىم مودېللانمىغان (مەسىلەن `REINDEX`) قىۋس ماسلاشتۇرۇش تەكشۈرۈشتىن ئۆتكەندىن كېيىن، ئۇچۇرلۇق سۆزلىرى ۋە دائىرىسى `Stmt::Generic` سۈپىتىدە ساقلىنىدۇ؛ نامەلۇم سۆز ياكى سان بىلەن باشلىنىدىغان ئىناۋەتسىز بۇيۇرۇملار خاتالىق سۈپىتىدە رەت قىلىنىدۇ.

walsender ماتەن كۆچۈرۈش پروتوكولى SQL لېكسېرىنى ئۆتكەن مۇستەقىل كىرىش نۇقتىسى ئارقىلىق تەھلىل قىلىنىدۇ، بۇنداقتا `IDENTIFY_SYSTEM`، `TIMELINE_HISTORY`، `CREATE_REPLICATION_SLOT`، `DROP_REPLICATION_SLOT` ۋە `START_REPLICATION` قاتارلىقلارنى قاپلايدۇ.

## ئارائۈزىلەر

### كىرىش نۇقتىلىرى

- `parse`: كۆپ مىقداردىكى `;` بىلەن ئايرىلغان بۇيۇرۇقلارنى تەھلىل قىلىپ، `Parsed` (بىر `AstArena` ۋە ئەڭ يۇقىرى دەرىجىدىكى `StmtId` لارنىڭ تىزمىسى) قايتۇرىدۇ.
- `parse_with`: `ParseOpt` ئاساسىدا كۆپ بۇيۇرۇقلارنى تەھلىل قىلىدۇ؛ قايتا كىرىش چوڭلۇق چەكلىمىسى تۆۋەنلىتىلىشى مۇمكىن.
- `parse_expression`: يەككە ئىبارەنى تەھلىل قىلىپ، م
- `parse_expression_with`: `ParseOpt` ئاساسىدا يەككە ئىپادىنى تەھلىل قىلىدۇ.
- `parse_replication_cmd`: walsender كۆچۈرۈش بۇيۇرۇمىنى تەھلىل قىلىپ `ReplicationCmd` قايتۇرىدۇ.
- `Lexer`: `Token`لارنى بىر-بىردىن چىقىرىدۇ.
- `lookup`: يىغىش ۋاقتى ئۇچۇرلۇق سۆز جەدۋىلىنى سۆرەيدۇ.

### ئۇزلۇق كۆپىلىملىرى

- `AstArena`: يەككە ئۇزلۇق كۆپىلىمى ۋە قوش ئۇزلۇق مۇناسىۋەت كۆپىلىمى؛ `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ئىندىكس قوللىرى؛ `Span` بايت دائىرىسىنى خاتىرىلەيدۇ.
- `NodeList`: ئۈزۈكسىز قوش ئۇزلۇق دائىرىسى؛ `list_slice` ۋە `list_iter` ئورۇنلۇق تەلەپ قىلمايدۇ.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` ۋە `Generic`.

### ئىپادىلەر

- `Expr`: ستون ئىسلىرى، مۇقىم قىممەتلەر، پارامېتىرلار، بىرلىك/ئىككىلىك ئامىللار، `IS` ئائىلىسى يەكۈنلىرى، `BETWEEN`، `IN`، `LIKE`، `SIMILAR TO`، `OVERLAPS`، تىپ ئايلاندۇرۇشلار، ئاستى يېزىقلار، مەيدان تاللاش، ئامىل چاقىرىشلار، `CASE`، تىزىملار، قاتار قۇرغۇچلىرى، ئاستى سوئاللار، `EXISTS`، `COLLATE`، `AT TIME ZONE` ۋە `DEFAULT`.
- `TypeName`: بېكىتىلگەن ئىسىملار، تىپ تەڭشەكچىلىرى، تىزىم ئۆلچەملىرى ۋە تەھلىل قىلىنغان `SqlType`.

### دىئاگنوزىك

- `Error`: كاتېگورىيە، خەۋەر، قاتار، ئىستون ۋە بايت ئوپېرىسپىسى؛ `sqlstate` `42601`، `54001` ياكى `22025` قايتۇرىدۇ؛ `to_pg_diag` مەنبە ئورنىنى ئۆز ئىچىگە ئالىدۇ.
- ئەگەر ياشىنىش قاتتىرلىقى `ParseOpt::max_depth` (دېفولت 192؛ نۆل قىممىتى دېفولتنى ئەسلىگە كەلتۈرىدۇ) ئېشىپ كەتسە، `stack depth limit exceeded` قايتۇرىلىدۇ.

## رېگرېسسىيە تەكشۈرۈش دۈگىمىسى

ئىنتېگرېتسىيە سىناقلار `tool/pg_manifest.json` دىن Tier-1 ئامىللارنىڭ ھەممىسىنى يۈكلەپ، `pg/src/test/regress/sql` دا كۆرۈلگەن ھەر بىر بىۋانېنى ئايرىم-ئايرىم ئانالىز قىلىدۇ.

`expected` دا خاتالىق قىلىپ بەلگىلەنگەن مەنپىي مىساللار ۋە ھەرگىز سېرۋېرغا يوللانمايدىغان fixture پارچىلىرى (مەسىلەن psql ئۆزگەرگۈچى تارقىتىشلىرى (`:name`) ۋە `\p`/`\r` سوراۋ بۇفېر بۇيرۇقلىرى) پەقەتلا ئۆتكۈزۈپ ئەتىلىدۇ؛ قالغان Tier-1 بىۋانېلارنىڭ ھەممىسى ھېچقانداق بۇزۇلۇش بولمىغان ھالدا ئانالىز قىلىنىشى كېرەك.
