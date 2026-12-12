# anydb_parser

PostgreSQL 19 SQL-frontend: DFA-ordbehandlar for einskanning, flat `AstArena` og rekursiv nedstigningsparser.

Støttar spørringar, DML, DDL, løyve, transaksjonar, diagnostiske setningar, fleirbrukarutvidingar og kommandoar for logisk replikering, og tilbyr dei utvida heiltalskategoriane `i8`..`u128` og parametrane `$n` og `:name`.

Identifikatorar og literalar blir lånte direkte frå kjeldekoden, medan nøkkelord blir klassifiserte med ein `phf`-tabell under kompilering; nodar for setningar, uttrykk og klausular blir lagde i ein samanhengande nodepulje og adresserte med `StmtId`, `ExprAstId` og `NodeList`, utan at ein enkelt node skaper `Box` eller fletta `Vec`.

## Bruk

Parset spørringar og kontroller CTE og mengdeoperasjonar:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Parset rekursive CTE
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

Parset DML og kontroller konflikthandsaming og `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Fleire radar med VALUES, ON CONFLICT og RETURNING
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

Når du berre parset uttrykk, bruk `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Utvida typar og namngjevne parametrar
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Dekning av setningar

Spørringar og datahandsaming:

- `SELECT`: `WITH [RECURSIVE]`, mengdeoperasjonar, grupperingsmengder, vindauge, `ORDER BY`/`LIMIT`/`FETCH`, radelåsing, `FROM`-funksjonar, `WITH ORDINALITY` og `ROWS FROM`.
- Vektoroperatorane `<->`, `<=>`, `<#>` og `<+>` blir parset etter prioriteten til generelle operatorar og kan brukast i utvalskolonnar, `WHERE` og `ORDER BY`.
- `INSERT`: fleire rekker med `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` syntaksvalidering: manglande `RETURNING`, manglande konfliktrampe eller aliaskonflikt i `RETURNING WITH` gir alle `42601` ved parsing; når berre éin side blir endra, gir òg eit eksplisitt alias som har same namn som standardaliaset `old`/`new` på den andre siden feil.
- `UPDATE`: tildeling med `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, kjelde for sambinding, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/sti/`PROGRAM`, kjelde som spørring og alle alternativformene.

DDL og løyve:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT` og øktsparametrar som `tenant` i `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kolonnebegrensingar, tabellbegrensingar, primær- og framandnøkklar, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` i `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT` og identitetskolonnar.
- `INDEX`-alternativa `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, delindeksar og tilgangsmetodar, inkludert operatorklassane `vector_l2_ops`, `vector_cosine_ops` og `vector_ip_ops` for `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (med kolonneliste og `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: tilkoplingsstreng, liste over publikasjonar, `REFRESH`, `ENABLE`/`DISABLE` og alternativ.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Rekkjenivå-sikkerheit: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Styring og diagnostikk:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN`-alternativa `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` og `FORMAT`, samt `DO $$ ... $$`.
- Strukturerte verktøysetningar: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-setningar som ikkje er modellerte éin for éin (til dømes `REINDEX`) blir, etter at parentesparet er godkjent, haldne att som `Stmt::Generic` med nøkkelord og omfang intakte; ugyldige setningar som byrjar med ukjende ord eller siffer gir feil direkte.

Tekstprotokollen til walsender blir analysert via ein eigen inngang utanom SQL-lexaren, og dekkjer `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` og `START_REPLICATION`.

## Grensesnitt

### Inngangar

- `parse`: Analyserer fleire setningar skilde med `;` og returnerer `Parsed` (ein `AstArena` og ei liste over `StmtId` på toppnivå).
- `parse_with`: Analyserer fleire setningar etter `ParseOpt`, og den øvste rekursjonsdjupna kan reduserast.
- `parse_expression`: Analyserer eitt uttrykk og returnerer arena og `ExprAstId`.
- `parse_expression_with`: Analyserer eitt uttrykk etter `ParseOpt`.
- `parse_replication_cmd`: Analyserer éi replikeringskommando frå walsender og returnerer `ReplicationCmd`.
- `Lexer`: Produserer `Token` éin etter éin.
- `lookup`: Slår opp i nøkkelordtabellen for kompileringstid.

### Nodebasseng

- `AstArena`: Eit enkelt nodebasseng og eit basseng for lenkjer mellom undernodar; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-indekshandtak; `Span` registrerer byteintervall.
- `NodeList`: Kontinuerlege intervall av undernodar; `list_slice` og `list_iter` krev ingen allokering.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` og `Generic`.

### Uttrykk

- `Expr`: Kolonnerreferansar, literalar, parametrar, unaryre/binære operasjonar, `IS`-predikat, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, typekasting, indeksing, feltval, funksjonskall, `CASE`, arrayar, radkonstruksjonar, underspurningar, `EXISTS`, `COLLATE`, `AT TIME ZONE` og `DEFAULT`.
- `TypeName`: Kvalifiserte namn, typemodifikatorar, arraydimensjonar og den analyserte `SqlType`.

### Diagnostikk

- `Error`: Kategori, melding, linje, kolonne og byteavvik; `sqlstate` returnerer `42601`, `54001` eller `22025`, og `to_pg_diag` legg ved nettverksposisjonen.
- Dersom den fletta djupna overstig `ParseOpt::max_depth` (standard 192; null gjenopprettar standardverdien), blir `stack depth limit exceeded` returnert.

## Regressionsgrense

Integrasjonstestane les alle Tier-1-pakkar frå `tool/pg_manifest.json` og analyserer setningane i `pg/src/test/regress/sql` éin etter éin.

Berre negativtestar med `expected` merkte som feil, i tillegg til psql-variabelutvidingar (`:name`) og klipp frå `\p`/`\r`-spørjebuffere som ikkje blir sende til tenesta, blir hoppa over; alle andre Tier-1-setningar må analyserast utan feil.
