# anydb_parser

PostgreSQL 19 SQL फ्रंटएंड: एकल-स्कैन DFA लेक्सर, फ्लैट `AstArena` और रिकर्सिव-डिसेंट पार्सर।

क्वेरी, DML, DDL, अनुमतियाँ, लेनदेन, डायग्नोस्टिक स्टेटमेंट, मल्टी-टेनेंट एक्सटेंशन और लॉजिकल रेप्लिकेशन कमांड का समर्थन; साथ ही `i8`..`u128` एक्सटेंडेड इंटीजर टाइप और `$n` तथा `:name` पैरामीटर उपलब्ध हैं।

आइडेंटिफ़ायर और लिटरल सीधे सोर्स कोड से लिए जाते हैं, जबकि कीवर्ड को कंपाइल-टाइम `phf` टेबल के माध्यम से वर्गीकृत किया जाता है; स्टेटमेंट, एक्सप्रेशन और क्लॉज़ नोड्स को एक सतत नोड पूल में रखा जाता है, जिन्हें `StmtId`, `ExprAstId` और `NodeList` से एड्रेस किया जाता है, और कोई भी अलग नोड `Box` या नेस्टेड `Vec` उत्पन्न नहीं करता है।

## उपयोग

क्वेरी को पार्स करें और CTE तथा सेट ऑपरेशन्स की जाँच करें:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // रिकर्सिव CTE को पार्स करें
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

DML को पार्स करें और कॉन्फ़्लिक्ट हैंडलिंग तथा `RETURNING` की जाँच करें:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // मल्टी-रो VALUES, ON CONFLICT और RETURNING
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
  // एक्सटेंडेड टाइप और नामित पैरामीटर
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## स्टेटमेंट कवरेज

क्वेरी और डेटा ऑपरेशन्स:

- `SELECT`: `WITH [RECURSIVE]`, सेट ऑपरेशन्स, ग्रुप सेट्स, विंडो, `ORDER BY`/`LIMIT`/`FETCH`, रो लॉक, `FROM` फ़ंक्शन, `WITH ORDINALITY` और `ROWS FROM`।
- वेक्टर ऑपरेटर `<->`, `<=>`, `<#>`, `<+>` को सामान्य ऑपरेटर प्राथमिकता के अनुसार पार्स किया जाता है और इन्हें टारगेट कॉलम, `WHERE` तथा `ORDER BY` में उपयोग किया जा सकता है।
- `INSERT`: मल्टी-रो `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`।
- PG 19 `DO SELECT` सिंटैक्स नियंत्रण: `RETURNING` का अभाव, कोई आर्बिट्रेशन टारगेट न होना या `RETURNING WITH` एलियास का टकराव—सभी स्थितियों में पार्सिंग चरण के दौरान `42601` लौटाया जाता है; केवल एक पक्ष को रीराइट करते समय, एक्सप्लिसिट एलियास का दूसरे पक्ष के डिफ़ॉल्ट `old`/`new` से नाम टकराना भी त्रुटि माना जाता है।
- `UPDATE`: `SET` असाइनमेंट, `FROM`, `WHERE CURRENT OF`, `RETURNING`।
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`।
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, सोर्स को जोड़ना, `RETURNING`।
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/पाथ/`PROGRAM`, क्वेरी सोर्स और सभी विकल्प रूप।

DDL और अनुमतियाँ:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, साथ ही `SET`/`SHOW`/`RESET` के `tenant` जैसे सेशन पैरामीटर।
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`।
- कॉलम कंस्ट्रेंट, टेबल कंस्ट्रेंट, प्राइमरी और फॉरेन की, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` के `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, और आइडेंटिटी कॉलम।
- `INDEX` के `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, पार्शियल इंडेक्स और एक्सेस मेथड, जिनमें `hnsw`/`ivfflat` के `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` ऑपरेटर क्लास शामिल हैं।
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (कॉलम सूची और `WHERE`), `FOR TABLES IN SCHEMA`।
- `CREATE/ALTER/DROP SUBSCRIPTION`: कनेक्शन स्ट्रिंग, पब्लिकेशन सूची, `REFRESH`, `ENABLE`/`DISABLE` और विकल्प।
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`।
- रो-लेवल सुरक्षा: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`।
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`।

नियंत्रण और डायग्नोस्टिक्स:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`।
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`।
- `EXPLAIN` के `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` और `FORMAT` विकल्प, साथ ही `DO $$ ... $$`।
- संरचनात्मक टूल स्टेटमेंट: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`।

PostgreSQL के वे स्टेटमेंट जो अलग-अलग मॉडल नहीं किए गए (जैसे `REINDEX`), ब्रैकेट पेयरिंग सत्यापन पास होने के बाद `Stmt::Generic` के रूप में कीवर्ड और रेंज के साथ संरक्षित रहते हैं; अज्ञात शब्द या अंक से शुरू होने वाले अवैध स्टेटमेंट सीधे त्रुटि देते हैं।

walsender कॉपी टेक्स्ट प्रोटोकॉल को एक स्वतंत्र एंट्री पॉइंट से पार्स किया जाता है, SQL लीक्सर के बिना, जो `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` तथा `START_REPLICATION` को कवर करता है।

## इंटरफ़ेस

### एंट्री पॉइंट

- `parse`: `;` से अलग किए गए कई स्टेटमेंट्स को पार्स करता है, `Parsed` (`AstArena` और टॉप-लेवल `StmtId` सूची) लौटाता है।
- `parse_with`: `ParseOpt` के अनुसार कई स्टेटमेंट्स को पार्स करता है; रिकर्शन गहराई की ऊपरी सीमा को कम किया जा सकता है।
- `parse_expression`: एक एकल एक्सप्रेशन को पार्स करता है, एरिना और `ExprAstId` लौटाता है।
- `parse_expression_with`: `ParseOpt` के अनुसार एक एकल एक्सप्रेशन को पार्स करता है।
- `parse_replication_cmd`: एक walsender रेप्लिकेशन कमांड को पार्स करता है, `ReplicationCmd` लौटाता है।
- `Lexer`: एक-एक करके `Token` उत्पन्न करता है।
- `lookup`: कंपाइल-टाइम कीवर्ड टेबल में खोज करता है।

### नोड पूल

- `AstArena`: एकल नोड पूल और सब-नोड लिंक पूल; `push`, `push_expr`, `push_stmt`, `push_list`।
- `StmtId`, `ExprAstId`, `NodeId`: `u32` इंडेक्स हैंडल; `Span` बाइट रेंज दर्ज करता है।
- `NodeList`: लगातार सब-नोड रेंज; `list_slice` और `list_iter` को कोई एलोकेशन की आवश्यकता नहीं होती।
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` और `Generic`।

### एक्सप्रेशन

- `Expr`: कॉलम रेफरेंस, लिटरल, पैरामीटर, यूनरी/बाइनरी ऑपरेशन, `IS` प्रेडिकेट सीरीज़, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, टाइपकास्ट, इंडेक्स, फ़ील्ड चयन, फ़ंक्शन कॉल, `CASE`, ऐरे, टुपल कंस्ट्रक्शन, सबक्वेरी, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`।
- `TypeName`: क्वालिफ़ाइड नाम, टाइप मॉडिफ़ायर, ऐरे डायमेंशन और पार्स किया गया `SqlType`।

### डायग्नोस्टिक्स

- `Error`: श्रेणी, संदेश, लाइन, कॉलम और बाइट ऑफ़सेट; `sqlstate` `42601`, `54001` या `22025` लौटाता है, `to_pg_diag` में लाइन-आधारित स्थिति भी शामिल है।
- नेस्टेड गहराई `ParseOpt::max_depth` (डिफ़ॉल्ट 192, शून्य मान डिफ़ॉल्ट पर पुनःस्थापित) से अधिक होने पर `stack depth limit exceeded` लौटता है।

## रिग्रेशन गेट

इंटीग्रेशन टेस्ट `tool/pg_manifest.json` में दर्ज सभी Tier-1 सूट पढ़ता है और `pg/src/test/regress/sql` के प्रत्येक स्टेटमेंट को क्रमशः पार्स करता है।

केवल `expected` में त्रुटि-चिह्नित नेगेटिव केस, साथ ही psql वेरिएबल एक्सपन (`:name`) और `\p`/`\r` क्वेरी बफ़र जैसे सर्वर तक नहीं पहुँचने वाले फ़िक्स्चर फ़्रैगमेंट छोड़े जाते हैं; शेष सभी Tier-1 स्टेटमेंट्स का शून्य पार्सिंग-वित्थन होता है।
