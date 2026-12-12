# anydb_parser

PostgreSQL 19 SQL ఫ్రంటెండ్: ఒకే స్కాన్‌లో DFA టోకెనైజర్, ఫ్లాట్ `AstArena` మరియు రికర్సివ్-డిసెంట్ పార్సర్.

క్వెరీలు, DML, DDL, అనుమతులు, ట్రాన్సాక్షన్లు, డయాగ్నోస్టిక్ స్టేట్‌మెంట్లు, మల్టీటెనెంట్ ఎక్స్‌టెన్షన్‌లు మరియు లాజికల్ రెప్లికేషన్ కమాండ్‌లను కవర్ చేస్తుంది; అలాగే `i8`..`u128` ఎక్స్‌టెన్డెడ్ పూర్ణాంక రకాలు, `$n` మరియు `:name` పారామీటర్లను అందిస్తుంది.

ఐడెంటిఫైయర్లు మరియు లిటరల్‌లను నేరుగా సోర్స్ కోడ్ నుండి బోరో చేస్తుంది; కీవర్డ్‌లను కంపైల్-టైమ్ `phf` టేబుల్ ద్వారా వర్గీకరిస్తుంది; స్టేట్‌మెంట్, ఎక్స్‌ప్రెషన్ మరియు క్లాజ్ నోడ్‌లను నిరంతర నోడ్ పూల్‌లో నిల్వ చేసి, `StmtId`, `ExprAstId` మరియు `NodeList` ద్వారా అడ్రెస్ చేస్తుంది; ఏకైక నోడ్ కూడా `Box` లేదా నెస్టెడ్ `Vec`ను సృష్టించదు.

## ఉపయోగం

క్వెరీని పార్స్ చేసి CTE మరియు సెట్ ఆపరేషన్‌లను తనిఖీ చేయడం:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // రికర్సివ్ CTEను పార్స్ చేయడం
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

DMLను పార్స్ చేసి కన్ఫ్లిక్ట్ హ్యాండ్లింగ్ మరియు `RETURNING`ను తనిఖీ చేయడం:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // మల్టీ-రో `VALUES`, `ON CONFLICT` మరియు `RETURNING`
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

ఎక్స్‌ప్రెషన్‌లను మాత్రమే పార్స్ చేయాల్సినప్పుడు `parse_expression`ను ఉపయోగించండి:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // ఎక్స్‌టెన్డెడ్ రకాలు మరియు నామకరణ పారామీటర్లు
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## స్టేట్‌మెంట్ కవరేజ్

క్వెరీలు మరియు డేటా మానిప్యులేషన్:

- `SELECT`: `WITH [RECURSIVE]`, సెట్ ఆపరేషన్‌లు, గ్రూపింగ్ సెట్‌లు, విండో, `ORDER BY`/`LIMIT`/`FETCH`, రో లాక్‌లు, `FROM` ఫంక్షన్‌లు, `WITH ORDINALITY` మరియు `ROWS FROM`.
- వెక్టర్ ఆపరేటర్లు `<->`, `<=>`, `<#>`, `<+>` సాధారణ ఆపరేటర్ ప్రయారిటీ ప్రకారం పార్స్ చేయబడతాయి; వాటిని టార్గెట్ కాలమ్‌లు, `WHERE` మరియు `ORDER BY`లో ఉపయోగించవచ్చు.
- `INSERT`: మల్టీ-రో `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` సింటాక్స్ గేట్‌కింగ్: `RETURNING` లేకపోవడం, అర్బిట్రేషన్ టార్గెట్ లేకపోవడం లేదా `RETURNING WITH` అలియాస్ ఘర్షణ ఉన్నప్పుడు పార్సింగ్ దశలోనే `42601` తిరిగి ఇస్తుంది; ఒక వైపున మాత్రమే రీరైట్ చేసినప్పుడు, ఎక్స్‌ప్లిసిట్ అలియాస్ మరియు మరో వైపు డిఫాల్ట్ `old`/`new` పేరు ఘర్షించితే అదే విధంగా తప్పు వస్తుంది.
- `UPDATE`: `SET` అసైన్‌మెంట్‌లు, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, జాయిన్ సోర్స్, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/పాత్/`PROGRAM`, క్వెరీ సోర్స్ మరియు అన్ని ఆప్షన్ రూపాలు.

DDL మరియు అనుమతులు:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, అలాగే `SET`/`SHOW`/`RESET`లోని `tenant` వంటి సెషన్ పారామీటర్లు.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- కాలమ్ కన్స్ట్రెయింట్‌లు, టేబుల్ కన్స్ట్రెయింట్‌లు, ప్రైమరీ మరియు ఫారెన్ కీలు, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)`లోని `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, ఐడెంటిటీ కాలమ్‌లు.
- `INDEX`లోని `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, పార్షియల్ ఇండెక్స్‌లు మరియు యాక్సెస్ మెథడ్‌లు; వీటిలో `hnsw`/`ivfflat` యొక్క `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` ఆపరేటర్ క్లాస్‌లు కూడా ఉన్నాయి.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (కాలమ్ జాబితా మరియు `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: కనెక్షన్ స్ట్రింగ్, పబ్లికేషన్ జాబితా, `REFRESH`, `ENABLE`/`DISABLE` మరియు ఆప్షన్‌లు.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- రో-లెవెల్ సెక్యూరిటీ: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

నియంత్రణ మరియు డయాగ్నోస్టిక్స్:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN`లోని `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` మరియు `FORMAT` ఆప్షన్‌లు; అలాగే `DO $$ ... $$`.
- స్ట్రక్చర్డ్ టూల్ స్టేట్‌మెంట్‌లు: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

వ్యక్తిగతంగా మోడల్ చేయని PostgreSQL స్టేట్‌మెంట్‌లు (ఉదా. `REINDEX`) కోషల పేరింగ్ ధృవీకరణ దాటిన తర్వాత `Stmt::Generic` ద్వారా కీవర్డ్‌లు మరియు పరిధిని నిల్వ చేస్తాయి; తెలియని పదాలు లేదా సంఖ్యలతో ప్రారంభమయ్యే అక్రమ స్టేట్‌మెంట్‌లు నేరుగా తప్పును పేర్కొంటాయి.

walsender రిప్లికేషన్ టెక్స్ట్ ప్రోటోకాల్‌ను స్వతంత్ర ఎంట్రీ పాయింట్ ద్వారా పార్స్ చేస్తారు; అది SQL లెక్సికల్ అనలైజర్‌ను ఉపయోగించకుండా `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` మరియు `START_REPLICATION`‌లను కవర్ చేస్తుంది.

## ఇంటర్‌ఫేస్‌లు

### ఎంట్రీలు

- `parse`: `;` ద్వారా వేరు చేయబడిన అనేక స్టేట్‌మెంట్‌లను పార్స్ చేసి, `Parsed` (`AstArena` మరియు టాప్-లెవల్ `StmtId` జాబితా)ను తిరిగి ఇస్తుంది.
- `parse_with`: `ParseOpt` ప్రకారం అనేక స్టేట్‌మెంట్‌లను పార్స్ చేసి, రికర్షన్ డీప్త్ ఉపరితనాన్ని తగ్గించవచ్చు.
- `parse_expression`: ఒకే ఎక్స్‌ప్రెషన్‌ను పార్స్ చేసి, arena మరియు `ExprAstId`ను తిరిగి ఇస్తుంది.
- `parse_expression_with`: `ParseOpt` ప్రకారం ఒకే ఎక్స్‌ప్రెషన్‌ను పార్స్ చేస్తుంది.
- `parse_replication_cmd`: ఒక walsender రిప్లికేషన్ కమాండ్‌ను పార్స్ చేసి, `ReplicationCmd`ను తిరిగి ఇస్తుంది.
- `Lexer`: ఒక్కొక్క `Token`ను ఉత్పత్తి చేస్తుంది.
- `lookup`: కంపైల్-టైమ్ కీవర్డ్ టేబుల్‌ను పరిశీలించడం.

### నోడ్ పూల్‌లు

- `AstArena`: ఒకే నోడ్ పూల్ మరియు సబ్‌నోడ్ లింక్ పూల్; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ఇండెక్స్ హ్యాండ్లర్లు; `Span` బైట్ పరిధిని నమోదు చేస్తుంది.
- `NodeList`: సమేకీకృత సబ్‌నోడ్ పరిధి; `list_slice`, `list_iter`కు మెమొరీ అలాటేషన్ అవసరం లేదు.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` మరియు `Generic`.

### ఎక్స్‌ప్రెషన్‌లు

- `Expr`: కాలమ్ రిఫరెన్స్‌లు, లిటరల్‌లు, పారామీటర్లు, యూనరీ/బైనరీ ఆపరేషన్‌లు, `IS` సీరీస్ ప్రెడికేట్‌లు, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, టైప్‌కాస్టింగ్, సబ్‌స్క్రిప్ట్, ఫీల్డ్ ఎంపిక, ఫంక్షన్ కాల్‌లు, `CASE`, అరేలు, ట్యుప్ల్ నిర్మాణం, సబ్‌క్వెరీలు, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: క్వాలిఫైడ్ నేమ్‌లు, టైప్ మోడిఫైయర్లు, అరే డైమెన్షన్లు మరియు పార్స్ చేసిన తర్వాత `SqlType`.

### డయాగ్నోస్టిక్స్

- `Error`: క్యాటగరీ, సందేశం, లైన్, కాలమ్ మరియు బైట్ ఆఫ్‌సెట్; `sqlstate` `42601`, `54001` లేదా `22025`ను తిరిగి ఇస్తుంది, `to_pg_diag` స్థానాన్ని అందిస్తుంది.
- నెస్టింగ్ డీప్త్ `ParseOpt::max_depth` (డిఫాల్ట్ 192, సున్నా విలువ డిఫాల్ట్‌కు తిరిగి వస్తుంది)ను దాటినప్పుడు `stack depth limit exceeded` తిరిగి ఇవ్వబడుతుంది.

## రిగ్రెషన్ గేట్

ఇంటిగ్రేషన్ టెస్టులు `tool/pg_manifest.json`లోని అన్ని Tier-1 సూట్‌లను చదివి, `pg/src/test/regress/sql`లోని ప్రతి స్టేట్‌మెంట్‌ను వ్యక్తిగతంగా పార్స్ చేస్తాయి.

`expected` ఎర్రర్‌గా గుర్తించబడిన నెగటివ్ కేసులు, అలాగే psql వేరియబుల్ ఎక్స్‌పాన్షన్ (`:name`) మరియు `\p`/`\r` క్వెరీ బఫర్ వంటి సర్వర్‌కు పంపబడని ఫిక్చర్ పార్ట్‌లను మాత్రమే స్కిప్ చేస్తాయి; మిగిలిన అన్ని Tier-1 స్టేట్‌మెంట్‌లకు పార్సింగ్ విఫలతలు సున్నా.
