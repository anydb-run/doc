# anydb_parser

PostgreSQL 19 SQL-frontend: en DFA-lexer med én gjennomgang, en flat `AstArena` og en rekursiv nedstigningsparser.

Dekker søk, DML, DDL, rettigheter, transaksjoner, diagnostiske setninger, fleroppgaveutvidelser og kommandoer for logisk replikering, med støtte for utvidede heltallstyper fra `i8` til `u128` samt parametrer `$n` / `:name`.

Identifikatorer og literaler lånes direkte fra kildekoden; nøkkelord klassifiseres via en `phf`-tabell under kompilering. Setnings-, uttrykks- og klausulnoder befinner seg i en sammenhengende nodepool og adresseres med `StmtId`, `ExprAstId` og `NodeList`; ingen enkeltknute allokeres med `Box` eller innebygd `Vec`.

## Bruk

Parser søk og kontrollerer CTE-er og mengdeoperasjoner:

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

Parser DML og kontrollerer konfliktbehandling og `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES med flere rader, ON CONFLICT og RETURNING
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

Bruk `parse_expression` når bare uttrykk skal parses:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Utvidede typer og navngitte parametere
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

- `SELECT`: `WITH [RECURSIVE]`, mengdeoperasjoner, grupperingssett, vinduer, `ORDER BY`/`LIMIT`/`FETCH`, radlåsing, `FROM`-funksjoner, `WITH ORDINALITY` og `ROWS FROM`.
- Vektoroperatorene `<->`, `<=>`, `<#>` og `<+>` parses med standard operatørprioritet og kan forekomme i målkolonner, `WHERE` og `ORDER BY`.
- `INSERT`: flerrekkers `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Syntaksport for PG 19 `DO SELECT`: manglende `RETURNING`, manglende mål for konfliktavklaring eller konflikt med aliaset i `RETURNING WITH` gir alle `42601` under parsing. Når bare én side overskrives, utløser også eksplisitte aliaser som står i konflikt med standard `old`/`new` på den andre siden en feil.
- `UPDATE`: `SET`-tilordning, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, join-kilde, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/stier/`PROGRAM`, datakilder for søk, samt alle alternativformene.

DDL og rettigheter:

- `CREATE/ALTER/DROP ORG`, `USE ORG` og øksepresetter som settes med `SET`/`SHOW`/`RESET` (for eksempel `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kolonnebegrensninger, tabellbegrensninger, primær- og fremmednøkler, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` med `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` og identitetskolonner.
- `INDEX` med `UNIQUE`, `CONCURRENTLY` og `INCLUDE`, delindekser og tilgangsmetoder (inkludert operatorklassene `vector_l2_ops`, `vector_cosine_ops` og `vector_ip_ops` for `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (med kolonnelister og `WHERE`) og `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: tilkoblingsstrenger, publiseringslister, `REFRESH`, `ENABLE`/`DISABLE` og alternativer.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Radbasert sikkerhet: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontroll og diagnostikk:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` med alternativene `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` og `FORMAT`, samt `DO $$ ... $$`.
- Praktiske setninger: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN` og `DISCARD`.

PostgreSQL-setninger som ikke modelleres separat (for eksempel `REINDEX`) beholdes som `Stmt::Generic` etter at parenteser og tilhørighet er kontrollert; ugyldige setninger som begynner med et ukjent ord eller tall, avslås som feil.

Tekstreplikkeringsprotokollen til walsender parses via en egen inngang som omgår SQL-lexeren, og dekker `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` og `START_REPLICATION`.

## Grensesnitt

### Innganger

- `parse`: parser flere setninger skilt med `;` og returnerer en `Parsed` (som inneholder en `AstArena` og en liste over `StmtId` på toppnivå).
- `parse_with`: parser flere setninger i henhold til `ParseOpt`; kan redusere grensen for rekursjonsdybde.
- `parse_expression`: parser ett enkelt uttrykk og returnerer en arena og en `ExprAstId`.
- `parse_expression_with`: parser ett enkelt uttrykk i henhold til `ParseOpt`.
- `parse_replication_cmd`: parser replikeringskommandoer fra walsender og returnerer en `ReplicationCmd`.
- `Lexer`: returnerer `Token` én etter én.
- `lookup`: Søker i kompileringsnøkkeltabelen.

### Knutepooler

- `AstArena`: én enkelt nodepool og én nodepool for barnelenker; tilbyr metodene `push`, `push_expr`, `push_stmt` og `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-indekshåndtak; `Span` registrerer byteområder.
- `NodeList`: et sammenhengende område med barnenoder; `list_slice` og `list_iter` krever ingen minneallokering.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` og `Generic`.

### Uttrykk

- `Expr`: kolonnehenvisninger, literaler, parametere, unære/binære operasjoner, `IS`-predikater, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, typekonverteringer, indeksering, feltvalg, funksjonsanrop, `CASE`, arrayer, radkonstruktorer, delspørringer, `EXISTS`, `COLLATE`, `AT TIME ZONE` og `DEFAULT`.
- `TypeName`: kvalifiserte navn, typemodifikatorer, arraydimensjoner og den analyserte `SqlType`.

### Diagnostikk

- `Error`: kategori, melding, linjenummer, kolonnenummer og byteoffset; `sqlstate` returnerer `42601`, `54001` eller `22025`; `to_pg_diag` inneholder posisjonsinformasjon.
- Dersom nøstingsdybden overstiger `ParseOpt::max_depth` (standardverdi 192; nullverdi gjenoppretter standardverdien), returneres `stack depth limit exceeded`.

## Regresjonsport

Integrasjonstestene laster alle testsett på øverste nivå fra `tool/pg_manifest.json` og analyserer hver setning i `pg/src/test/regress/sql` én etter én.

Bare negative eksempler merket som feil i `expected` og fixture-deler som aldri sendes til serveren (for eksempel psql-variabelutvidelser (`:name`) og `\p`/`\r`-kommandoer for spørringsbufferen) utelates; alle øvrige setninger på øverste nivå må analyseres uten feil – null feil er tillatt.
