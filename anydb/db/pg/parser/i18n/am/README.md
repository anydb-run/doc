# anydb_parser

የPostgreSQL 19 SQL ፕሮንትኤንድ፦ አንድ-ጉዠታ DFA ሌክሰር፣ ፋት `AstArena` እና ሩከሪሲቭ-ዲስጤንት ፓርሰር።

ቁጠብታዎችን፣ DML፣ DDL፣ መብቶችን፣ ተሽከርካሪዎችን፣ መጠበቂያ መግለጫዎችን፣ ብዙ-ቋት-አድማታዊ ዝተለጠፉ እና ሎጂካዊ ምብሌ ተግባራትን ያጠቃል፤ ከ`i8` እስከ `u128` ያሉ ተጨማሪ ኢንቲጀር አይነቶችን እና `$n` / `:name` ፓራሜትሮችን ይደግፋል።

መለያዎች እና ፊደላዊ ዋጋዎች በቀጥታ ከምንጭ ኮድ ይታወሃሉ፤ ቃላት በጥገና-ጊዜ `phf` ሰሌዳ በመጠቀም ይከፋፈላሉ። መግለጫ፣ ልሳዊ እና ወረፋ ነዝዎች በአንድ ቀጣይኛ ነዝ-ጠቅላል ውስጥ ይኖራሉ፣ በ`StmtId`፣ `ExprAstId` እና `NodeList` ይመረጣሉ፤ ማንኛውም ተቀራረቢ ነዝ `Box` ወይም ውስብስብ `Vec` አያመዘዝም።

## አጠቃቀም

ቁጠብታን ተነትኗል እና CTE እና ስብስብ ተግባራትን ያረጋግጣል፦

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

DML ተነትኗል እና ግጭት-እቅጣትን ጋር `RETURNING`ን ያረጋግጣል፦

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // ብዙ-ረዳ VALUES፣ ON CONFLICT እና RETURNING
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

ልሳት ብቻ ሲተነትን `parse_expression` ይጠቀሙ፦

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // ተጨማሪ አይነቶች እና በስም የተጠሩ ፓራሜትሮች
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

- `SELECT`፦ `WITH [RECURSIVE]`፣ ስብስብ ተግባራት፣ ቡድን-ስብስቦች፣ መስኮቶች፣ `ORDER BY`/`LIMIT`/`FETCH`፣ ረድ-ቀደፊያ፣ `FROM` ፈንክሽኖች፣ `WITH ORDINALITY` እና `ROWS FROM`።
- ቬክተር ፈራሮዎች `<->`፣ `<=>`፣ `<#>`፣ `<+>` በአጠቃላይ ፈራራዊ ድርጅት ይተነትናሉ፣ በግቤ ረገቶች፣ `WHERE` እና `ORDER BY` ውስጥ መገኘት ይችላሉ።
- `INSERT`፡ ብዙ-ረገብ `VALUES`፣ `INSERT ... SELECT`፣ `DEFAULT VALUES`፣ `OVERRIDING`፣ `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`፣ `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`፣ `RETURNING [WITH (OLD AS ..., NEW AS ...)]`።
- የPG 19 `DO SELECT` ሠንባት-ገብነት፦ `RETURNING` ማጣት፣ ማስገደብያ ግብ ማጣት፣ ወይም `RETURNING WITH` ጥራት-ግጭት፣ ሁሉም በተነትነው ጊዜ `42601` ይመልሳል፤ አንድ በኩል ብቻ ሲጻፍ፣ ከሌላኛው በኩል ዋና `old`/`new` ጋር የሚጋጭ ግልጽ ጥራት እንዲሁ ስህተት ይፈጥራል።
- `UPDATE`፡ የ`SET` ተመጣጣኝ፣ `FROM`፣ `WHERE CURRENT OF`፣ `RETURNING`።
- `DELETE`፡ `USING`፣ `WHERE CURRENT OF`፣ `RETURNING`።
- `MERGE`፡ `WHEN MATCHED`፣ `WHEN NOT MATCHED [BY SOURCE]`፣ የመገናኛ ምንጭ፣ `RETURNING`።
- `COPY`፦ `FROM`/`TO`፣ `STDIN`/`STDOUT`/መንገድ/`PROGRAM`፣ ቁጠብታ ዳታ ምንጭ፣ እና ሁሉም አማራጭ መልኮች።

DDL እና መብቶች፡

- `CREATE/ALTER/DROP ORG`፣ `USE ORG`፣ እና በ`SET`/`SHOW`/`RESET` የሚገጥሙ መተኛ-ተግባራዊ ፓራሜትሮች (እንደ `org`)።
- `CREATE/ALTER/DROP DATABASE`፣ `SCHEMA`፣ `TABLE`፣ `INDEX`፣ `VIEW`፣ `MATERIALIZED VIEW`፣ `SEQUENCE`፣ `TYPE`፣ `DOMAIN`፣ `ROLE`፣ `USER`።
- ረገት-ግጅቶች፣ ሰሌዳ-ግጅቶች፣ መሠረታዊ/ውጫዊ ቁልፎች፣ `CHECK`፣ `DEFAULT`፣ በ`STORED`/`VIRTUAL` ጋር `GENERATED ... AS (...)`፣ `UNIQUE NULLS [NOT] DISTINCT`፣ እና መለያ ረገቶች።
- `UNIQUE`፣ `CONCURRENTLY`፣ `INCLUDE` ጋር `INDEX`፣ ገባባዊ ጠቋቂዎች፣ እና መግቢያ ዘዴዎች (ለ`hnsw`/`ivfflat` `vector_l2_ops`፣ `vector_cosine_ops` እና `vector_ip_ops` ፈራራዊ ክፍሎችን ጨምሮ)።
- `CREATE/ALTER/DROP PUBLICATION`፦ `FOR ALL TABLES`፣ `FOR TABLE` (ረገት-ርዝሙ እና `WHERE`)፣ `FOR TABLES IN SCHEMA`።
- `CREATE/ALTER/DROP SUBSCRIPTION`፦ የግንኙነት ግላጭ፣ ማዕድሎች-ርዝሙ፣ `REFRESH`፣ `ENABLE`/`DISABLE`፣ እና አማራጮች።
- `GRANT`/`REVOKE`፣ `TRUNCATE`፣ `COMMENT ON`፣ `LISTEN`/`NOTIFY`።
- የረገብ ደረጃ ደህንነት፡ `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`፣ `CREATE/ALTER/DROP POLICY`።
- `CREATE/DROP TRIGGER`፣ `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`።

ቁጥጥር እና ምርመራ፡

- `BEGIN`/`START TRANSACTION`፣ `COMMIT`፣ `ROLLBACK`፣ `SAVEPOINT`፣ `RELEASE`፣ `ROLLBACK TO`።
- `PREPARE`/`EXECUTE`/`DEALLOCATE`፣ `SET`/`SHOW`/`RESET`።
- `ANALYZE`፣ `BUFFERS`፣ `VERBOSE`፣ `COSTS`፣ `SETTINGS`፣ `WAL`፣ `TIMING`፣ `SUMMARY`፣ `MEMORY`፣ `SERIALIZE [TEXT|BINARY]`፣ `TIKV` እና `FORMAT` አማራጮች ጋር `EXPLAIN`፣ እንዲሁም `DO $$ ... $$`።
- አገልታይ መግለጫዎች፦ `VACUUM`፣ `ANALYZE`/`ANALYSE`፣ `CALL`፣ `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`፣ `UNLISTEN`፣ `DISCARD`።

በግሌጽነት ያልተሰራጩም የPostgreSQL መግለጫዎች (ለምሳሌ `REINDEX`) በፍጥር-መገጣጠም ምርጫ ካልገቡ በኋላ በቃላቸው እና በዓቅሟቸው እንደ `Stmt::Generic` ይቆያሉ፤ ከአልታወቀ ቃል ወይም ቁጥር የሚጅ ያልተሳኩ መግለጫዎች እንደ ስህተት ይገደባሉ።

የwalsender ጽሕፈት ምብሌ ፕሮቶኮል SQL ሌክሰርን በማለፍ በተመጣጠኘ መግቢያ-ነጥብ ይተነትናል፣ `IDENTIFY_SYSTEM`፣ `TIMELINE_HISTORY`፣ `CREATE_REPLICATION_SLOT`፣ `DROP_REPLICATION_SLOT` እና `START_REPLICATION`ን ያጠቃል።

## ገበታዎች

### መግቢያ ነጥቦች

- `parse`፦ በ`;` የተነገሉ ብዙ መግለጫዎችን ይተነትናል፣ አንድ `Parsed` (አንድ `AstArena` እና የላይ-ሥተዋ `StmtId` ርዝም ጨምሮ) ይመልሳል።
- `parse_with`፦ በ`ParseOpt` መሰረት ብዙ መግለጫዎችን ይተነትናል፤ የምብሌ-ጥልቀት ገደብን ሊቀንስ ይችላል።
- `parse_expression`፦ ብቻ ልሳት ይተነትናል፣ ኬራ እና `ExprAstId` ይመልሳል።
- `parse_expression_with`፦ በ`ParseOpt` መሰረት ብቻ ልሳት ይተነትናል።
- `parse_replication_cmd`፦ የwalsender ምብሌ ተግባር ይተነትናል፣ `ReplicationCmd` ይመልሳል።
- `Lexer`፦ `Token`ዎችን በአንድ-አንድ ይሰጣል።
- `lookup`: የመገብተኛ ጊዜ ቁልፍ ቃል ሰንጠረዥን ይፈልጋል።

### የኖድ ፖሎች

- `AstArena`፦ ብቻ ነዝ-ጠቅላል እና የልጅ-ነዝ ግንኙነት-ጠቅላል፤ `push`፣ `push_expr`፣ `push_stmt`፣ `push_list` ዘዴዎችን ይሰጣል።
- `StmtId`፣ `ExprAstId`፣ `NodeId`፦ `u32` ኢንዴክስ ተቆጣጣሪዎች፤ `Span` ባይት ክልሎችን ይመዘግባል።
- `NodeList`፦ ቀጣይ የልጅ-ነዝ ክልል፤ `list_slice` እና `list_iter` የታሽ ማመዘኛ አያስፈልጋቸውም።
- `Stmt`፡ `Select`፣ `Insert`፣ `Update`፣ `Delete`፣ `Merge`፣ `Copy`፣ `Create`፣ `Alter`፣ `Drop`፣ `Grant`፣ `Truncate`፣ `Comment`፣ `Transaction`፣ `Prepare`፣ `Execute`፣ `Deallocate`፣ `Set`፣ `Show`፣ `Reset`፣ `Explain`፣ `Do`፣ `UseOrg`፣ `Vacuum`፣ `Analyze`፣ `Call`፣ `RefreshMaterializedView`፣ `Unlisten`፣ `Discard`፣ `Listen`፣ `Notify` እና `Generic`።

### መግለጫዎች

- `Expr`፡ የክፍል መጣቀሻ፣ ግላጅ ዋጋ፣ ፓራሜትር፣ ራህ ያለ/ሁለታዊ ስርዓት፣ የ`IS` ስድስታ ንጽጽራት፣ `BETWEEN`፣ `IN`፣ `LIKE`፣ `SIMILAR TO`፣ `OVERLAPS`፣ የዓይነት መቀየሪያ፣ ሳፈል ማሳያ፣ መስኬ ምረጫ፣ የፋንክሽን ጋገገገገገ፣ `CASE`፣ አቀራረብ፣ የረገራ ማጣጫ፣ ውስጣዊ ጠይቅ፣ `EXISTS`፣ `COLLATE`፣ `AT TIME ZONE` እና `DEFAULT`።
- `TypeName`፡ የተገለጸ ስም፣ የዓይነት መጋባቪያ፣ የአቀራረብ ርግ፣ እና የተነቋ `SqlType`።

### ፍተሻዎች

- `Error`፡ ክፍል፣ መልዕክት፣ የረገር ቁጥር፣ የክፍል ቁጥር እና የባይት ልዩነት፤ `sqlstate` `42601`፣ `54001` ወይም `22025` ይመልሳል፤ `to_pg_diag` የቦታ መረጃ ያካትታል።
- ከውስጣዊ ጥልቀት `ParseOpt::max_depth`ን (ዋና ዋጋ 192፤ ሲሜር ዋና ዋጋ ይመለሳል) ቢጠብጥ፣ `stack depth limit exceeded` ይመልሳል።

## የመለኪያ ጠርጣር

የማንግጓጅ ፈተና ሁሉንም የመጀመሪያ ደረጃ ፈተና ቡድኖችን ከ`tool/pg_manifest.json` ይቆልፋል፣ እና `pg/src/test/regress/sql` ውስጥ ያሉትን ሁሉንም መገለጫዎችን በአንድ በአንድ ይነቃል።

በ`expected` ውስጥ ለጥገት የተቀመጡ ነጠቋጭራዊ ምሳሌዎችን እና ወደ ሰርቨር ከሚላኩት ውጪ ያሉ የፊክሰር ክፍሎችን (እንደ psql ፓራሜትር ማፍጣት (`:name`) እና `\p`/`\r` ጠይቂ ቡፈር ተዋጪዎች) ብቻ ይቀላል፤ ቀሪዎቹ ሁሉ የመጀመሪያ ደረጃ መገለጫዎች ፈተናውን ማለፍ አለባቸው፣ ዜሮ አልፈቻ።
