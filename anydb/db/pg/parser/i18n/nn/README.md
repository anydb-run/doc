# anydb_parser

PostgreSQL 19 SQL-frontend: éinpass DFA-lexikar, flat `AstArena` og rekursiv nedstigningsparser.

Dekkar spørringar, DML, DDL, løyve, transaksjonar, diagnostiske setningar, fleirorganisasjonsutvidingar og kommandoar for logisk replikering; støttar utvida heiltalstypar frå `i8` til `u128` og parametrar som `$n` / `:name`.

Identifikatorar og literalar blir lånte direkte frå kjeldekoden; nøkkelord klassifiserast med ei `phf`-tabell under kompilering. Setnings-, uttrykks- og klausulnoder held til i ein samanhengande nodepool og blir adresserte med `StmtId`, `ExprAstId` og `NodeList`; ingen enkeltnode allokerer `Box` eller innebygd `Vec`.

## Bruk

Parset spørringar og kontrollerte CTE og mengdeoperasjonar:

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

Parset DML og kontrollerte konflikthandsaming og `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES med fleire rekker, ON CONFLICT og RETURNING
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

Bruk `parse_expression` når du berre skal parse uttrykk:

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

Spøyringar og datahending:

- `SELECT`: `WITH [RECURSIVE]`, mengdeoperasjonar, grupperingsmengder, vindauge, `ORDER BY`/`LIMIT`/`FETCH`, radlåsing, `FROM`-funksjonar, `WITH ORDINALITY` og `ROWS FROM`.
- Vektoroperatorane `<->`, `<=>`, `<#>` og `<+>` blir parset med vanleg operatorprioritet og kan stå i målkolonnene, `WHERE` og `ORDER BY`.
- `INSERT`: fleire rader `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19-syntaksport for `DO SELECT`: manglande `RETURNING`, manglande skiljeobjekt eller namnekonflikt med aliaset `RETURNING WITH` gir feilkoden `42601` under parsing. Når berre éi side blir overskriven, utløyser òg eksplisitte alias som står i konflikt med standard `old`/`new` på den andre sida ein feil.
- `UPDATE`: `SET`-tilvising, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, join-kjelde, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/sti/`PROGRAM`, spørringsdatakjelder og alle alternativformene.

DDL og rettar:

- `CREATE/ALTER/DROP ORG`, `USE ORG` og øktsparametrar som blir sette med `SET`/`SHOW`/`RESET` (til dømes `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kolonnebegrensingar, tabellbegrensingar, primær- og framandnøkklar, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` med `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` og identitetskolonnar.
- `INDEX` med `UNIQUE`, `CONCURRENTLY` og `INCLUDE`, delindeksar og tilgangsmetodar (inkludert operatorklassane `vector_l2_ops`, `vector_cosine_ops` og `vector_ip_ops` for `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (med kolonneliste og `WHERE`) og `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: sambandsstrengar, publiseringslister, `REFRESH`, `ENABLE`/`DISABLE` og alternativ.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Radnivåssikkerheit: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Styring og diagnostikk:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` med alternativa `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` og `FORMAT`, samt `DO $$ ... $$`.
- Praktiske setningar: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN` og `DISCARD`.

PostgreSQL-setningar som ikkje blir modellerte separat (til dømes `REINDEX`) blir, etter at parentesmatchinga er kontrollert, bevarte som `Stmt::Generic` med nøkkelordet og omfanget sitt. Ugyldige setningar som byrjar med eit ukjent ord eller tal blir avviste som feil.

Tekstreplikeringprotokollen til walsender blir parset via eit eige inngangspunkt som går rundt SQL-lexikaren og omfattar `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` og `START_REPLICATION`.

## Grensesnitt

### Inngangspunkt

- `parse`: Parset fleire setningar skilde med `;` og returnerer ein `Parsed` (som inneheld ein `AstArena` og ei liste over `StmtId` på toppnivå).
- `parse_with`: Parset fleire setningar ut frå `ParseOpt`; kan redusere grensa for rekursjonsdjupna.
- `parse_expression`: Parset eitt uttrykk og returnerer arenaen og ein `ExprAstId`.
- `parse_expression_with`: Parset eitt uttrykk ut frå `ParseOpt`.
- `parse_replication_cmd`: Parset walsender-replikeringskommandoar og returnerer ein `ReplicationCmd`.
- `Lexer`: Leverer `Token` éin etter éin.
- `lookup`: Spyrer kompiletids-kjerneordstabellen.

### Nodapollar

- `AstArena`: Éin nodepool og éin barnlenkepool; tilbyr metodane `push`, `push_expr`, `push_stmt` og `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-indekshandtak; `Span` registrerer byteområdet.
- `NodeList`: Eit samanhengande område med barnenoder; `list_slice` og `list_iter` krev ingen minneallokering.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` og `Generic`.

### Uttrykk

- `Expr`: kolonreferanse, litteral, parameter, unære/binære operasjonar, predikat i `IS`-familien, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, typkonvertering, indeks, feltval, funksjonstilkall, `CASE`, array, radekonstruktør, delspørring, `EXISTS`, `COLLATE`, `AT TIME ZONE` og `DEFAULT`.
- `TypeName`: kvalifisert namn, typmodifikatorar, dimensjonar for arrayar og den analyserte `SqlType`.

### Diagnostikk

- `Error`: kategoriar, meldingar, linjetal, kolonnummer og byteforskyving; `sqlstate` returnerer `42601`, `54001` eller `22025`; `to_pg_diag` inneheld posisjonsinformasjon.
- Dersom nestingsdjupnet overstig `ParseOpt::max_depth` (standardverdi 192; nullverdi gjenoppretter standardverdien), returneres `stack depth limit exceeded`.

## Regresjonsgate

Integrasjonstestane laster alle testsett i første-nivå frå `tool/pg_manifest.json` og parsar kvar setning i `pg/src/test/regress/sql` for seg.

Bert hoppa over negative døme merkte som feil i `expected`, og fixture-fragment som aldri sendast til serveren (t.d. psql-variabelutvikling (`:name`) og `\p`/`\r`-spørringsbufferkommandoar); alle øvrige første-nivå-setningar må bli analysert utan feil – null feil.
