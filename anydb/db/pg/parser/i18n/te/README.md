# anydb_parser

PostgreSQL 19 SQL ఫ్రంటెండ్: సింగిల్-పాస్ DFA లెక్సికల్ అనలైజర్, ఫ్లాట్ `AstArena` మరియు రికర్సివ్-డిసెంట్ పార్సర్.

క్వెరీలు, DML, DDL, అనుమతులు, ట్రాన్సాక్షన్లు, డయాగ్నోస్టిక్ స్టేట్‌మెంట్లు, మల్టీ-ఆర్గనైజేషన్ విస్తరణలు మరియు లాజికల్ రెప్లికేషన్ కమాండ్‌లను కవర్ చేస్తుంది; `i8` నుండి `u128` వరకు విస్తరిత పూర్ణాంక టైప్‌లతోపాటు `$n` / `:name` పారామీటర్లకు మద్దతు ఇస్తుంది.

ఐడెంటిఫైయర్లు మరియు లిటరల్‌లు నేరుగా సోర్స్ కోడ్ నుండి అరువు చేస్తాయి; కీవర్డ్‌లను కంపైల్-టైమ్ `phf` టేబుల్ ద్వారా వర్గీకరిస్తారు. స్టేట్‌మెంట్, ఎక్స్‌ప్రెషన్ మరియు క్లాజ్ నోడ్‌లు ఒక సాంద్రమైన నోడ్ పూల్‌లో ఉంటాయి; వీటిని `StmtId`, `ExprAstId` మరియు `NodeList` ద్వారా అడ్రెస్ చేస్తారు; ఏకైక నోడ్‌కు `Box` లేదా నెస్ట్ చేసిన `Vec` కేటాయించబడదు.

## ఉపయోగం

క్వెరీని పార్స్ చేసి CTE మరియు సెట్ ఆపరేషన్‌లను తనిఖీ చేయడం:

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

DMLని పార్స్ చేసి కన్ఫ్లిక్ట్ హ్యాండ్లింగ్ మరియు `RETURNING`ను తనిఖీ చేయడం:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // మల్టీ-లైన్ VALUES, ON CONFLICT మరియు RETURNING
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

ఎక్స్‌ప్రెషన్‌ను మాత్రమే పార్స్ చేయడానికి `parse_expression`ను ఉపయోగించండి:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // విస్తరిత టైప్‌లు మరియు నామిత పారామీటర్లు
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

- `SELECT`: `WITH [RECURSIVE]`, సెట్ ఆపరేషన్‌లు, గ్రూప్ సెట్‌లు, విండోలు, `ORDER BY`/`LIMIT`/`FETCH`, రో లాకింగ్, `FROM` ఫంక్షన్‌లు, `WITH ORDINALITY` మరియు `ROWS FROM`.
- వెక్టర్ ఆపరేటర్లు `<->`, `<=>`, `<#>`, `<+>` సాధారణ ఆపరేటర్ ప్రియారిటీ ప్రకారం పార్స్ చేయబడతాయి; వీటిని టార్గెట్ కాలమ్‌లు, `WHERE` మరియు `ORDER BY`లో ఉపయోగించవచ్చు.
- `INSERT`: బహు-రురేడుల `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` సింటాక్స్ గేటింగ్: `RETURNING` లేకపోవడం, ఆర్బిట్రేషన్ టార్గెట్ లేకపోవడం లేదా `RETURNING WITH` అలియాస్ కన్ఫ్లిక్ట్ ఉన్నప్పుడు, పార్సింగ్ దశలో `42601` తిరిగి ఇవ్వబడుతుంది; ఒక వైపున మాత్రమే రీరైట్ చేసినప్పుడు, మరో వైపు డిఫాల్ట్ `old`/`new`తో కన్ఫ్లిక్ట్ అయ్యే స్పష్టమైన అలియాస్ కూడా దోషాన్ని ట్రిగ్గర్ చేస్తుంది.
- `UPDATE`: `SET` కేటాయనం, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, జోన్ మూలం, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/పాత్/`PROGRAM`, క్వెరీ డేటా సోర్స్‌లు మరియు అన్ని ఆప్షన్ రూపాలు.

DDL మరియు అధికారాలు:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, అలాగే `SET`/`SHOW`/`RESET` ద్వారా సెట్ చేసే సెషన్ పారామీటర్లు (ఉదా. `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- కాలమ్ కన్స్ట్రెయింట్‌లు, టేబుల్ కన్స్ట్రెయింట్‌లు, ప్రైమరీ/ఫారెయిన్ కీలు, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL`తో కూడిన `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, అలాగే ఐడెంటిటీ కాలమ్‌లు.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE`తో కూడిన `INDEX`, పార్షియల్ ఇండెక్స్‌లు మరియు యాక్సెస్ మెథడ్‌లు (`hnsw`/`ivfflat` యొక్క `vector_l2_ops`, `vector_cosine_ops` మరియు `vector_ip_ops` ఆపరేటర్ క్లాస్‌లతో సహా).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (కాలమ్ జాబితా మరియు `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: కనెక్షన్ స్ట్రింగ్, పబ్లికేషన్ జాబితా, `REFRESH`, `ENABLE`/`DISABLE` మరియు ఆప్షన్‌లు.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- రురేడు-స్థాయి భద్రత: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

నియంత్రణ మరియు నిర్ధారణలు:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` మరియు `FORMAT` ఆప్షన్‌లతో కూడిన `EXPLAIN`, అలాగే `DO $$ ... $$`.
- ఉపయోగకరమైన స్టేట్‌మెంట్‌లు: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

వేరుగా మోడల్ చేయని PostgreSQL స్టేట్‌మెంట్‌లు (ఉదా. `REINDEX`) బ్రాకెట్ మ్యాచింగ్ ధృవీకరణను పూర్తి చేసిన తరువాత, వాటి కీవర్డ్ మరియు స్కోప్‌ను `Stmt::Generic`గా నిలుపుకుంటాయి; తెలియని పదం లేదా సంఖ్యతో ప్రారంభమయ్యే అమాన్యమైన స్టేట్‌మెంట్‌లు దోషంగా తిరస్కరించబడతాయి.

walsender టెక్స్ట్ రెప్లికేషన్ ప్రోటోకాల్‌ను ప్రత్యేక ఎంట్రీ పాయింట్ ద్వారా పార్స్ చేస్తారు; ఈ ఎంట్రీ పాయింట్ SQL లెక్సికల్ అనలైజర్‌ను బైపాస్ చేసి `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` మరియు `START_REPLICATION`లను కవర్ చేస్తుంది.

## ఇంటర్‌ఫేస్‌లు

### ఎంట్రీ పాయింట్‌లు

- `parse`: `;` ద్వారా వేరుచేయబడిన అనేక స్టేట్‌మెంట్‌లను పార్స్ చేసి, ఒక `Parsed` (ఒక `AstArena` మరియు టాప్-లెవల్ `StmtId` జాబితాతో కూడినది)ని తిరిగి ఇస్తుంది.
- `parse_with`: `ParseOpt` ప్రకారం అనేక స్టేట్‌మెంట్‌లను పార్స్ చేస్తుంది; రికర్సివ్ డెప్త్ పరిమితిని తగ్గించవచ్చు.
- `parse_expression`: ఒకే ఎక్స్‌ప్రెషన్‌ను పార్స్ చేసి, arena మరియు ఒక `ExprAstId`ని తిరిగి ఇస్తుంది.
- `parse_expression_with`: `ParseOpt` ప్రకారం ఒకే ఎక్స్‌ప్రెషన్‌ను పార్స్ చేస్తుంది.
- `parse_replication_cmd`: walsender రెప్లికేషన్ కమాండ్‌ను పార్స్ చేసి, ఒక `ReplicationCmd`ని తిరిగి ఇస్తుంది.
- `Lexer`: ఒక్కొక్కటిగా `Token`లను అవుట్‌పుట్ చేస్తుంది.
- `lookup`: కాంపైల్-టైమ్ కీవర్డ్ టేబుల్‌ను శోధిస్తుంది.

### నోడ్ పూల్‌లు

- `AstArena`: ఒకే నోడ్ పూల్ మరియు సబ్‌నోడ్ లింక్ పూల్; `push`, `push_expr`, `push_stmt`, `push_list` మెథడ్‌లను అందిస్తుంది.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ఇండెక్స్ హ్యాండిల్‌లు; `Span` బైట్ పరిధిని నమోదు చేస్తుంది.
- `NodeList`: సాంద్రమైన సబ్‌నోడ్ పరిధి; `list_slice` మరియు `list_iter`కు మెమరీ అల్లోకేషన్ అవసరం లేదు.
- `Stmt`：`Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` మరియు `Generic`.

### సూత్రాలు

- `Expr`：కాలమ్ రెఫరెన్స్‌లు, లిటరల్‌లు, పారామీటర్‌లు, యూనరీ/బైనరీ ఆపరేషన్‌లు, `IS` ఫ్యామిలీ ప్రెడికేట్‌లు, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, టైప్ కన్వర్షన్, ఇండెక్సింగ్, ఫీల్డ్ సెలెక్షన్, ఫంక్షన్ కాల్‌లు, `CASE`, అర్రేలు, ట్యూపుల్ కన్‌స్ట్రక్టర్, సబ్‌క్వెరీలు, `EXISTS`, `COLLATE`, `AT TIME ZONE` మరియు `DEFAULT`.
- `TypeName`：క్వాలిఫైడ్ నేమ్, టైప్ మోడిఫైయర్‌లు, అర్రే డైమెన్షన్‌లు మరియు పార్స్ చేసిన `SqlType`.

### డయగ్నోస్టిక్స్

- `Error`：కేటగరీ, మెసేజ్, లైన్ నంబర్, కాలమ్ నంబర్ మరియు బైట్ ఆఫ్‌సెట్; `sqlstate` `42601`, `54001` లేదా `22025`ను రిటర్న్ చేస్తుంది; `to_pg_diag`లో పొజిషన్ ఇన్ఫర్మేషన్ ఉంటుంది.
- నెస్టెడ్ డెప్త్ `ParseOpt::max_depth` (డిఫాల్ట్ విలువ 192; శూన్యం డిఫాల్ట్‌ను రీస్టోర్ చేస్తుంది)ను దాటినట్లయితే, `stack depth limit exceeded` రిటర్న్ అవుతుంది.

## రిగ్రెషన్ గేట్‌కింగ్

ఇంటిగ్రేషన్ టెస్ట్‌లు `tool/pg_manifest.json` నుండి అన్ని ఫస్ట్-లెవల్ టెస్ట్ సూట్‌లను లోడ్ చేసి, `pg/src/test/regress/sql`లోని ప్రతి స్టేట్‌మెంట్‌ను వరుసగా పార్స్ చేస్తాయి.

`expected`లో ఎర్రర్‌గా మార్క్ చేయబడిన నెగటివ్ కేసులు, అలాగే ఎప్పటికీ సర్వర్‌కు పంపబడని ఫిక్స్చర్ ఫ్రాగ్మెంట్‌లు (ఉదా: psql వేరియబుల్ ఎక్స్‌పాన్షన్ (`:name`), `\p`/`\r` క్వెరీ బఫర్ కమాండ్‌లు) మాత్రమే స్కిప్ చేయబడతాయి; మిగిలిన అన్ని ఫస్ట్-లెవల్ స్టేట్‌మెంట్‌లు విజయవంతంగా పార్స్ అవ్వాలి, సున్నా ఫెయిల్యూర్.
