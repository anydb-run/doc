# anydb_parser

PostgreSQL 19 SQL ଫ୍ରଣ୍ଟଏଣ୍ଡ: ଏକକ ସ୍କାନ DFA ଟୋକନାଇଜର, ସମତଳ `AstArena` ଓ ରିକର୍ସିଭ୍ ଡିସେଣ୍ଡ ପାର୍ସର।

କ୍ୱେରି, DML, DDL, ଅନୁମତି, ଟ୍ରାଞ୍ଜାକ୍ସନ୍, ଡାୟାଗ୍ନୋଷ୍ଟିକ୍ ଷ୍ଟେଟମେଣ୍ଟ, ମଲ୍ଟି-ଟେନାଣ୍ଟ ସମ୍ପ୍ରସାରଣ ଓ ଲଜିକାଲ୍ ରେପ୍ଲିକେସନ୍ କମାଣ୍ଡକୁ ସମର୍ଥନ କରେ; ଏହା `i8`..`u128` ସମ୍ପ୍ରସାରିତ ପୂର୍ଣ୍ଣାଙ୍କ ପ୍ରକାର, `$n` ଓ `:name` ପାରାମିଟର ମଧ୍ୟ ଯୋଗାଏ।

ପରିଚାୟକ ଓ ଲିଟେରାଲ୍ ସିଧାସଳଖ ସୋର୍ସ କୋଡ୍‌ରୁ ଋଣ ନିଏ, କୀୱାର୍ଡଗୁଡ଼ିକୁ କମ୍ପାଇଲ୍ ସମୟର `phf` ଟେବୁଲ୍ ମାଧ୍ୟମରେ ବର୍ଗୀକୃତ କରାଯାଏ; ଷ୍ଟେଟମେଣ୍ଟ, ଏକ୍ସପ୍ରେସନ୍ ଓ କ୍ଲଜ୍ ନୋଡ୍‌ଗୁଡ଼ିକ ଏକ ସତତ ନୋଡ୍ ପୁଲ୍‌ରେ ସଂରକ୍ଷିତ ହୁଏ ଏବଂ `StmtId`, `ExprAstId` ଓ `NodeList` ଦ୍ୱାରା ଠିକଣା କରାଯାଏ—କୌଣସି ଏକକ ନୋଡ୍ `Box` କିମ୍ବା ନେଷ୍ଟ୍ `Vec` ସୃଷ୍ଟି କରେ ନାହିଁ।

## ବ୍ୟବହାର

କ୍ୱେରିକୁ ପାର୍ସ କରି CTE ଓ ସେଟ୍ ଅପରେସନ୍ ଯାଞ୍ଚ କରନ୍ତୁ:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // ରିକର୍ସିଭ୍ CTE ପାର୍ସ କରନ୍ତୁ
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

DML ପାର୍ସ କରି ସଂଘର୍ଷ ପରିଚାଳନା ଓ `RETURNING` ଯାଞ୍ଚ କରନ୍ତୁ:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // ବହୁ-ରୋ VALUES, ON CONFLICT ଓ RETURNING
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
  // ସମ୍ପ୍ରସାରିତ ପ୍ରକାର ଓ ନାମିତ ପାରାମିଟର
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## ଷ୍ଟେଟମେଣ୍ଟ ସମର୍ଥନ

କ୍ୱେରି ଓ ଡାଟା ପରିଚାଳନା:

- `SELECT`: `WITH [RECURSIVE]`, ସେଟ୍ ଅପରେସନ୍, ଗ୍ରୁପ୍ ସେଟ୍, ୱିଣ୍ଡୋ, `ORDER BY`/`LIMIT`/`FETCH`, ରୋ-ଲକ୍, `FROM` ଫଙ୍କସନ୍, `WITH ORDINALITY` ଓ `ROWS FROM`।
- ଭେକ୍ଟର ଅପରେଟର `<->`, `<=>`, `<#>` ଓ `<+>`କୁ ସାଧାରଣ ଅପରେଟର ପ୍ରାଥମିକତା ଅନୁସାରେ ପାର୍ସ କରାଯାଏ ଏବଂ ଏଗୁଡ଼ିକ ଲକ୍ଷ୍ୟ କଲମ୍, `WHERE` ଓ `ORDER BY`ରେ ବ୍ୟବହାର କରାଯାଇପାରେ।
- `INSERT`: ବହୁ-ରୋ `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`।
- PG 19 `DO SELECT` ସିଣ୍ଟାକ୍ସ ଯାଞ୍ଚ: `RETURNING` ଅନୁପସ୍ଥିତି, ନିଷ୍ପତ୍ତି ଲକ୍ଷ୍ୟ ଅନୁପସ୍ଥିତି କିମ୍ବା `RETURNING WITH` ଆଲିଆସ୍‌ର ସଂଘର୍ଷ ଥିଲେ ପାର୍ସିଂ ସମୟରେ `42601` ଫେରାଯାଏ; କେବଳ ଗୋଟିଏ ପକ୍ଷକୁ ପୁନର୍ଲିଖନ କରାଗଲେ, ସ୍ପଷ୍ଟ ଆଲିଆସ୍‌ର ନାମ ଅନ୍ୟ ପକ୍ଷର ଡିଫଲ୍ଟ `old`/`new` ସହ ମେଳ ଖାଇଲେ ମଧ୍ୟ ତ୍ରୁଟି ଦିଆଯାଏ।
- `UPDATE`: `SET` ଆସାଇନ୍‌ମେଣ୍ଟ, `FROM`, `WHERE CURRENT OF`, `RETURNING`।
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`।
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, ସଂଯୋଗ ସୋର୍ସ, `RETURNING`।
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/ପାଥ୍/`PROGRAM`, କ୍ୱେରି ସୋର୍ସ ଏବଂ ସମସ୍ତ ଓପ୍ସନ୍ ରୂପ।

DDL ଓ ଅନୁମତି:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, ଏବଂ `SET`/`SHOW`/`RESET` ସହ `tenant` ପରି ସେସନ୍ ପାରାମିଟର।
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`।
- କଲମ୍ କନ୍‌ଷ୍ଟ୍ରେଣ୍ଟ, ଟେବୁଲ୍ କନ୍‌ଷ୍ଟ୍ରେଣ୍ଟ, ପ୍ରାଇମାରି ଓ ଫରେନ୍ କୀ, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)`ର `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` ଓ ଆଇଡେଣ୍ଟିଟି କଲମ୍।
- `INDEX`ର `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, ଆଂଶିକ ଇଣ୍ଡେକ୍ସ ଓ ଆକ୍ସେସ୍ ମେଥଡ୍; ଏଥିରେ `hnsw`/`ivfflat`ର `vector_l2_ops`, `vector_cosine_ops` ଓ `vector_ip_ops` ଅପରେଟର କ୍ଲାସ୍ ଅନ୍ତର୍ଭୁକ୍ତ।
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (କଲମ୍ ତାଲିକା ଓ `WHERE`), `FOR TABLES IN SCHEMA`।
- `CREATE/ALTER/DROP SUBSCRIPTION`: କନେକ୍ସନ୍ ସ୍ଟ୍ରିଙ୍ଗ୍, ପବ୍ଲିକେସନ୍ ତାଲିକା, `REFRESH`, `ENABLE`/`DISABLE` ଓ ଓପ୍ସନ୍।
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`।
- ରୋ-ଲେଭେଲ୍ ସୁରକ୍ଷା: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`।
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`।

ନିୟନ୍ତ୍ରଣ ଓ ଡାୟାଗ୍ନୋଷ୍ଟିକ୍:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`।
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`।
- `EXPLAIN`ର `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ଓ `FORMAT` ଓପ୍ସନ୍, ଏବଂ `DO $$ ... $$`।
- ଗଠିତ ଉପକରଣ ଷ୍ଟେଟମେଣ୍ଟ: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`।

ଯେଉଁ PostgreSQL କଥାଗୁଡ଼ିକ ପଦେ-ପଦେ ମଡେଲ୍ କରାଯାଇନାହିଁ (ଯେପରି `REINDEX`), ବନ୍ଧନୀ ଯୋଡ଼ି ଯାଞ୍ଚ ଉତ୍ତୀର୍ଣ୍ଣ ହେବା ପରେ ସେଗୁଡ଼ିକୁ `Stmt::Generic` ଦ୍ୱାରା କୀୱାର୍ଡ ଓ ପରିସର ସହିତ ସଂରକ୍ଷିତ ରଖାଯାଏ; ଅଜଣା ଶବ୍ଦ କିମ୍ବା ସଂଖ୍ୟା ଦ୍ୱାରା ଆରମ୍ଭ ହୋଇଥିବା ଅବୈଧ କଥାଗୁଡ଼ିକ ସିଧାସଳଖ ତ୍ରୁଟି ଦେଇଥାଏ।

walsender ପ୍ରତିଲିପି ପାଠ୍ୟ ପ୍ରୋଟୋକଲ୍ ଏକ ସ୍ୱାଧୀନ ପ୍ରବେଶବିନ୍ଦୁ ଦ୍ୱାରା ବିଶ୍ଳେଷଣ କରାଯାଏ, SQL ଶବ୍ଦବିଭାଜକ ଦେଇ ଯାଏ ନାହିଁ, ଏବଂ `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ଓ `START_REPLICATION` କୁ ଆବୃତ କରେ।

## ଇଣ୍ଟରଫେସ୍

### ପ୍ରବେଶବିନ୍ଦୁ

- `parse`: `;` ଦ୍ୱାରା ପୃଥକ କରାଯାଇଥିବା ଏକାଧିକ କଥାକୁ ବିଶ୍ଳେଷଣ କରି `Parsed` (`AstArena` ଓ ଶୀର୍ଷସ୍ତରୀୟ `StmtId` ତାଲିକା) ଫେରାଏ।
- `parse_with`: `ParseOpt` ଅନୁସାରେ ଏକାଧିକ କଥାକୁ ବିଶ୍ଳେଷଣ କରେ, ପୁନରାବୃତ୍ତି ଗଭୀରତାର ସର୍ବାଧିକ ସୀମାକୁ କମାଇ ହୋଇପାରିବ।
- `parse_expression`: ଏକକ ଅଭିବ୍ୟକ୍ତିକୁ ବିଶ୍ଳେଷଣ କରି arena ଓ `ExprAstId` ଫେରାଏ।
- `parse_expression_with`: `ParseOpt` ଅନୁସାରେ ଏକକ ଅଭିବ୍ୟକ୍ତିକୁ ବିଶ୍ଳେଷଣ କରେ।
- `parse_replication_cmd`: ଏକ walsender ପ୍ରତିଲିପି କମାଣ୍ଡକୁ ବିଶ୍ଳେଷଣ କରି `ReplicationCmd` ଫେରାଏ।
- `Lexer`: ଗୋଟିଏ ପରେ ଗୋଟିଏ `Token` ଉତ୍ପନ୍ନ କରେ।
- `lookup`: ସଂକଳନ-ସମୟ କୀୱାର୍ଡ ତାଲିକାରୁ ଖୋଜିଥାଏ।

### ନୋଡ୍ ପୁଲ୍

- `AstArena`: ଏକକ ନୋଡ୍ ପୁଲ୍ ଓ ଉପନୋଡ୍ ଲିଙ୍କ୍ ପୁଲ୍; `push`, `push_expr`, `push_stmt`, `push_list`।
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ସୂଚକ ହ୍ୟାଣ୍ଡଲ୍; `Span` ବାଇଟ୍ ପରିସର ରେକର୍ଡ କରେ।
- `NodeList`: ସଂଲଗ୍ନ ଉପନୋଡ୍ ପରିସର, `list_slice`, `list_iter` ପାଇଁ ଆଲୋକନ ଆବଶ୍ୟକ ନୁହେଁ।
- `Stmt`:`Select`,`Insert`,`Update`,`Delete`,`Merge`,`Copy`,`Create`,`Alter`,`Drop`,`Grant`,`Truncate`,`Comment`,`Transaction`,`Prepare`,`Execute`,`Deallocate`,`Set`,`Show`,`Reset`,`Explain`,`Do`,`UseTenant`,`Vacuum`,`Analyze`,`Call`,`RefreshMaterializedView`,`Unlisten`,`Discard`,`Listen`,`Notify` ଓ `Generic`।

### ପ୍ରକାଶ

- `Expr`: ସ୍ତମ୍ଭ ପରିପ୍ରେକ୍ଷିତ, ପ୍ରତ୍ୟାକ୍ଷ ମୂଲ୍ୟ, ପାରାମିଟର, ଏକାର୍ଥକ/ଦ୍ୱିାର୍ଥକ ପ୍ରକ୍ରିୟା, `IS` ଶ୍ରେଣୀ ପ୍ରଧାନ, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, ଦୃଢ ଟାଇପ୍-କାଷ୍ଟ, ସୂଚକ, ଫିଲ୍ଡ ଚୟନ, ଫଙ୍କସନ୍ ଅଭିକ୍ଷେପ, `CASE`, ଅଂଶାମ୍ୱ, ଲାଇନ୍ ଗଠନ, ଅଧୀନ ପ୍ରଶ୍ନ, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`।
- `TypeName`: ପ୍ରତିବନ୍ଧିତ ନାମ, ଟାଇପ୍ ସଂସ୍କରଣ, ଅଂଶାମ୍ୱ ଆୟାମ ଓ ବିଶ୍ଳେଷଣ ଶେଷରେ `SqlType`।

### ନିଦାନ୍ନ

- `Error`: ଶ୍ରେଣୀ, ସଂକେତ, ଲାଇନ୍, ସ୍ତମ୍ଭ ଓ ବାଇଟ୍ ଅପସ୍ଥାନ; `sqlstate` ରେ `42601`, `54001` କିମ୍ବା `22025` ଫେରାଏ, `to_pg_diag` ରେ ଲାଇନ୍-ଅବସ୍ଥା ଅନ୍ତର୍ଭୁକ୍ତ।
- ଅନ୍ତର୍ଭୁକ୍ତ ଗଭୀରତା `ParseOpt::max_depth` (ପ୍ରାରମ୍ଭିକ 192, ଶୂନ୍ୟ ମୂଲ୍ୟ ପ୍ରାରମ୍ଭିକ ଅବସ୍ଥାକୁ ଫେରେ) ଅତିକ୍ରମ କଲେ `stack depth limit exceeded` ଫେରାଏ।

## ପ୍ରତିବର୍ତ୍ତନ ଦ୍ୱାର

ସମାହରଣ ପରୀକ୍ଷା `tool/pg_manifest.json` ର ସମସ୍ତ Tier-1 କିଟ୍ ପଢ଼େ, `pg/src/test/regress/sql` ର ପ୍ରତ୍ୟେକ ବିବରଣ କ୍ରମାନ୍ୱୟ ବିଶ୍ଳେଷଣ କରେ।

କେବଳ `expected` ରେ ତ୍ରୁଟି ଚିହ୍ନିତ ଋଣାତ୍ମକ କେସ୍, ଏବଂ psql ପରିବର୍ତ୍ତନ ବିସ୍ତାର (»:name») ଓ `\p`/`\r` ପ୍ରଶ୍ନ ବୁଫର ଭଳି ସେର୍ଭରକୁ ପଠାଯାଉନଥିବା ଫିକ୍ସଚର ଅଂଶ ବାଦ୍ ଦିଆଯାଏ; ବାକୀ ସମସ୍ତ Tier-1 ବିବରଣ ଶୂନ୍ୟ ବିଶ୍ଳେଷଣ ବିଫଳତା ସହିତ।
