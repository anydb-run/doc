# anydb_parser

PostgreSQL 19 SQL frontend: single-pass DFA tokenizer, flat `AstArena`, at recursive-descent parser.

Saklaw: mga query, DML, DDL, pahintulot, transaksyon, diagnostic statement, multi-tenant extension, at logical replication command; naglalaman ng `i8`..`u128` na extended integer type, `$n` at `:name` parameter.

Ang mga identifier at literal ay direktang hinihiram mula sa source code; ang mga keyword ay inuuri gamit ang compile-time `phf` table; ang mga node para sa statement, expression, at clause ay nasa contiguous node pool, tinutukoy gamit ang `StmtId`, `ExprAstId`, at `NodeList`; isang node ay hindi nagliliwanag ng `Box` o nested na `Vec`.

## Paggamit

I-parse ang query at suriin ang CTE at set operations:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // I-parse ang recursive CTE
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

Gamitin ang `parse_expression` kapag expression lang ang ipe-parse:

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

## Saklaw ng mga statement

Mga query at data manipulation:

- `SELECT`: `WITH [RECURSIVE]`, set operations, grouping sets, window, `ORDER BY`/`LIMIT`/`FETCH`, row locks, `FROM` functions, `WITH ORDINALITY`, at `ROWS FROM`.
- Ang mga vector operator na `<->`, `<=>`, `<#>`, at `<+>` ay pino-parse ayon sa pangkalahatang operator precedence; maaaring gamitin sa target column, `WHERE`, at `ORDER BY`.
- `INSERT`: multi-row `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` syntax gate: ang pagkakulang sa `RETURNING`, pagkakulang sa arbitration target, o alias conflict sa `RETURNING WITH` ay lahat nagbabalik ng `42601` sa parse time; kapag isang panig lang ang isinusulat, ang explicit na alias na kaparehong pangalan sa default na `old`/`new` ng kabilang panig ay may kasamang error.
- `UPDATE`: `SET` assignment, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, join source, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/path/`PROGRAM`, query source at lahat ng anyo ng option.

DDL at mga pahintulot:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, at ang mga parameter ng session tulad ng `tenant` sa `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Mga constraint sa column, constraint sa table, primary at foreign key, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` sa `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, at identity column.
- Ang `UNIQUE`, `CONCURRENTLY`, `INCLUDE` ng `INDEX`, partial index at access method, kasama ang operator class na `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` para sa `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (listahan ng column at `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: connection string, listahan ng publication, `REFRESH`, `ENABLE`/`DISABLE`, at mga opsyon.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Row-level security: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Mga kontrol at diagnosis:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Ang `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, at `FORMAT` na mga opsyon ng `EXPLAIN`, pati na rin ang `DO $$ ... $$`.
- Mga pahayag ng structured tool: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Ang mga pahayag sa PostgreSQL na hindi minodelo nang bawat isa (hal. `REINDEX`) ay pinapanatili ang mga keyword at saklaw bilang `Stmt::Generic` pagkatapos makapasa ang pag-verify ng pagpapares ng panaklong; ang mga di-wastong pahayag na nagsisimula sa hindi kilalang salita o numero ay direktang nagdudulot ng error.

Ang text protocol sa replikasyon ng walsender ay sinusuri sa pamamagitan ng isang hiwalay na entry point at hindi dumadaan sa SQL tokenizer; sinasaklaw nito ang `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, at `START_REPLICATION`.

## Mga interface

### Mga entry point

- `parse`: Sinusuri ang maraming pahayag na pinaghihiwalay ng `;` at nagbabalik ng `Parsed` (isang `AstArena` at listahan ng mga `StmtId` sa pinakamataas na antas).
- `parse_with`: Sinusuri ang maraming pahayag ayon sa `ParseOpt` at maaaring bawasan ang maximum na lalim ng recursion.
- `parse_expression`: Sinusuri ang isang ekspresyon at nagbabalik ng arena at `ExprAstId`.
- `parse_expression_with`: Sinusuri ang isang ekspresyon ayon sa `ParseOpt`.
- `parse_replication_cmd`: Sinusuri ang isang command sa replikasyon ng walsender at nagbabalik ng `ReplicationCmd`.
- `Lexer`: Isa-isang naglalabas ng mga `Token`.
- `lookup`: Naghahanap sa table ng mga keyword na naka-compile.

### Mga node pool

- `AstArena`: Isang solong node pool at pool para sa mga link ng child node; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: Mga `u32` index handle; itinatala ng `Span` ang saklaw ng mga byte.
- `NodeList`: Isang tuloy-tuloy na saklaw ng mga child node; hindi nangangailangan ng allocation ang `list_slice` at `list_iter`.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, at `Generic`.

### Mga ekspresyon

- `Expr`: Mga reference sa column, literal, parameter, unary/binary na operasyon, mga predicate na serye ng `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, type cast, index, pagpili ng field, function call, `CASE`, array, row construction, subquery, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: Mga qualified na pangalan, mga type modifier, mga dimensyon ng array, at ang na-parse na `SqlType`.

### Mga diagnosis

- `Error`: Kategorya, mensahe, linya, column, at byte offset; ibinabalik ng `sqlstate` ang `42601`, `54001`, o `22025`, at isinasama ng `to_pg_diag` ang lokasyon sa linya.
- Kapag lumampas ang nesting depth sa `ParseOpt::max_depth` (default na 192; kung zero, ibabalik sa default), nagbabalik ito ng `stack depth limit exceeded`.

## Mga regression gate

Binabasa ng integration test ang lahat ng Tier-1 suite mula sa `tool/pg_manifest.json` at isa-isang sinusuri ang mga pahayag sa `pg/src/test/regress/sql`.

Tanging nilalaktawan ang mga negatibong halimbawa na may markang `expected` bilang error, pati na rin ang mga fixture fragment na hindi ipinapadala sa server—tulad ng psql variable expansion (`:name`) at mga query buffer na `\p`/`\r`—habang ang lahat ng ibang Tier-1 na pahayag ay walang anumang pagkabigo sa pag-parse.
