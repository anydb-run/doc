# anydb_parser

PostgreSQL 19 SQL frontend: single-pass DFA-lexer, flad `AstArena` og rekursiv nedstigningsparser.

Dækker forespørgsler, DML, DDL, rettigheder, transaktioner, diagnostiske udsagn, multi-org-udvidelser og logiske replikeringskommandoer, med udvidede heltalstyper fra `i8`..`u128` samt `$n` / `:name`-parametre.

Identifikatorer og litteraler lånes direkte fra kildekode; reserverede ord klassificeres via en `phf`-tabel ved kompilingstidspunktet. Noder for udsagn, udtryk og klausul befinder sig i en samlet nodepool adresseret af `StmtId`, `ExprAstId` og `NodeList`; ingen enkelt node allokerer en `Box` eller indlejret `Vec`.

## Brug

Parser en forespørgsel og undersøg CTE'er og mængdeoperationer:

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

Parser DML og undersøg konfliktbehandling og `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Flerrekkers VALUES, ON CONFLICT og RETURNING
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

Brug `parse_expression`, når der udelukkende skal parses udtryk:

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

- `SELECT`: `WITH [RECURSIVE]`, mængdeoperationer, grupperingsmængder, vinduer, `ORDER BY`/`LIMIT`/`FETCH`, række-låsing, `FROM`-funktioner, `WITH ORDINALITY` og `ROWS FROM`.
- Vektoroperatorerne `<->`, `<=>`, `<#>`, `<+>` parses med generisk operatorprioritet og kan forekomme i målkolonner, `WHERE` og `ORDER BY`.
- `INSERT`: fler-rækker `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` syntaksbegrænsninger: et manglende `RETURNING`, et manglende arbitrationsmål eller en `RETURNING WITH`-aliaskonflikt returnerer alle `42601` ved parsning; når kun én side omskrives, giver en eksplicit alias, der kolliderer med de standard `old`/`new` på den anden side, også en fejl.
- `UPDATE`: `SET`-tildeling, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, join-kilde, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/sti/`PROGRAM`, forespørgelseskilde og alle optionsformer.

DDL og rettigheder:

- `CREATE/ALTER/DROP ORG`, `USE ORG` og sessionparametre såsom `org` via `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kolonnebegrænsninger, tabelbegrænsninger, primær-/fremmednøgler, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` med `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` og identitetskolumner.
- `INDEX` med `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, delvise indekser og adgangsmetoder, herunder operatorklasserne `vector_l2_ops`, `vector_cosine_ops` og `vector_ip_ops` til `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (kolumneliste og `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: forbindelsesstreng, publicationsliste, `REFRESH`, `ENABLE`/`DISABLE` og options.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Rækkesikkerhed: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrol og diagnostik:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` med `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` og `FORMAT`-options samt `DO $$ ... $$`.
- Værktøjsforestillinger: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-udsagn, der ikke er modelleret individuelt (f.eks. `REINDEX`), bevare deres nøgleord og omfang som `Stmt::Generic` efter validering af klamre; ugyldige udsagn, der begynder med et ukendt ord eller et tal, afvises som fejl.

Walsender-tekstreplikeringsprotokollen analyseres via et dedikeret indgangspunkt, der omgår SQL-leksikeren, og dækker `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` og `START_REPLICATION`.

## Grænseflader

### Indgangspunkter

- `parse`: Analyserer flere `;`-adskilte udsagn og returnerer en `Parsed` (en `AstArena` samt en liste over topniveau-`StmtId`s).
- `parse_with`: Analyserer flere udsagn i henhold til `ParseOpt`; grænsen for rekursionsdybden kan sættes lavere.
- `parse_expression`: Analyserer et enkelt udtryk og returnerer arenaen samt en `ExprAstId`.
- `parse_expression_with`: Analyserer et enkelt udtryk i henhold til `ParseOpt`.
- `parse_replication_cmd`: Analyserer en walsender-replikeringskommando og returnerer en `ReplicationCmd`.
- `Lexer`: Udsender `Token`s én ad gangen.
- `lookup`: Slår op i nøgleordstabellen ved kompileringstid.

### Nodepuljer

- `AstArena`: En enkelt nodepulje og en pulje for undnode-lænker; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-indeks-referencer; `Span` registrerer et byteinterval.
- `NodeList`: Et sammenhængende undnode-interval; `list_slice` og `list_iter` kræver ingen allokering.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` og `Generic`.

### Udtryk

- `Expr`: Kolonreferencer, литерaler, parametre, unære/binære operationer, `IS`-familie-predikater, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, typekonversioner, indeksoperatører, fælgtvalg, funktionskald, `CASE`, arrays, rækkekonstruktører, delqueries, `EXISTS`, `COLLATE`, `AT TIME ZONE` og `DEFAULT`.
- `TypeName`: Kvalificerede navne, typemodificerer, arraydimensioner og den analyserede `SqlType`.

### Diagnostik

- `Error`: Kategori, besked, linje, kolonne og byteoffset; `sqlstate` returnerer `42601`, `54001` eller `22025`; `to_pg_diag` inkluderer positionen i kildeteksten.
- Hvis indlejringens dybde overstiger `ParseOpt::max_depth` (standardværdi 192; en nulværdi genopretter standardværdien), returneres `stack depth limit exceeded`.

## Regressionsport

Integrationstests indlæser alle Tier-1-sampler fra `tool/pg_manifest.json` og tolker hvert enkelt udsagn i `pg/src/test/regress/sql` individuelt.

Kun negative eksempler, der er markeret som fejl i `expected`, og fixturefragmenter, der aldrig sendes til serveren—såsom psql-variabeludvidelser (`:name`) og `\p`/`\r`-spørgselsbufferkommandoer—udelades; alle tilbageværende Tier-1-udsagn skal kunne tolkes uden fejl.
