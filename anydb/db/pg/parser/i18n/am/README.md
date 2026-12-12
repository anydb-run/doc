# anydb_parser

የ PostgreSQL 19 SQL ፊትፈትሽ፦ በአንድ ጊዜ የሚያጠና DFA ቃል አባራዊ፣ ጠፍጣፋ `AstArena` እና ወደ ታች ሪከርሲቭ ተንታኝ።

የጥያቄ ማሸጊያ፣ DML፣ DDL፣ ፈቃዶች፣ ትሬንዝክሽኖች፣ የመመርመሪያ ትዕዛዞች፣ የባለብዙ ተከራይ አስፋፊዎች እና የሎጂካዊ ግልጽ ማዛዎችን ይሸፍናል፤ እንዲሁም `i8`..`u128` የተስፋፉ የሙሉ ቁጥር ዓይነቶችን፣ `$n` እና `:name` መለኪያዎችን ያቀርባል።

መለያዎችና ሊቴራሎች በቀጥታ ከምንጭ ኮዱ ይወሰዳሉ፤ ቁልፍ ቃላት ደግሞ በኮምፓይል ጊዜ `phf` ሰንጠረዥ ይመደባሉ። የትዕዛዝ፣ የመግለጫ እና የቅደም ተከተል ኖዶች በተከታታይ የኖድ ማጋዘን ውስጥ ይቀመጣሉ፤ `StmtId`፣ `ExprAstId` እና `NodeList` በመጠቀም ይወሰናሉ። አንድ ኖድ `Box` ወይም የተወሳሰበ `Vec` አያመነጭም።

## አጠቃቀም

ጥያቄን ተንታኝ እና CTEን ከሙከራ ስራዎች ጋር ይመርምራል፦

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // ሪከርሲቭ CTEን ተንታኝ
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

DMLን ተንታኝ እና የግጭት ማስተናገድን ከ `RETURNING` ጋር ይመርምራል፦

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // ባለብዙ ረድፍ VALUES፣ ON CONFLICT እና RETURNING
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

መግለጫዎችን ብቻ ሲተነትን `parse_expression` ይጠቀማሉ፦

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // የተስፋፉ ዓይነቶች እና ስያሜ ያላቸው መለኪያዎች
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## የትዕዛዞች ሽፋን

ጥያቄዎችና የውሂብ ክዋኔዎች፦

- `SELECT`፦ `WITH [RECURSIVE]`፣ የሙከራ ስራዎች፣ የማኅበሪያ ስብስቦች፣ መስኮቶች፣ `ORDER BY`/`LIMIT`/`FETCH`፣ የስርዓተ ተረኛ መቆለፊያ፣ `FROM` ፋንክሽኖች፣ `WITH ORDINALITY` እና `ROWS FROM`።
- የቬክተር ኦፐሬተሮች `<->`፣ `<=>`፣ `<#>` እና `<+>` በአጠቃላይ የኦፐሬተር ቅድሚያ መሠረት ይተነታናሉ፤ ለዒላማ ኮሎሞች፣ `WHERE` እና `ORDER BY`ም ሊጠቀሙ ይችላሉ።
- `INSERT`፦ ባለብዙ ረድፍ `VALUES`፣ `INSERT ... SELECT`፣ `DEFAULT VALUES`፣ `OVERRIDING`፣ `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`፣ `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]` እና `RETURNING [WITH (OLD AS ..., NEW AS ...)]`።
- የ PG 19 `DO SELECT` ስንታክስ መግቢያ ቁጥጥር፦ `RETURNING` ሲጎድል፣ የመወሰን ዒላማ ሲጎድል ወይም የ `RETURNING WITH` ስያሜ ግጭት ሲኖር በመተንተን ደረጃ `42601` ይመለሳል፤ አንዱን ወገን ብቻ ሲቀይር፣ ግልጽ ስያሜው ከሌላው ወገን ከሚጠቀመው የ default `old`/`new` ስያሜ ጋር ቢደራረብም ተመሳሳይ ስህተት ይኖራል።
- `UPDATE`፦ `SET` ማስቀመጥ፣ `FROM`፣ `WHERE CURRENT OF` እና `RETURNING`።
- `DELETE`፦ `USING`፣ `WHERE CURRENT OF` እና `RETURNING`።
- `MERGE`፦ `WHEN MATCHED`፣ `WHEN NOT MATCHED [BY SOURCE]`፣ የማገናኛ ምንጭ እና `RETURNING`።
- `COPY`፦ `FROM`/`TO`፣ `STDIN`/`STDOUT`/መንገድ/`PROGRAM`፣ የጥያቄ ምንጭ እና ሁሉም የአማራጭ ቅርጾች።

DDL እና ፈቃዶች፦

- `CREATE/ALTER/DROP TENANT`፣ `USE TENANT` እንዲሁም `SET`/`SHOW`/`RESET` ላይ `tenant` የመሳሰሉ የሰሽን መለኪያዎች።
- `CREATE/ALTER/DROP DATABASE`፣ `SCHEMA`፣ `TABLE`፣ `INDEX`፣ `VIEW`፣ `MATERIALIZED VIEW`፣ `SEQUENCE`፣ `TYPE`፣ `DOMAIN`፣ `ROLE` እና `USER`።
- የኮሎም ገደቦች፣ የሰንጠረዥ ገደቦች፣ ዋና እና የውጭ ቁልፎች፣ `CHECK`፣ `DEFAULT`፣ `GENERATED ... AS (...)` ላይ `STORED`/`VIRTUAL`፣ `UNIQUE NULLS [NOT] DISTINCT` እና መለያ ረድፎች።
- የ `INDEX` `UNIQUE`፣ `CONCURRENTLY`፣ `INCLUDE`፣ ከፊል ኢንዴክሶች እና የመዳሰሻ ዘዴዎች፤ `hnsw`/`ivfflat` ላይ `vector_l2_ops`፣ `vector_cosine_ops` እና `vector_ip_ops` የኦፐሬተር ምድቦችንም ያካትታል።
- `CREATE/ALTER/DROP PUBLICATION`፦ `FOR ALL TABLES`፣ `FOR TABLE` (የኮሎም ዝርዝር እና `WHERE`) እና `FOR TABLES IN SCHEMA`።
- `CREATE/ALTER/DROP SUBSCRIPTION`፦ የማገናኛ ስትሪንግ፣ የህትመት ዝርዝር፣ `REFRESH`፣ `ENABLE`/`DISABLE` እና አማራጮች።
- `GRANT`/`REVOKE`፣ `TRUNCATE`፣ `COMMENT ON`፣ `LISTEN`/`NOTIFY`።
- በስርዓተ ተረኛ ደረጃ ያለው ደህንነት፦ `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`፣ `CREATE/ALTER/DROP POLICY`።
- `CREATE/DROP TRIGGER`፣ `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`።

ቁጥጥር እና መመርመሪያ፦

- `BEGIN`/`START TRANSACTION`፣ `COMMIT`፣ `ROLLBACK`፣ `SAVEPOINT`፣ `RELEASE` እና `ROLLBACK TO`።
- `PREPARE`/`EXECUTE`/`DEALLOCATE`፣ `SET`/`SHOW`/`RESET`።
- የ `EXPLAIN` `ANALYZE`፣ `BUFFERS`፣ `VERBOSE`፣ `COSTS`፣ `SETTINGS`፣ `WAL`፣ `TIMING`፣ `SUMMARY`፣ `MEMORY`፣ `SERIALIZE [TEXT|BINARY]`፣ `TIKV` እና `FORMAT` አማራጮች፣ እንዲሁም `DO $$ ... $$`።
- የመዋቅር መሳሪያ ትዕዛዞች፦ `VACUUM`፣ `ANALYZE`/`ANALYSE`፣ `CALL`፣ `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`፣ `UNLISTEN` እና `DISCARD`።

በተለይ ለእያንዳንዱ ሞዴል አልተሰራላቸውም የሚለው PostgreSQL ቃላት (ለምሳሌ `REINDEX`)፣ የቅንፅ ጥምዝ ምርመራ ከተሳካ በኋላ፣ `Stmt::Generic` ስር ቁልፍ ቃላቱንና ክልሉን እንደገባ ይጠበቃሉ፤ ያልታወቀ ቃል ወይም በቁጥር የሚጀምሩ ህገና ቃላት በቀጥታ ስህተት ያመጣሉ።

የwalsender ቅጂ ንግግር ዘዴ በገና ክፈት ሲፈጸም በSQL ቃል-ቀነብጥ አይገባም፤ `IDENTIFY_SYSTEM`፣ `TIMELINE_HISTORY`፣ `CREATE_REPLICATION_SLOT`፣ `DROP_REPLICATION_SLOT` እና `START_REPLICATION`ን ይሸፍናል።

## መገባደፊያ

### መግቢያ

- `parse`፣ በ `;` የሚለያዩ ብዙ ቃላትን የሚፈትሽ፣ `Parsed` (`AstArena` እና ላይኛው ደረጃ `StmtId` ዝርዝር) ይመልሳል።
- `parse_with`፣ በ `ParseOpt` መሰረት ብዙ ቃላትን የሚፈትሽ፣ የጥልቀት ላይኛው ገደብ ሊቀንስ ይችላል።
- `parse_expression`፣ አንድ ግልጽ የሚፈትሽ፣ arena እና `ExprAstId` ይመልሳል።
- `parse_expression_with`፣ በ `ParseOpt` መሰረት አንድ ግልጽ የሚፈትሽ።
- `parse_replication_cmd`፣ አንድ walsender ቅጂ አዋጅ የሚፈትሽ፣ `ReplicationCmd` ይመልሳል።
- `Lexer`፣ በቀጥራ `Token` የሚፈጥር።
- `lookup`፣ በጥቅላት ጊዜ ቁልፍ ቃላት ሰንደቅን የሚፈትሽ።

### ነጥብ ማከማቻ

- `AstArena`፣ ብርታዊ ነጥብ ማከማቻ እና ሕጩዝ ነጥብ ግንኙነት ማከማቻ፤ `push`፣ `push_expr`፣ `push_stmt`፣ `push_list`።
- `StmtId`፣ `ExprAstId`፣ `NodeId`፣ `u32` ግልጽ ንዑስ፤ `Span` ባይት ክልል ይመዝግባል።
- `NodeList`፣ ቀጣይ ሕጩዝ ነጥብ ክልል፣ `list_slice`፣ `list_iter` ምንም አያስፈልጉም።
- `Stmt`፣ `Select`፣ `Insert`፣ `Update`፣ `Delete`፣ `Merge`፣ `Copy`፣ `Create`፣ `Alter`፣ `Drop`፣ `Grant`፣ `Truncate`፣ `Comment`፣ `Transaction`፣ `Prepare`፣ `Execute`፣ `Deallocate`፣ `Set`፣ `Show`፣ `Reset`፣ `Explain`፣ `Do`፣ `UseTenant`፣ `Vacuum`፣ `Analyze`፣ `Call`፣ `RefreshMaterializedView`፣ `Unlisten`፣ `Discard`፣ `Listen`፣ `Notify` እና `Generic`።

### ግልጾች

- `Expr`፣ የቅጠል ግልጽ፣ ቋሚ፣ መለክዮ፣ አንድ-ገባ/ሁለት-ገባ ስሌታ፣ `IS` ተከታታይ ማስረጃ፣ `BETWEEN`፣ `IN`፣ `LIKE`፣ `SIMILAR TO`፣ `OVERLAPS`፣ ጠንካራ መለወጥ፣ መለያ፣ መስፈርት፣ ፋንክሽን ጥሪ፣ `CASE`፣ ማዕዘን፣ ረድፍ መገንባት፣ ንዑስ ጥያቄ፣ `EXISTS`፣ `COLLATE`፣ `AT TIME ZONE`፣ `DEFAULT`።
- `TypeName`፣ የተጠበቀ ስም፣ የምድር ማሻገሻ፣ የማዕዘን አቅጣጫ እና ከተፈተሰ `SqlType`።

### ማስረጃ

- `Error`፣ ግላጭ፣ መልዕክት፣ መስመር፣ አምፕላንት እና ባይት አግዝቦ፤ `sqlstate` `42601`፣ `54001` ወይም `22025` ይመልሳል፣ `to_pg_diag` በመስመሩ ላይ ያለውን ቦታ ይያዛል።
- የተጫነ ጥልቀት `ParseOpt::max_depth`ን (ብቁ 192፣ ዜሮ ወደ ብቁ ይመልሳል) ሲካብራል `stack depth limit exceeded` ይመልሳል።

## ሪግረሽን ግምን

የአብታች ምርጫ `tool/pg_manifest.json` ውስጥ ባሉ ሁሉንም Tier-1 መገናኛዎችን ያነቃል፣ `pg/src/test/regress/sql` ቃላትን አንድ በአንድ ይፈትሳል።

`expected` ምልክታት ስህተት ለሆኑ አላማካኞችን፣ እንዲሁም psql ተለዋዋጭ ማጭበርበር (`:name`) እና `\p`/`\r` ጥያቄ ቅጠል ማጥመድ ወደ አገልታይ አይላኩም የሚለውን ክፍል ይለቃል፤ ሌሎቹ ሁሉም Tier-1 ቃላት ዜሮ ምርመራ ስህተት አላቸው።
