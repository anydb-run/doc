# anydb_parser

PostgreSQL 19 SQL ئالدى قىسمى: بىر قېتىملىق سىكاننىرلاشقا ئاساسلانغان DFA سۆز پارچىلىغۇچىسى، تەكشى `AstArena` ۋە قايتا چۈشۈش ئايرىغۇچىسى.

سوراقنى قاپلاش، DML، DDL، ھوقۇق، مۇئامىلە، دىياگنوستىكا بۇيرۇقلىرى، كۆپ تىجارەتچى كېڭەيتىلمىسى ۋە لوگىكىلىق كۆچۈرۈش بۇيرۇقلىرىنى قوللايدۇ؛ شۇنداقلا `i8`..`u128` كېڭەيتىلگەن پۈتۈن سان تىپلىرى ۋە `$n` بىلەن `:name` پارامېتىرلىرىنى تەمىنلەيدۇ.

ماختانما ۋە قىممەت قىسقارتىلمىلىرى بىۋاسىتە مەنبە كوددىن ئىشلىتىلىدۇ، ئاچقۇچلۇق سۆزلەر بولسا مۇرەسسە قىلىش مەزگىلىدىكى `phf` جەدۋىلى ئارقىلىق تۈرگە ئايرىلىدۇ؛ بۇيرۇق، ئىپادە ۋە تارماق تۈگۈنلىرى ئۈزلۈكسىز تۈگۈن ئامبىرىدا ساقلىنىپ، `StmtId`، `ExprAstId` ۋە `NodeList` ئارقىلىق ئادرېسلىنىدۇ، يەككە تۈگۈن ھېچقانداق `Box` ياكى قاتلاملىق `Vec` ھاسىل قىلمايدۇ.

## ئىشلىتىش

سوراقنى ئايرىپ، CTE ۋە توپلام ھەرىكەتلىرىنى تەكشۈرۈش:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // قايتا چۈشۈش CTE سىنى ئايرىش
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

DML نى ئايرىپ، توقۇنۇشنى بىر تەرەپ قىلىش ۋە `RETURNING` نى تەكشۈرۈش:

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

پەقەت ئىپادىنى ئايرىغاندا `parse_expression` نى ئىشلىتىش:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // كېڭەيتىلگەن تىپلار ۋە نام قويۇلغان پارامېتىرلار
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## بۇيرۇقلارنى قاپلاش

سوراق ۋە سانلىق مەلۇمات ھەرىكىتى:

- `SELECT`: `WITH [RECURSIVE]`، توپلام ھەرىكەتلىرى، گۇرۇپپىلاش توپلىمى، كۆزنەك، `ORDER BY`/`LIMIT`/`FETCH`، قاتار قۇلۇلى، `FROM` فۇنكسىيەسى، `WITH ORDINALITY` ۋە `ROWS FROM`.
- ۋېكتور ئوپېراتورلىرى `<->`، `<=>`، `<#>` ۋە `<+>` ئومۇمىي ئوپېراتور ئالدىن ئولجىسى بويىچە ئايرىلىدۇ ھەمدە نىشان تۈرى، `WHERE` ۋە `ORDER BY` دا ئىشلىتىلىدۇ.
- `INSERT`: كۆپ قاتارلىق `VALUES`، `INSERT ... SELECT`، `DEFAULT VALUES`، `OVERRIDING`، `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`، `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]` ۋە `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` سىنتاكسىسىنىڭ قاپقۇسى: `RETURNING` يوق بولسا، ھەل قىلىش نىشانى يوق بولسا ياكى `RETURNING WITH` تەڭداش نامى توقۇنۇشسا، ئايرىش مەزگىلىدە `42601` قايتۇرۇلىدۇ؛ پەقەت بىر تەرەپلا قايتا يېزىلغاندا، ئاشكارا تەڭداش نامىنىڭ يەنە بىر تەرەپنىڭ كۆڭۈلدىكى `old`/`new` بىلەن نامى ئوخشاش بولسىمۇ خاتالىق چىقىرىلىدۇ.
- `UPDATE`: `SET` قىممەت تەيىنلەش، `FROM`، `WHERE CURRENT OF` ۋە `RETURNING`.
- `DELETE`: `USING`، `WHERE CURRENT OF` ۋە `RETURNING`.
- `MERGE`: `WHEN MATCHED`، `WHEN NOT MATCHED [BY SOURCE]`، مەنبەنى تۇتاشتۇرۇش ۋە `RETURNING`.
- `COPY`: `FROM`/`TO`، `STDIN`/`STDOUT`/يول/`PROGRAM`، سوراق مەنبەسى ۋە بارلىق تاللانما شەكىللىرى.

DDL ۋە ھوقۇق:

- `CREATE/ALTER/DROP TENANT`، `USE TENANT` ھەمدە `SET`/`SHOW`/`RESET` نىڭ `tenant` قاتارلىق سېسسىيە پارامېتىرلىرى.
- `CREATE/ALTER/DROP DATABASE`، `SCHEMA`، `TABLE`، `INDEX`، `VIEW`، `MATERIALIZED VIEW`، `SEQUENCE`، `TYPE`، `DOMAIN`، `ROLE` ۋە `USER`.
- تۈر چەكلىمىلىرى، جەدۋەل چەكلىمىلىرى، ئاساسىي ۋە تاشقى ئاچقۇچلار، `CHECK`، `DEFAULT`، `GENERATED ... AS (...)` نىڭ `STORED`/`VIRTUAL`، `UNIQUE NULLS [NOT] DISTINCT` ۋە سىجىل تۈر تۈگۈنلىرى.
- `INDEX` نىڭ `UNIQUE`، `CONCURRENTLY`، `INCLUDE`، قىسمەن ئىندېكس ۋە ئېرىشىش ئۇسۇللىرى؛ شۇنىڭدىن باشقا `hnsw`/`ivfflat` نىڭ `vector_l2_ops`، `vector_cosine_ops` ۋە `vector_ip_ops` ئوپېراتور تۈرلىرى.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`، `FOR TABLE` (تۈر تىزىملىكى ۋە `WHERE`) ۋە `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: تۇتاشۇش قاتارى، نەشر تىزىملىكى، `REFRESH`، `ENABLE`/`DISABLE` ۋە تاللانمالار.
- `GRANT`/`REVOKE`، `TRUNCATE`، `COMMENT ON`، `LISTEN`/`NOTIFY`.
- قاتار دەرىجىلىك بىخەتەرلىك: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY` ۋە `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER` ۋە `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

كونترول ۋە دىياگنوستىكا:

- `BEGIN`/`START TRANSACTION`، `COMMIT`، `ROLLBACK`، `SAVEPOINT`، `RELEASE` ۋە `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE` ۋە `SET`/`SHOW`/`RESET`.
- `EXPLAIN` نىڭ `ANALYZE`، `BUFFERS`، `VERBOSE`، `COSTS`، `SETTINGS`، `WAL`، `TIMING`، `SUMMARY`، `MEMORY`، `SERIALIZE [TEXT|BINARY]`، `TIKV` ۋە `FORMAT` تاللانمىلىرى، شۇنداقلا `DO $$ ... $$`.
- قۇرۇلمىلىق قورال بۇيرۇقلىرى: `VACUUM`، `ANALYZE`/`ANALYSE`، `CALL`، `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`، `UNLISTEN` ۋە `DISCARD`.

PostgreSQL دىن ئايرىپ مودېل قىلىنمىغان سورۇقلار (مەسىلەن `REINDEX`) قوش ياقا جۈپلىشىش تەكشۈرۈشىدىن ئۆتكەندىن كېيىن `Stmt::Generic` شەكلىدە ئاچقۇچلۇق سۆز ۋە دائىرىسى ساقلىنىدۇ؛ نامەلۇم سۆز ياكى سان بىلەن باشلانغان ئىناۋەتسىز سورۇقلار بىۋاسىتە خاتالىق قايتۇرىدۇ.

walsender نۇسخىلاش مەتەم پروتوكولى مۇستەقىل كىرىش نۇقتىسى ئارقىلىق ئايرىلىدۇ، SQL سۆز ئايرىغۇچىسىدىن ئۆتمەيدۇ، `IDENTIFY_SYSTEM`، `TIMELINE_HISTORY`، `CREATE_REPLICATION_SLOT`، `DROP_REPLICATION_SLOT` ۋە `START_REPLICATION` نى قاپلايدۇ.

## ئارايۈز

### كىرىش نۇقتىسى

- `parse`：`;` بىلەن ئايرىلغان كۆپ بايانلارنى ئايرىيدۇ، `Parsed` قايتۇرىدۇ (`AstArena` ۋە ئەڭ يۇقىرى قاتلام `StmtId` تىزىملىكى).
- `parse_with`：`ParseOpt` بويىچە كۆپ بايانلارنى ئايرىيدۇ، رېكۇرسىيە چوڭقۇرلۇق چەكلىمىسىنى كىچىكلىتىشكە بولىدۇ.
- `parse_expression`：بىر ئىپادىنى ئايرىيدۇ، arena ۋە `ExprAstId` قايتۇرىدۇ.
- `parse_expression_with`：`ParseOpt` بويىچە بىر ئىپادىنى ئايرىيدۇ.
- `parse_replication_cmd`：بىر walsender نۇسخىلاش بۇيرۇقىنى ئايرىيدۇ، `ReplicationCmd` قايتۇرىدۇ.
- `Lexer`：بىر-بىرلەپ `Token` چىقىرىدۇ.
- `lookup`：تەرجىمە قىلىش مەزگىلىدىكى ئاچقۇچلۇق سۆزلەر جەدۋىلىنى سورايدۇ.

### تۈگۈن مېڭىسى

- `AstArena`：بىرلا تۈگۈن مېڭىسى ۋە تارماق تۈگۈنلەر باغلىنىش مېڭىسى؛ `push`، `push_expr`، `push_stmt`، `push_list`.
- `StmtId`، `ExprAstId`، `NodeId`：`u32` كۆرسەتكۈچ تۇتقىلىرى؛ `Span` بايت دائىرىسىنى خاتىرىلەيدۇ.
- `NodeList`：ئۇدا تارماق تۈگۈنلەر دائىرىسى؛ `list_slice`، `list_iter` غا ئايرىم ئورۇن ئاجرىتىش ھاجەتسىز.
- `Stmt`：`Select`، `Insert`، `Update`، `Delete`، `Merge`، `Copy`، `Create`، `Alter`، `Drop`، `Grant`، `Truncate`، `Comment`، `Transaction`، `Prepare`، `Execute`، `Deallocate`، `Set`، `Show`، `Reset`، `Explain`، `Do`، `UseTenant`، `Vacuum`، `Analyze`، `Call`، `RefreshMaterializedView`، `Unlisten`، `Discard`، `Listen`، `Notify` ۋە `Generic`.

### ئىپادىلەر

- `Expr`：باغلاما مەلۇماتى، تۇراقلىق قىممەت، پارامېتىر، بىر/ئىككىلىك ھېسابلاش، `IS` قاتارىدىكى شەرتلەر، `BETWEEN`، `IN`، `LIKE`، `SIMILAR TO`، `OVERLAPS`، كۈچلۈك ئايلاندۇرۇش، ئىندېكس، مەيدان تاللاش، فۇنكسىيە چاقىرىشى، `CASE`، ماترىتسا، قۇر قۇرۇلۇشى، تارماق سوراق، `EXISTS`، `COLLATE`، `AT TIME ZONE`، `DEFAULT`.
- `TypeName`：چەكلەنگەن نام، تىپ مودىفىكاتورى، ماترىتسا ئۆلچىمى ۋە ئايرىلىپ بولغاندىن كېيىنكى `SqlType`.

### دىياگنوز

- `Error`：تۈرى، ئۇچۇرى، قۇر، باغلاما ۋە بايت سۈرۈلمىسى؛ `sqlstate` `42601`، `54001` ياكى `22025` قايتۇرىدۇ، `to_pg_diag` تور ئورنىنى قوشۇپ بېرىدۇ.
- قەۋەتلىنىش چوڭقۇرلۇقى `ParseOpt::max_depth` دىن (كۆڭۈلدىكى قىممىتى 192، نۆل بولسا كۆڭۈلدىكى قىممەتكە قايتىدۇ) ئېشىپ كەتسە، `stack depth limit exceeded` قايتۇرىدۇ.

## قايتۇرۇپ سىناق قاپالىتى

بىرلەشمە سىناق `tool/pg_manifest.json` دىكى بارلىق Tier-1 توپلاملىرىنى ئوقۇپ، `pg/src/test/regress/sql` دىكى بايانلارنى بىر-بىرلەپ ئايرىيدۇ.

`expected` بەلگىسى خاتالىق دەپ بەلگىلەنگەن مەنپىي مىساللارنى، شۇنداقلا psql ئۆزگەرگۈچىلەرنىڭ ئېچىلىشى (`:name`)، `\p`/`\r` سوراق بوفېرى قاتارلىق مۇلازىمەتچىگە ئەۋەتىلمەيدىغان قىشقارتىلغان بۆلەكلەرنىلا سەپەرۋەر قىلىدۇ؛ قالغان بارلىق Tier-1 بايانلىرىنىڭ ئايرىلىشىدا مەغلۇب بولمايدۇ.
