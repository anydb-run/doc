# anydb_parser

PostgreSQL 19 SQL फ्रंटएंड: एक-पास DFA लेक्सर, फ्लॅट `AstArena` आणि रिकर्सिव-डिसेंट पार्सर।

क्वेरी, DML, DDL, परवाने, व्यवहार, निदान स्टेटमेंट्स, मल्टी-ऑर्गनायझेशन विस्तार आणि लॉजिकल रेप्लिकेशन कमांड्स कव्हरेज; `i8` ते `u128` पर्यंतचे विस्तारित पूर्णांक प्रकार तसेच `$n` / `:name` पॅरामीटर समर्थित।

ओळखकर्ते आणि लिटरल थेट सोर्स कोडमधून उधार घेतले जातात; कीवर्ड्सचे वर्गीकरण कंपाइल-टाइम `phf` टेबलद्वारे केले जाते. स्टेटमेंट, एक्सप्रेशन आणि क्लॉज नोड्स एका सलग नोड पूलमध्ये राहतात आणि `StmtId`, `ExprAstId` तसेच `NodeList` वापरून अॅड्रेस केले जातात; एका नोडसाठी `Box` किंवा नेस्टेड `Vec` अॅलोकेट केले जात नाही.

## वापर

क्वेरी पार्स करा आणि CTE तसेच सेट ऑपरेशन्स तपासा:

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

DML पार्स करा आणि कॉन्फ्लिक्ट हँडलिंग तसेच `RETURNING` तपासा:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // अनेक-रेखा VALUES, ON CONFLICT आणि RETURNING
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
  // विस्तारित प्रकार आणि नामित पॅरामीटर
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

- `SELECT`: `WITH [RECURSIVE]`, संच-कार्यवाहिका, समूह-संच, विंडो, `ORDER BY`/`LIMIT`/`FETCH`, पंक्ती-लॉक, `FROM` फलन, `WITH ORDINALITY` आणि `ROWS FROM`.
- व्हेक्टर ऑपरेटर `<->`, `<=>`, `<#>`, `<+>` सामान्य ऑपरेटर प्राधान्यानुसार विश्लेषण केले जातात; ते लक्ष्य स्तंभ, `WHERE` आणि `ORDER BY` मध्ये दिसू शकतात.
- `INSERT`: अनेक-ओळ `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` सिंटॅक्स गेटिंग: `RETURNING` अपूर्ण, मध्यस्थता लक्ष्य अपूर्ण, किंवा `RETURNING WITH` अलियास संघर्ष — ही सर्व विश्लेषणाच्या टप्प्यात `42601` परत करते; केवळ एका बाजूचे पुनर्लेखन केल्यास, दुसऱ्या बाजूच्या डीफॉल्ट `old`/`new` शी संघर्ष करणारा स्पष्ट अलियासही त्रुटी निर्माण करतो.
- `UPDATE`: `SET` नियुक्ती, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, जोडन स्रोत, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/मार्ग/`PROGRAM`, क्वेरी डेटा-स्रोत, आणि सर्व पर्याय-रूपे.

DDL आणि अधिकार:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, तसेच `SET`/`SHOW`/`RESET` द्वारे सेट केलेले सत्र-प्राचल (उदा. `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- स्तंभ-बंधने, तालिका-बंधने, प्राथमिक की/बाह्य की, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` असलेले `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, आणि ओळख-स्तंभ.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` असलेले `INDEX`, अंश-निर्देशांक, आणि प्रविष्टी-पद्धती (यात `hnsw`/`ivfflat` चे `vector_l2_ops`, `vector_cosine_ops` आणि `vector_ip_ops` ऑपरेटर-वर्गांचा समावेश).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (स्तंभ-सूची आणि `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: कनेक्शन स्ट्रिंग, प्रकाशन-सूची, `REFRESH`, `ENABLE`/`DISABLE`, आणि पर्याय.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- ओळस्तर सुरक्षा: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

नियंत्रण आणि निदान:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` आणि `FORMAT` पर्यायांसह `EXPLAIN`, तसेच `DO $$ ... $$`.
- उपयुक्त विधाने: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

स्वतंत्रपणे मॉडेल केलेली नसलेली PostgreSQL विधाने (उदा. `REINDEX`) कंसांची जुळणी-तपासणी झाल्यानंतर, त्यांच्या कीवर्ड आणि कार्यक्षेत्रासह `Stmt::Generic` म्हणून जतन केली जातात; अज्ञात शब्द किंवा संख्येने सुरू होणारी अवैध विधाने त्रुटी म्हणून नाकारली जातात.

walsender टेक्स्ट-रेप्लिकेशन प्रोटोकॉल खासगी प्रवेशबिंदूद्वारे विश्लेषित केला जातो; हा प्रवेशबिंदू SQL लेक्सिकल विश्लेषकाकडे वळण घेतो आणि `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` आणि `START_REPLICATION` समाविष्ट करतो.

## इंटरफेस

### प्रवेशबिंदू

- `parse`: `;` ने विभागलेली अनेक विधाने विश्लेषित करून एक `Parsed` परत करते (यात एक `AstArena` आणि शीर्ष-स्तरीय `StmtId` सूची समाविष्ट आहे).
- `parse_with`: `ParseOpt` नुसार अनेक विधाने विश्लेषित करते; पुनरावृत्ती खोली मर्यादा कमी करता येते.
- `parse_expression`: एकल अभिव्यक्ती विश्लेषित करून arena आणि एक `ExprAstId` परत करते.
- `parse_expression_with`: `ParseOpt` नुसार एकल अभिव्यक्ती विश्लेषित करते.
- `parse_replication_cmd`: walsender रेप्लिकेशन आदेश विश्लेषित करून एक `ReplicationCmd` परत करते.
- `Lexer`: एकानंतर एक `Token` काढते.
- `lookup`: कंपाईल-टाइम कीवर्ड तक्ता विचारतो.

### node पूल्स

- `AstArena`: एकमेव नोड-पूल आणि उपनोड-लिंक पूल; `push`, `push_expr`, `push_stmt`, `push_list` पद्धती उपलब्ध करून देते.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` निर्देशक हँडल; `Span` बाइट-पसर नोंदवते.
- `NodeList`: सलग उपनोड-पसर; `list_slice` आणि `list_iter` ला मेमरी-वाटपाची आवश्यकता नसते.
- `Stmt`：`Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` आणि `Generic`.

### अभिव्यक्ती

- `Expr`：स्तंभ संदर्भ, लिटरल, पॅरामीटर, एकपदी/द्विपदी क्रिया, `IS` कुटुंबातील प्रेडिकेट्स, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, प्रकार रूपांतरण, निर्देशांक, क्षेत्र निवड, फंक्शन कॉल, `CASE`, सरण, रो कंस्ट्रक्टर, उप-क्वेरी, `EXISTS`, `COLLATE`, `AT TIME ZONE` आणि `DEFAULT`.
- `TypeName`：मर्यादित नाव, प्रकार संशोधक, सरणाचे परिमाण तसेच विश्लेषित `SqlType`.

### निदान

- `Error`：श्रेणी, संदेश, ओळ क्रमांक, स्तंभ क्रमांक व बाइट ऑफसेट; `sqlstate` मध्ये `42601`, `54001` किंवा `22025` परत येते; `to_pg_diag` मध्ये स्थानासंबंधी माहिती असते.
- नेस्टिंग खोली `ParseOpt::max_depth` (डीफॉल्ट मूल्य 192; शून्य मूल्य असल्यास डीफॉल्ट मूल्य पुनर्स्थापित होते) पेक्षा जास्त झाल्यास `stack depth limit exceeded` परत येते.

## रिग्रेशन गेट

इंटिग्रेशन चाचणी `tool/pg_manifest.json` मधून सर्व प्रथम-स्तरीय चाचणी संच लोड करते आणि `pg/src/test/regress/sql` मधील प्रत्येक स्टेटमेंट एकाएक विश्लेषित करते.

केवळ `expected` मध्ये त्रुटी म्हणून चिन्हांकित केलेली नकारात्मक उदाहरणे आणि सर्व्हरकडे कधीही पाठवली जाणार नसलेले फिक्चर खंड (जसे की psql चल विस्तार (`:name`) आणि `\p`/`\r` क्वेरी बफर कमांड्स) वगळली जातात; उरलेल्या सर्व प्रथम-स्तरीय स्टेटमेंट्सचे विश्लेषण यशस्वी झाले पाहिजे, शून्य अपयश.
