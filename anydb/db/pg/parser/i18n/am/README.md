# anydb_parser

PostgreSQL 19 SQL ፊት: አንድ-ጊዜ DFA ለክሰር፣ ቀጥተኛ `AstArena`፣ እና ተደጋጋሚ ዝርያ ጫፍሪ።

ጠይቆች፣ DML፣ DDL፣ ፈቃዳት፣ ግብዓቶች፣ የምርመራ መግለጫዎች፣ የብዙ-ድርጅት ማራዘሚያዎች፣ እና የጂቦላዊ ምቀራረጥ ትዕዛዞችን ይሸፍናል፣ ከ `i8` እስከ `u128` ጨጋጨባ የሙያዊ ቁጥር ዓይነቶች እና `$n` / `:name` መለኪያዎች ያሉበት።

ማሳያዎች እና ግለሰቦች ከምንጭ በቀጥታ ይበራሉ፤ ቁልፍ ቃላት በመፈጸም-ጊዜ `phf` ሰገል በመጠቀም ይለያያሉ። የትእዛዝ፣ የግልጽ መግለጫ፣ እና የጠቋይ ነዳት በተጠጋጋ ነዳ-ፖል ይኖራሉ እና በ `StmtId`፣ `ExprAstId`፣ እና `NodeList` ይገኛሉ፤ ምንም ነዳ `Box` ወይም ውስብ `Vec` አይለብስም።

## መጠቀም

ጠይቅን ፈጥሮ፤ CTEs እና ስብስብ ውህደቶችን ተመልከት:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // ተደጋጋሚ CTEን ፈጥር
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

DMLን ፈጥሮ እና የግጭት ቁጣን እና `RETURNING`ን ተመልከት:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // ብዙ-ሥርወት VALUES፣ ON CONFLICT፣ እና RETURNING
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

ግልጽ መግለጫዎችን ብቻ ሲፈጥሩ `parse_expression` ተጠቀሙ:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // ጨጋጨባ ዓይነቶች እና ስም ያላቸው መለኪያዎች
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## የትእዛዝ ውህደት

ጠይቆች እና የውሂብ ምዝና:

- `SELECT`: `WITH [RECURSIVE]`፣ ስብስብ ውህደቶች፣ የቡድን ስብስባት፣ ዛፎች፣ `ORDER BY`/`LIMIT`/`FETCH`፣ የሥርወት ጎትት፣ `FROM` ተግባሮች፣ `WITH ORDINALITY`፣ እና `ROWS FROM`።
- የቬክተር ፈጣሪዎች `<->`፣ `<=>`፣ `<#>`፣ `<+>` በመደበኛ ፈጣሪ ክብር ይፈጠራሉ እና በግላዊ ሴሎች፣ `WHERE`፣ እና `ORDER BY` ውስጥ ሊገኙ ይችላሉ።
- `INSERT`፡ ብዙ-ረገብ `VALUES`፣ `INSERT ... SELECT`፣ `DEFAULT VALUES`፣ `OVERRIDING`፣ `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`፣ `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`፣ `RETURNING [WITH (OLD AS ..., NEW AS ...)]`።
- PG 19 `DO SELECT` የሲንታክስ ግድባ፡ የላቀ `RETURNING`፣ የላቀ የምርጫ ዓላማ፣ ወይም የ`RETURNING WITH` አሊያስ ግጭት በፓርስ ጊዜ ሁሉም `42601` ይመልሳሉ፤ አንድ ወገን ብቻ ከተሻሻለ፣ በሌላው ወገን ከቆንጆ `old`/`new` ጋር የሚጋጭ ግልጽ አሊያስ ሆነው ይጋባል።
- `UPDATE`፡ የ`SET` ተመጣጣኝ፣ `FROM`፣ `WHERE CURRENT OF`፣ `RETURNING`።
- `DELETE`፡ `USING`፣ `WHERE CURRENT OF`፣ `RETURNING`።
- `MERGE`፡ `WHEN MATCHED`፣ `WHEN NOT MATCHED [BY SOURCE]`፣ የመገናኛ ምንጭ፣ `RETURNING`።
- `COPY`፡ `FROM`/`TO`፣ `STDIN`/`STDOUT`/መስመር/`PROGRAM`፣ የመፍትሔ ምንጭ፣ እና ሁሉም የአማራጭ ቅርጾች።

DDL እና መብቶች፡

- `CREATE/ALTER/DROP ORG`፣ `USE ORG`፣ እና ለምሳሌ `org` ያሉ የመስኮት መለኪያዎች በ`SET`/`SHOW`/`RESET` ያለፉ።
- `CREATE/ALTER/DROP DATABASE`፣ `SCHEMA`፣ `TABLE`፣ `INDEX`፣ `VIEW`፣ `MATERIALIZED VIEW`፣ `SEQUENCE`፣ `TYPE`፣ `DOMAIN`፣ `ROLE`፣ `USER`።
- የገበታ ግዴታዎች፣ የሰንጠረዥ ግዴታዎች፣ ዋና/ውጭ ቁልፎች፣ `CHECK`፣ `DEFAULT`፣ `GENERATED ... AS (...)` ከ`STORED`/`VIRTUAL` ጋር፣ `UNIQUE NULLS [NOT] DISTINCT`፣ እና መለያ ገበታዎች።
- `INDEX` ለ`UNIQUE`፣ `CONCURRENTLY`፣ `INCLUDE`፣ ቁርጥና ማህተሞች፣ እና የድረስ መንገዶች፣ ለ`hnsw`/`ivfflat` ሆኑ የ`vector_l2_ops`፣ `vector_cosine_ops`፣ እና `vector_ip_ops` የአሰሪ ክፍሎችን ጨምሮ።
- `CREATE/ALTER/DROP PUBLICATION`፡ `FOR ALL TABLES`፣ `FOR TABLE` (የገበታ ዝርዝር እና `WHERE`)፣ `FOR TABLES IN SCHEMA`።
- `CREATE/ALTER/DROP SUBSCRIPTION`፡ የግንኙነት ሰንጠረዥ፣ የሳጺዕት ዝርዝር፣ `REFRESH`፣ `ENABLE`/`DISABLE`፣ እና አማራጮች።
- `GRANT`/`REVOKE`፣ `TRUNCATE`፣ `COMMENT ON`፣ `LISTEN`/`NOTIFY`።
- የረገብ ደረጃ ደህንነት፡ `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`፣ `CREATE/ALTER/DROP POLICY`።
- `CREATE/DROP TRIGGER`፣ `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`።

ቁጥጥር እና ምርመራ፡

- `BEGIN`/`START TRANSACTION`፣ `COMMIT`፣ `ROLLBACK`፣ `SAVEPOINT`፣ `RELEASE`፣ `ROLLBACK TO`።
- `PREPARE`/`EXECUTE`/`DEALLOCATE`፣ `SET`/`SHOW`/`RESET`።
- `EXPLAIN` ከ`ANALYZE`፣ `BUFFERS`፣ `VERBOSE`፣ `COSTS`፣ `SETTINGS`፣ `WAL`፣ `TIMING`፣ `SUMMARY`፣ `MEMORY`፣ `SERIALIZE [TEXT|BINARY]`፣ `TIKV`፣ እና `FORMAT` አማራጮች ጋር፣ እንዲሁም `DO $$ ... $$`።
- የአገልግሎት ማዕዘን፡ `VACUUM`፣ `ANALYZE`/`ANALYSE`፣ `CALL`፣ `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`፣ `UNLISTEN`፣ `DISCARD`።

የ-PostgreSQL ዛሬዎች፣ በግራ ሞዴል ያልተሰጡ (ለምሳሌ `REINDEX`)፣ የክልተ ሚጥጠያ ማረጋገጫ በከፈቱ በኋላ ቁልፍ ቃላቸውን እና ክልላቸውን በ `Stmt::Generic` ሥር ይጠብቃሉ፤ ያልታወቀ ቃል ወይም ቁጥር ለጀምረው ውግዳ ቅዳሴዎች እንደ ስህተት ይውዳሉ።

የwalsender ግልባጭ ምታበርከት ፕሮቶኮል በSQL ሊክሰሩን የሚያሳንት በተለየ ግቤት ነጥብ ይገልጻል፣ `IDENTIFY_SYSTEM`፣ `TIMELINE_HISTORY`፣ `CREATE_REPLICATION_SLOT`፣ `DROP_REPLICATION_SLOT` እና `START_REPLICATION` ያጠቃል።

## ገበታዎች

### ግቤት ነጥቦች

- `parse`: በ`;` የተከፋፈሉ ቅዳሴዎችን ይገልጻል እና `Parsed` (አንድ `AstArena` በተጨምሮ ላይ ደረጃ `StmtId` ማስ) ይመልሳል።
- `parse_with`: ባለጣ ቅዳሴዎችን በ `ParseOpt` መሠረት ይገልጻል፤ የሬክርሽን ጥልቀት ገደብ መቀነስ ይቻላል።
- `parse_expression`: አንድ መግለጫን ይገልጻል እና አረና እና `ExprAstId` ይመልሳል።
- `parse_expression_with`: አንድ መግለጫን በ `ParseOpt` መሠረት ይገልጻል።
- `parse_replication_cmd`: የwalsender ምታበርከት ተዋግዣን ይገልጻል እና `ReplicationCmd` ይመልሳል።
- `Lexer`: `Token` ክፍሎችን አንድ በአንድ ያወጣል።
- `lookup`: የመገብተኛ ጊዜ ቁልፍ ቃል ሰንጠረዥን ይፈልጋል።

### የኖድ ፖሎች

- `AstArena`: አንድ ኖድ ፖል እና ንዑስ-ኖድ ማገናኝ ፖል፤ `push`፣ `push_expr`፣ `push_stmt`፣ `push_list`።
- `StmtId`፣ `ExprAstId`፣ `NodeId`: `u32` ኢንዴክስ ሠልቶች፤ `Span` የባይት ክልል ይመዘግባል።
- `NodeList`: ቀጣይ ንዑስ-ኖድ ክልል፤ `list_slice` እና `list_iter` አሎጌሽን አያስፈልጉም።
- `Stmt`: `Select`፣ `Insert`፣ `Update`፣ `Delete`፣ `Merge`፣ `Copy`፣ `Create`፣ `Alter`፣ `Drop`፣ `Grant`፣ `Truncate`፣ `Comment`፣ `Transaction`፣ `Prepare`፣ `Execute`፣ `Deallocate`፣ `Set`፣ `Show`፣ `Reset`፣ `Explain`፣ `Do`፣ `UseOrg`፣ `Vacuum`፣ `Analyze`፣ `Call`፣ `RefreshMaterializedView`፣ `Unlisten`፣ `Discard`፣ `Listen`፣ `Notify` እና `Generic`።

### መግለጫዎች

- `Expr`: የዓምድ ማሳወቂያዎች፣ ቋሚ መግለጫዎች፣ ፓራሜተሮች፣ አንድ/ሁለት ንቁ ኢረፍቶች፣ `IS`-ቤተሰብ ቅድመ-ሁኔታዎች፣ `BETWEEN`፣ `IN`፣ `LIKE`፣ `SIMILAR TO`፣ `OVERLAPS`፣ ማቅረቢያዎች፣ ሥር-ቁጥሮች፣ የመስክ ምረጥ፣ የክፈታ ጥሪዎች፣ `CASE`፣ አረክሎች፣ የሥርወት ገንባቾች፣ ሥር-ጥያቄዎች፣ `EXISTS`፣ `COLLATE`፣ `AT TIME ZONE` እና `DEFAULT`።
- `TypeName`: የተጠበቁ ስሞች፣ የዓይነት ማሻሪያዎች፣ የአረክ ልኬቶች እና የተገልጸ `SqlType`።

### ፍተሻዎች

- `Error`: ምድረኛ፣ መልዕክት፣ መስመር፣ ዓምድ እና የባይት ልዩነት፤ `sqlstate` `42601`፣ `54001` ወይም `22025` ይመልሳል፤ `to_pg_diag` የመገንኛ ቦታ ያካትታል።
- የመጭመቂያ ጥልቀት `ParseOpt::max_depth`ን (መጀመሪያ 192፤ ዜሮ ዋጋ መጀመሪያውን ይመልሳል) ከሚጋፈል ጊዜ፣ `stack depth limit exceeded` ይመልሳል።

## የሬግረሽን ግብብ

የማጣቀያ ሙከራዎች ከ`tool/pg_manifest.json` ሁሉን Tier-1 የሙከራ ቡድኖች ይጭኑ፣ በ`pg/src/test/regress/sql` ውስጥ ባሉ ሁሉንም ዛፎችንም በተናጠል ይተረጉማሉ።

በ`expected` ውስጥ ስህተት ሆነው የተመደቡ አሉታዊ ምሳሌዎች ብቻ፣ እንዲሁም ወደ ሰርቬሩ ማይላኩም የፊክስቸር ድብድቦች (ለምሳሌ psql ተለዋዋጭ ማስፋፋቶች (`:name`) እና `\p`/`\r` የጠይቂያ-ማጽዳቂ አዝዞች) ይቅራረባሉ፤ ቀሪ ሁሉም Tier-1 ዛፎች ዜሮ ጭልፊቶች ያላቸው መተረጉም ይገባል።
