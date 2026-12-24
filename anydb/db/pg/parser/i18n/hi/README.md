# anydb_parser

PostgreSQL 19 SQL फ्रंटएंड: सिंगल-पास DFA लेक्सर, फ़्लैट `AstArena` और रिकर्सिव-डिसेंट पार्सर।

क्वेरी, DML, DDL, परमिशन, ट्रांज़ैक्शन, डायग्नोस्टिक स्टेटमेंट, मल्टी-ऑर्गनाइज़ेशन एक्सटेंशन और लॉजिकल रेप्लिकेशन कमांड को कवर करता है, और `i8` से `u128` तक के एक्सटेंडेड इंटीजर टाइप तथा `$n` / `:name` पैरामीटर का समर्थन करता है।

आइडेंटिफ़ायर और लिटरल सीधे सोर्स कोड से बरो किए जाते हैं; कीवर्ड को कंपाइल-टाइम `phf` टेबल के ज़रिए क्लासिफ़ाई किया जाता है। स्टेटमेंट, एक्सप्रेशन और क्लॉज़ नोड एक लगातार नोड पूल में रहते हैं और `StmtId`, `ExprAstId` तथा `NodeList` के ज़रिए एड्रेस किए जाते हैं; किसी भी नोड को `Box` या नेस्टेड `Vec` असाइन नहीं किया जाता।

## उपयोग

क्वेरी पार्स करें और CTE तथा सेट ऑपरेशन की जाँच करें:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // पुनरावर्ती CTE पार्स करें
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

DML पार्स करें और कॉन्फ़्लिक्ट हैंडलिंग तथा `RETURNING` की जाँच करें:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // मल्टी-लाइन VALUES, ON CONFLICT और RETURNING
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

केवल एक्सप्रेशन पार्स करते समय `parse_expression` का उपयोग करें:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // एक्सटेंडेड टाइप और नेम्ड पैरामीटर
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## स्टेटमेंट कवरेज

क्वेरी और डेटा मैनिपुलेशन:

- `SELECT`: `WITH [RECURSIVE]`, सेट ऑपरेशन, ग्रुपिंग सेट, विंडो, `ORDER BY`/`LIMIT`/`FETCH`, रो लॉकिंग, `FROM` फ़ंक्शन, `WITH ORDINALITY` और `ROWS FROM`।
- वेक्टर ऑपरेटर `<->`, `<=>`, `<#>`, `<+>` सामान्य ऑपरेटर प्राथमिकता के अनुसार पार्स किए जाते हैं और टारगेट कॉलम, `WHERE` तथा `ORDER BY` में आ सकते हैं।
- `INSERT` में बहु-पंक्ति `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`।
- PG 19 `DO SELECT` सिंटैक्स गेटिंग: `RETURNING` का अभाव, आर्बिट्रेशन टारगेट का अभाव, या `RETURNING WITH` एलियास कॉन्फ़्लिक्ट—इन सभी में पार्सिंग चरण के दौरान `42601` लौटाया जाता है; जब केवल एक पक्ष को ओवरराइट किया जाता है, तो दूसरे पक्ष के डिफ़ॉल्ट `old`/`new` से टकराने वाला एक्सप्लिसिट एलियास भी त्रुटि उत्पन्न करता है।
- `UPDATE`: `SET` असाइनमेंट, `FROM`, `WHERE CURRENT OF`, `RETURNING`।
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`।
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, जॉइन सोर्स, `RETURNING`।
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/पाथ/`PROGRAM`, क्वेरी डेटा सोर्स, और सभी ऑप्शन फ़ॉर्म।

DDL और अधिकार:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, और `SET`/`SHOW`/`RESET` के ज़रिए सेट किए जाने वाले सेशन पैरामीटर (जैसे `org`)।
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`।
- कॉलम कंस्ट्रेंट, टेबल कंस्ट्रेंट, प्राइमरी/फ़ॉरेन की, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` के साथ `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, और आइडेंटिटी कॉलम।
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` के साथ `INDEX`, पार्शियल इंडेक्स, और एक्सेस मेथड (`hnsw`/`ivfflat` के `vector_l2_ops`, `vector_cosine_ops` और `vector_ip_ops` ऑपरेटर क्लास सहित)।
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (कॉलम लिस्ट और `WHERE`), `FOR TABLES IN SCHEMA`।
- `CREATE/ALTER/DROP SUBSCRIPTION`: कनेक्शन स्ट्रिंग, पब्लिकेशन लिस्ट, `REFRESH`, `ENABLE`/`DISABLE`, और ऑप्शन।
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`।
- रो-स्तर सुरक्षा: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`।
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`।

नियंत्रण और निदान:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`।
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`।
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` और `FORMAT` ऑप्शन के साथ `EXPLAIN`, तथा `DO $$ ... $$`।
- यूटिलिटी स्टेटमेंट: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`।

जिन PostgreSQL स्टेटमेंट को अलग से मॉडल नहीं किया गया है (जैसे `REINDEX`), उन्हें ब्रैकेट मैचिंग सत्यापन के बाद उनके कीवर्ड और स्कोप के साथ `Stmt::Generic` के रूप में बनाए रखा जाता है; अज्ञात शब्द या संख्या से शुरू होने वाले अमान्य स्टेटमेंट को त्रुटि के रूप में अस्वीकार कर दिया जाता है।

walsender टेक्स्ट रेप्लिकेशन प्रोटोकॉल को एक समर्पित एंट्री पॉइंट के ज़रिए पार्स किया जाता है, जो SQL लेक्सर को बायपास करता है और `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` तथा `START_REPLICATION` को कवर करता है।

## इंटरफ़ेस

### एंट्री पॉइंट

- `parse`: `;` से अलग किए गए कई स्टेटमेंट पार्स करता है और एक `Parsed` (जिसमें एक `AstArena` और टॉप-लेवल `StmtId` लिस्ट होती है) लौटाता है।
- `parse_with`: `ParseOpt` के अनुसार कई स्टेटमेंट पार्स करता है; रिकर्सिव डेप्थ लिमिट को कम कर सकता है।
- `parse_expression`: एक एकल एक्सप्रेशन पार्स करता है और एरीना तथा एक `ExprAstId` लौटाता है।
- `parse_expression_with`: `ParseOpt` के अनुसार एक एकल एक्सप्रेशन पार्स करता है।
- `parse_replication_cmd`: walsender रेप्लिकेशन कमांड पार्स करता है और एक `ReplicationCmd` लौटाता है।
- `Lexer`: एक-एक करके `Token` आउटपुट करता है।
- `lookup`: compile-time keyword table में query करता है।

### Node pools

- `AstArena`: एक ही नोड पूल और सबनोड लिंक पूल; `push`, `push_expr`, `push_stmt`, `push_list` मेथड प्रदान करता है।
- `StmtId`, `ExprAstId`, `NodeId`: `u32` इंडेक्स हैंडल; `Span` बाइट रेंज रिकॉर्ड करता है।
- `NodeList`: लगातार सबनोड रेंज; `list_slice` और `list_iter` को मेमोरी एलोकेशन की आवश्यकता नहीं होती।
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` और `Generic`।

### Expressions

- `Expr`: कॉलम संदर्भ, लिटरल, पैरामीटर, एक-अवयव/दो-अवयव संचालन, `IS` समूह प्रेडिकेट, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, प्रकार रूपांतरण, उपसंकेत, क्षेत्र चयन, फ़ंक्शन कॉल, `CASE`, समूह, पंक्ति निर्माता, उप-पूछताछ, `EXISTS`, `COLLATE`, `AT TIME ZONE` और `DEFAULT`।
- `TypeName`: निर्धारित नाम, प्रकार संशोधक, समूह आयाम और पार्स किए गए `SqlType`।

### Diagnostics

- `Error`: श्रेणी, संदेश, पंक्ति संख्या, स्तंभ संख्या और बाइट ऑफ़सेट; `sqlstate` `42601`, `54001` या `22025` लौटाता है; `to_pg_diag` में स्थान संबंधी जानकारी शामिल है।
- यदि नेस्टिंग गहराई `ParseOpt::max_depth` (डिफ़ॉल्ट मान 192; शून्य मान डिफ़ॉल्ट को बहाल करता है) से अधिक हो, तो `stack depth limit exceeded` लौटता है।

## रिग्रेशन गेट

एकीकरण परीक्षण `tool/pg_manifest.json` से सभी प्रथम-स्तरी परीक्षण सूट लोड करते हैं और `pg/src/test/regress/sql` में प्रत्येक वाक्य को क्रमशः पार्स करते हैं।

केवल उन नकारात्मक उदाहरणों को छोड़ा जाता है जिन्हें `expected` में त्रुटि के रूप में चिह्नित किया गया है, और उन फ़िक्स्चर खंडों को भी जो कभी सर्वर पर नहीं भेजे जाते (जैसे psql चर विस्तार
