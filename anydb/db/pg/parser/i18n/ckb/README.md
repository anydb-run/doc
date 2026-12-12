# anydb_parser

پێشەوەی SQL بۆ PostgreSQL 19: وشەشیکەرەوەی DFA بە یەک جار ڕوونان، `AstArena`ی تەخت و شیکەرەوەی دابەزینی ڕەچەتەیی.

پۆشانی داواکاری، DML، DDL، مافەکان، مامەڵەکان، فەرمانەکانی دیاگنۆستیک، فراوانکردنی چەندخاوەن و فەرمانەکانی ڕیکۆپی‌کردنی لۆجیکی؛ هەروەها جۆرە تەواوکراوەکانی ژمارەی `i8`..`u128` و پارامەتەرەکانی `$n` و `:name` دابین دەکات.

ناسنامە و ڕەچەتەکان ڕاستەوخۆ لە کۆدی سەرچاوە وەرگیراون، وشە کلیدییەکانیش بە خشتەی `phf`ی کاتی کۆمپایلکردن پۆلێن دەکرێن؛ گرێکانی فەرمان، دەربڕین و بەش لە کۆمەڵەیەکی بەردەوامی گرێدا هەڵدەگیرێن و بە `StmtId`، `ExprAstId` و `NodeList` شوێنیان دیاری دەکرێت؛ هیچ گرێیەک `Box` یان `Vec`ی ناوناو دروست ناکات.

## بەکارهێنان

شیکردنەوەی داواکاری و پشکنینی CTE و کردارەکانی کۆمەڵە:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // شیکردنەوەی CTEی ڕەچەتەیی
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

شیکردنەوەی DML و پشکنینی مامەڵەکردن لەگەڵ ناکۆکی و `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUESی چەندڕیزە، ON CONFLICT و RETURNING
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

کاتێک تەنها دەربڕین شیکردنەوە دەکرێت، `parse_expression` بەکاربهێنە:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // جۆرە فراوانکراوەکان و پارامەتەری ناودار
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## پۆشانی فەرمانەکان

داواکاری و کردارەکانی داتا:

- `SELECT`: `WITH [RECURSIVE]`، کردارەکانی کۆمەڵە، کۆمەڵەی گرووپکردن، پەنجەرە، `ORDER BY`/`LIMIT`/`FETCH`، قوفڵی ڕیز، فەنکشنی `FROM`، `WITH ORDINALITY` و `ROWS FROM`.
- ئۆپەراتەرە ڤێکتەرییەکانی `<->`، `<=>`، `<#>` و `<+>` بەپێی پێشینەی ئۆپەراتەرە گشتییەکان شیکردنەوە دەکرێن و دەتوانرێن لە ستوونی ئامانج، `WHERE` و `ORDER BY`دا بەکاربهێنرێن.
- `INSERT`: `VALUES`ی چەندڕیزە، `INSERT ... SELECT`، `DEFAULT VALUES`، `OVERRIDING`، `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`، `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`، `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- پشکنینی گەیت ڕستەی `DO SELECT` لە PG 19: نەبوونی `RETURNING`، نەبوونی ئامانجی یەکلاکەرەوە یان ناکۆکیی ناو لە `RETURNING WITH`، هەموویان لە قۆناغی شیکردنەوەدا کۆدی `42601` دەگەڕێنەوە؛ تەنها کاتێک یەک لایەن دەنووسرێتەوە، ناوی ڕوون لەگەڵ ناوی بنەڕەتیی `old`/`new` لە لایەکی دیکەش هەمان هەڵەیە دروست دەکات.
- `UPDATE`: دیاریکردنی بەها بە `SET`، `FROM`، `WHERE CURRENT OF` و `RETURNING`.
- `DELETE`: `USING`، `WHERE CURRENT OF` و `RETURNING`.
- `MERGE`: `WHEN MATCHED`، `WHEN NOT MATCHED [BY SOURCE]`، سەرچاوەی پەیوەستکراو و `RETURNING`.
- `COPY`: `FROM`/`TO`، `STDIN`/`STDOUT`/ڕێڕەو/`PROGRAM`، سەرچاوەی داواکاری و هەموو شێوەکانی هەڵبژاردەکان.

DDL و مافەکان:

- `CREATE/ALTER/DROP TENANT`، `USE TENANT`، هەروەها پارامەتەرەکانی دانوستانی وەک `tenant` لە `SET`/`SHOW`/`RESET`دا.
- `CREATE/ALTER/DROP DATABASE`، `SCHEMA`، `TABLE`، `INDEX`، `VIEW`، `MATERIALIZED VIEW`، `SEQUENCE`، `TYPE`، `DOMAIN`، `ROLE` و `USER`.
- سنوورداریی ستوون، سنوورداریی خشتە، کلیلە سەرەکی و بیانییەکان، `CHECK`، `DEFAULT`، `GENERATED ... AS (...)` بە `STORED`/`VIRTUAL`، `UNIQUE NULLS [NOT] DISTINCT` و ستوونی ناسنامە.
- بەشەکانی `UNIQUE`، `CONCURRENTLY`، `INCLUDE` و ئیندێکسی بەشدار لە `INDEX`، هەروەها ڕێگاکانی دەستپێکردن؛ لەوانەش پۆلەکانی ئۆپەراتەری `vector_l2_ops`، `vector_cosine_ops` و `vector_ip_ops` بۆ `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`، `FOR TABLE` (لیستی ستوون و `WHERE`) و `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: زنجیرەی پەیوەندی، لیستی بڵاوکراوەکان، `REFRESH`، `ENABLE`/`DISABLE` و هەڵبژاردەکان.
- `GRANT`/`REVOKE`، `TRUNCATE`، `COMMENT ON`، `LISTEN`/`NOTIFY`.
- ئاسایشی ئاستی ڕیز: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`، `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`، `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

کۆنترۆڵ و دیاگنۆستیک:

- `BEGIN`/`START TRANSACTION`، `COMMIT`، `ROLLBACK`، `SAVEPOINT`، `RELEASE` و `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`، `SET`/`SHOW`/`RESET`.
- هەڵبژاردەکانی `EXPLAIN` وەک `ANALYZE`، `BUFFERS`، `VERBOSE`، `COSTS`، `SETTINGS`، `WAL`، `TIMING`، `SUMMARY`، `MEMORY`، `SERIALIZE [TEXT|BINARY]`، `TIKV` و `FORMAT`، هەروەها `DO $$ ... $$`.
- فەرمانە ساختەسازییەکان: `VACUUM`، `ANALYZE`/`ANALYSE`، `CALL`، `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`، `UNLISTEN` و `DISCARD`.

دەربڕینەکانی PostgreSQL کە یەک بە یەک مۆدێل نەکراون (وەک `REINDEX`)، دوای تێپەڕاندنی پشکنینی هاوتاکردنی قەڵەمەکان، بە `Stmt::Generic` کلیلەواژە و مەوداکانیان دەپارێزێت؛ دەربڕینی نایاسایی کە بە وشەیەکی نەناسراو یان ژمارە دەست پێ بکات، ڕاستەوخۆ هەڵە دەدات.

پرۆتۆکۆلی کۆپیکردنی دەقی walsender لەلایەن خاڵێکی هاتنەژوورەوەی سەربەخۆ شیکاری دەکرێت، بەبێ تێپەڕاندن لە وشەشیکاری SQL، `IDENTIFY_SYSTEM`، `TIMELINE_HISTORY`، `CREATE_REPLICATION_SLOT`، `DROP_REPLICATION_SLOT` و `START_REPLICATION` دەپۆشێتەوە.

## ڕووکارەکان

### خاڵەکانی هاتنەژوورەوە

- `parse`: چەندین دەربڕینی جیاکراو بە `;` شیکاری دەکات و `Parsed` (`AstArena` و لیستی `StmtId`ـەکانی ئاستی سەرەوە) دەگەڕێنێتەوە.
- `parse_with`: بەپێی `ParseOpt` چەندین دەربڕین شیکاری دەکات و دەتوانرێت سنووری قووڵایی ڕیکورسیف کەم بکرێتەوە.
- `parse_expression`: دەربڕینێکی تاک شیکاری دەکات و arena و `ExprAstId` دەگەڕێنێتەوە.
- `parse_expression_with`: بەپێی `ParseOpt` دەربڕینێکی تاک شیکاری دەکات.
- `parse_replication_cmd`: فەرمانێکی کۆپیکردنی walsender شیکاری دەکات و `ReplicationCmd` دەگەڕێنێتەوە.
- `Lexer`: بە یەک بە یەک `Token` بەرهەم دەهێنێت.
- `lookup`: لە خشتەی کلیلەواژەکانی کاتی کۆمپایلکردندا دەگەڕێت.

### کۆگای گرێکان

- `AstArena`: کۆگایەکی تاک بۆ گرێکان و کۆگایەکی پەیوەندیی ژێرگرێکان؛ `push`، `push_expr`، `push_stmt`، `push_list`.
- `StmtId`، `ExprAstId`، `NodeId`: دەستگیرەی ئیندێکسی `u32`؛ `Span` مەودای باایت تۆمار دەکات.
- `NodeList`: مەودایەکی بەردەوامی ژێرگرێکان؛ `list_slice` و `list_iter` پێویستیان بە تەرخانکردنی بیرگە نییە.
- `Stmt`: `Select`، `Insert`، `Update`، `Delete`، `Merge`، `Copy`، `Create`، `Alter`، `Drop`، `Grant`، `Truncate`، `Comment`، `Transaction`، `Prepare`، `Execute`، `Deallocate`، `Set`، `Show`، `Reset`، `Explain`، `Do`، `UseTenant`، `Vacuum`، `Analyze`، `Call`، `RefreshMaterializedView`، `Unlisten`، `Discard`، `Listen`، `Notify` و `Generic`.

### دەربڕینەکان

- `Expr`: سەندووقی ستوون، ڕەها، پارامەتر، کردارە یەک‌لایەنە/دولایەنەکان، پێدیگەکانی زنجیرەی `IS`، `BETWEEN`، `IN`، `LIKE`، `SIMILAR TO`، `OVERLAPS`، گۆڕینی جۆر، ئیندێکس، هەڵبژاردنی مەیدان، بانگکردنی فانکشن، `CASE`، ئارایە، دروستکردنی ڕیز، ژێرپرسیار، `EXISTS`، `COLLATE`، `AT TIME ZONE`، `DEFAULT`.
- `TypeName`: ناوی سنووردارکراو، ڕازێنەرەوەی جۆر، ڕەهەندی ئارایە و `SqlType`ـی شیکراو.

### دیانۆستیکەکان

- `Error`: پۆل، پەیام، ڕیز، ستوون و لادانی باایت؛ `sqlstate` بەهای `42601`، `54001` یان `22025` دەگەڕێنێتەوە، `to_pg_diag` شوێنی هێڵیش زیاد دەکات.
- ئەگەر قووڵایی ناوچەپچەپ لە `ParseOpt::max_depth` (پێشبینی‌کراو 192، بەهای سفر دەگەڕێتەوە بۆ پێشبینی‌کراو) زیاتر بێت، `stack depth limit exceeded` دەگەڕێتەوە.

## چاودێریی گەڕانەوە

تاقیکردنەوەی یەکخراو هەموو کۆمەڵەکانی Tier-1 لە `tool/pg_manifest.json` دەخوێنێتەوە و دەربڕینەکانی `pg/src/test/regress/sql` یەک بە یەک شیکاری دەکات.

تەنها نموونە نەرێنییەکانی کە نیشانەی `expected`ـیان هەڵەیە، هەروەها پارچەکانی فیکچەر کە بۆ سێرڤەر نەنێردرێن وەک فراوانکردنی گۆڕاوەکانی psql (`:name`) و بافەری پرسیاری `\p`/`\r`، پشتگوێ دەخرێن؛ هەموو دەربڕینەکانی دیکەی Tier-1 نابێت هیچ شکستێکی شیکارییان هەبێت.
