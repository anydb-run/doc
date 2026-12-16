# anydb_parser

PostgreSQL 19 SQL फ़्रंटएंड: सिंगल-पास DFA लेक्सर, फ़्लैट `AstArena`, और रिकर्सिव डिसेंट पार्सर।

इसमें क्वेरी, DML, DDL, विशेषाधिकार, ट्रांज़ैक्शन, डायग्नोस्टिक स्टेटमेंट, मल्टी-ऑर्ग एक्सटेंशन और लॉजिकल रेप्लिकेशन कमांड शामिल हैं, साथ ही `i8`..`u128` तक के विस्तारित पूर्णांक प्रकार और `$n` / `:name` पैरामीटर।

पहचानकर्ता और लिटरल सीधे स्रोत से उधार लिए जाते हैं; कीवर्ड कंपाइल-टाइम `phf` तालिका के माध्यम से वर्गीकृत होते हैं। स्टेटमेंट, एक्सप्रेशन और क्लॉज़ नोड्स एक सतत नोड पूल में रहते हैं जिसे `StmtId`, `ExprAstId` और `NodeList` द्वारा संबोधित किया जाता है; कोई भी व्यक्तिगत नोड `Box` या नेस्टेड `Vec` आवंटित नहीं करता।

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
  // बहु-पंक्ति VALUES, ON CONFLICT, और RETURNING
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
  // विस्तारित प्रकार और नामित पैरामीटर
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

- `SELECT`: `WITH [RECURSIVE]`, सेट ऑपरेशन, ग्रुपिंग सेट, विंडो, `ORDER BY`/`LIMIT`/`FETCH`, रो लॉकिंग, `FROM` फ़ंक्शन, `WITH ORDINALITY`, और `ROWS FROM`।
- वेक्टर ऑपरेटर `<->`, `<=>`, `<#>`, `<+>` जेनेरिक ऑपरेटर प्राथमिकता के साथ पार्स होते हैं और टारगेट कॉलम, `WHERE` तथा `ORDER BY` में आ सकते हैं।
- `INSERT` में बहु-पंक्ति `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`।
- PG 19 `DO SELECT` सिंटैक्स गेटिंग: अनुपस्थित `RETURNING`, अनुपस्थित अरबिट्रेशन टार्गेट, या `RETURNING WITH` एलियास टकराव — इन सभी की पार्स समय पर `42601` वापसी होती है; जब केवल एक ओर को री-लिखित किया जाता है, तो एक स्पष्ट एलियास जो दूसरी ओर के डिफ़ॉल्ट `old`/`new` से टकराता है, वह भी त्रुटि उत्पन्न करता है।
- `UPDATE`: `SET` असाइनमेंट, `FROM`, `WHERE CURRENT OF`, `RETURNING`।
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`।
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, जॉइन सोर्स, `RETURNING`।
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/पाथ/`PROGRAM`, क्वेरी सोर्स, और सभी विकल्प रूप।

DDL और अधिकार:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, और `SET`/`SHOW`/`RESET` के माध्यम से `org` जैसी सेशन पैरामीटर।
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`।
- कॉलम बिधेय, टेबल बिधेय, प्राथमिक/बहिर्वर्तमान कुंजियाँ, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` सहित `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, और पहचान कॉलम।
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, आंशिक इंडेक्स, और एक्सेस विधियों सहित `INDEX`, जिसमें `hnsw`/`ivfflat` के लिए `vector_l2_ops`, `vector_cosine_ops`, और `vector_ip_ops` ऑपरेटर क्लासेस शामिल हैं।
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (कॉलम सूची और `WHERE`), `FOR TABLES IN SCHEMA`।
- `CREATE/ALTER/DROP SUBSCRIPTION`: कनेक्शन स्ट्रिंग, पब्लिकेशन सूची, `REFRESH`, `ENABLE`/`DISABLE`, और विकल्प।
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`।
- रो-स्तर सुरक्षा: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`।
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`।

नियंत्रण और निदान:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`।
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`।
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, और `FORMAT` विकल्प सहित `EXPLAIN`, तथा `DO $$ ... $$`।
- उपयोगी कथन: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`।

PostgreSQL के वे statements जो अलग-अलग model नहीं किए गए हैं (जैसे `REINDEX`), bracket-matching validation पार करने के बाद अपने keywords और scope को `Stmt::Generic` के रूप में maintain करते हैं; किसी अज्ञात शब्द या संख्या से शुरू होने वाले invalid statements को errors के रूप में reject कर दिया जाता है।

walsender text replication protocol को एक dedicated entry point के माध्यम से parse किया जाता है जो SQL lexer को bypass करता है, और इसमें `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, और `START_REPLICATION` शामिल हैं।

## इंटरफ़ेस

### Entry points

- `parse`: कई `;`-separated statements को parse करता है और एक `Parsed` (एक `AstArena` सहित top-level `StmtId` की एक सूची) लौटाता है।
- `parse_with`: `ParseOpt` के अनुसार कई statements को parse करता है; recursion depth limit को कम किया जा सकता है।
- `parse_expression`: एक single expression को parse करता है और arena सहित एक `ExprAstId` लौटाता है।
- `parse_expression_with`: `ParseOpt` के अनुसार एक single expression को parse करता है।
- `parse_replication_cmd`: एक walsender replication command को parse करता है और एक `ReplicationCmd` लौटाता है।
- `Lexer`: `Token` एक-एक करके emit करता है।
- `lookup`: compile-time keyword table में query करता है।

### Node pools

- `AstArena`: एक single node pool और sub-node link pool; `push`, `push_expr`, `push_stmt`, `push_list`।
- `StmtId`, `ExprAstId`, `NodeId`: `u32` index handles; `Span` एक byte range दर्ज करता है।
- `NodeList`: एक contiguous sub-node range; `list_slice` और `list_iter` में कोई allocation आवश्यक नहीं होती।
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, और `Generic`।

### Expressions

- `Expr`: column references, literals, parameters, unary/binary operations, `IS`-family predicates, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, casts, subscripts, field selection, function calls, `CASE`, arrays, row constructors, subqueries, `EXISTS`, `COLLATE`, `AT TIME ZONE`, और `DEFAULT`।
- `TypeName`: qualified names, type modifiers, array dimensions, और parsed `SqlType`।

### Diagnostics

- `Error`: category, message, line, column, और byte offset; `sqlstate` `42601`, `54001`, या `22025` लौटाता है; `to_pg_diag` में online position शामिल है।
- यदि nesting depth `ParseOpt::max_depth` (default 192; zero value default को restore करता है) से अधिक हो जाता है, तो `stack depth limit exceeded` लौटाया जाता है।

## Regression gate

इंट्रेशन टेस्ट `tool/pg_manifest.json` से सभी Tier-1 सूट लोड करते हैं और `pg/src/test/regress/sql` में प्रत्येक स्टेटमेंट को व्यक्तिगत रूप से पार्स करते हैं।

केवल `expected` में त्रुटि के रूप में चिह्नित नेगेटिव उदाहरण, और फिक्स्चर फ्रैगमेंट्स जो कभी सर्वर को नहीं भेजे जाते—जैसे psql वेरिएबल एक्सपैंशन (`:name`) और `\p`/`\r` क्वेरी-बफर कमांड—छोड़े जाते हैं; शेष सभी Tier-1 स्टेटमेंट्स का पार्स शून्य विफलता के साथ होना चाहिए।
