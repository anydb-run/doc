# anydb_parser

PostgreSQL 19 SQL-frontend: DFA-ordgenerator til enkelt gennemblæsning, flad `AstArena` og rekursiv nedstigningsparser.

Dækker forespørgsler, DML, DDL, rettigheder, transaktioner, diagnosesætninger, multitenant-udvidelser og kommandoer til logisk replikering samt tilbyder de udvidede heltalstyper `i8`..`u128` og parametrene `$n` og `:name`.

Identifikatorer og literaler genbruges direkte fra kildekoden, mens nøgleord klassificeres via en `phf`-tabel under kompilering; sætnings-, udtryks- og klausulknuder lagres i en sammenhængende knudepulje og adresseres med `StmtId`, `ExprAstId` og `NodeList`, idet en enkelt knude ikke genererer `Box` eller indlejrede `Vec`.

## Brug

Fortolk en forespørgsel, og kontroller CTE og mængdeoperationer:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Fortolk rekursiv CTE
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

Fortolk DML, og kontroller konfliktbehandling samt `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Flerrækkede VALUES, ON CONFLICT og RETURNING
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

Brug `parse_expression`, når kun udtryk skal fortolkes:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Udvidede typer og navngivne parametre
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Sætningsdækning

Forespørgsler og databehandling:

- `SELECT`: `WITH [RECURSIVE]`, mængdeoperationer, grupperingssæt, vinduer, `ORDER BY`/`LIMIT`/`FETCH`, rækkelås, `FROM`-funktioner, `WITH ORDINALITY` og `ROWS FROM`.
- Vektoroperatorerne `<->`, `<=>`, `<#>` og `<+>` fortolkes efter den generelle operatorprioritet og kan bruges i mållister, `WHERE` og `ORDER BY`.
- `INSERT`: flerrækkede `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]` samt `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19-syntaksprøvning for `DO SELECT`: Manglende `RETURNING`, manglende mæglingsmål eller navnekonflikter med `RETURNING WITH`-alias returnerer alle `42601` under fortolkning; ved kun at omskrive den ene side giver et eksplicit alias, der er identisk med den andens standardaliaser `old`/`new`, ligeledes en fejl.
- `UPDATE`: `SET`-tilordning, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, kildetilslutning, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/sti/`PROGRAM`, forespørgselskilde og alle optionsformer.

DDL og rettigheder:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT` samt sessionsparametre som `tenant` for `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kolonnebegrænsninger, tabelbegrænsninger, primær- og fremmednøgler, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` i `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT` samt identitetskolonner.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, delvise indeks og adgangsmetoder i `INDEX`, inkl. operatorklasserne `vector_l2_ops`, `vector_cosine_ops` og `vector_ip_ops` for `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (kolonneliste og `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: forbindelsesstreng, publikationsliste, `REFRESH`, `ENABLE`/`DISABLE` og options.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Radbaseret sikkerhed: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Styring og diagnosticering:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Tilvalgene `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` og `FORMAT` for `EXPLAIN`, samt `DO $$ ... $$`.
- Strukturerede værktøjskommandoer: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-sætninger, der ikke er modelleret én for én (f.eks. `REINDEX`), bevares som `Stmt::Generic` med nøgleord og interval, når parentespar-valideringen er bestået; ugyldige sætninger, der starter med ukendte ord eller tal, udløser en fejl med det samme.

walsender-replikeringstekstprotokollen parses via et uafhængigt indgangspunkt uden at gå gennem SQL-lexeren og dækker `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` og `START_REPLICATION`.

## Grænseflade

### Indgangspunkter

- `parse`: Analyserer flere sætninger adskilt af `;` og returnerer `Parsed` (en `AstArena` og en topniveau-liste af `StmtId`).
- `parse_with`: Analyserer flere sætninger i henhold til `ParseOpt`; den øvre grænse for rekursionsdybde kan nedsættes.
- `parse_expression`: Analyserer et enkelt udtryk og returnerer arenaen samt en `ExprAstId`.
- `parse_expression_with`: Analyserer et enkelt udtryk i henhold til `ParseOpt`.
- `parse_replication_cmd`: Analyserer én walsender-replikeringkommando og returnerer en `ReplicationCmd`.
- `Lexer`: Producerer `Token` ét ad gangen.
- `lookup`: Slår op i nøgleordstabellen fra kompileringstid.

### Nodepulje

- `AstArena`: En enkelt nodepulje og en undernode-linkpulje; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-indekshåndtag; `Span` registrerer byteintervaller.
- `NodeList`: Et sammenhængende interval af undernoder; `list_slice` og `list_iter` kræver ingen allokering.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` og `Generic`.

### Udtryk

- `Expr`: Kolonnehenvisninger, literaler, parametre, unære/binære operationer, `IS`-predikater, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, eksplicit cast, indeks, feltvalg, funktionskald, `CASE`, array, rækkekonstruktion, subqueries, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: Kvalificerede navne, typemodifikatorer, arraydimensioner samt den analyserede `SqlType`.

### Diagnostik

- `Error`: Kategori, besked, række, kolonne og byteoffset; `sqlstate` returnerer `42601`, `54001` eller `22025`, og `to_pg_diag` medsender positionen på linjen.
- Hvis den indlejrede dybde overstiger `ParseOpt::max_depth` (standardværdi 192; nul gendan standardværdien), returneres `stack depth limit exceeded`.

## Regressionstestkontrol

Integrationstesten læser alle Tier-1-suites fra `tool/pg_manifest.json` og analyserer hver enkelt sætning i `pg/src/test/regress/sql`.

Kun negative eksempler, der er markeret som fejl i `expected`, samt psql-variabeludvidelser (`:name`) og `\p`/`\r`-forespørgselsbuffere m.m. (klemmeafsnit, der ikke sendes til serveren), springes over; alle øvrige Tier-1-sætninger skal kunne analyseres uden fejl.
