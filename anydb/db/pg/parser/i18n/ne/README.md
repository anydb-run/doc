# anydb_parser

PostgreSQL 19 SQL फ्रन्टएन्ड: एकल-स्क्यान DFA लेक्सर, फ्ल्याट `AstArena` र रिकर्सिभ-डिसेन्ट पार्सर।

क्वेरी, DML, DDL, अनुमति, ट्रान्जेक्सन, डायग्नोस्टिक स्टेटमेन्ट, मल्टि-टेनेन्ट एक्सटेन्सन र लोजिकल रेप्लिकेसन कमान्डहरूलाई समेट्छ, साथै `i8`..`u128` एक्सटेन्डेड पूर्णाङ्क प्रकार र `$n` तथा `:name` प्यारामिटरहरू प्रदान गर्छ।

आइडेन्टिफायर र लिटरलहरू स्रोत कोडबाट सिधै उधार गरिएका छन्, र कीवर्डहरूलाई कम्पाइल-टाइम `phf` तालिकाबाट वर्गीकरण गरिन्छ; स्टेटमेन्ट, एक्सप्रेसन र क्लोज नोडहरू लगातार नोड पूलमा राखिन्छन् तथा `StmtId`, `ExprAstId` र `NodeList` मार्फत एड्रेस गरिन्छन्, जसले कुनै पनि एकल नोडमा `Box` वा नेस्टेड `Vec` उत्पन्न गर्दैन।

## प्रयोग

क्वेरी पार्स गरी CTE र सङ्ग्रह सञ्चालनहरू जाँच गर्ने:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // रिकर्सिभ CTE पार्स गर्ने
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

DML पार्स गरी संघर्ष सम्बोधन र `RETURNING` जाँच गर्ने:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // बहु-पङ्क्ति VALUES, ON CONFLICT र RETURNING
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

केवल एक्सप्रेसन पार्स गर्दा `parse_expression` प्रयोग गर्ने:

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

## स्टेटमेन्ट समावेश

क्वेरी र डेटा सञ्चालन:

- `SELECT`: `WITH [RECURSIVE]`, सङ्ग्रह सञ्चालन, ग्रुपिङ सेट, विन्डो, `ORDER BY`/`LIMIT`/`FETCH`, पङ्क्ति लक, `FROM` फङ्क्सन, `WITH ORDINALITY` र `ROWS FROM`।
- भेक्टर अपरेटरहरू `<->`, `<=>`, `<#>`, `<+>` लाई सामान्य अपरेटर प्राथमिकताअनुसार पार्स गरिन्छ र लक्ष्य कलम, `WHERE` तथा `ORDER BY` मा प्रयोग गर्न सकिन्छ।
- `INSERT`: बहु-पङ्क्ति `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`।
- PG 19 `DO SELECT` सिन्ट्याक्स नियन्त्रण: `RETURNING` अभाव, निर्णायक लक्ष्य अभाव वा `RETURNING WITH` को एलियास संघर्ष भएमा पार्सिङ चरणमै `42601` फिर्ता गरिन्छ; केवल एउटा पक्ष पुनर्लेखन गर्दा स्पष्ट एलियास र अर्को पक्षको डिफल्ट `old`/`new` बीच नाम टकराव भएमा पनि त्रुटि आउँछ।
- `UPDATE`: `SET` असाइनमेन्ट, `FROM`, `WHERE CURRENT OF`, `RETURNING`।
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`।
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, सोर्स जोड्ने, `RETURNING`।
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/पाथ/`PROGRAM`, क्वेरी सोर्स र सबै विकल्प स्वरूपहरू।

DDL र अनुमति:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, साथै `SET`/`SHOW`/`RESET` का `tenant` जस्ता सेसन प्यारामिटरहरू।
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`।
- कलम कन्स्ट्रेन्ट, तालिका कन्स्ट्रेन्ट, प्राइमरी–फरेन की, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` का `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` र आइडेन्टिटी कलमहरू।
- `INDEX` का `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, आंशिक इन्डेक्स र एक्सेस मेथडहरू, जसमा `hnsw`/`ivfflat` का `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` अपरेटर क्लासहरू समावेश छन्।
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (कलम सूची र `WHERE`), `FOR TABLES IN SCHEMA`।
- `CREATE/ALTER/DROP SUBSCRIPTION`: कनेक्सन स्ट्रिङ, पब्लिकेसन सूची, `REFRESH`, `ENABLE`/`DISABLE` र विकल्पहरू।
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`।
- पङ्क्ति-स्तरीय सुरक्षा: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`।
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`।

नियन्त्रण र डायग्नोस्टिक्स:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`।
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`।
- `EXPLAIN` का `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` र `FORMAT` विकल्पहरू, साथै `DO $$ ... $$`।
- संरचित उपयोगिता स्टेटमेन्टहरू: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`।

PostgreSQL का हरेक व्यक्तिलाई एउटै मोडेलमा राखिएका भन्दा बाहिरका कथनहरू (जस्तै `REINDEX`) कोष्ठक जोडी सत्यापन पार गरेपछि `Stmt::Generic` मा कीवर्ड र दायरा कायम रहन्छन्; अज्ञात शब्द वा अङ्कले सुरु हुने अवैध कथनले सिधै त्रुटि दिन्छ।

walsender प्रतिलिपि पाठ प्रोटोकोललाई छुट्टै प्रवेशबिन्दुले विश्लेषण गर्छ, SQL लेक्सरबाट नगई `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` र `START_REPLICATION` लाई समावेश गर्छ।

## इन्टरफेस

### प्रवेशबिन्दु

- `parse`: `;` ले छुट्याइएका धेरै कथनहरू विश्लेषण गरी `Parsed` (`AstArena` र शीर्षस्तरीय `StmtId` सूची) फर्काउँछ।
- `parse_with`: `ParseOpt` अनुसार धेरै कथनहरू विश्लेषण गर्छ, पुनरावर्ती गहिराइको सीमा घटाउन सकिन्छ।
- `parse_expression`: एउटा अभिव्यक्ति विश्लेषण गरी arena र `ExprAstId` फर्काउँछ।
- `parse_expression_with`: `ParseOpt` अनुसार एउटा अभिव्यक्ति विश्लेषण गर्छ।
- `parse_replication_cmd`: एउटा walsender प्रतिलिपि कमाण्ड विश्लेषण गरी `ReplicationCmd` फर्काउँछ।
- `Lexer`: एउटाएउटा गरी `Token` उत्पादन गर्छ।
- `lookup`: कम्पाइल-समयको कीवर्ड तालिकामा खोज गर्छ।

### नोड पूल

- `AstArena`: एउटै नोड पूल र उप-नोड लिङ्क पूल; `push`, `push_expr`, `push_stmt`, `push_list`।
- `StmtId`, `ExprAstId`, `NodeId`: `u32` इन्डेक्स ह्यान्डलहरू; `Span` ले बाइट दायरा दर्ज गर्छ।
- `NodeList`: निरन्तर उप-नोड दायरा; `list_slice` र `list_iter` लाई मेमोरी आवंटन आवश्यक पर्दैन।
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` र `Generic`।

### अभिव्यक्ति

- `Expr`: कोलम सन्दर्भ, लिटरल, प्यारामिटर, एकी/द्विइ सञ्चालन, `IS` शृङ्खलाका प्रेडिकेट, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, जबरदस्ती रूपान्तरण, इन्डेक्स, फिल्ड चयन, फलन कल, `CASE`, सरणी, पङ्क्ति निर्माण, उप-क्वेरी, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`।
- `TypeName`: सीमित नाम, प्रकार संशोधक, सरणी आयाम र विश्लेषणपछिको `SqlType`।

### निदान

- `Error`: श्रेणी, सन्देश, पङ्क्ति, कोलम र बाइट स्थानान्तरण; `sqlstate` ले `42601`, `54001` वा `22025` फर्काउँछ, `to_pg_diag` ले इनलाइन स्थान समेत समावेश गर्छ।
- नेस्टिङ गहिराइ `ParseOpt::max_depth` (डिफल्ट 192, शून्य मानले डिफल्ट पुनःस्थापना) भन्दा बढी भएमा `stack depth limit exceeded` फर्काउँछ।

## रिग्रेसन गेटकेप

एकीकृत परीक्षणले `tool/pg_manifest.json` मा रहेका सबै Tier-1 सुटहरू पढेर `pg/src/test/regress/sql` का कथनहरूलाई एउटाएउटा गरी विश्लेषण गर्छ।

केवल `expected` मा त्रुटि चिन्हित नकारात्मक परीक्षणहरू, psql चर विस्तार (`:name`) र `\p`/`\r` क्वेरी बफर जस्ता सर्भरमा नपठाइने फिक्स्चर टुक्राहरू मात्र छोड्ने; बाँकी सबै Tier-1 कथनहरूमा शून्य विश्लेषण असफलता।
