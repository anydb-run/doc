# anydb_parser

PostgreSQL 19 SQL-frontend: éngangs DFA-lesar, flatt `AstArena`, og rekursiv avstigningsparser.

Tekner for seg spøyringar, DML, DDL, rettar, transaksjonar, diagnostiske setningar, fleirorganisasjonsutvidingar og logiske reproduseringskommandoar, med utvida heiltalstypar frå `i8`..`u128` og `$n` / `:name`-parametrar.

Identifikatorar og littlar blir lånte direkte frå kjelda; nøkkelord blir klassifisert via ei kompileringstids-`phf`-tabell. Setnings-, uttryks- og klausula-noder finst i ein samanhengande nodepool som adresserast av `StmtId`, `ExprAstId` og `NodeList`; ingen enkel node allokerer ei `Box` eller ein innestilt `Vec`.

## Bruk

Pars ein spøyring og undersøk CTE-ar og mengdeoperasjonar:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Pars ein rekursiv CTE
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

Pars DML og undersøk konflikt-handtering og `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Flerrad VALUES, ON CONFLICT og RETURNING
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

Bruk `parse_expression` når ein berre parsar uttrykk:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Utvida typar og nemnde parametrar
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Dekning av setningar

Spøyringar og datahending:

- `SELECT`: `WITH [RECURSIVE]`, mengdeoperasjonar, grupperingssett, vindauge, `ORDER BY`/`LIMIT`/`FETCH`, radlås, `FROM`-funksjonar, `WITH ORDINALITY` og `ROWS FROM`.
- Vektoroperatorar `<->`, `<=>`, `<#>`, `<+>` blir parsa med generell operatørprioritet og kan kome føre i målsøyler, `WHERE` og `ORDER BY`.
- `INSERT`: fleire rader `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` syntaksvalidering: eit manglande `RETURNING`, eit manglande arbitrasjonsmål eller ein `RETURNING WITH`-aliaskonflikt gjev alle `42601` ved parsetid; når berre éin side blir omskriven, gjev òg ein eksplisitt alias som kolliderer med standard `old`/`new` på den andre siden ein feil.
- `UPDATE`: `SET`-tilvising, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, join-kjelde, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/sti/`PROGRAM`, spørringskjelde og alle alternativaformer.

DDL og rettar:

- `CREATE/ALTER/DROP ORG`, `USE ORG` og sesjonsparametrar som `org` via `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kolonnebetingingar, tabellbetingingar, primær- og fremmandnøklar, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` med `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` og identitetskolonnar.
- `INDEX` med `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, delvise indeksar og tilgjengeligheitsmetodar, inkludert operatorklassane `vector_l2_ops`, `vector_cosine_ops` og `vector_ip_ops` for `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (kollonnaliste og `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: tilkoblingsstreng, publiseringsliste, `REFRESH`, `ENABLE`/`DISABLE` og alternativ.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Radnivåssikkerheit: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Styring og diagnostikk:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` med `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` og `FORMAT`-alternativ, samt `DO $$ ... $$`.
- Hjelpesettingar: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-uttale som ikkje er modellerte individvis (t.d. `REINDEX`) held kjerneord og omfang som `Stmt::Generic` etter å ha gått gjennom klamerpassing-validering; ugyldige uttale som startar med eit ukjend ord eller eit tal blir avvise som feil.

walsender-tekstreplikasjonsprotokollet blir tolka gjennom eit dedikert inngangspunkt som omgår SQL-lexeren, og dekkjer `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` og `START_REPLICATION`.

## Grensesnitt

### Inngangspunkt

- `parse`: Tolkar fleire `;`-skilte uttale og returnerer ein `Parsed` (eit `AstArena` pluss ei liste med toppnivå-`StmtId`-ar).
- `parse_with`: Tolkar fleire uttale i samsvar med `ParseOpt`; djupnsgrensa for rekursjon kan senkast.
- `parse_expression`: Tolkar eitt einskilt uttrykk og returnerer arenaen og ein `ExprAstId`.
- `parse_expression_with`: Tolkar eitt einskilt uttrykk i samsvar med `ParseOpt`.
- `parse_replication_cmd`: Tolkar ei walsender-replikasjonskommando og returnerer ein `ReplicationCmd`.
- `Lexer`: Sender ut `Token`-ar éin om gongen.
- `lookup`: Spyrer kompiletids-kjerneordstabellen.

### Nodapollar

- `AstArena`: Eitt enkelt nodapøl og ein pool for undernode-lenkjer; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-indeksar; `Span` registrerer eit byteområde.
- `NodeList`: Eit samanhengande undernodeområde; `list_slice` og `list_iter` krev ikkje allokering.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` og `Generic`.

### Uttrykk

- `Expr`: Kolonnreferansar, literalar, parameterar, unære/binære operasjonar, predikat frå `IS`-familien, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, typkast, indissar, feltval, funksjonskall, `CASE`, arrayar, rekkekonstruktørar, underspøyringar, `EXISTS`, `COLLATE`, `AT TIME ZONE` og `DEFAULT`.
- `TypeName`: Kvalifiserte namn, typmodifikatorar, arraydimensjonar og den tolkte `SqlType`-en.

### Diagnostikk

- `Error`: Kategori, melding, linje, kolonne og byteavstand; `sqlstate` returnerer `42601`, `54001` eller `22025`; `to_pg_diag` inneheld kjeldeposisjonen.
- Dersom innsneivingsdjupda overskridar `ParseOpt::max_depth` (standard 192; ei nullverdi gjenopprettar standardverdien), vert `stack depth limit exceeded` returnert.

## Regressjonssleus

Integrasjonstestar lastar alle Tier-1-suittar frå `tool/pg_manifest.json` og parsar kvart enkelt utsagn i `pg/src/test/regress/sql` einskilt.

Berre negative døme merkte som feil i `expected`, og fixture-fragment som aldri sendast til tjeneren—til dømes psql-variabelutvidingar (`:name`) og `\p`/`\r`-kommandoar for spøringsbuffera—blir skisteigne over; alle attverande Tier-1-utsagn må bli parsta utan feil.
