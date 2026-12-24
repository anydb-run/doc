# anydb_parser

PostgreSQL 19 SQL ئالدى قىسمى: بىر قېتىملىق DFA سۆز پارچىلىغۇچىسى، تەكشى `AstArena` ۋە قايتما چۈشۈش پارچىلىغۇچىسى.

سۈرۈشتۈرۈش سورۇقلىرى، DML، DDL، ھوقۇق، مۇئامىلە، دىياگنوستىكا بايانلىرى، كۆپ تەشكىل قوشۇلمىسى ۋە لوگىكىلىق كۆپەيتىش بۇيرۇقلىرىنى قاپلايدۇ؛ `i8` دىن `u128` غىچە بولغان كېڭەيتىلگەن پۈتۈن سان تىپلىرى ۋە `$n` / `:name` پارامېتىرلىرىنى قوللايدۇ.

سىمۋوللار ۋە قىممەت قىسقۇچلىرى بىۋاسىتە مەنبە كودىدىن قەرز ئېلىنىدۇ؛ ئاچقۇچلۇق سۆزلەر مەزگىل تېخنىكىسىدىكى `phf` جەدۋىلى ئارقىلىق تۈرگە ئايرىلىدۇ. بايان، ئىپادە ۋە تارماق تۈگۈنلىرى بىر ئۈزلۈكسىز تۈگۈن مېڭىسىدە ساقلىنىپ، `StmtId`، `ExprAstId` ۋە `NodeList` ئارقىلىق ئادرېسلىنىدۇ؛ يەككە تۈگۈنگە `Box` ياكى قوشۇلما `Vec` تەقسىملەنمەيدۇ.

## ئىشلىتىش

سۈرۈشتۈرۈشنى پارچىلاپ، CTE ۋە توپلام مەشغۇلاتلىرىنى تەكشۈرۈش:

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

DML نى پارچىلاپ، توقۇنۇشنى بىر تەرەپ قىلىش ۋە `RETURNING` نى تەكشۈرۈش:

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

پەقەت ئىپادىنى پارچىلاشقا `parse_expression` نى ئىشلىتىش:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // كېڭەيتىلگەن تىپلار ۋە ئىسىملىك پارامېتىرلار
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

- `SELECT`: `WITH [RECURSIVE]`، توپلام مەشغۇلاتلىرى، گۇرۇپپىلاش توپلىمى، كۆزنەك، `ORDER BY`/`LIMIT`/`FETCH`، قاتار قۇلۇپلاش، `FROM` فۇنكسىيەسى، `WITH ORDINALITY` ۋە `ROWS FROM`.
- ۋېكتور ئوپېراتورلىرى `<->`، `<=>`، `<#>`، `<+>` ئومۇمىي ئوپېراتور ئالدىن ئولجىسى بويىچە پارچىلىنىدۇ ۋە نىشان تۈزۈمى، `WHERE` ھەمدە `ORDER BY` دا كۆرۈنۈشى مۇمكىن.
- `INSERT`: كۆپ قۇرلۇق `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` گىلىتىنىڭ كونترول قىلىنىشى: `RETURNING` يوقلۇقى، ھەل قىلىش نىشانى يوقلۇقى ياكى `RETURNING WITH` تەڭداش نامى توقۇنۇشى بولسا، پارچىلاش باسقۇچىدا `42601` قايتۇرۇلىدۇ؛ پەقەت بىر تەرەپلا قايتا يېزىلغاندا، يەنە بىر تەرەپنىڭ كۆڭۈلدىكى `old`/`new` بىلەن توقۇنۇشقا كەلگەن ئاشكارا تەڭداش ناممۇ خاتالىق پەيدا قىلىدۇ.
- `UPDATE`: `SET` تەڭشىگۈچىسى، `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, بىرىكتۈرۈش مەنبەسى، `RETURNING`.
- `COPY`: `FROM`/`TO`، `STDIN`/`STDOUT`/يول/`PROGRAM`، سورۇق سانلىق مەلۇمات مەنبەسى ۋە بارلىق تاللانما شەكىللىرى.

DDL ۋە ھوقۇقلار:

- `CREATE/ALTER/DROP ORG`، `USE ORG` ۋە `SET`/`SHOW`/`RESET` ئارقىلىق تەڭشىلىدىغان سىياسەت پارامېتىرلىرى (مەسىلەن `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- تۈرۈم چەكلىمىلىرى، جەدۋەل چەكلىمىلىرى، ئاساسىي ئاچقۇچ/تاشقى ئاچقۇچ، `CHECK`، `DEFAULT`، `STORED`/`VIRTUAL` بولغان `GENERATED ... AS (...)`، `UNIQUE NULLS [NOT] DISTINCT` ۋە سىمۋول تۈرۈملىرى.
- `UNIQUE`، `CONCURRENTLY`، `INCLUDE` بولغان `INDEX`، قىسمەن ئىندېكس ۋە كىرىش ئۇسۇللىرى (شۇ جۈملىدىن `hnsw`/`ivfflat` نىڭ `vector_l2_ops`، `vector_cosine_ops` ۋە `vector_ip_ops` ئوپېراتور سىنىپلىرى).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`، `FOR TABLE` (تۈرۈم تىزىملىكى ۋە `WHERE`)، `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: ئۇلىنىش قۇرچىقى، نەشر تىزىملىكى، `REFRESH`، `ENABLE`/`DISABLE` ۋە تاللانمالار.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- قۇر سەۋىيەلىك بىخەتەرلىك: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

كونترول ۋە دىئاگنوستىكا:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`، `BUFFERS`، `VERBOSE`، `COSTS`، `SETTINGS`، `WAL`، `TIMING`، `SUMMARY`، `MEMORY`، `SERIALIZE [TEXT|BINARY]`، `TIKV` ۋە `FORMAT` تاللانمىلىرى بولغان `EXPLAIN` ھەمدە `DO $$ ... $$`.
- ئاماللىق بايانلار: `VACUUM`، `ANALYZE`/`ANALYSE`، `CALL`، `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`، `UNLISTEN`، `DISCARD`.

ئايرىم مودېللاشتۇرۇلمىغان PostgreSQL بايانلىرى (مەسىلەن `REINDEX`) قوشۇق ماسلاشتۇرۇش تەكشۈرۈشىدىن ئۆتكەندىن كېيىن، ئاچقۇچلۇق سۆزى ۋە دائىرىسى ساقلاپ قالنىپ `Stmt::Generic` قىلىنىدۇ؛ نامەلۇم سۆز ياكى سان بىلەن باشلانغان نۆۋەتسىز بايانلار خاتالىق سۈپىتىدە رەت قىلىنىدۇ.

walsender ماتېنلىق كۆپەيتىش پروتوكولى SQL لېكسىك پارچىلىغۇچىسىدىن ھالقىپ ئۆتىدىغان مەخسۇس كىرىش نۇقتىسى ئارقىلىق پارچىلىنىدۇ؛ بۇ `IDENTIFY_SYSTEM`، `TIMELINE_HISTORY`، `CREATE_REPLICATION_SLOT`، `DROP_REPLICATION_SLOT` ۋە `START_REPLICATION` نى قاپلايدۇ.

## ئارائۈزىلەر

### كىرىش نۇقتىلىرى

- `parse`: `;` بىلەن ئايرىلغان كۆپ باياننى پارچىلاپ، `AstArena` ۋە ئۈستۈن قاتلاملىق `StmtId` تىزىملىكىنى ئۆز ئىچىگە ئالغان `Parsed` قايتۇرىدۇ.
- `parse_with`: `ParseOpt` بويىچە كۆپ باياننى پارچىلايدۇ؛ قايتما چۈشۈش چوڭقۇرلۇقى چەكلىمىسىنى تۆۋەنلىتىدۇ.
- `parse_expression`: بىر ئىپادىنى پارچىلاپ، arena ۋە بىر `ExprAstId` قايتۇرىدۇ.
- `parse_expression_with`: `ParseOpt` بويىچە بىر ئىپادىنى پارچىلايدۇ.
- `parse_replication_cmd`: walsender كۆپەيتىش بۇيرۇقىنى پارچىلاپ، بىر `ReplicationCmd` قايتۇرىدۇ.
- `Lexer`: `Token` لارنى بىر-بىرلەپ چىقىرىدۇ.
- `lookup`: يىغىش ۋاقتى ئۇچۇرلۇق سۆز جەدۋىلىنى سۆرەيدۇ.

### ئۇزلۇق كۆپىلىملىرى

- `AstArena`: بىرلا تۈگۈن مېڭىسى ۋە تارماق تۈگۈن ئۇلىنىش مېڭىسى؛ `push`، `push_expr`، `push_stmt` ۋە `push_list` ئۇسۇللىرىنى تەمىنلەيدۇ.
- `StmtId`، `ExprAstId`، `NodeId`: `u32` ئىندېكس تۇتقۇچلىرى؛ `Span` بايت دائىرىسىنى خاتىرىلەيدۇ.
- `NodeList`: ئۈزلۈكسىز تارماق تۈگۈن دائىرىسى؛ `list_slice` ۋە `list_iter` ئىچكى ساقلىغۇچ تەقسىملەشنى تەلەپ قىلمايدۇ.
- `Stmt` ئۇچۇرلىرى: `Select`، `Insert`، `Update`، `Delete`، `Merge`، `Copy`، `Create`، `Alter`، `Drop`، `Grant`، `Truncate`، `Comment`، `Transaction`، `Prepare`، `Execute`، `Deallocate`، `Set`، `Show`، `Reset`، `Explain`، `Do`، `UseOrg`، `Vacuum`، `Analyze`، `Call`، `RefreshMaterializedView`، `Unlisten`، `Discard`، `Listen`، `Notify` ۋە `Generic`.

### ئىپادىلەر

- `Expr`: ئىستون مۇراجىئەتلىرى، سۆزلىك قىممەتلەر، پارامېتىرلار، بىرلىك/ئىككىلىك ئوپېراتسىيەلەر، `IS` گۇرۇپپىسى پېدىكاتلىرى، `BETWEEN`، `IN`، `LIKE`، `SIMILAR TO`، `OVERLAPS`، تۈرگە ئايلاندۇرۇش، ئىندېكس، مەيدان تاللاش، فۇنكسىيە چاقىرىقى، `CASE`، ماترىتسا، قۇر قۇرغۇچى، تارماق سوراق، `EXISTS`، `COLLATE`، `AT TIME ZONE` ۋە `DEFAULT`.
- `TypeName`: چەكلەنگەن نام، تۈر مودىفىكاتورى، ماترىتسا ئۆلچىمى ۋە تەھلىل قىلىنغان `SqlType`.

### دىئاگنوزىك

- `Error`: تۈرى، ئۇچۇرى، قۇر نومۇرى، ئىستون نومۇرى ۋە بايت ئوپتاپكىسلىكى؛ `sqlstate` `42601`، `54001` ياكى `22025` قايتۇرىدۇ؛ `to_pg_diag` ئورۇن ئۇچۇرىنى ئۆز ئىچىگە ئالىدۇ.
- قاتلاملىشىش چوڭقۇرلۇقى `ParseOpt::max_depth` دىن (كۆڭۈلدىكى قىممەت 192؛ نۆل بولسا كۆڭۈلدىكى قىممەتكە قايتىدۇ) ئېشىپ كەتسە، `stack depth limit exceeded` قايتۇرۇلىدۇ.

## قايتىش كونترول گېتى

بىرلەشمە سىناق `tool/pg_manifest.json` دىن بارلىق بىرىنچى قاتلام سىناق توپلىمىنى يۈكلەيدۇ ھەمدە `pg/src/test/regress/sql` دىكى ھەر بىر ئىپادىنى بىر-بىرلەپ تەھلىل قىلىدۇ.

پەقەت `expected` دا خاتا دەپ بەلگىلەنگەن مەنپىي مىساللار ۋە مۇلازىمېتىرغا ھەرگىز ئەۋەتىلمەيدىغان fixture قىسىملىرى (مەسىلەن، psql ئۆزگەرگۈچىسىنىڭ ئېچىلىشى (`:name`) ۋە `\p`/`\r` سوراقلانما بوفېرى بۇيرۇقلىرى) سەكرىتىلىدۇ؛ قالغان بارلىق بىرىنچى قاتلام ئىپادىلىرى مۇۋەپپەقىيەتلىك تەھلىل قىلىنىشى ھەمدە نۆل مەغلۇبىيەت بولۇشى كېرەك.
