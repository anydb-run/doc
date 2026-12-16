# anydb_parser

PostgreSQL 19 SQL ఫ్రంటెండ్: ఏక-పాస్ DFA లెక్సర్, ఫ్లట్ `AstArena`, మరియు రిక్రసివ్ డెసెంట్ పార్సర్.

ప్రశ్నలు, DML, DDL, అనువాదనలు, లావాదోవలు, సిద్ధాంత పరిశీలన వాక్యాలు, బహు-సంస్థ ప్రాతరణలు, మరియు తార్కిక పునావృత్తి ఆదేశాలను కవర్ చేస్తుంది, `i8`..`u128` నుండి విస్తరించిన పూర్ణాంక రకాలు మరియు `$n` / `:name` పారామితులతో.

గుర్తింపుపేర్లు మరియు స్థిరాలు వాస్తవ వనరు నుండి నేరుగా ధరణ చేయబడతాయి; కీవర్డ్‌లు కంపైల్-టైమ్ `phf` టేబుల్ ద్వారా వర్గీకరించబడతాయి. వాక్యం, సూత్రం, మరియు క్లాజ్ నోడ్‌లు ఒక నిరంతర నోడ్ పూల్‌లో నిర్వహించబడతాయి, `StmtId`, `ExprAstId`, మరియు `NodeList` ద్వారా చిరునామా చేయబడతాయి; ఏ వ్యక్తిగత నోడ్ `Box` లేదా అంతర్గత `Vec` కేటాయించదు.

## వాడకం

ప్రశ్నను పార్స్ చేసి CTEలు మరియు సెట్ ఆపరేషన్లను పరిశీలించండి:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // రిక్రసివ్ CTEను పార్స్ చేయడం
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

DMLను పార్స్ చేసి కన్‌ఫ్లిక్ట్ హ్యాండ్లింగ్ మరియు `RETURNING`ను పరిశీలించండి:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // బహు-వరుస VALUES, ON CONFLICT, మరియు RETURNING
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

కేవలం సూత్రాలను పార్స్ చేయడానికి `parse_expression`ను వాడండి:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // విస్తరించిన రకాలు మరియు నామక పారామితులు
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## వాక్యాల తదిత్వం

ప్రశ్నలు మరియు డేటా మార్పిడి:

- `SELECT`: `WITH [RECURSIVE]`, సెట్ ఆపరేషన్లు, గ్రూపింగ్ సెట్లు, విండోలు, `ORDER BY`/`LIMIT`/`FETCH`, వరుస లాకింగ్, `FROM` ఫంక్షన్‌లు, `WITH ORDINALITY`, మరియు `ROWS FROM`.
- వెక్టర్ ఆపరేటర్లు `<->`, `<=>`, `<#>`, `<+>` జనరిక్ ఆపరేటర్ ప్రాథమికతతో పార్స్ చేయబడతాయి మరియు లక్ష్య రూపలంబులలో, `WHERE`, మరియు `ORDER BY` లో కనిపించవచ్చు.
- `INSERT`: బహు-రురేడుల `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` సంకలన నియంత్రణ: `RETURNING` లేకపోవడం, నియంత్రణ లక్ష్యం లేకపోవడం, లేదా `RETURNING WITH` అలియాస్ విరోధం అన్నీ పార్స్ సమయంలో `42601`ను తిరిగి ఇస్తాయి; ఒక వైపు మాత్రమే పునర్వ్యవస్థీకరించినప్పుడు, రెండవ వైపునని మూలనిర్దేశిత `old`/`new`తో విరోధపడే స్పష్టమైన అలియాస్ కూడా తప్పును ఉత్పత్తి చేస్తుంది.
- `UPDATE`: `SET` కేటాయనం, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, జోన్ మూలం, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/మార్గం/`PROGRAM`, ప్రశ్న మూలం, మరియు అన్ని ఎంపిక రూపాలు.

DDL మరియు అధికారాలు:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, మరియు `org` వంటి సెషన్ పారామితులను `SET`/`SHOW`/`RESET` ద్వారా.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- గణ నిబంధనలు, టేబుల్ నిబంధనలు, ప్రధాన/బాహ్య కీలు, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL`తో కూడిన `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, మరియు గుర్తింపు గణాలు.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, అధాత్మిక ఇండెక్స్‌లు, మరియు ప్రాప్యత పద్ధతులతో `INDEX`, అలాగే `hnsw`/`ivfflat` కోసం `vector_l2_ops`, `vector_cosine_ops`, మరియు `vector_ip_ops` ఆపరేటర్ క్లాస్‌లు కూడా.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (గణ జాబితా మరియు `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: కనెక్షన్ స్ట్రింగ్, ప్రచురణ జాబితా, `REFRESH`, `ENABLE`/`DISABLE`, మరియు ఎంపికలు.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- రురేడు-స్థాయి భద్రత: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

నియంత్రణ మరియు నిర్ధారణలు:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN`తో `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, మరియు `FORMAT` ఎంపికలు, అలా
- సహాయక నిర్దేశాలు: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL వాక్యాలు వ్యక్తిగతంగా మోడల్‌లుగా చేయబడనివి (ఉదా., `REINDEX`) బ్రాకెట్-మ్యాచింగ్ పరిశీలనను దాటిన తర్వాత వాటి కీవర్డ్‌లు మరియు స్కోప్‌ను `Stmt::Generic`గా నిర్వహిస్తాయి; అపరిచిత పదం లేదా సంఖ్యతో ప్రారంభమయ్యే అవిధిమైన వాక్యాలు పొరపాట్లుగా తిరస్కరించబడతాయి.

walsender టెక్స్ట్ రెప్లికేషన్ ప్రొటోకాల్, SQL లెక్సర్‌ను దాటవేసే ప్రత్యేకమైన ఎంత్రి పాయింట్ ద్వారా పేర్స్ చేయబడుతుంది; ఇది `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, మరియు `START_REPLICATION`‌ను కవర్ చేస్తుంది.

## ఇంటర్‌ఫేస్‌లు

### ఎంత్రి పాయింట్‌లు

- `parse`: అనేక `;`-పంచబడిన వాక్యాలను పేర్స్ చేసి `Parsed` (ఒక `AstArena` మరియు టాప్-లెవల్ `StmtId`ల జాబితా)ను మీలుస్తుంది.
- `parse_with`: `ParseOpt` ప్రకారం అనేక వాక్యాలను పేర్స్ చేస్తుంది; రీకర్షన్ లోతాకు పరిమితిని తగ్గించవచ్చు.
- `parse_expression`: ఒకే ఒక ఎక్స్‌ప్రెషన్‌ను పేర్స్ చేసి అరీనా మరియు `ExprAstId`ను మీలుస్తుంది.
- `parse_expression_with`: `ParseOpt` ప్రకారం ఒకే ఒక ఎక్స్‌ప్రెషన్‌ను పేర్స్ చేస్తుంది.
- `parse_replication_cmd`: walsender రెప్లికేషన్ ఆధికరణను పేర్స్ చేసి `ReplicationCmd`ను మీలుస్తుంది.
- `Lexer`: `Token`లను ఒక్కొక్కటిగా వెదచల్లుతుంది.
- `lookup`: కాంపైల్-టైమ్ కీవర్డ్ టేబుల్‌ను శోధిస్తుంది.

### నోడ్ పూల్‌లు

- `AstArena`: ఒకే నోడ్ పూల్ మరియు సబ్-నోడ్ లింక్ పూల్; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ఇండెక్స్ హ్యాండుల్స్; `Span` బైట్ వ్యాప్తిని నమోదు చేస్తుంది.
- `NodeList`: కలిసిన సబ్-నోడ్ వ్యాప్తి; `list_slice` మరియు `list_iter`కు ఆలోకేషన్ అవసరం లేదు.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, మరియు `Generic`.

### సూత్రాలు

- `Expr`: కాలమ్ ముగ్గులు, లిటరల్స్, పరామితులు, యూనరీ/బైనరీ ఆపరేషన్లు, `IS`-క్రిందాన పూర్వార్థాలు, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, కాస్ట్స్, సబ్‌స్క్రిప్ట్లు, ఫీల్డ్ ఎంపిక, ఫంక్షన్ కాల్స్, `CASE`, అరేలు, రో కన్స్ట్రుక్టర్లు, సబ్‌క్వరీలు, `EXISTS`, `COLLATE`, `AT TIME ZONE`, మరియు `DEFAULT`.
- `TypeName`: క్వాలిఫైడ్ నేమ్స్, టైప్ మోడిఫైయర్లు, అరే డైమెన్షన్లు, మరియు పార్స్ చేయబడిన `SqlType`.

### డయగ్నోస్టిక్స్

- `Error`: క్యాటగరీ, మెసేజ్, లైన్, కాలమ్, మరియు బైట్ ఆఫ్‌సెట్; `sqlstate` `42601`, `54001`, లేదా `22025`ను తిరిగి ఇస్తుంది; `to_pg_diag` ఆన్‌లైన్ స్థానాన్ని కలిగి ఉంటుంది.
- నెస్టింగ్ లోతు `ParseOpt::max_depth`ను (డిఫాల్ట్ 192; జీరో విలువ సెట్ చేస్తే డిఫాల్ట్‌కు తిరిగి వస్తుంది) అతీక్రిస్తే, `stack depth limit exceeded` తిరిగి వస్తుంది.

## రీగ్రెషన్ గేట్

ఇంటిగ్రేషన్ పరీక్షలు `tool/pg_manifest.json` నుండి అన్ని Tier-1 సూట్‌లను లోడ్ చేస్తాయి మరియు `pg/src/test/regress/sql` లోని ప్రతి వ్యాఖ్యానాన్ని వ్యక్తిగతంగా విశ్లేషిస్తాయి.

`expected` లో ఎర్రర్లుగా గుర్తించబడిన ఋణాత్మక ఉదాహరణలు, మరియు సర్వర్‌కు ఎప్పుడూ పంపబడని ఫిక్స్చర్ ఫ్రాగ్‌మెంట్లు—ఉదాహరణకు, psql వేరియబుల్ విస్తరణలు (`:name`) మరియు `\p`/`\r` క్వెరీ-బఫర్ కమాండ్‌లు—మాత్రమే విస్మృతం చేయబడతాయి; మిగిలిన అన్ని Tier-1 వాక్యాలు సున్నా విఫలాలతో పార్స్ చేయబడాలి.
