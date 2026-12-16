# anydb_parser

پێشەکی SQL بۆ PostgreSQL 19: لێکێنەری DFA ی یەک-ڕۆیشتن، `AstArena` ی تەخت، و لێکێنەری شکاندنی دوگمەیی.

دەگرێتەخوێنی پرسیارەکان، DML، DDL، مۆڵەتەکان، ترانزەکان، بڕیاری دیاگنۆستیک، بەپێوەندییەکانی زۆر-ڕێکخراو، و فەرمانەکانی ڕەسەرکردنی لۆجیکی، بە شێوەزارە کونجی ڕەها لە `i8`..`u128` و پارامەتری `$n` / `:name`.

ناسنامە و ڕووناسەکان بە ڕاستی لە سەرچاوەوە دەگرن؛ وشە ڕەنگاوڕەنگەکان بە ڕوونامەی `phf` کاتی کۆمپایلکرن دەستنیشان دەکرێن. هەرێمە بڕیاری، ڕەوتە، و بنکەییەکان لە هەوڵە هەڵکێڵاوەکی بەردەوامدان دەکرێن بە `StmtId`, `ExprAstId`, و `NodeList`؛ هیچ هەرێمێکی تاکە `Box` یەکەان `Vec` ی ناوژمێری نایگرێت.

## بەکارهێنان

پرسیارێک لێکە و CTE و کردەکانی کۆمبوون بپشێرن:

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

DML لێکە و بەڕێوەبەری کێشە و `RETURNING` بپشێرن:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES ی زۆر-ڕیز، ON CONFLICT، و RETURNING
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

کاتی لێکەنی ڕەوتەکان تەنها `parse_expression` بەکاربهێنە:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // شێوەزارە گەشەپێدراو و پارامەتری ناودار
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

- `SELECT`: `WITH [RECURSIVE]`, کردەکانی کۆمبوون، هەڵکێڵاوەکانی ڕیز، پەنجەرەکان، `ORDER BY`/`LIMIT`/`FETCH`, قوفڵکردنی ڕیزەکان، کرێکارەکانی `FROM`, `WITH ORDINALITY`, و `ROWS FROM`.
- ئۆپەراتۆرە ڤێکتۆریەکانی `<->`, `<=>`, `<#>`, `<+>` بە بۆنکردنی ئۆپەراتۆری گشتگیر لێک دەکرێن و دەکرێن لە ستوونی مەبەست، `WHERE`, و `ORDER BY` دەردەکەون.
- `INSERT`: چەند ڕیزیی `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 دەستوری سینتاکسی `DO SELECT`: نەبوونی `RETURNING`, نەبوونی ئامانجی ڕێکوپێک، یان کۆڵی ئالینتۆی `RETURNING WITH` هەموویان `42601` دەگەڕێننەوە لە کاتی ڕوونکردنەوە; کاتێک تەنیا یەک لای نووسراوەتەوە، ئالینتۆی ڕوونکەری کە لەگەڵ `old`/`new`ی بڕیاری لای تر کۆڵدات، هەڵەیەکیش دروستدەکات.
- `UPDATE`: بەربەستنەوەی `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, سەرچاوەی یەکگرتن, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/ڕێڕەو/`PROGRAM`, سەرچاوەی پرسیار، و هەموو شێوەکانی ئامراز.

DDL و ڕەسمەکان:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, و پارامەترەکانی سێشن وەک `org` بە ڕێگەی `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- مەرجەکانی ستوون، مەرجەکانی خشتە، کلیلی سەرەکی/دەرەکی, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` لەگەڵ `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, و ستوونە ناسنامەییەکان.
- `INDEX` لەگەڵ `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, ئیندەکسە بەشەکان، و ڕێگای گەیشتن، لەوانە دەستەکانی ئۆپەراتۆری `vector_l2_ops`, `vector_cosine_ops`, و `vector_ip_ops` بۆ `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (لیستی ستوونەکان و `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: زنجیرەی پەیوەندی، لیستی بڵاوکردنەوەکان، `REFRESH`, `ENABLE`/`DISABLE`, و ئامرازەکان.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- ئاسایشی ئاستی ڕیز: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

کۆنترۆڵ و دیاجنۆستیک:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` لەگەڵ `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, و ئامرازە `FORMAT`, هەروەها `DO $$ ... $$`.
- بڕیاری ئامرازەکان: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

دەستەوامی PostgreSQL کە بە شێوەیەکی تاکانە ڕووکار لێیان نەکراوە (بۆ نموونە، `REINDEX`) دوای تێپەڕاندنی پشکنینی هاوکاردی قەرەبوڵەکان، وشە سەرەکییەکان و مەودایان وەک `Stmt::Generic` پارێزراو دەمێننەوە؛ دەستەوامی نادروست کە وشەیەکی نەناسراو یان ژمارەیەک دەستپێدەکەن وەک هەڵە دیاری دەکرین.

ڕووکار لێگرتنی نەخشەڕێکی دواستەری دڵێنراوی دەقی walsender بە ڕێگای خاڵێکی تایبەتی دەستپێک دەکرێت کە لەبەردەستەوەی ڕووکار لێکەرەوەی SQL دەپەڕێتەوە، کە `IDENTIFY_SYSTEM`، `TIMELINE_HISTORY`، `CREATE_REPLICATION_SLOT`، `DROP_REPLICATION_SLOT`، و `START_REPLICATION` دایکەڵێتەوە.

## ڕووکارەکان

### خاڵەکانی دەستپێک

- `parse`: ژمارەیەک دەستەوامی جیاکراوە بە `;` ڕووکار لێدەگەڕێتەوە و `Parsed` (یان `AstArena` یەکگرتووی لەگەڵ لیستی `StmtId`ەکانی ئاستی سەرەوە) دەگەڕێنێتەوە.
- `parse_with`: ژمارەیەک دەستەوام بەپێی `ParseOpt` ڕووکار لێدەگەڕێتەوە؛ سنووری قووڵایی ڕووتوێنەوە دەکرێت کەمبکاتەوە.
- `parse_expression`: یەک ڕەوتە ڕووکار لێدەگەڕێتەوە و `AstArena` و `ExprAstId` دەگەڕێنێتەوە.
- `parse_expression_with`: یەک ڕەوتە بەپێی `ParseOpt` ڕووکار لێدەگەڕێتەوە.
- `parse_replication_cmd`: فەرمانێکی دڵێنراوی دەستەوای walsender ڕووکار لێدەگەڕێتەوە و `ReplicationCmd` دەگەڕێنێتەوە.
- `Lexer`: `Token`ەکان یەک بە یەک دەردەخات.
- `lookup`: پوختەی وشە سەرەکییەکانی کاتی کۆمپایلکردن بۆ دەگەڕێت.

### هۆڵەکانی نۆد

- `AstArena`: هۆڵێکی تەنیا بۆ نۆد و هۆڵی بەسترەکانی نۆدی ژێرین؛ `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: دەستکەکانی ناونیشانی `u32`؛ `Span` باڵای بەیت تۆمار دەکات.
- `NodeList`: باڵای یەکدەستی نۆدی ژێرین؛ `list_slice` و `list_iter` پێویستیان بە دابەشکردنی بیرگە نییە.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` و `Generic`.

### گەڕانەکان

- `Expr`: ڕێنمایی ستوونەکان، نرخەکانی ڕاستەوخۆ، پارامەترەکان، کارلەکانی تاک و دووک، پێداچوونەوەکانی خێزانی `IS`، `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, گۆڕین، ژمارەدانەکان، هەڵبژاردنی خانە، دەقی فەنکشنەکان، `CASE`, چێندەکان، سەپانەکانی هێڵ، ژێرپرسییەکان، `EXISTS`, `COLLATE`, `AT TIME ZONE` و `DEFAULT`.
- `TypeName`: ناوەکانی تەواوکراو، ڕێکخەرەکانی جۆر، قەبارەکانی چێندە، و `SqlType`ی پەشکراو.

### دیاگنۆستیک

- `Error`: پۆل، پەیام، هێڵ، ستوون، و شوێنی بەیت؛ `sqlstate` دەگەڕێنێتەوە بۆ `42601`, `54001` یان `22025`؛ `to_pg_diag` شوێنی ئۆنلاینی تێدایە.
- ئەگەر قوڵای ناوژێنکردن لەسەر `ParseOpt::max_depth` تێپەڕێت (بنەڕەت 192ە؛ بە ڕەتکردنەوەیەکی سفر بنەڕەت دەگەڕێتەوە)، `stack depth limit exceeded` دەگەڕێتەوە.

## گەیتەی ڕوخی ڕەگەشە

تاقیکردنەوەیەکی یەکگرتو هەموو کۆکانی ئاستی 1ی لە `tool/pg_manifest.json` باردهکێنێن و هەموو دەستپێشخستنەکانی `pg/src/test/regress/sql` یەک بە یەک شکدرێنەوە.

تەنها نموونەی سەرەتا کە لە `expected` وەک هەڵە دیاری کراون، و پارچەکانی fixture کە هەرگیز بۆ سێڤەر نرێنن—وەک فراوانکردنی گۆڕاوێکانی psql (`:name`) و فەرمانەکانی بۆفری پرسیاری `\p`/`\r`—دەڕۆنرێن؛ هەموو دەستپێشخستنەکانی مانای ئاستی 1ی پێویستە بەبێ هەر هەڵەیەک شکدرێنەوە.
