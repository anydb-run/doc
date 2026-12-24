# anydb_parser

پێشەوەی SQL-ی PostgreSQL 19: وشەشیکەرەوەی DFAی یەک‌پاس، `AstArena`ی تەخت و شیکەرەوەی دابەزینی ڕەچەتەیی.

پشکنینی پرسیارەکان، DML، DDL، مافەکان، مامەڵەکان، فەرمانەکانی دۆزینەوە، فراوانکردنی چەند ڕێکخراو و فەرمانەکانی ڕژێنی لۆجیکی؛ پشتگیری لە جۆرە ژمارەییە فراوانکراوەکان لە `i8` تا `u128` و پارامەتەرەکانی `$n` / `:name`.

ناسنامەکان و ڕەهاکان ڕاستەوخۆ لە کۆدی سەرچاوەوە وەردەگیرێن؛ وشە کللیەکان بە تابلۆی `phf`ی کاتی پێکهێنان پۆلێن دەکرێن. گرێکانی فەرمان، دەربڕین و بەند لە کۆمەڵەیەکی بەردەوامی گرێدا هەڵدەگیرێن و بە `StmtId`، `ExprAstId` و `NodeList` شوێنیان دیاری دەکرێت؛ هیچ گرێیەکی تکی `Box` یان `Vec`ی ناو‌ناوی پێ نادرێت.

## بەکارهێنان

شیکردنەوەی پرسیار و پشکنینی CTE و کردارە کۆمەڵەییەکان:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // CTE ی دوگمەیی لێکە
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

شیکردنەوەی DML و پشکنینی مامەڵەکردن لەگەڵ دژبەری و `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUESی چەندڕیزی، ON CONFLICT و RETURNING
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
  // جۆرە فراوانکراوەکان و پارامەتەرە ناودارەکان
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## پوختەی بڕیارەکان

پرسیارەکان و دەستکاری کردنی داتاکان:

- `SELECT`: `WITH [RECURSIVE]`، کردارە کۆمەڵەییەکان، کۆمەڵەکانی گرووپکردن، پەنجەرەکان، `ORDER BY`/`LIMIT`/`FETCH`، قوفڵکردنی ڕیز، فەنکشنەکانی `FROM`، `WITH ORDINALITY` و `ROWS FROM`.
- ئۆپەراتەرە ڤێکتەرییەکانی `<->`، `<=>`، `<#>` و `<+>` بەپێی پێشینەی ئۆپەراتەرە گشتییەکان شیکردنەوە دەکرێن و دەتوانن لە ستوونی ئامانج، `WHERE` و `ORDER BY`دا دەرکەون.
- `INSERT`: چەند ڕیزیی `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- گەیتکردنی ڕێکخستنی `DO SELECT`ی PG 19: نەبوونی `RETURNING`، نەبوونی ئامانجی چارەسەرکردن یان دژبەریی ناوی جێگرەوەی `RETURNING WITH`، هەموویان لە قۆناغی شیکردنەوەدا کۆدی `42601` دەگەڕێننەوە؛ کاتێک تەنها لایەک دووبارە دەنووسرێتەوە، ناوی جێگرەوەی ڕوون کە لەگەڵ `old`/`new`ی بنەڕەتی لای دیکە دژبەری دەکات، هەمان شێوە هەڵە دروست دەکات.
- `UPDATE`: بەربەستنەوەی `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, سەرچاوەی یەکگرتن, `RETURNING`.
- `COPY`: `FROM`/`TO`، `STDIN`/`STDOUT`/ڕێڕەو/`PROGRAM`، سەرچاوەی داتای پرسیار و هەموو شێوەکانی هەڵبژاردەکان.

DDL و ڕەسمەکان:

- `CREATE/ALTER/DROP ORG`، `USE ORG` و پارامەتەرەکانی کۆنفرانسی کە بە `SET`/`SHOW`/`RESET` ڕێک دەخرێن (وەک `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- سنوورداریی ستوون، سنوورداریی خشتە، کلیلە سەرەکی/بیانییەکان، `CHECK`، `DEFAULT`، `GENERATED ... AS (...)` بە `STORED`/`VIRTUAL`، `UNIQUE NULLS [NOT] DISTINCT` و ستوونی ناساندن.
- `INDEX` بە `UNIQUE`، `CONCURRENTLY` و `INCLUDE`، ئیندێکسی بەشدار و ڕێبازەکانی دەستگەیشتن (لەوانە پۆلەکانی ئۆپەراتەری `vector_l2_ops`، `vector_cosine_ops` و `vector_ip_ops` بۆ `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`، `FOR TABLE` (لیستی ستوون و `WHERE`) و `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: زنجیرەی پەیوەندی، لیستی بڵاوکردنەوە، `REFRESH`، `ENABLE`/`DISABLE` و هەڵبژاردەکان.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- ئاسایشی ئاستی ڕیز: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

کۆنترۆڵ و دیاجنۆستیک:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` بە هەڵبژاردەکانی `ANALYZE`، `BUFFERS`، `VERBOSE`، `COSTS`، `SETTINGS`، `WAL`، `TIMING`، `SUMMARY`، `MEMORY`، `SERIALIZE [TEXT|BINARY]`، `TIKV` و `FORMAT`، هەروەها `DO $$ ... $$`.
- فەرمانە بەسوودەکان: `VACUUM`، `ANALYZE`/`ANALYSE`، `CALL`، `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`، `UNLISTEN` و `DISCARD`.

فەرمانەکانی PostgreSQL کە بە جیا مۆدێل نەکراون (وەک `REINDEX`)، دوای پشتڕاستکردنەوەی هاوتاکردنی قەڵەمەکان، بە وشە کلیل و مەودای خۆیان وەک `Stmt::Generic` دەمێننەوە؛ فەرمانە نادروستەکان کە بە وشەی نەناسراو یان ژمارە دەست پێ دەکەن، وەک هەڵە ڕەت دەکرێنەوە.

پڕۆتۆکۆلی ڕژێنی دەقی walsender بە خاڵی چوونەژوورەوەی تایبەت شیکردنەوە دەکرێت؛ ئەم خاڵە وشەشیکەرەوەی SQL دەدوورێتەوە و `IDENTIFY_SYSTEM`، `TIMELINE_HISTORY`، `CREATE_REPLICATION_SLOT`، `DROP_REPLICATION_SLOT` و `START_REPLICATION` دەگرێتەوە.

## ڕووکارەکان

### خاڵەکانی چوونەژوورەوە

- `parse`: شیکردنەوەی چەند فەرمانێکی جیاکراو بە `;` و گەڕاندنەوەی `Parsed`ێک (کە `AstArena` و لیستێک لە `StmtId`ی ئاستی سەرەوە لەخۆ دەگرێت).
- `parse_with`: شیکردنەوەی چەند فەرمان بەپێی `ParseOpt`؛ دەتوانێت سنووری قووڵایی ڕەچەتەیی کەم بکاتەوە.
- `parse_expression`: شیکردنەوەی دەربڕینێکی تاک و گەڕاندنەوەی arena و `ExprAstId`ێک.
- `parse_expression_with`: شیکردنەوەی دەربڕینێکی تاک بەپێی `ParseOpt`.
- `parse_replication_cmd`: شیکردنەوەی فەرمانی ڕژێنی walsender و گەڕاندنەوەی `ReplicationCmd`ێک.
- `Lexer`: دەرکردنی `Token` بە شێوەی تاک‌تاک.
- `lookup`: پوختەی وشە سەرەکییەکانی کاتی کۆمپایلکردن بۆ دەگەڕێت.

### هۆڵەکانی نۆد

- `AstArena`: کۆمەڵەیەکی تاک بۆ گرێکان و کۆمەڵەیەکی تاک بۆ گرێبەندی ژێرگرێکان؛ ڕێبازەکانی `push`، `push_expr`، `push_stmt` و `push_list` دابین دەکات.
- `StmtId`، `ExprAstId` و `NodeId`: دەستەوێژەکانی ناساندن بە `u32`؛ `Span` مەودای بایت تۆمار دەکات.
- `NodeList`: مەودایەکی بەردەوام بۆ ژێرگرێکان؛ `list_slice` و `list_iter` پێویستیان بە تەرخانکردنی بیرگە نییە.
- `Stmt`：`Select`، `Insert`، `Update`، `Delete`، `Merge`، `Copy`، `Create`، `Alter`، `Drop`، `Grant`، `Truncate`، `Comment`، `Transaction`، `Prepare`، `Execute`، `Deallocate`، `Set`، `Show`، `Reset`، `Explain`، `Do`، `UseOrg`، `Vacuum`، `Analyze`، `Call`، `RefreshMaterializedView`، `Unlisten`، `Discard`، `Listen`، `Notify` و `Generic`.

### گەڕانەکان

- `Expr`：سەرجەوی ستوون، لیتەراڵ، پەرەمیتەر، ڕووکاری یەک/دووانە، پێشنیاری `IS`، `BETWEEN`، `IN`، `LIKE`، `SIMILAR TO`، `OVERLAPS`، گۆڕینی جۆر، ئیندەکس، هەڵبژاردنی میدیا، فراخیی فەنکشن، `CASE`، ئارەی، دروستکەری ڕیز، پرسیاری ژێرەوە، `EXISTS`، `COLLATE`، `AT TIME ZONE` و `DEFAULT`.
- `TypeName`：ناوی مەحجود، وەسفکاری جۆر، ڕەهەندی ئارەی و `SqlType`ی شێردراو.

### دیاگنۆستیک

- `Error`：جۆر، پەیام، ژمارەی ڕیز، ژمارەی ستوون و ڕەوشی بایت؛ `sqlstate` `42601`، `54001` یان `22025` دەگەڕێنێتەوە؛ `to_pg_diag` زانیاری شوێن تێدایە.
- ئەگەر قووڵایی نەستکردن لە `ParseOpt::max_depth` تێپەڕێت (قەیمەتی بنەڕەتی 192ە؛ قەیمەتی سفر بنەڕەتیمەوگەڕێنێتەوە)، `stack depth limit exceeded` دەگەڕێتەوە.

## گەیتەی ڕەگرسیۆن

تاقیکردنەوەی یەکگرتوو هەموو سێتەکانی تاقیکردنەوەی لایە یەکەم لە `tool/pg_manifest.json` باردەکات و یەکبەیانە هەر ڕوونماییەک لە `pg/src/test/regress/sql` شێردەکات.

تەنها ئەو نموونە مەنفیانە بەجێدەهێڵدرێن کە لە `expected` دا وەک هەڵە نیشانەکراون، و ئەو پارچە fixture-انەی هەرگیز بۆ سێرڤەر نەنێردرێن (وەک گەشەپێدنی پەرەمیتەری psql (`:name`) و ڕوونماوەکانی `\p`/`\r` بۆ بۆفەرەی پرسیار)؛ هەموو ڕوونماوەکانی لایە یەکەمەی مانەوە دەبێت بە سەرکەوتنەوە شێربکرێن، بە بێ هیچ هەڵەیەک.
