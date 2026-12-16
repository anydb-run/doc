# anydb_parser

PostgreSQL 19 SQL ଫ୍ରଣ୍ଟଏଣ୍ଡ: ଏକ-ପାସ DFA ଲେକ୍ସର, ଫ୍ଲାଟ `AstArena`, ଏବଂ ରିକର୍ସିଭ୍ ଡେସେଣ୍ଟ ପାର୍ସର।

ଏହା କ୍ୱେରୀ, DML, DDL, ଅଧିକାର, ଟ୍ରାଙ୍କସନ୍, ଡାଏଗ୍ନସ୍ଟିକ୍ ବିବେଚନା, ମଲ୍ଟି-ଅର୍ଗ ଅଭିବୃଦ୍ଧି, ଏବଂ ଲଜିକାଲ୍ ରିପ୍ଲିକେସନ୍ କମାଣ୍ଡକୁ ସାମ୍ଭାଳେ, `i8`..`u128` ରୁ ବର୍ଦ୍ଧିତ ପୂର୍ଣ୍ଣସଂଖ୍ୟା ପ୍ରକାର ଏବଂ `$n` / `:name` ପାରାମିଟର ସହିତ।

ଅଭିଧାନ ଏବଂ ଲିଟେରାଲ୍ ମୂଳ ଇନପୁଟରୁ ପ୍ରତ୍ୟକ୍ଷ ଭାବେ ବହାଳ ହୁଏ; କିୱାର୍ଡଗୁଡ଼ିକ କମ୍ପାଇଲ୍-ଟାଇମ୍ `phf` ଟେବୁଲ୍ ମାଧ୍ୟମରେ ଶ୍ରେଣୀଭୁକ୍ତ ହୁଏ। ବିବେଚନା, ପ୍ରକାଶନ, ଏବଂ କଲଜ୍ ନୋଡ୍ଗୁଡ଼ିକ ଏକ କ୍ରମାନ୍ୱୟ ନୋଡ୍ ପୁଲରେ ରହେ ଯାହା `StmtId`, `ExprAstId`, ଏବଂ `NodeList` ଦ୍ୱାରା ସୂଚିତ ହୁଏ; କୌଣସି ନିର୍ଦ୍ଦିଷ୍ଟ ନୋଡ୍ `Box` କିମ୍ବା ନିଷ୍ଟିତ `Vec` ଆଲୋକେଟ୍ କରେ ନାହିଁ।

## ବ୍ୟବହାର

ଏକ କ୍ୱେରୀ ପାର୍ସ୍ କରନ୍ତୁ ଏବଂ CTE ଏବଂ ସେଟ୍ ଅପରେସନ୍ସ ପରୀକ୍ଷା କରନ୍ତୁ:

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

DML ପାର୍ସ୍ କରନ୍ତୁ ଏବଂ କନଫ୍ଲିକ୍ଟ ପ୍ରତିକାର ଏବଂ `RETURNING` ପରୀକ୍ଷା କରନ୍ତୁ:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // ବହୁ-ପଞ୍ଚୀ VALUES, ON CONFLICT, ଏବଂ RETURNING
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

କେବଳ expression ପାର୍ସ୍ କରିବା ସମୟରେ `parse_expression` ବ୍ୟବହାର କରନ୍ତୁ:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // ବିସ୍ତାରିତ types ଏବଂ named parameters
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

- `SELECT`: `WITH [RECURSIVE]`, set operations, grouping sets, windows, `ORDER BY`/`LIMIT`/`FETCH`, row locking, `FROM` functions, `WITH ORDINALITY`, ଏବଂ `ROWS FROM`.
- Vector operators `<->`, `<=>`, `<#>`, `<+>` generic operator precedence ସହିତ parse ହୁଅନ୍ତି ଏବଂ target columns, `WHERE`, ଏବଂ `ORDER BY` ରେ ଦେଖାଯାଇପାରେ।
- `INSERT`: ବହୁ-ସତ୍ର `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`।
- PG 19 ରେ `DO SELECT` syntax gating: `RETURNING` ଅଭାବ, arbitration target ଅଭାବ, କିମ୍ବା `RETURNING WITH` alias conflict - ଏସବୁ parse ସମୟରେ `42601` return କରେ; ଯେତେବେଳେ କେବଳ ଗୋଟିଏ ପାର୍ଶ୍ୱ rewrite ହୁଏ, ଅନ୍ୟ ପାର୍ଶ୍ୱରେ default `old`/`new` ସହିତ collision ହେଉଥିବା explicit alias ମଧ୍ୟ error ଉତ୍ପନ୍ନ କରେ।
- `UPDATE`: `SET` assignment, `FROM`, `WHERE CURRENT OF`, `RETURNING`।
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`।
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, join source, `RETURNING`।
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/path/`PROGRAM`, query source, ଏବଂ ସମସ୍ତ option forms।

DDL ଏବଂ privileges:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, ଏବଂ `org` ପରି session parameters, `SET`/`SHOW`/`RESET` ମାଧ୍ୟମରେ।
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`।
- Column constraints, table constraints, primary/foreign keys, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` with `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, ଏବଂ identity columns।
- `INDEX` with `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, partial indexes, ଏବଂ access methods, `hnsw`/`ivfflat` ପାଇଁ `vector_l2_ops`, `vector_cosine_ops`, ଏବଂ `vector_ip_ops` operator classes ସହିତ।
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (column list ଏବଂ `WHERE`), `FOR TABLES IN SCHEMA`।
- `CREATE/ALTER/DROP SUBSCRIPTION`: connection string, publication list, `REFRESH`, `ENABLE`/`DISABLE`, ଏବଂ options।
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`।
- Row-level security: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`।
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`।

Control ଏବଂ diagnostics:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`।
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`।
- `EXPLAIN` with `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, ଏବଂ `FORMAT` options, ସହିତ `DO $$ ... $$`।
- Utility statements: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`।

PostgreSQL ରେ ସ୍ୱତନ୍ତ୍ର ଭାବରେ model ନ ହୋଇଥିବା statements (ଯଥା, `REINDEX`) bracket-matching validation ଅତିକ୍ରମ କରିବା ପରେ ସେମାନଙ୍କର keywords ଏବଂ scope ସହ `Stmt::Generic` ଭାବରେ ରଖାଯାଏ; ଅଜଣା ଶବଦ କିମ୍ବା ସଂଖ୍ୟା ଦ୍ୱାରା ଆରମ୍ଭ ହେଉଥିବା ଅବ୍ଯବସ୍ଥା statements ତ୍ରୁଟି ଭାବରେ reject କରାଯାଏ।

walsender text replication protocol ଟି ଏକ dedicated entry point ମାଧ୍ୟମରେ parse ହୁଏ, ଯାହା SQL lexer କୁ bypass କରେ, ଏବଂ `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, ଏବଂ `START_REPLICATION` କୁ cover କରେ।

## Interface ଗୁଡ଼ିକ

### Entry point ଗୁଡ଼ିକ

- `parse`: multiple `;`-separated statements parse କରେ ଏବଂ ଏକ `Parsed` (ଏକ `AstArena` ଓ top-level `StmtId` ଗୁଡ଼ିକର ଏକ list) return କରେ।
- `parse_with`: `ParseOpt` ଅନୁଯାୟୀ multiple statements parse କରେ; recursion depth limit କମାଇ ଥାପେକିଏ।
- `parse_expression`: ଏକ single expression parse କରେ ଏବଂ arena ଓ ଏକ `ExprAstId` return କରେ।
- `parse_expression_with`: `ParseOpt` ଅନୁଯାୟୀ ଏକ single expression parse କରେ।
- `parse_replication_cmd`: ଏକ walsender replication command parse କରେ ଏବଂ ଏକ `ReplicationCmd` return କରେ।
- `Lexer`: `Token` ଗୁଡ଼ିକୁ ଏକ ପରେ ଏକ emit କରେ।
- `lookup`: compile-time keyword table ରୁ query କରେ।

### Node pool ଗୁଡ଼ିକ

- `AstArena`: ଏକ single node pool ଓ sub-node link pool; `push`, `push_expr`, `push_stmt`, `push_list`।
- `StmtId`, `ExprAstId`, `NodeId`: `u32` index handle ଗୁଡ଼ିକ; `Span` ଏକ byte range ରେକର୍ଡ କରେ।
- `NodeList`: ଏକ contiguous sub-node range; `list_slice` ଏବଂ `list_iter` କୁ allocation ଆବଶ୍ୟକ ହୁଏନାହିଁ।
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, ଏବଂ `Generic`।

### Expression ଗୁଡ଼ିକ

- `Expr`: column reference ଗୁଡ଼ିକ, literal ଗୁଡ଼ିକ, parameter ଗୁଡ଼ିକ, unary/binary operations, `IS`-family predicates, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, casts, subscripts, field selection, function calls, `CASE`, array ଗୁଡ଼ିକ, row constructors, subqueries, `EXISTS`, `COLLATE`, `AT TIME ZONE`, ଏବଂ `DEFAULT`।
- `TypeName`: qualified names, type modifiers, array dimensions, ଏବଂ parse ହୋଇଥିବା `SqlType`।

### ଡାଇଗ୍ନୋଷ୍ଟିକ୍ସ

- `Error`: category, message, line, column, ଏବଂ byte offset; `sqlstate` `42601`, `54001`, କିମ୍ବା `22025` return କରେ; `to_pg_diag` online position ସହ ସମୂଚୀତ ହୁଏ।
- ଯଦି nesting depth `ParseOpt::max_depth` (default 192; zero ମାନ default ପୁନଃସ୍ଥାପନ କରେ) ଅତିକ୍ରମ କରେ, `stack depth limit exceeded` return କରାଯାଏ।

## regression gate

ଇଣ୍ଟିଗ୍ରେସନ୍ ଟେଷ୍ଟଗୁଡ଼ିକ `tool/pg_manifest.json` ରୁ ସମସ୍ତ Tier-1 ସୁଇଟ୍ ଗୁଡ଼ିକୁ ଲୋଡ୍ କରନ୍ତି ଏବଂ `pg/src/test/regress/sql` ରେ ଥିବା ପ୍ରତ୍ୟେକ ବିବେଚନାକୁ ସ୍ୱତନ୍ତ୍ର ଭାବରେ ପାର୍ସ୍ କରନ୍ତି।

କେବଳ `expected` ରେ ତ୍ରୁଟି ଭାବରେ ଚିହ୍ନିତ ଋଣାତ୍ମକ ଉଦାହରଣଗୁଡ଼ିକ ଏବଂ ସର୍ଭରକୁ କେବେବି ପଠାଯାଉନଥିବା ଫିକ୍ସଚର ଫ୍ରାଗମେଣ୍ଟଗୁଡ଼ିକ—ଯେପରିକି psql ଭେରିଏବଲ୍ ପ୍ରସାରଣଗୁଡ଼ିକ (`:name`) ଏବଂ `\p`/`\r` query-buffer କମ୍ୟାଣ୍ଡଗୁଡ଼ିକ—ଛାଡ଼ିଦିଆଯାଏ; ଅବଶିଷ୍ଟ ସମସ୍ତ Tier-1 ବିବେଚନାଗୁଡ଼ିକକୁ zero failures ସହିତ ପାର୍ସ୍ ହେବା ଆବଶ୍ୟକ।
