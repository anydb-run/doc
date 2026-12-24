# anydb_parser

PostgreSQL 19 SQL फ्रन्टएन्ड: एकपटकमै चल्ने DFA लेक्सर, फ्ल्याट `AstArena` र रिकर्सिभ-डिसेन्ट पार्सर।

क्वेरी, DML, DDL, अनुमति, ट्रान्जेक्सन, डायग्नोस्टिक स्टेटमेन्ट, मल्टि-अर्गनाइजेसन एक्सटेन्सन र लोजिकल रेप्लिकेसन कमान्डहरू समेट्छ; `i8` देखि `u128` सम्मका एक्सटेन्डेड पूर्णाङ्क प्रकार तथा `$n` / `:name` प्यारामिटरहरू समर्थन गर्छ।

आइडेन्टिफायर र लिटरलहरू सिधै सोर्स कोडबाट उधार लिइन्छन्; कीवर्डहरूलाई कम्पाइल-टाइम `phf` तालिकाद्वारा वर्गीकरण गरिन्छ। स्टेटमेन्ट, एक्सप्रेसन र क्लोज नोडहरू एउटै निरन्तर नोड पुलमा रहन्छन् र `StmtId`, `ExprAstId` तथा `NodeList` मार्फत एड्रेस गरिन्छन्; कुनै पनि एकल नोडलाई `Box` वा नेस्टेड `Vec` आवंटन गरिँदैन।

## प्रयोग

क्वेरी पार्स गर्नु र CTE तथा सङ्ग्रह सञ्चालनहरू जाँच्नु:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // पुनरावृत्त CTE parse गर्नुहोस्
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

DML पार्स गर्नु र कन्फ्लिक्ट ह्यान्डलिङ तथा `RETURNING` जाँच्नु:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // धेरै-पङ्क्ति VALUES, ON CONFLICT र RETURNING
  let parsed = parse(
    "INSERT INTO t (a, b) VALUES (1, 2), (3, 4) \
     ON CONFLICT (a) DO UPDATE SET b = excluded.b RETURNING *",
  )?;
  let Stmt::Insert(insert) = parsed.stmt(parsed.stmt_li[0]) else {
    unreachable!();
  };
  assert
  assert!(!parsed.arena.list_slice(insert.returning_li).is_empty());
  Ok(())
}
```

केवल एक्सप्रेसन पार्स गर्दा `parse_expression` प्रयोग गर्नु:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // एक्सटेन्डेड प्रकार र नामित प्यारामिटरहरू
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## विधान कभरेज

क्वेरीहरू र डाटा म्यानुपुलेसन:

- `SELECT`: `WITH [RECURSIVE]`, सङ्ग्रह सञ्चालन, ग्रुपिङ सेट, विन्डो, `ORDER BY`/`LIMIT`/`FETCH`, रो लकिङ, `FROM` फङ्सन, `WITH ORDINALITY` र `ROWS FROM`।
- भेक्टर अपरेटरहरू `<->`, `<=>`, `<#>`, `<+>` लाई सामान्य अपरेटर प्राथमिकताअनुसार पार्स गरिन्छ; यी लक्ष्य कलम, `WHERE` र `ORDER BY` मा देखा पर्न सक्छन्।
- `INSERT`: बहु-पङ्क्ति `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` सिंटैक्स गेटिङ: `RETURNING` को अभाव, निर्णायक लक्ष्यको अभाव, वा `RETURNING WITH` एलियास कन्फ्लिक्ट भएमा पार्सिङ चरणमा `42601` फिर्ता गरिन्छ; केवल एउटा पक्ष पुनर्लेखन गर्दा अर्को पक्षको डिफल्ट `old`/`new` सँग कन्फ्लिक्ट हुने स्पष्ट एलियासले पनि त्रुटि उत्पन्न गर्छ।
- `UPDATE`: `SET` सङ्कायन, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, join source, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/पाथ/`PROGRAM`, क्वेरी डेटा सोर्स तथा सबै विकल्पका रूपहरू।

DDL र अनुमतियाँ:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, तथा `SET`/`SHOW`/`RESET` मार्फत सेट गरिने सेसन प्यारामिटरहरू (जस्तै `org`)।
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- कलम कन्स्ट्रेन्ट, टेबल कन्स्ट्रेन्ट, प्राइमरी/फरेन की, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` सहितका `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, तथा आइडेन्टिटी कलमहरू।
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` सहितका `INDEX`, आंशिक इन्डेक्स, तथा एक्सेस मेथडहरू (`hnsw`/`ivfflat` का `vector_l2_ops`, `vector_cosine_ops` र `vector_ip_ops` अपरेटर क्लाससहित)।
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (कलम सूची र `WHERE` सहित), तथा `FOR TABLES IN SCHEMA`।
- `CREATE/ALTER/DROP SUBSCRIPTION`: कनेक्सन स्ट्रिङ, पब्लिकेसन सूची, `REFRESH`, `ENABLE`/`DISABLE`, तथा विकल्पहरू।
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Row-level सुरक्षा: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

नियन्त्रण र निदान:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` र `FORMAT` विकल्पहरू सहितका `EXPLAIN`, तथा `DO $$ ... $$`।
- उपयोगी स्टेटमेन्टहरू: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`।

छुट्टै मोडलिङ नगरिएका PostgreSQL स्टेटमेन्टहरू (जस्तै `REINDEX`) ब्र्याकेट मिलान सत्यापनपछि आफ्ना कीवर्ड र स्कोपसहित `Stmt::Generic` का रूपमा जोगाइन्छन्; अज्ञात शब्द वा अङ्कबाट सुरु हुने अमान्य स्टेटमेन्टहरू त्रुटिका रूपमा अस्वीकार गरिन्छन्।

walsender टेक्स्ट रेप्लिकेसन प्रोटोकललाई विशेष इन्ट्री पोइन्टद्वारा पार्स गरिन्छ; यो इन्ट्री पोइन्ट SQL लेक्सरलाई बाइपास गर्छ र `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` तथा `START_REPLICATION` समेट्छ।

## इन्टरफेसहरू

### इन्ट्री पोइन्टहरू

- `parse`: `;` द्वारा छुट्याइएका धेरै स्टेटमेन्टहरू पार्स गरी एउटा `Parsed` (एउटा `AstArena` र टप-लेभल `StmtId` सूचीसहित) फिर्ता गर्छ।
- `parse_with`: `ParseOpt` अनुसार धेरै स्टेटमेन्टहरू पार्स गर्छ; यसले रिकर्सिभ डेप्थ सीमा घटाउन सक्छ।
- `parse_expression`: एउटा एक्सप्रेसन पार्स गरी एरिना र एउटा `ExprAstId` फिर्ता गर्छ।
- `parse_expression_with`: `ParseOpt` अनुसार एउटा एक्सप्रेसन पार्स गर्छ।
- `parse_replication_cmd`: walsender रेप्लिकेसन कमान्डहरू पार्स गरी एउटा `ReplicationCmd` फिर्ता गर्छ।
- `Lexer`: एउटा-एउटा गरी `Token` आउटपुट गर्छ।
- `lookup`: कम्पाइल-समय कीवर्ड तालिकामा पछ्याङ्गना गर्छ।

### नोड पूलहरू

- `AstArena`: एउटै नोड पुल र सब-नोड लिङ्क पुल; `push`, `push_expr`, `push_stmt` र `push_list` मेथडहरू उपलब्ध गराउँछ।
- `StmtId`, `ExprAstId`, `NodeId`: `u32` इन्डेक्स ह्यान्डलहरू; `Span` ले बाइट रेन्ज रेकर्ड गर्छ।
- `NodeList`: निरन्तर सब-नोड रेन्ज; `list_slice` र `list_iter` लाई मेमोरी आवंटन आवश्यक पर्दैन।
- `Stmt` मा: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` र `Generic`।

### अभिव्यक्तिहरू

- `Expr` मा: कलम सन्दर्भ, लिटरल, प्यारामिटर, एकारी/द्विधारी सञ्चालन, `IS` श्रेणीका प्रेडिकेट, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, प्रकार रूपान्तरण, इन्डेक्सिङ, फिल्ड चयन, फलन कल, `CASE`, ऐरे, रो कन्स्ट्रक्टर, उप-क्वेरी, `EXISTS`, `COLLATE`, `AT TIME ZONE` र `DEFAULT`।
- `TypeName` मा: सीमित नाम, प्रकार संशोधक, ऐरे आयाम तथा विश्लेषणपश्चात् `SqlType`।

### डायज्ञोस्टिक्स

- `Error` मा: श्रेणी, सन्देश, पङ्क्ति नम्बर, कलम नम्बर र बाइट अफसेट; `sqlstate` ले `42601`, `54001` वा `22025` फर्काउँछ; `to_pg_diag` मा स्थानसम्बन्धी जानकारी समावेश छ।
- नेस्टिङ गहिराइ `ParseOpt::max_depth` (डिफल्ट मान 192; शून्य मानले डिफल्ट पुनःस्थापित गर्छ) भन्दा बढी भएमा `stack depth limit exceeded` फर्काइन्छ।

## रिग्रेसन गेट

एकीकृत परीक्षणले `tool/pg_manifest.json` बाट सबै पहिलो-स्तरीय परीक्षण सुटहरू लोड गर्छ र `pg/src/test/regress/sql` मा रहेका प्रत्येक कथन क्रमशः विश्लेषण गर्छ।

`expected` मा त्रुटि भनी चिन्हित नकारात्मक उदाहरणहरू तथा सर्भरमा कहिल्यै पठाइने नभएका fixture खण्डहरू (जस्तै psql चर विस्तार (`:name`) र `\p`/`\r` क्वेरी बफर कमान्डहरू) मात्र छोडिन्छन्; बाँकी सबै पहिलो-स्तरीय कथनहरू विश्लेषणमा पारित हुनुपर्छ, शून्य विफलता।
