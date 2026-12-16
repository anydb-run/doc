# anydb_parser

PostgreSQL 19 SQL frontend: iisang-pasanag na DFA lexer, patag na `AstArena`, at recursive descent parser.

Nakakabuo ng queries, DML, DDL, mga karapatan, transaksyon, mga pahayag diagnostiko, multi-org extensions, at mga utos sa logical replication, kasama ang mga nakapalawak na integer types mula `i8`..`u128` at `$n` / `:name` parameters.

Ang mga identifier at literal ay kinukuha direktang mula sa source; ang mga keyword ay sinasagilalan sa pamamagitan ng isang compile-time na `phf` table. Ang mga statement, expression, at clause nodes ay nakatira sa isang contiguous node pool na naa-address ng `StmtId`, `ExprAstId`, at `NodeList`; walang individual na node na nag-a-allocate ng `Box` o nested na `Vec`.

## Paggamit

I-parse ang isang query at suriin ang mga CTE at set operations:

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

I-parse ang DML at suriin ang paghawak ng conflict at `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Multi-row VALUES, ON CONFLICT, at RETURNING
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

Gamitin ang `parse_expression` kapag ang pag-parse ay para sa mga expression lamang:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Mga nakapalawak na type at named parameters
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

- `SELECT`: `WITH [RECURSIVE]`, mga set operations, grouping sets, windows, `ORDER BY`/`LIMIT`/`FETCH`, row locking, `FROM` functions, `WITH ORDINALITY`, at `ROWS FROM`.
- Ang mga vector operators `<->`, `<=>`, `<#>`, `<+>` ay iin-parse gamit ang generic operator precedence at maaaring lumitaw sa mga target column, `WHERE`, at `ORDER BY`.
- `INSERT`: `VALUES` na multi-row, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` syntax gating: ang kawalan ng `RETURNING`, kawalan ng arbitration target, o `RETURNING WITH` alias conflict ay lahat ay nagbabalik ng `42601` sa parse time; kapag isang gilid lamang ang nare-rewrite, ang explicit alias na tumatugma sa default `old`/`new` ng kabilang gilid ay nagpapakita din ng error.
- `UPDATE`: `SET` assignment, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, join na source, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/path/`PROGRAM`, query na source, at lahat ng anyo ng option.

DDL at mga privilehiyo:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, at mga parameter ng session tulad ng `org` sa pamamagitan ng `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Mga constraint sa kolum, constraint sa table, primary/foreign key, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` na may `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, at mga identity column.
- `INDEX` na may `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, partial index, at access methods, kasama ang `vector_l2_ops`, `vector_cosine_ops`, at `vector_ip_ops` operator class para sa `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (lista ng kolum at `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: connection string, listahan ng publication, `REFRESH`, `ENABLE`/`DISABLE`, at mga option.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Row-level security: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrol at diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` na may `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, at `FORMAT` options, bilang din ang `DO $$ ... $$`.
- Mga utility statement: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Mga PostgreSQL statement na hindi na-indibidwal na na-model (hal., `REINDEX`) ay napanatili ang kanilang mga keyword at scope bilang `Stmt::Generic` pagkatapos pumasa sa bracket-matching validation; ang mga statement na hindi valid at nagsisimula sa isang hindi kilalang salita o numero ay tinatanggi bilang error.

Ang walsender text replication protocol ay inipapaliwanag gamit ang isang dedicated na entry point na bumabagaysa sa SQL lexer, na nakasasaklaw sa `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, at `START_REPLICATION`.

## Mga Interfase

### Mga Entry Point

- `parse`: Inipapaliwanag ang maraming `;`-nakahiwalay na statement at ibinubalik ang isang `Parsed` (isang `AstArena` kasama ang listahan ng mga top-level `StmtId`).
- `parse_with`: Inipapaliwanag ang maraming statement ayon sa `ParseOpt`; maaaring pababaan ang recursion depth limit.
- `parse_expression`: Inipapaliwanag ang isang expression at ibinubalik ang arena at isang `ExprAstId`.
- `parse_expression_with`: Inipapaliwanag ang isang expression ayon sa `ParseOpt`.
- `parse_replication_cmd`: Inipapaliwanag ang isang walsender replication command at ibinubalik ang isang `ReplicationCmd`.
- `Lexer`: Lumalabas ng mga `Token` isa-isa.
- `lookup`: Tumutuklas sa compile-time keyword table.

### Mga Node Pool

- `AstArena`: Isang pool ng node at sub-node link pool; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: mga `u32` index handle; `Span` nagta-tala ng isang byte range.
- `NodeList`: Isang contiguous na sub-node range; `list_slice` at `list_iter` ay hindi nangangailangan ng allocation.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, at `Generic`.

### Mga Expression

- `Expr`: column reference, literal, parameter, unary/binary operations, `IS`-family predicate, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, casts, subscripts, field selection, function calls, `CASE`, arrays, row constructors, subqueries, `EXISTS`, `COLLATE`, `AT TIME ZONE`, at `DEFAULT`.
- `TypeName`: qualified name, type modifier, array dimension, at ang na-parse na `SqlType`.

### Mga Diagnostic

- `Error`: category, message, line, column, at byte offset; `sqlstate` ay nagbabalik ng `42601`, `54001`, o `22025`; `to_pg_diag` ay kasama ang online position.
- Kung ang nesting depth ay lumalampas sa `ParseOpt::max_depth` (default 192; ang zero value ay nagbubalik sa default), ang `stack depth limit exceeded` ang ibinubalik.

## Regression Gate

Ila-load ng mga integration test ang lahat ng Tier-1 na suite mula sa `tool/pg_manifest.json` at i-parse nang isa-isa ang bawat statement sa `pg/src/test/regress/sql`.

Ang mga negative example lamang na nakamarkahan bilang error sa `expected`, at ang mga fragment ng fixture na hindi kailanman ipinapadala sa server—gaya ng psql variable expansion (`:name`) at `\p`/`\r` query-buffer command—ang nasisiwalan; ang lahat ng natitirang Tier-1 na statement ay dapat i-parse nang walang pagkabigo.
