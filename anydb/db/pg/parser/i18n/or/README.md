# anydb_parser

PostgreSQL 19 SQL ଫ୍ରଣ୍ଟଏଣ୍ଡ: ଏକକ-ପାସ୍ DFA ଟୋକନାଇଜର, ସମତଳ `AstArena` ଓ ରିକର୍ସିଭ୍ ଡିସେଣ୍ଟ ପାର୍ସର।

କଭର୍ କ୍ୱେରି, DML, DDL, ଅନୁମତି, ଟ୍ରାଞ୍ଜାକ୍ସନ୍, ଡାୟାଗ୍ନୋଷ୍ଟିକ୍ ଷ୍ଟେଟମେଣ୍ଟ, ମଲ୍ଟି-ଅର୍ଗାନାଇଜେସନ୍ ଏକ୍ସଟେନ୍ସନ୍ ଏବଂ ଲଜିକାଲ୍ ରେପ୍ଲିକେସନ୍ କମାଣ୍ଡକୁ ଅନ୍ତର୍ଭୁକ୍ତ କରେ; `i8` ରୁ `u128` ପର୍ଯ୍ୟନ୍ତ ସମ୍ପ୍ରସାରିତ ପୂର୍ଣ୍ଣାଙ୍କ ପ୍ରକାର ଏବଂ `$n` / `:name` ପାରାମିଟର୍‌କୁ ସମର୍ଥନ କରେ।

ଆଇଡେଣ୍ଟିଫାୟର୍ ଏବଂ ଲିଟେରାଲ୍‌ଗୁଡ଼ିକ ସିଧାସଳଖ ସୋର୍ସ କୋଡ୍‌ରୁ ବୋରୋ କରାଯାଏ; କୀୱାର୍ଡଗୁଡ଼ିକୁ କମ୍ପାଇଲ୍-ସମୟର `phf` ଟେବୁଲ୍ ମାଧ୍ୟମରେ ବର୍ଗୀକୃତ କରାଯାଏ। ଷ୍ଟେଟମେଣ୍ଟ, ଏକ୍ସପ୍ରେସନ୍ ଏବଂ କ୍ଲଜ୍ ନୋଡ୍‌ଗୁଡ଼ିକ ଏକ ସତତ ନୋଡ୍ ପୁଲ୍‌ରେ ରହେ, `StmtId`, `ExprAstId` ଓ `NodeList` ମାଧ୍ୟମରେ ଚିହ୍ନଟ ହୁଏ; କୌଣସି ଏକକ ନୋଡ୍‌କୁ `Box` କିମ୍ବା ନେଷ୍ଟଡ୍ `Vec` ଆବଣ୍ଟନ କରାଯାଏ ନାହିଁ।

## ବ୍ୟବହାର

କ୍ୱେରି ପାର୍ସ କରନ୍ତୁ ଏବଂ CTE ଓ ସେଟ୍ ଅପରେସନ୍ ଯାଞ୍ଚ କରନ୍ତୁ:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // ଏକ ରିକର୍ସିଭ୍ CTE ପାର୍ସ୍ କରିବା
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

DML ପାର୍ସ କରନ୍ତୁ ଏବଂ ସଂଘର୍ଷ ପରିଚାଳନା ଓ `RETURNING` ଯାଞ୍ଚ କରନ୍ତୁ:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // ବହୁ-ଲାଇନ୍ VALUES, ON CONFLICT ଏବଂ RETURNING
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

କେବଳ ଏକ୍ସପ୍ରେସନ୍ ପାର୍ସ କରିବାବେଳେ `parse_expression` ବ୍ୟବହାର କରନ୍ତୁ:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // ସମ୍ପ୍ରସାରିତ ପ୍ରକାର ଏବଂ ନାମିତ ପାରାମିଟର୍
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Statement Coverage

Queries ଓ data manipulation:

- `SELECT`: `WITH [RECURSIVE]`, ସେଟ୍ ଅପରେସନ୍, ଗ୍ରୁପ୍ ସେଟ୍, ୱିଣ୍ଡୋ, `ORDER BY`/`LIMIT`/`FETCH`, ରୋ-ଲକିଂ, `FROM` ଫଙ୍କସନ୍, `WITH ORDINALITY` ଏବଂ `ROWS FROM`।
- ଭେକ୍ଟର୍ ଅପରେଟର୍ `<->`, `<=`, `<#>`, `<+>` ସାଧାରଣ ଅପରେଟର୍ ପ୍ରାଥମିକତା ଅନୁସାରେ ପାର୍ସ ହୁଏ, ଏବଂ ଟାର୍ଗେଟ୍ କଲମ୍, `WHERE` ଓ `ORDER BY`ରେ ଦେଖାଯାଇପାରେ।
- `INSERT`: ବହୁ-ସତ୍ର `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`।
- PG 19 `DO SELECT` ସିଣ୍ଟାକ୍ସ ଗେଟିଂ: `RETURNING` ଅନୁପସ୍ଥିତି, ଆର୍ବିଟ୍ରେସନ୍ ଟାର୍ଗେଟ୍ ଅନୁପସ୍ଥିତି, କିମ୍ବା `RETURNING WITH` ଆଲିଆସ୍ ସଂଘର୍ଷ ଥିଲେ ପାର୍ସିଂ ପର୍ଯ୍ୟାୟରେ `42601` ଫେରାଇବ; କେବଳ ଗୋଟିଏ ପକ୍ଷକୁ ପୁନର୍ଲେଖନ କରାଗଲେ, ଅନ୍ୟ ପକ୍ଷର ଡିଫଲ୍ଟ `old`/`new` ସହ ସଂଘର୍ଷ କରୁଥିବା ସ୍ପଷ୍ଟ ଆଲିଆସ୍ ମଧ୍ୟ ତ୍ରୁଟି ସୃଷ୍ଟି କରିବ।
- `UPDATE`: `SET` assignment, `FROM`, `WHERE CURRENT OF`, `RETURNING`।
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`।
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, join source, `RETURNING`।
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/ପାଥ୍/`PROGRAM`, କ୍ୱେରି ଡାଟା ସୋର୍ସ ଏବଂ ସମସ୍ତ ଓପ୍ସନ୍ ରୂପ।

DDL ଏବଂ privileges:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, ଏବଂ `SET`/`SHOW`/`RESET` ମାଧ୍ୟମରେ ସେଟ୍ କରାଯାଇଥିବା ସେସନ୍ ପାରାମିଟର୍ (ଯେପରିକି `org`)।
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`।
- କଲମ୍ କନ୍‌ଷ୍ଟ୍ରେଣ୍ଟ, ଟେବୁଲ୍ କନ୍‌ଷ୍ଟ୍ରେଣ୍ଟ, ପ୍ରାଇମାରି/ଫରେନ୍ କୀ, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` ସହିତ `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, ଏବଂ ଆଇଡେଣ୍ଟିଟି କଲମ୍।
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` ସହିତ `INDEX`, ପାର୍ଶିଆଲ୍ ଇଣ୍ଡେକ୍ସ, ଏବଂ ଆକ୍ସେସ୍ ମେଥଡ୍ (ଯାହା `hnsw`/`ivfflat` ପାଇଁ `vector_l2_ops`, `vector_cosine_ops` ଏବଂ `vector_ip_ops` ଅପରେଟର୍ କ୍ଲାସ୍‌କୁ ଅନ୍ତର୍ଭୁକ୍ତ କରେ)।
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (କଲମ୍ ତାଲିକା ଓ `WHERE`), ଏବଂ `FOR TABLES IN SCHEMA`।
- `CREATE/ALTER/DROP SUBSCRIPTION`: କନେକ୍ସନ୍ ଷ୍ଟ୍ରିଙ୍ଗ୍, ପବ୍ଲିକେସନ୍ ତାଲିକା, `REFRESH`, `ENABLE`/`DISABLE`, ଏବଂ ଓପ୍ସନ୍।
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`।
- Row-level security: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`।
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`।

Control ଏବଂ diagnostics:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`।
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`।
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ଏବଂ `FORMAT` ଓପ୍ସନ୍‌ସହିତ `EXPLAIN`, ଏବଂ `DO $$ ... $$`।
- ଉପଯୋଗୀ ଷ୍ଟେଟମେଣ୍ଟ: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`।

ପୃଥକ ଭାବେ ମଡେଲ୍ କରାଯାଇନଥିବା PostgreSQL ଷ୍ଟେଟମେଣ୍ଟଗୁଡ଼ିକ (ଯେପରିକି `REINDEX`) ବ୍ରାକେଟ୍ ମ୍ୟାଚିଂ ଯାଞ୍ଚ ପରେ ସେମାନଙ୍କ କୀୱାର୍ଡ ଏବଂ ସ୍କୋପ୍ ସହିତ `Stmt::Generic` ଭାବେ ରହେ; ଅଜଣା ଶବ୍ଦ କିମ୍ବା ସଂଖ୍ୟାରେ ଆରମ୍ଭ ହେଉଥିବା ଅବୈଧ ଷ୍ଟେଟମେଣ୍ଟକୁ ତ୍ରୁଟି ଭାବେ ପ୍ରତ୍ୟାଖ୍ୟାନ କରାଯିବ।

walsender ଟେକ୍ସଟ୍ ରେପ୍ଲିକେସନ୍ ପ୍ରୋଟୋକଲ୍ ଏକ ସ୍ୱତନ୍ତ୍ର ଏଣ୍ଟ୍ରି ପଏଣ୍ଟ ମାଧ୍ୟମରେ ପାର୍ସ ହୁଏ, ଯାହା SQL ଲେକ୍ସିକାଲ୍ ଆନାଲାଇଜର୍‌କୁ ବାଇପାସ୍ କରେ ଏବଂ `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ଓ `START_REPLICATION`କୁ ଅନ୍ତର୍ଭୁକ୍ତ କରେ।

## Interface ଗୁଡ଼ିକ

### ଏଣ୍ଟ୍ରି ପଏଣ୍ଟ

- `parse`: `;` ଦ୍ୱାରା ପୃଥକ କରାଯାଇଥିବା ଏକାଧିକ ଷ୍ଟେଟମେଣ୍ଟ ପାର୍ସ କରେ ଏବଂ ଏକ `Parsed` (ଏକ `AstArena` ଓ ଟପ୍-ଲେଭେଲ୍ `StmtId` ତାଲିକା ସହିତ) ଫେରାଇବ।
- `parse_with`: `ParseOpt` ଅନୁସାରେ ଏକାଧିକ ଷ୍ଟେଟମେଣ୍ଟ ପାର୍ସ କରେ; ଏହା ରିକର୍ସନ୍ ଗଭୀରତା ସୀମାକୁ କମାଇପାରେ।
- `parse_expression`: ଏକକ ଏକ୍ସପ୍ରେସନ୍ ପାର୍ସ କରେ ଏବଂ ଏକ arena ଓ ଏକ `ExprAstId` ଫେରାଇବ।
- `parse_expression_with`: `ParseOpt` ଅନୁସାରେ ଏକକ ଏକ୍ସପ୍ରେସନ୍ ପାର୍ସ କରେ।
- `parse_replication_cmd`: walsender ରେପ୍ଲିକେସନ୍ କମାଣ୍ଡ ପାର୍ସ କରେ ଏବଂ ଏକ `ReplicationCmd` ଫେରାଇବ।
- `Lexer`: ଗୋଟିଏ ଗୋଟିଏ `Token` ଆଉଟ୍ପୁଟ୍ କରେ।
- `lookup`: compile-time keyword table ରୁ query କରେ।

### Node pool ଗୁଡ଼ିକ

- `AstArena`: ଏକକ ନୋଡ୍ ପୁଲ୍ ଏବଂ ସବ୍‌ନୋଡ୍ ଲିଙ୍କ୍ ପୁଲ୍; `push`, `push_expr`, `push_stmt`, `push_list` ମେଥଡ୍ ଯୋଗାଏ।
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ଇଣ୍ଡେକ୍ସ ହ୍ୟାଣ୍ଡଲ୍; `Span` ବାଇଟ୍ ପରିସର ରେକର୍ଡ କରେ।
- `NodeList`: ସତତ ସବ୍‌ନୋଡ୍ ପରିସର; `list_slice` ଏବଂ `list_iter`କୁ ମେମୋରି ଆବଣ୍ଟନର ଆବଶ୍ୟକତା ନାହିଁ।
- `Stmt`:`Select`、`Insert`、`Update`、`Delete`、`Merge`、`Copy`、`Create`、`Alter`、`Drop`、`Grant`、`Truncate`、`Comment`、`Transaction`、`Prepare`、`Execute`、`Deallocate`、`Set`、`Show`、`Reset`、`Explain`、`Do`、`UseOrg`、`Vacuum`、`Analyze`、`Call`、`RefreshMaterializedView`、`Unlisten`、`Discard`、`Listen`、`Notify` ଏବଂ `Generic`।

### Expression ଗୁଡ଼ିକ

- `Expr`:କଲମ୍ ସନ୍ଦର୍ଭ, ଲିଟେରାଲ୍, ପାରାମିଟର୍, ଏକାରୀ/ଦ୍ୱିଆରୀ ଅପରେସନ୍, `IS` ପରିବାର ପ୍ରେଡିକେଟ୍, `BETWEEN`、`IN`、`LIKE`、`SIMILAR TO`、`OVERLAPS`、ଟାଇପ୍ କନଭର୍ସନ୍, ଇଣ୍ଡେକ୍ସ, ଫିଲ୍ଡ ସିଲେକ୍ସନ୍, ଫଙ୍କସନ୍ କଲ୍, `CASE`、ଆରେ, ରୋ କଣ୍ଷ୍ଟ୍ରକ୍ଟର୍, ସବକ୍ୱେରି, `EXISTS`、`COLLATE`、`AT TIME ZONE` ଏବଂ `DEFAULT`।
- `TypeName`:କ୍ୱାଲିଫାଏଡ୍ ନାମ, ଟାଇପ୍ ମଡିଫାୟର୍, ଆରେ ଡାଇମେନ୍ସନ୍ ଏବଂ ପାର୍ସ କରାଯାଇଥିବା `SqlType`।

### ଡାଇଗ୍ନୋଷ୍ଟିକ୍ସ

- `Error`:ଶ୍ରେଣୀ, ସନ୍ଦେଶ, ଲାଇନ୍ ନମ୍ବର, କଲମ୍ ନମ୍ବର ଏବଂ ବାଇଟ୍ ଅଫସେଟ୍; `sqlstate` `42601`, `54001` କିମ୍ବା `22025` ଫେରାଏ; `to_pg_diag` ରେ ସ୍ଥାନ ସୂଚନା ଆହୁଛି।
- ନେଷ୍ଟିଂ ଗଭୀରତା `ParseOpt::max_depth`(ଡିଫଲ୍ଟ ମୂଲ୍ୟ 192; ଶୂନ୍ୟ ମୂଲ୍ୟ ଡିଫଲ୍ଟକୁ ପୁନଃସ୍ଥାପନ କରେ)କୁ ଅତିକ୍ରମ କଲେ, `stack depth limit exceeded` ଫେରାଯାଏ।

## ରିଗ୍ରେସନ୍ ଗେଟ୍

ଇଣ୍ଟିଗ୍ରେସନ୍ ଟେଷ୍ଟ `tool/pg_manifest.json` ରୁ ସମସ୍ତ ପ୍ରଥମ-ସ୍ତରୀୟ ଟେଷ୍ଟ ସୁଇଟ୍ ଲୋଡ୍ କରେ ଏବଂ `pg/src/test/regress/sql` ର ପ୍ରତ୍ୟେକ ଷ୍ଟେଟମେଣ୍ଟକୁ କ୍ରମେ ପାର୍ସ କରେ।

କେବଳ `expected` ରେ ତ୍ରୁଟି ଭାବେ ଚିହ୍ନିତ ନେଗେଟିଭ୍ ଉଦାହରଣ ଏବଂ ସର୍ଭର୍‌କୁ କେବେବି ପଠାଯାଉନଥିବା ଫିକ୍ଚର୍ ଖଣ୍ଡ(ଯେପରି psql ଭେରିଏବଲ୍ ଏକ୍ସପାନ୍ସନ୍(`:name`) ଏବଂ `\p`/`\r` କ୍ୱେରି ବଫର୍ କମାଣ୍ଡ)କୁ ସ୍କିପ୍ କରାଯାଏ; ଅବଶିଷ୍ଟ ସମସ୍ତ ପ୍ରଥମ-ସ୍ତରୀୟ ଷ୍ଟେଟମେଣ୍ଟ ପାର୍ସିଂରେ ପାସ୍ ହେବା ଆବଶ୍ୟକ, ଶୂନ୍ୟ ଫେଲ୍।
