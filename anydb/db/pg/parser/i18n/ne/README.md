# anydb_parser

PostgreSQL 19 SQL फ्रन्टएन्ड: एक-पारगमन DFA लेक्सर, सपाट `AstArena`, र recursive descent parser।

जिज्ञासा, DML, DDL, अधिकार, संमेलन, निदान कथन, बहु-संस्था प्रवर्धन, र तार्किक प्रतिकृति निर्देशकहरू स्रोत, विस्तारित पूर्णाङ्क प्रकारहरू `i8`..`u128` र `$n` / `:name` पैरामिटरहरूसहित समावेश छन्।

व्यङ्ग्य र स्थिराङ्कहरूलाई प्रत्यक्ष रूपमा स्रोतबाट उधारो लिइन्छ; मुख्यशब्दहरू compile-time `phf` सारणीद्वारा वर्गीकृत हुन्छन्। कथन, अभिव्यक्ति, र मूलाङ्गक नोडहरू `StmtId`, `ExprAstId`, र `NodeList` द्वारा सङ्केत गरिएको निरन्तर नोड पूलमा राखिएका हुन्; कुनै पनि व्यक्तिगत नोडले `Box` वा nested `Vec` आवंटन गर्दैन।

## प्रयोग

एक जिज्ञासा parse गरी CTE र सेट सञ्चालनहरूको छानबिन गर्नुहोस्:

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

DML parse गरी संघर्ष प्रबन्धन र `RETURNING` को छानबिन गर्नुहोस्:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // बहु-पङ्क्ति VALUES, ON CONFLICT, र RETURNING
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

सूत्रहरू मात्र पार्स गर्दा `parse_expression` प्रयोग गर्नुहोस्:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // विस्तारित टाइपहरू र नामाङकित प्यारामीटरहरू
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

- `SELECT`: `WITH [RECURSIVE]`, सेट अपरेसनहरू, ग्रुपिङ सेटहरू, विन्डोहरू, `ORDER BY`/`LIMIT`/`FETCH`, रो लोकिङ, `FROM` फन्क्सनहरू, `WITH ORDINALITY`, र `ROWS FROM`।
- भेक्टर अपरेटरहरू `<->`, `<=>`, `<#>`, `<+>` सामान्य अपरेटर प्रियोरिटीसँग पार्स गरिन्छन् र यो टारगेट कलमहरू, `WHERE`, र `ORDER BY` मा देखिन सक्छन्।
- `INSERT`: बहु-पङ्क्ति `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 मा `DO SELECT` syntax नियन्त्रण: `RETURNING` नभएको, arbitration target नभएको, वा `RETURNING WITH` alias ठाराम्बाहक — यी सबै parse गर्दा `42601` फर्काउँछन्; जब एकपक्ष मात्र पुनर्रचना गरिन्छ, अर्को पक्षको default `old`/`new` सँग ठाराम्बाहक हुने स्पष्ट alias ले पनि त्रुटि देखाउँछ।
- `UPDATE`: `SET` सङ्कायन, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, join source, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/path/`PROGRAM`, query source, र सबै विकल्पहरूको रूपहरू।

DDL र अनुमतियाँ:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, र `SET`/`SHOW`/`RESET` मार्फत `org` जस्ता session parameterहरू।
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Column constraintहरू, table constraintहरू, primary/foreign keyहरू, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` को `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, र identity columnहरू।
- `INDEX` सँग `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, partial indexहरू, र access methodहरू, जसमा `hnsw`/`ivfflat` को लागि `vector_l2_ops`, `vector_cosine_ops`, र `vector_ip_ops` operator classहरू समावेश छन्।
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (column list र `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: connection string, publication list, `REFRESH`, `ENABLE`/`DISABLE`, र विकल्पहरू।
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Row-level सुरक्षा: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

नियन्त्रण र निदान:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` सँग `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, र `FORMAT` विकल्पहरू, साथै `DO $$ ... $$`.
- उपयोगी statementहरू: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL स्टेटमेन्टहरू जो व्यक्तिगत रूपमा मोडेल गरिएको छैन (जस्तै `REINDEX`) ब्र्याकेट-म्याचिङ प्रमाणीकरण पार गरेपछि आफ्नै कीवर्ड र स्कोप `Stmt::Generic` को रूपमा कायम राख्छन्; अज्ञात शब्द वा संख्यासहित सुरु हुने अमान्य स्टेटमेन्टहरूलाई त्रुटिका रूपमा अस्वीकार गरिन्छ।

walsender टेक्स्ट प्रतिलिपि प्रोटोकल SQL लेक्सरलाई बाईपास गरेर एक समर्पित प्रवेश बिन्दु मार्फत विश्लेषण गरिन्छ, जसले `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, र `START_REPLICATION` समावेश गर्छ।

## इन्टरफेसहरू

### प्रवेश बिन्दुहरू

- `parse`: धेरै `;`-छुट्याइएका स्टेटमेन्टहरूलाई विश्लेषण गर्छ र `Parsed` फर्काउँछ (एक `AstArena` र टप-लेभल `StmtId` को सूचीसहित)।
- `parse_with`: `ParseOpt` अनुसार धेरै स्टेटमेन्टहरूलाई विश्लेषण गर्छ; रिक्अर्सन गहिराइ सीमा घटाउन सकिन्छ।
- `parse_expression`: एकल अभिव्यक्तिलाई विश्लेषण गर्छ र एरेना तथा `ExprAstId` फर्काउँछ।
- `parse_expression_with`: `ParseOpt` अनुसार एकल अभिव्यक्तिलाई विश्लेषण गर्छ।
- `parse_replication_cmd`: walsender प्रतिलिपि कमान्डलाई विश्लेषण गर्छ र `ReplicationCmd` फर्काउँछ।
- `Lexer`: `Token`हरूलाई एक-एक गर्दै उत्पादन गर्छ।
- `lookup`: कम्पाइल-समय कीवर्ड तालिकामा पछ्याङ्गना गर्छ।

### नोड पूलहरू

- `AstArena`: एउटै नोड पूल र उप-नोड लिंक पूल; `push`, `push_expr`, `push_stmt`, `push_list`।
- `StmtId`, `ExprAstId`, `NodeId`: `u32` इन्डेक्स ह्यान्डलहरू; `Span` ले बाइट दायरा रेकर्ड गर्छ।
- `NodeList`: निरन्तर उप-नोड दायरा; `list_slice` र `list_iter` को लागि अलोकेशन चाहिँदैन।
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, र `Generic`।

### अभिव्यक्तिहरू

- `Expr`: कलम संदर्भ, लिटरल, प्यारामिटर, युनरी/बिनरी अपरेशन, `IS`-परिवार प्रेडिकेट, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, क्यास्ट, सब्सक्रिप्ट, फिल्ड चयन, फङ्क्सन कल, `CASE`, एर्रे, रो कन्स्ट्रक्टर, सबक्वेरी, `EXISTS`, `COLLATE`, `AT TIME ZONE`, र `DEFAULT`।
- `TypeName`: क्वालिफाइड नाम, प्रकार म्युडिफायर, एर्रे आयाम, र विश्लेषण गरिएको `SqlType`।

### डायज्ञोस्टिक्स

- `Error`: श्रेणी, सन्देश, पङ्क्ति, स्तम्भ, र बाइट अफसेट; `sqlstate` ले `42601`, `54001`, वा `22025` फर्काउँछ; `to_pg_diag` मा अनलाइन पोजिसन समावेश छ।
- यदि नेस्टिङ गहिराइ `ParseOpt::max_depth` (पूर्वनिर्धारित 192; शून्य मानले पूर्वनिर्धारित बहाल गर्छ) भन्दा बढी छ भने, `stack depth limit exceeded` फर्काइन्छ।

## रेग्रेशन गेट

एकीकृत परीक्षणहरूले `tool/pg_manifest.json` बाट सबै Tier-1 सूटहरू लोड गर्छन् र `pg/src/test/regress/sql` मा रहेका प्रत्येक स्टेटमेन्टलाई व्यक्तिगत रूपमा parse गर्छन्।

`expected` मा त्रुटि रूपमा चिह्नित नेगेटिभ उदाहरणहरू, र सर्भरमा कहिल्यै पठाइने नभएका fixture fragmeantsहरू—जस्तै psql चर विस्तारहरू (`:name`) र `\p`/`\r` query-buffer कमाण्डहरू—skip गरिन्छन्; बाँकी सबै Tier-1 स्टेटमेन्टहरू शून्य विफलतासहित parse हुनुपर्छ।
