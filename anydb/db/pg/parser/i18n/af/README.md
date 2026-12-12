# anydb_parser

PostgreSQL 19 SQL-voorkant: 'n DFA-lexer vir 'n enkele deurloping, 'n plat `AstArena` en 'n rekursiewe dalingsparser.

Omvat opvrae, DML, DDL, magte, transaksies, diagnose-instruksies, multi-tenant-uitbreidings en logiese replikasie-opdragte, en bied die uitgebreide heelgetaltipes `i8`..`u128` en die parameters `$n` en `:name`.

Identifiseerders en literale word direk uit die bronkode geleen, terwyl sleutelwoorde tydens kompilering deur die `phf`-tabel geklassifiseer word; instruksie-, uitdrukking- en kousa-knope word in 'n aaneenlopende knooppool geplaas en met `StmtId`, `ExprAstId` en `NodeList` toegespreek, sonder dat 'n enkele knoop 'n `Box` of 'n geneste `Vec` genereer.

## Gebruik

Ontleed opvrae en kontroleer CTE's en versamelingsoperasies:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Ontleed rekursiewe CTE's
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

Ontleed DML en kontroleer botsingshantering en `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Meervoudige reëls met VALUES, ON CONFLICT en RETURNING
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

Gebruik `parse_expression` wanneer slegs uitdrukkings ontleed word:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Uitgebreide tipes en benoemde parameters
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Instruksie-omvang

Opvrae en datahantering:

- `SELECT`: `WITH [RECURSIVE]`, versamelingsoperasies, groeperingsversamelings, vensters, `ORDER BY`/`LIMIT`/`FETCH`, reëlsvergrendeling, `FROM`-funksies, `WITH ORDINALITY` en `ROWS FROM`.
- Vektoroperatore `<->`, `<=>`, `<#>` en `<+>` word volgens die prioriteit van algemene operatore ontleed en kan in die doelkolom, `WHERE` en `ORDER BY` gebruik word.
- `INSERT`: meervoudige reëls met `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]` en `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19-sintaksisbeperkinge vir `DO SELECT`: die afwesigheid van `RETURNING`, die afwesigheid van 'n arbitras
- `UPDATE`: `SET`-toewysings, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, verbindingsbron, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/pad/`PROGRAM`, opvragbron en alle opsievorms.

DDL en regte:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, asook `SET`/`SHOW`/`RESET` `tenant` ensessieparameters.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kolombeperkings, tabelbeperkings, primêre en buitelandse sleutels, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` se `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, identiteitskolomme.
- `INDEX` se `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, gedeeltelike indekse en toegangsmetodes, insluitende `hnsw`/`ivfflat` se `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` operatorklasse.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (kolomlys en `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: verbindingsreeks, publikasielys, `REFRESH`, `ENABLE`/`DISABLE` en opsies.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Rievlak-beveiliging: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Beheer en diagnostiek:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` se `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` en `FORMAT`-opsies, asook `DO $$ ... $$`.
- Gestruktureerde nutsstatamente: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-aanwysings wat nie een-vir-een gemodelleer is nie (soos `REINDEX`) behou die sleutelwoord en omvang as `Stmt::Generic` nadat die hakiespaaringsvalidering geslaag het; ongeldige aanwysings wat met 'n onbekende woord of syfer begin, veroorsaak direk 'n fout.

Die walsender-replikatieteksprotokol word deur 'n onafhanklike invoerpunt ontleed, sonder om die SQL-lexikalisator te gebruik, en dek `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` en `START_REPLICATION`.

## Koppelvlak

### Invoerpunt

- `parse`: Ontleed verskeie aanwysings wat deur `;` geskei word en gee `Parsed` terug ('n `AstArena` en 'n lys van boontse `StmtId`s).
- `parse_with`: Ontleed verskeie aanwysings volgens `ParseOpt`; die maksimum rekursiediepte kan verlaag word.
- `parse_expression`: Ontleed 'n enkele uitdrukking en gee die arena en 'n `ExprAstId` terug.
- `parse_expression_with`: Ontleed 'n enkele uitdrukking volgens `ParseOpt`.
- `parse_replication_cmd`: Ontleed 'n enkele walsender-replikeringsopdrag en gee 'n `ReplicationCmd` terug.
- `Lexer`: Lewer `Token`s een vir een.
- `lookup`: Soek in die kompilasietyd-sleutelwoordtabel.

### Knoppool

- `AstArena`: 'n Enkele knoppool en 'n subknoop-skakelpoel; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-indeksgehandigdes; `Span` teken 'n byteomvang.
- `NodeList`: 'n aaneenlopende subknoop-omvang; `list_slice` en `list_iter` benodig geen toewysing nie.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` en `Generic`.

### Uitdrukkings

- `Expr`: Kolomverwysings, literale, parameters, unêre/binêre operasies, `IS`-reeks-predikate, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, tipeomskakelings, subskripte, veldkeuses, funksieaanroepe, `CASE`, arrays, rykonstruksies, subkwesties, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: Gekwalifiseerde naam, typeroderskrifte, reedimensionaliteite en die ontleede `SqlType`.

### Diagnostiek

- `Error`: Kategorie, boodskap, reël, kolom en byteverskuiwing; `sqlstate` gee `42601`, `54001` of `22025` terug, en `to_pg_diag` sluit die lynposisie in.
- As die geneste diepte `ParseOpt::max_depth` (standaard 192; 'n nulwaarde herstel die standaard) oorskry, word `stack depth limit exceeded` teruggegee.

## Regressiepoort

Geïntegreerde toetse lees alle Tier-1-suties uit `tool/pg_manifest.json` en ontleed die aanwysings in `pg/src/test/regress/sql` een vir een.

Slegs negatiewe gevalle wat as foute in `expected` gemerk is, asook klemstukfragmente wat nie na die bediener gestuur word soos psql-variabele-uitbreiding (`:name`) en `\p`/`\r`-kwestiebuffers, word oorgeslaan; al die oorblywende Tier-1-aanwysings moet sonder enige ontleedingsfoute slaag.
