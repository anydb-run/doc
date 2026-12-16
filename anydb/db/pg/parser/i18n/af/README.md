# anydb_parser

PostgreSQL 19 SQL-voorfront: enkelgang DFA-lexikeer, plat `AstArena` en rekursiewe aftogontleder.

Deck vrae, DML, DDL, bevoegdhede, transaksies, diagnostiese stellings, multi-org-uitbreidings en logiese replikasie-opdragte, met uitgebreide heelgetal-tipes van `i8`..`u128` en `$n` / `:name`-parameters.

Identifiers en literals word direk uit die bron geleen; sleutelwoorde word geklassifiseer deur 'n op kompiltied `phf`-tabel. Stelling-, uitdrukking- en klousel-knope is in 'n aaneenlopende knoppool gevestig, geadresseer deur `StmtId`, `ExprAstId` en `NodeList`; geen individuele knoop allokeer 'n `Box` of 'n geneste `Vec` nie.

## Gebruik

Ontleed 'n vrag en ondersoek CTE's en steloperasies:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Ontleed 'n rekursiewe CTE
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

Ontleed DML en ondersoek konflikbehandeling en `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Multi-ry VALUES, ON CONFLICT en RETURNING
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

Gebruik `parse_expression` wanneer slegs uitdressings ontleed word:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Uitgebreide tipes en genoomde parameters
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Stellingbedekking

Vrae en data-manipulasie:

- `SELECT`: `WITH [RECURSIVE]`, steloperasies, groeperingstelle, vensters, `ORDER BY`/`LIMIT`/`FETCH`, ry-opsper, `FROM`-funksies, `WITH ORDINALITY` en `ROWS FROM`.
- Vektoroperateurs `<->`, `<=>`, `<#>`, `<+>` word met generiese operatorprecedensie ontleed en kan in teikenkolomme, `WHERE` en `ORDER BY` voorkom.
- `INSERT`: veelry `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT`-sintaksbeperking: 'n ontbrekende `RETURNING`, 'n ontbrekende arbitrasieteen, of 'n `RETURNING WITH`-benaamdingkonflik lewer almal `42601` tydens sintaksontleding; wan slegs een kant herskryf word, veroorsaak 'n eksplisiete benaming wat bots met die verstelde `old`/`new` op die ander kant ook 'n fout.
- `UPDATE`: `SET`-toewysing, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, bronnoppel, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/pad/`PROGRAM`, brongoed, en alle opsievorms.

DDL en bevoegdhede:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, en sessieparameters soos `org` via `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kolombeperkings, tabelbeperkings, primêre/buitelandse sleutels, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` met `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, en identiteitskolomme.
- `INDEX` met `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, gedeeltelike indeksse, en toegangsmetodes, insluitend die `vector_l2_ops`, `vector_cosine_ops`, en `vector_ip_ops`-operatorklasse vir `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (kolomlys en `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: verbindingsreeks, publikasielys, `REFRESH`, `ENABLE`/`DISABLE`, en opsies.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Veiligheid op ryvlak: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Beheer en diagnostiek:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` met `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, en `FORMAT`-opsies, asook `DO $$ ... $$`.
- Bykomstighedstatements: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-stellings wat nie individuut gemodelleer is nie (bv. `REINDEX`) behou hul sleutelwoorde en bereik as `Stmt::Generic` na hulle die haakies-ooreenkomstoets bestaan; ongeldige stellings wat begin met 'n onbekende woord of 'n getal word as foute verwerp.

Die walsender-tekstereplikasieprotokol word via 'n toegewyde instappunt ontleed wat die SQL-lexer omseil, en dek `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` en `START_REPLICATION`.

## Koppelvlakke

### Instappunte

- `parse`: Ontleed veelvoudige `;`-geskeelde stellings en keer 'n `Parsed` terug ('n `AstArena` plus 'n lys van boontehoofse `StmtId`s).
- `parse_with`: Ontleed veelvoudige stellings volgens `ParseOpt`; die resursiediepte-beperking kan verlaag word.
- `parse_expression`: Ontleed 'n enkele uitdrukking en keer die arena en 'n `ExprAstId` terug.
- `parse_expression_with`: Ontleed 'n enkele uitdrukking volgens `ParseOpt`.
- `parse_replication_cmd`: Ontleed 'n walsender-replikasieopdrag en keer 'n `ReplicationCmd` terug.
- `Lexer`: Stuur `Token`s een vir een uit.
- `lookup`: Vra die kompileertyd-sleutelwoordtabelle na.

### Knoppiespoele

- `AstArena`: 'n Enkele knoppiespoel en sub-knoppieskoppelpoel; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-indeks-handvatsels; `Span` teken 'n biete-reeks op.
- `NodeList`: 'n Aaneenlopende sub-knoppie-bereik; `list_slice` en `list_iter` vereis geen toewysing nie.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` en `Generic`.

### Uitdrukkings

- `Expr`: Kolomverwysings, letterlikes, parameters, unêre/bînêre operasies, `IS`-familie-predikate, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, omskakelings, subindisse, veldkeuses, funksieoproepies, `CASE`, reekse, ry-konstruktors, subvrae, `EXISTS`, `COLLATE`, `AT TIME ZONE` en `DEFAULT`.
- `TypeName`: Gekwalifiseerde name, tipe-aanduiders, reeks-dimensies en die ontlede `SqlType`.

### Diagnostiek

- `Error`: Kategory, boodskap, lyn, kolom en biete-verskuiw; `sqlstate` keer `42601`, `54001` of `22025` terug; `to_pg_diag` sluit die aanlynposisie in.
- As die genestingsdiepte `ParseOpt::max_depth` oorskry (standaard 192; 'n nulwaarde herstel die standaard), word `stack depth limit exceeded` teruggegee.

## Terugregpoort

Integrasieteste laai alle Tier-1-suite uit `tool/pg_manifest.json` en ontleed elke statement in `pg/src/test/regress/sql` individueel.

Slegs negatiewe voorbeelde wat as foute in `expected` gemerk is, en oprigtingsfragmente wat nooit na die bediener gestuur word nie—soos psql-variabele-uitbreidings (`:name`) en `\p`/`\r` query-buffer-opdragte—word oorgesprong; alle oorblywende Tier-1-statements moet sonder enige foute ontleed word.
