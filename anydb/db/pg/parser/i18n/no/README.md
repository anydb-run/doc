# anydb_parser

PostgreSQL 19 SQL-frontdel: enkeltpass DFA-ordskanner, flatt `AstArena` og parser for rekursiv nedbør.

Dekker spørringer, DML, DDL, rettigheter, transaksjoner, diagnostiske uttalelser, multiorganisasjonsutvidelser og logiske replikasjonskommandoer, med utvidede heltallstyper fra `i8`..`u128` og `$n` / `:name`-parametre.

Identifikatorer og litteraler lånes direkte fra kilde; nøkkelord klassifiseres via en kompilerings-tids-`phf`-tabell. Uttalelses-, uttrykks- og klausulnoder befinner seg i en sammenhengende nodepulje adressert av `StmtId`, `ExprAstId` og `NodeList`; ingen individuell node allokerer en `Box` eller innbygd `Vec`.

## Bruk

Tolk en spørring og inspiser CTE-er og mengdeoperasjoner:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Tolk en rekursiv CTE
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

Tolk DML og inspiser konfliktbehandling og `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Flerrader VALUES, ON CONFLICT og RETURNING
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

Bruk `parse_expression` når du kun tolker uttrykk:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Utvidede typer og navngitte parametre
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Uttalelsesdekning

Spørringer og datamanipulasjon:

- `SELECT`: `WITH [RECURSIVE]`, mengdeoperasjoner, grupperingssett, vinduer, `ORDER BY`/`LIMIT`/`FETCH`, låsing av rader, `FROM`-funksjoner, `WITH ORDINALITY` og `ROWS FROM`.
- Vektoroperatørene `<->`, `<=>`, `<#>` og `<+>` tolkes med generell operatørprioritet og kan forekomme i målskolonner, `WHERE` og `ORDER BY`.
- `INSERT`: flerrekkers `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` syntaksstyring: manglende `RETURNING`, manglende arbitreringmål, eller en `RETURNING WITH` aliaskonflikt gir alle `42601` ved parsing; når bare én side er omtolket, gir også en eksplisitt alias som kolliderer med standarden `old`/`new` på den andre siden en feil.
- `UPDATE`: `SET`-tilordning, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, join-kilde, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/sti/`PROGRAM`, spøringskilde og alle valgformer.

DDL og rettigheter:

- `CREATE/ALTER/DROP ORG`, `USE ORG` og sessjonsparametere som `org` via `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Spaltebegrensninger, tabellbegrensninger, primær-/fremmednøkler, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` med `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` og identitetskolonner.
- `INDEX` med `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, delvise indekser og tilgangsmetoder, inkludert `vector_l2_ops`, `vector_cosine_ops` og `vector_ip_ops` operatorklasser for `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (spalteliste og `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: tilkoblingsstreng, publikasjonsliste, `REFRESH`, `ENABLE`/`DISABLE`, og alternativer.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Radbasert sikkerhet: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontroll og diagnostikk:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` med `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, og `FORMAT`-alternativer, samt `DO $$ ... $$`.
- Verktøysetninger: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-utsagn som ikke er modellert individuelt (f.eks. `REINDEX`) beholder nøkkelordene og området sitt som `Stmt::Generic` etter å ha bestått klammerpar-validering; ugyldige utsagn som starter med et ukjent ord eller et tall, avvises som feil.

Walsender tekstreplikasjonsprotokollen analyseres gjennom et dedikert inngangspunkt som omgår SQL-lexeren, og dekker `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` og `START_REPLICATION`.

## Grensesnitt

### Inngangspunkter

- `parse`: Parserer flere `;`-separerte utsagn og returnerer en `Parsed` (en `AstArena` pluss en liste over toppnivå-`StmtId`-er).
- `parse_with`: Parserer flere utsagn iht. `ParseOpt`; grensen for rekursjonsdybde kan senkes.
- `parse_expression`: Parserer et enkelt uttrykk og returnerer arenaen og en `ExprAstId`.
- `parse_expression_with`: Parserer et enkelt uttrykk iht. `ParseOpt`.
- `parse_replication_cmd`: Parserer en walsender-replikasjonskommando og returnerer en `ReplicationCmd`.
- `Lexer`: Utgir `Token`-er én av gangen.
- `lookup`: Søker i kompileringsnøkkeltabelen.

### Knutepooler

- `AstArena`: En enkelt knutepool og underknute-lenkepool; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-indekshendler; `Span` registrerer et byteintervall.
- `NodeList`: Et sammenhengende underknuteintervall; `list_slice` og `list_iter` krever ingen allokering.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` og `Generic`.

### Uttrykk

- `Expr`: Spaltreferanser, literaler, parametere, unære/binære operasjoner, predikater fra `IS`-familien, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, typekastinger, indekser, feltvalg, funksjonskall, `CASE`, arrayer, radkonstruktører, subforespørringer, `EXISTS`, `COLLATE`, `AT TIME ZONE` og `DEFAULT`.
- `TypeName`: Kvalifiserte navn, typemodifikatorer, arraydimensjoner, og den parsede `SqlType`.

### Diagnostikk

- `Error`: Kategori, melding, linje, kolonne og byteforskyvning; `sqlstate` returnerer `42601`, `54001` eller `22025`; `to_pg_diag` inneholder den online posisjonen.
- Hvis inngrepsdybden overskrider `ParseOpt::max_depth` (standard 192; en nullverdi gjenoppretter standardverdien), returneres `stack depth limit exceeded`.

## Regresjonsgate

Integrasjonstester laster alle Tier-1-suiter fra `tool/pg_manifest.json` og parserer hver statement i `pg/src/test/regress/sql` individuelt.

Kun negative eksempler markert som feil i `expected`, og fixture-fraser som aldri sendes til tjeneren—slik som psql-variabelekspansjoner (`:name`) og `\p`/`\r`-spørringsbufferkommandoer—blir hoppet over; alle gjenværende Tier-1-statements må parseres uten feil.
