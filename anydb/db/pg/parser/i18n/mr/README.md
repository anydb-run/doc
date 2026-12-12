# anydb_parser

PostgreSQL 19 SQL फ्रंटएंड: एकल-स्कॅन DFA लेक्सर, फ्लॅट `AstArena` आणि रिकर्सिव्ह-डिसेंट पार्सर।

क्वेरी, DML, DDL, अनुमती, ट्रान्झॅक्शन, डायग्नोस्टिक स्टेटमेंट, मल्टी-टेनंट एक्सटेंशन आणि लॉजिकल रेप्लिकेशन कमांड्सला समर्थन; तसेच `i8`..`u128` एक्सटेंडेड इंटिजर टाइप्स आणि `$n` तसेच `:name` पॅरामीटर्स उपलब्ध करून देते।

आयडेंटिफायर्स आणि लिटरल्स थेट सोर्स कोडमधून उधार घेतले जातात; कीवर्ड्सचे वर्गीकरण कंपाइल-टाइम `phf` टेबलद्वारे केले जाते. स्टेटमेंट, एक्सप्रेशन आणि क्लॉज नोड्स सलग नोड पूलमध्ये ठेवले जातात आणि `StmtId`, `ExprAstId` तसेच `NodeList` वापरून अॅड्रेस केले जातात; एका नोडमुळे `Box` किंवा नेस्टेड `Vec` तयार होत नाही।

## वापर

क्वेरी पार्स करा आणि CTE तसेच सेट ऑपरेशन्स तपासा:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // रिकर्सिव्ह CTE पार्स करा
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

DML पार्स करा आणि कॉन्फ्लिक्ट हँडलिंग तसेच `RETURNING` तपासा:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // मल्टी-रो `VALUES`, `ON CONFLICT` आणि `RETURNING`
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

केवळ एक्सप्रेशन पार्स करताना `parse_expression` वापरा:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // एक्सटेंडेड टाइप्स आणि नेमलेले पॅरामीटर्स
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## स्टेटमेंट कव्हरेज

क्वेरी आणि डेटा मॅनिप्युलेशन:

- `SELECT`: `WITH [RECURSIVE]`, सेट ऑपरेशन्स, ग्रुप सेट्स, विंडोज, `ORDER BY`/`LIMIT`/`FETCH`, रो लॉक्स, `FROM` फंक्शन्स, `WITH ORDINALITY` आणि `ROWS FROM`।
- व्हेक्टर ऑपरेटर्स `<->`, `<=>`, `<#>` आणि `<+>` यांचे पार्सिंग सामान्य ऑपरेटर प्रायोरिटीनुसार केले जाते; ते टार्गेट कॉलम्स, `WHERE` आणि `ORDER BY` मध्ये वापरता येतात।
- `INSERT`: मल्टी-रो `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`।
- PG 19 `DO SELECT` सिंटॅक्स एंट्री-गेट: `RETURNING` नसल्यास, अर्बिट्रेशन टार्गेट नसल्यास किंवा `RETURNING WITH` अलियासचा संघर्ष असल्यास पार्सिंग टायमवर `42601` परत केले जाते; केवळ एका बाजूचे रीराइट केल्यास, स्पष्ट अलियास आणि दुसऱ्या बाजूच्या डिफॉल्ट `old`/`new` यांचे नाव जुळल्यासही त्रुटी दिली जाते।
- `UPDATE`: `SET` असाइनमेंट्स, `FROM`, `WHERE CURRENT OF` आणि `RETURNING`।
- `DELETE`: `USING`, `WHERE CURRENT OF` आणि `RETURNING`।
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, जॉइन सोर्स आणि `RETURNING`।
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/पाथ/`PROGRAM`, क्वेरी सोर्स आणि सर्व पर्यायांचे स्वरूप।

DDL आणि अनुमती:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT` तसेच `SET`/`SHOW`/`RESET` मधील `tenant` यांसारखे सेशन पॅरामीटर्स।
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`।
- कॉलम कन्स्ट्रेंट्स, टेबल कन्स्ट्रेंट्स, प्राइमरी आणि फॉरेन कीज, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` मधील `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` आणि आयडेंटिटी कॉलम्स।
- `INDEX` मधील `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, पार्शियल इंडेक्सेस आणि अॅक्सेस मेथड्स; तसेच `hnsw`/`ivfflat` चे `vector_l2_ops`, `vector_cosine_ops` आणि `vector_ip_ops` ऑपरेटर क्लासेस।
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (कॉलम लिस्ट आणि `WHERE`), `FOR TABLES IN SCHEMA`।
- `CREATE/ALTER/DROP SUBSCRIPTION`: कनेक्शन स्ट्रिंग, पब्लिकेशन लिस्ट, `REFRESH`, `ENABLE`/`DISABLE` आणि पर्याय।
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`।
- रो-लेव्हल सिक्युरिटी: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`।
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`।

नियंत्रण आणि डायग्नोस्टिक्स:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`।
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`।
- `EXPLAIN` मधील `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` आणि `FORMAT` पर्याय, तसेच `DO $$ ... $$`।
- संरचित टूल स्टेटमेंट्स: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`।

एकेक करून मॉडेल केले नसलेले PostgreSQL स्टेटमेंट्स (उदा. `REINDEX`) कंसांच्या जोडीची पडताळणी पार पावल्यानंतर `Stmt::Generic` मध्ये कीवर्ड आणि रेंज जतन केले जातात; अज्ञात शब्दात किंवा आकड्याने सुरू होणारी अवैध स्टेटमेंट्स थेट त्रुटी देतात.

walsender कॉपी टेक्स्ट प्रोटोकॉल स्वतंत्र प्रवेशबिंदूतून विश्लेषण केला जातो; तो SQL लेक्सरमधून जात नाही आणि `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` व `START_REPLICATION` यांचा समावेश आहे.

## इंटरफेस

### प्रवेशबिंदू

- `parse`: `;` ने विभागलेली अनेक स्टेटमेंट्स विश्लेषित करून `Parsed` (`AstArena` व शीर्ष-स्तरीय `StmtId` यादी) परत करतो.
- `parse_with`: `ParseOpt` नुसार अनेक स्टेटमेंट्स विश्लेषित करतो; पुनरावर्तनाची कमाल खोली कमी करता येते.
- `parse_expression`: एकल एक्सप्रेशन विश्लेषित करून arena व `ExprAstId` परत करतो.
- `parse_expression_with`: `ParseOpt` नुसार एकल एक्सप्रेशन विश्लेषित करतो.
- `parse_replication_cmd`: एक walsender कॉपी कमांड विश्लेषित करून `ReplicationCmd` परत करतो.
- `Lexer`: एकेक `Token` उत्पन्न करतो.
- `lookup`: संकलन-कालीन कीवर्ड तालिकेतून शोधतो.

### नोड पूल

- `AstArena`: एकच नोड पूल व उपनोड लिंक पूल; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` इंडेक्स हँडल्स; `Span` बाइट रेंज नोंदवतो.
- `NodeList`: सलग उपनोड रेंज; `list_slice` व `list_iter` यांना आवंटनेची गरज नसते.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` व `Generic`.

### एक्सप्रेशन्स

- `Expr`: कॉलम संदर्भ, लिटरल, पॅरामीटर, एकपदी/द्विपदी ऑपरेशन्स, `IS` मालिकेचे प्रेडिकेट्स, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, प्रबल रूपांतरण, इंडेक्सिंग, फील्ड निवड, फंक्शन कॉल, `CASE`, अॅरे, टप्पल कंस्ट्रक्शन, सबक्वेरी, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: क्वालिफाइड नाव, टाइप मॉडिफायर्स, अॅरे डायमेंशन्स व विश्लेषणानंतरचा `SqlType`.

### निदान

- `Error`: श्रेणी, संदेश, रांग, कॉलम व बाइट ऑफसेट; `sqlstate` मध्ये `42601`, `54001` किंवा `22025` परत होते, `to_pg_diag` मध्ये ऑनलाइन स्थान संलग्न होते.
- नेस्टिंग खोली `ParseOpt::max_depth` (डीफॉल्ट 192; शून्य मूल्य असल्यास डीफॉल्ट पुनर्स्थापित होते) पेक्षा जास्त असल्यास `stack depth limit exceeded` परत होतो.

## रिग्रेशन प्रवेश-नियंत्रण

इंटिग्रेशन चाचणी `tool/pg_manifest.json` मधील सर्व Tier-1 सुइट्स वाचते व `pg/src/test/regress/sql` मधील स्टेटमेंट्स एकेक करून विश्लेषित करते.

केवळ `expected` मध्ये त्रुटी म्हणून चिन्हांकित निगेटिव्ह केसेस व सर्व्हरकडे पाठवले जाणार नसलेले psql व्हेरिएबल एक्स्पॅन्शन (`:name`), `\p`/`\r` क्वेरी बफर इत्यादी फिक्शर फ्रॅगमेंट्स वगळले जातात; उरलेली सर्व Tier-1 स्टेटमेंट्स शून्य विश्लेषण-अपयशांसह पार होतात.
