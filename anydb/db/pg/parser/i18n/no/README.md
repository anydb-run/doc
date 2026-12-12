# anydb_parser

PostgreSQL 19 SQL-frontend: DFA-ordbehandler for enkeltgjennomløp, flat `AstArena` og rekursiv nedstigningsparser.

Støtter spørringer, DML, DDL, rettigheter, transaksjoner, diagnostiske setninger, flertileierutvidelser og kommandoer for logisk replikering, samt utvidede heltallstyper fra `i8`..`u128` og parametrer som `$n` og `:name`.

Identifikatorer og literaler lånes direkte fra kildekoden, mens nøkkelord klassifiseres via en `phf`-tabell under kompilering. Setnings-, uttrykks- og klausulnoder lagres i en sammenhengende nodepool og adresseres med `StmtId`, `ExprAstId` og `NodeList`; ingen enkeltnode skaper en `Box` eller en nestede `Vec`.

## Bruk

Parser spørringer og kontrollerer CTE-er og mengdeoperasjoner:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Parser rekursive CTE-er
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
  // Flere rader med VALUES, ON CONFLICT og RETURNING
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

Når bare uttrykk skal parses, brukes `parse_expression`:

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

## Dekning av setninger

Spørringer og databehandling:

- `SELECT`: `WITH [RECURSIVE]`, mengdeoperasjoner, grupperingssett, vinduer, `ORDER BY`/`LIMIT`/`FETCH`, radlåsing, `FROM`-funksjoner, `WITH ORDINALITY` og `ROWS FROM`.
- Vektoroperatorene `<->`, `<=>`, `<#>` og `<+>` parsers etter prioriteten til generelle operatorer og kan brukes i målkolonner, `WHERE` og `ORDER BY`.
- `INSERT`: flere rader med `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]` og `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT`-syntaksstørvakt: Manglende `RETURNING`, manglende konfliktmål eller navnekollisjon i `RETURNING WITH`-aliaser gir `42601` under parsing; ved endring av bare én side gir også et eksplisitt alias som er navnesammenfall med standardaliaset `old`/`new` på den andre siden, en feil.
- `UPDATE`: `SET`-tildeling, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, kildekobling, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/sti/`PROGRAM`, spørrekilde og alle alternativformene.

DDL og tillatelser:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT` samt økseparametre som `tenant` i `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kolonnebegrensninger, tabellbegrensninger, primær- og fremmednøkler, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` i `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, identitetskolonner.
- `UNIQUE`, `CONCURRENTLY` og `INCLUDE` for `INDEX`, delindekser og tilgangsmetoder, inkludert `hnsw`/`ivfflat`-operatortyper `vector_l2_ops`, `vector_cosine_ops` og `vector_ip_ops`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (med kolonneliste og `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: forbindelsesstreng, publiseringsliste, `REFRESH`, `ENABLE`/`DISABLE` og alternativer.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Radnivåsikkerhet: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontroll og diagnostikk:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN`-valgene `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` og `FORMAT`, samt `DO $$ ... $$`.
- Strukturerte verktøysetninger: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-setninger som ikke modelleres én for én (f.eks. `REINDEX`) beholdes som `Stmt::Generic` med nøkkelord og omfang intakt etter at parentesparing er validert; ugyldige setninger som begynner med ukjente ord eller tall gir feil direkte.

Tekstprotokollen for walsender-replisering analyseres av et eget inngangspunkt, ikke gjennom SQL-tokenisereren, og dekker `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` og `START_REPLICATION`.

## Grensesnitt

### Inngangspunkter

- `parse`: Analyserer flere setninger skilt med `;` og returnerer `Parsed` (`AstArena` og en toppnivå-liste av `StmtId`).
- `parse_with`: Analyserer flere setninger i henhold til `ParseOpt`, med justerbar øvre grense for rekursjonsdybde.
- `parse_expression`: Analyserer ett enkelt uttrykk og returnerer arena og `ExprAstId`.
- `parse_expression_with`: Analyserer ett enkelt uttrykk i henhold til `ParseOpt`.
- `parse_replication_cmd`: Analyserer én walsender-repliseringskommando og returnerer `ReplicationCmd`.
- `Lexer`: Produserer `Token`-er én etter én.
- `lookup`: Slår opp i nøkkelordtabellen fra kompileringstidspunktet.

### Nodebasseng

- `AstArena`: Ett enkelt nodebasseng og et lenkebasseng for undernoder; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-indekshåndtak; `Span` registrerer byteintervall.
- `NodeList`: Sammenhengende intervall av undernoder; `list_slice`, `list_iter` krever ingen allokering.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` og `Generic`.

### Uttrykk

- `Expr`: Kolonreferanser, literaler, parametere, unære/binære operasjoner, `IS`-seriens predikater, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, typekonvertering, indeksering, feltvalg, funksjonsanrop, `CASE`, arrayer, radkonstruksjon, subspørringer, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: Kvalifiserte navn, typemodifikatorer, arraydimensjoner og den analyserte `SqlType`.

### Diagnostikk

- `Error`: Kategori, melding, linje, kolonne og byteforskyvning; `sqlstate` returnerer `42601`, `54001` eller `22025`, `to_pg_diag` inkluderer posisjon i linjen.
- Hvis den innestegte dybden overskrider `ParseOpt::max_depth` (standard 192, nullverdi gjenoppretter standard) returneres `stack depth limit exceeded`.

## Regresjonsgrense

Integrasjonstestene leser alle Tier-1-pakkene fra `tool/pg_manifest.json` og analyserer setningene i `pg/src/test/regress/sql` én for én.

Bare negativtester merket som feil i `expected`, samt psql-variabelutvidelser (`:name`) og `\p`/`\r`-forespørselsbuffere og andre testfragmenter som ikke sendes til serveren, utelates; alle øvrige Tier-1-setninger har null analysfeil.
