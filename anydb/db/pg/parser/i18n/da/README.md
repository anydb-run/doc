# anydb_parser

PostgreSQL 19 SQL-frontend: en enkelt pass-DFA-lexer, en flad `AstArena` samt en rekursiv nedstigningsparser.

Dækker forespørgsler, DML, DDL, rettigheder, transaktioner, diagnosticeringskommandoer, udvidelser til flere organisationer samt kommandoer til logisk replikering. Understøtter udvidede heltalstyper fra `i8` til `u128` samt `$n`- og `:name`-parametre.

Identifikatorer og literaler lånes direkte fra kildekoden; nøgleord klassificeres via en `phf`-tabel under kompilering. Sætninger, udtryk og sætningsnoder placeres i en sammenhængende nodepulje og adresseres via `StmtId`, `ExprAstId` og `NodeList`; enkelte noder allokeres hverken `Box` eller indlejrede `Vec`.

## Brug

Fortolk en forespørgsel og kontroller CTE'er samt mængdeoperationer:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Parser en rekursiv CTE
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

Fortolk DML og kontroller konfliktbehandling samt `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES med flere rækker, ON CONFLICT og RETURNING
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

Brug `parse_expression`, når kun et udtryk skal fortolkes:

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

## Dækning af udsagn

Forespørgsler og datamanipulation:

- `SELECT`: `WITH [RECURSIVE]`, mængdeoperationer, grupperingssæt, vinduer, `ORDER BY`/`LIMIT`/`FETCH`, rækkemulning, `FROM`-funktioner, `WITH ORDINALITY` samt `ROWS FROM`.
- Vektoroperatorerne `<->`, `<=>`, `<#>` og `<+>` fortolkes efter den generelle operatorprioritet og kan forekomme i projekteringskolonner, `WHERE`-sætninger og `ORDER BY`.
- `INSERT`: fler-rækker `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19-syntaksbegrænsning for `DO SELECT`: manglende `RETURNING`, manglende mål for konfliktarbitrage eller navnekonflikter med `RETURNING WITH`-aliaser medfører alle `42601` under fortolkningen. Når kun den ene side omskrives, udløser et eksplicit alias, der er i konflikt med den anden sides standardaliaser `old`/`new`, ligeledes en fejl.
- `UPDATE`: `SET`-tildeling, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, join-kilde, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`, stier/`PROGRAM`, forespørgselsdatakilder samt alle optionsformer.

DDL og rettigheder:

- `CREATE/ALTER/DROP ORG`, `USE ORG` samt sessionsparametre, der sættes via `SET`/`SHOW`/`RESET` (f.eks. `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kolonnebegrænsninger, tabellbegrænsninger, primær-/fremmednøgler, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` med `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` samt identitetskolonner.
- `INDEX` med `UNIQUE`, `CONCURRENTLY` og `INCLUDE`, delvise indeks samt adgangsmetoder (inkl. operatorklasserne `vector_l2_ops`, `vector_cosine_ops` og `vector_ip_ops` for `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (kolonneliste samt `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: forbindelsesstreng, publikationsliste, `REFRESH`, `ENABLE`/`DISABLE` samt muligheder.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Rækkesikkerhed: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrol og diagnostik:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` med optionerne `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` og `FORMAT` samt `DO $$ ... $$`.
- Praktiske statements: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-statements, der ikke er modelleret separat (f.eks. `REINDEX`), bevares som `Stmt::Generic` med deres nøgleord og scope efter parentesmatching; ugyldige statements, der starter med et ukendt ord eller et tal, afvises som fejl.

Walsender-tekstreplikationsprotokollen analyseres via et dedikeret indgangspunkt, der omgår SQL-lexikanalysatoren, og som dækker `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` og `START_REPLICATION`.

## Grænseflader

### Indgangspunkt

- `parse`: analyserer flere med `;` adskilte statements og returnerer en `Parsed` (indeholdende en `AstArena` samt en topniveau-`StmtId`-liste).
- `parse_with`: analyserer flere statements i henhold til `ParseOpt`; kan reducere rekursionsdybdebegrænsningen.
- `parse_expression`: analyserer et enkelt udtryk og returnerer en arena samt en `ExprAstId`.
- `parse_expression_with`: analyserer et enkelt udtryk i henhold til `ParseOpt`.
- `parse_replication_cmd`: analyserer walsender-replikationskommandoer og returnerer en `ReplicationCmd`.
- `Lexer`: udskriver `Token` ét ad gangen.
- `lookup`: Slår op i nøgleordstabellen ved kompileringstid.

### Nodepuljer

- `AstArena`: en enkelt nodepulje samt en undernode-linkpulje; tilbyder metoderne `push`, `push_expr`, `push_stmt` og `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-indekshåndtag; `Span` registrerer byteområde.
- `NodeList`: et sammenhængende undernodeområde; `list_slice` og `list_iter` kræver ingen hukommelsestildeling.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` og `Generic`.

### Udtryk

- `Expr`: kolonnehenvisninger, literaler, parametre, unære/binære operationer, `IS`-familiepredikater, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, typekonvertering, underindeks, feltilvalg, funktionskald, `CASE`, arrayer, rækkekonstruktører, underspørgsmål, `EXISTS`, `COLLATE`, `AT TIME ZONE` og `DEFAULT`.
- `TypeName`: kvalificerede navne, typemodifikatorer, arraydimensioner og den analyserede `SqlType`.

### Diagnostik

- `Error`: kategori, meddelelse, linjenummer, kolonnenummer og byteoffset; `sqlstate` returnerer `42601`, `54001` eller `22025`; `to_pg_diag` indeholder positionsoplysninger.
- Hvis indlejringens dybde overstiger `ParseOpt::max_depth` (standardværdi 192; nulværdi genindstiller til standardværdien), returneres `stack depth limit exceeded`.

## Regressionsport

Integrationstestene indlæser alle testpakker på første niveau fra `tool/pg_manifest.json` og analyserer herefter hver enkelt sætning i `pg/src/test/regress/sql`.

Kun negative eksempler markeret som fejl i `expected` samt fixture-fragmenter, der aldrig sendes til serveren (såsom psql-variabeludvidelser (`:name`) og `\p`/`\r`-kommandoer til forespørgselsbufferen), springes over; alle øvrige sætninger på første niveau skal analyseres uden fejl.
