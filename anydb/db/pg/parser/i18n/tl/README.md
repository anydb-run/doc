# anydb_parser

PostgreSQL 19 SQL frontend: isang pass na DFA lexer, isang flat na `AstArena`, at isang recursive-descent parser.

Sinusuportahan ang mga query, DML, DDL, pahintulot, transaction, diagnostic statement, multi-organization extension, at mga command para sa logical replication; sinusuportahan din ang mga extended integer type mula `i8` hanggang `u128` pati na ang `$n` / `:name` na mga parameter.

Ang mga identifier at literal ay direktang hinuhiram mula sa source code; ang mga keyword ay ikinakategorya gamit ang isang compile-time na `phf` table. Ang mga node para sa statement, expression, at clause ay nananatili sa isang tuloy-tuloy na node pool at ina-access sa pamamagitan ng `StmtId`, `ExprAstId`, at `NodeList`; walang indibidwal na node ang nag-a-allocate ng `Box` o nag-nenest ng `Vec`.

## Paggamit

I-parse ang query at suriin ang CTE at mga set operation:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // I-parse ang isang recursive CTE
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

I-parse ang DML at suriin ang conflict handling at `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Maraming linya ng VALUES, ON CONFLICT, at RETURNING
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

Gamitin ang `parse_expression` kapag expression lang ang ipa-parse:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Mga extended type at named parameter
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Saklaw ng Mga Pahayag

Mga query at pagmanipula ng data:

- `SELECT`: `WITH [RECURSIVE]`, mga set operation, grouping sets, window, `ORDER BY`/`LIMIT`/`FETCH`, row locking, `FROM` function, `WITH ORDINALITY`, at `ROWS FROM`.
- Ang mga vector operator na `<->`, `<=>`, `<#>`, at `<+>` ay pino-parse ayon sa pangkalahatang precedence ng operator at maaaring lumitaw sa target column, `WHERE`, at `ORDER BY`.
- `INSERT`: `VALUES` na multi-row, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` syntax gate: kung nawawala ang `RETURNING`, walang target para sa arbitration, o may conflict sa alias ng `RETURNING WITH`, magbabalik ito ng `42601` sa yugto ng parsing; kapag isang panig lang ang isinulat-ulit, magti-trigger din ng error ang isang explicit na alias na sumasalungat sa default na `old`/`new` ng kabilang panig.
- `UPDATE`: `SET` assignment, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, join na source, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/path/`PROGRAM`, data source para sa query, at lahat ng anyo ng option.

DDL at mga privilehiyo:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, at mga session parameter na itinakda sa pamamagitan ng `SET`/`SHOW`/`RESET` (tulad ng `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Mga column constraint, table constraint, primary key/foreign key, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` na may `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, at mga identity column.
- `INDEX` na may `UNIQUE`, `CONCURRENTLY`, at `INCLUDE`, mga partial index, at access method (kabilang ang `vector_l2_ops`, `vector_cosine_ops`, at `vector_ip_ops` operator class para sa `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (kasama ang listahan ng column at `WHERE`), at `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: connection string, listahan ng publication, `REFRESH`, `ENABLE`/`DISABLE`, at mga option.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Row-level security: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrol at diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` na may mga option na `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, at `FORMAT`, pati na ang `DO $$ ... $$`.
- Mga utility statement: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, at `DISCARD`.

Ang mga PostgreSQL statement na hindi hiwalay na minomodelo (halimbawa, `REINDEX`) ay pinapanatili bilang `Stmt::Generic` kasama ang kanilang keyword at scope matapos ma-validate sa pamamagitan ng pagtutugma ng panaklong; ang mga invalid na statement na nagsisimula sa hindi kilalang salita o numero ay tatanggihan bilang error.

Ang walsender text replication protocol ay pino-parse sa pamamagitan ng isang dedicated entry point na umiiwas sa SQL lexer; sakop nito ang `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, at `START_REPLICATION`.

## Mga Interfase

### Mga entry point

- `parse`: nagpa-parse ng maraming statement na pinaghihiwalay ng `;` at nagbabalik ng isang `Parsed` (na naglalaman ng isang `AstArena` at listahan ng mga top-level na `StmtId`).
- `parse_with`: nagpa-parse ng maraming statement ayon sa `ParseOpt`; maaaring bawasan nito ang limitasyon sa recursion depth.
- `parse_expression`: nagpa-parse ng isang expression at nagbabalik ng arena at isang `ExprAstId`.
- `parse_expression_with`: nagpa-parse ng isang expression ayon sa `ParseOpt`.
- `parse_replication_cmd`: nagpa-parse ng walsender replication command at nagbabalik ng isang `ReplicationCmd`.
- `Lexer`: naglalabas ng bawat `Token` nang paisa-isa.
- `lookup`: Tumutuklas sa compile-time keyword table.

### Mga Node Pool

- `AstArena`: isang solong node pool at isang subnode-link pool; nagbibigay ng mga method na `push`, `push_expr`, `push_stmt`, at `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: mga `u32` index handle; itinatala ng `Span` ang byte range.
- `NodeList`: isang tuloy-tuloy na range ng mga subnode; hindi nangangailangan ng memory allocation ang `list_slice` at `list_iter`.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, at `Generic`.

### Mga Expression

- `Expr`: pagtukoy sa column, literal, parameter, unary/binary na operasyon, mga predicate ng pamilyang `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, type conversion, index, pagpili ng field, function call, `CASE`, array, row constructor, subquery, `EXISTS`, `COLLATE`, `AT TIME ZONE`, at `DEFAULT`.
- `TypeName`: qualified na pangalan, type modifier, dimensyon ng array, at ang na-parse na `SqlType`.

### Mga Diagnostic

- `Error`: kategorya, mensahe, bilang ng linya, bilang ng kolum, at byte offset; ang `sqlstate` ay nagbabalik ng `42601`, `54001`, o `22025`; ang `to_pg_diag` ay naglalaman ng impormasyon sa lokasyon.
- Kung lumampas ang nesting depth sa `ParseOpt::max_depth` (default na 192; ang zero value ay ibinububalik sa default), ibinabalik ang `stack depth limit exceeded`.

## Regression gate

Kinakarga ng integration test ang lahat ng first-level na test suite mula sa `tool/pg_manifest.json`, at pino-parse nang isa-isa ang bawat statement sa `pg/src/test/regress/sql`.

Nilalaktawan lamang ang mga negative example na minarkahan bilang error sa `expected`, pati na ang mga fixture fragment na hindi kailanman ipapadala sa server (tulad ng psql variable expansion (`:name`) at mga query buffer command na `\p`/`\r`); ang lahat ng natitirang first-level na statement ay dapat makapasa sa parsing, walang failure.
