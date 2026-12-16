# anydb_parser

PostgreSQL 19 SQL फ्रंटएंड: एक-पास DFA लेक्सर, फ्लॅट `AstArena`, आणि रिसेसिव्ह डिसेंट पार्सर.

क्व्हेरीज, DML, DDL, विशेषाधिकार, व्यवहार, निदान विधाने, बहु-संघटना विस्तार आणि लॉजिकल रिप्लिकेशन कमांड्स यांचा समावेश आहे; `i8` ते `u128` पर्यंतच्या विस्तारित पूर्णांक प्रकारांसह आणि `$n` / `:name` पॅरामीटर्ससह.

ओळखपत्रे आणि लिटरल्स स्रोतातून थेट उधार घेतले जातात; कीवर्ड्स कम्पाईल-टाइम `phf` टेबलद्वारे वर्गीकृत होतात. विधान, अभिव्यक्ती आणि क्लॉज नोड्स एका सलग नोड पूलमध्ये असतात, जे `StmtId`, `ExprAstId`, आणि `NodeList` द्वारे पत्ती दिले जातात; कोणताही स्वतंत्र नोड `Box` किंवा नेस्टेड `Vec` अलॉकेट करत नाही.

## वापर

एक क्व्हेरी पार्स करा आणि CTEs व सेट ऑपरेशन्स तपासा:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // रिसेसिव्ह CTE पार्स करा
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

DML पार्स करा आणि कॉन्फ्लिक्ट हँडलिंग व `RETURNING` तपासा:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // बहु-रो VALUES, ON CONFLICT, आणि RETURNING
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

फक्त अभिव्यक्ती पार्स करताना `parse_expression` वापरा:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // विस्तारित प्रकारे आणि नावित पॅरामीटर्स
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## विधानांचे कव्हरेज

क्व्हेरीज व डेटा मॅनिप्युलेशन:

- `SELECT`: `WITH [RECURSIVE]`, सेट ऑपरेशन्स, ग्रुपिंग सेट्स, विंडो, `ORDER BY`/`LIMIT`/`FETCH`, रो लॉकिंग, `FROM` फंक्शन्स, `WITH ORDINALITY`, आणि `ROWS FROM`.
- व्हेक्टर ऑपरेटर्स `<->`, `<=>`, `<#>`, `<+>` सामान्य ऑपरेटर प्रियोरिटीनुसार पार्स केले जातात आणि टार्गेट कॉलम्स, `WHERE`, व `ORDER BY` मध्ये दिसू शकतात.
- `INSERT`: अनेक-ओळ `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` सिंटॅक्स गेटिंग: `RETURNING` गहाळ, संघर्ष-निर्णय उद्दीपक गहाळ, किंवा `RETURNING WITH` एलियस संघर्ष — वरीलपैकी कोणतीही परिस्थिती पर्स करताना `42601` परत करते; फक्त एका बाजूला रीराइट केले असल्यास, दुसऱ्या बाजूच्या मुलभूत `old`/`new` शी संघर्षित स्पष्ट एलियस देखील त्रुटी निर्माण करते.
- `UPDATE`: `SET` नियुक्ती, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, जोडन स्रोत, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/पथ/`PROGRAM`, विचारणा स्रोत, व सर्व पर्याय रूपे.

DDL आणि अधिकार:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, तसेच `org` सारखे सेशन पॅरामीटर्स, `SET`/`SHOW`/`RESET` द्वारे.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- कॉलम संयमक, तक्ता संयमक, प्रथम/परकीय की, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` सोबत `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, आणि ओळखीत कॉलम.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, आंशिक इंडेक्स, आणि प्रवेश पद्धतींसह `INDEX`; ज्यात `hnsw`/`ivfflat` साठी `vector_l2_ops`, `vector_cosine_ops`, आणि `vector_ip_ops` ऑपरेटर वर्ग समाविष्ट आहेत.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (कॉलम यादी आणि `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: कनेक्शन स्ट्रिंग, प्रकाशन यादी, `REFRESH`, `ENABLE`/`DISABLE`, आणि पर्याय.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- ओळस्तर सुरक्षा: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

नियंत्रण आणि निदान:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, आणि `FORMAT` पर्यायांसह `EXPLAIN`, तसेच `DO $$ ... $$`.
- उपयोगी वाक्ये: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

विशिष्टरीत्या मोडेल न झालेली PostgreSQL विधाने (उदा., `REINDEX`) ब्रॅकेट-मॅचिंग वैधता पूर्ण केल्यानंतर त्यांचे कीवर्ड आणि स्कोप `Stmt::Generic` म्हणून कायम राहतात; अज्ञात शब्दावर किंवा आकड्याने सुरू होणारी अवैध विधाने त्रुटी म्हणून फेटाळली जातात.

walsender टेक्स्ट रिप्लिकेशन प्रोटोकॉल SQL लॅक्सर बायपास करणार्या एक विशिष्ट प्रवेश बिंदू द्वारे parse केले जाते, ज्यात `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, आणि `START_REPLICATION` यांचा समावेश आहे.

## इंटरफेस

### प्रवेश बिंदू

- `parse`: अनेक `;`-ने वेगळे केलेली विधाने parse करते आणि `Parsed` (ए
- `parse_with`: `ParseOpt` नुसार अनेक कथने विश्लेषित करते; परिक्रमण गहरी मर्यादा कमी केली जाऊ शकते.
- `parse_expression`: एक अभिव्यक्ती विश्लेषित करून अरेंना आणि `ExprAstId` परतावते.
- `parse_expression_with`: `ParseOpt` नुसार एक अभिव्यक्ती विश्लेषित करते.
- `parse_replication_cmd`: walsender प्रतिकारण कमांड विश्लेषित करून `ReplicationCmd` परतावते.
- `Lexer`: प्रत्येक वेळी एक `Token` सोडवते.
- `lookup`: कंपाईल-टाइम कीवर्ड तक्ता विचारतो.

### node पूल्स

- `AstArena`: एक नोड पूल आणि उप-नोड लिंक पूल; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` इंडेक्स हँडल्स; `Span` बाईट श्रेणी नोंदवतो.
- `NodeList`: सतत उप-नोड श्रेणी; `list_slice` आणि `list_iter` ला कोणतीही आवंटन आवश्यक नाही.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, आणि `Generic`.

### अभिव्यक्ती

- `Expr`: कॉलumn संदर्भ, स्थिरांक, पॅरामीटर, एकक/द्विक संक्रिया, `IS`-कुळ प्रेडिकेट, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, कॅस्ट, सबस्क्रिप्ट, फिल्ड निवड, फंक्शन कॉल, `CASE`, अरे, राउ कंसट्रक्टर, सबक्व्हरी, `EXISTS`, `COLLATE`, `AT TIME ZONE`, आणि `DEFAULT`.
- `TypeName`: क्वालिफाइड नावे, टाइप मॉडिफायर, अरे मिते, आणि विश्लेषित `SqlType`.

### निदान

- `Error`: श्रेणी, संदेश, ओळ, स्तंभ, आणि बाईट ऑफसेट; `sqlstate` `42601`, `54001`, किंवा `22025` परतावतो; `to_pg_diag` मध्ये ऑनलाइन स्थान समाविष्ट आहे.
- जर नेस्टिंग गहरी `ParseOpt::max_depth` पेक्षा जास्त असेल (डिफॉल्ट 192; शून्य मूल्य डिफॉल्ट पूर्ववत करते), `stack depth limit exceeded` परतावले जाते.

## regression gate

एकीकरण चाचणी `tool/pg_manifest.json` मधून सर्व Tier-1 सूट्स लोड करतात आणि `pg/src/test/regress/sql` मधील प्रत्येक विधानाचे पृथक् विश्लेषण करतात.

`expected` मध्ये त्रुटी म्हणून चिन्हांकित केलेली नकारात्मक उदाहरणे आणि सर्व्हरकडे कधीही पाठवले जाणारे नसलेले फिक्स्चर खंड—psql चल विस्तार (`:name`) आणि `\p`/`\r` क्वेरी-बफर कमांड्स सारखे—वगळले जातात; उरलेली सर्व Tier-1 विधाने शून्य अपयशांसह विश्लेषण करतावीत.
