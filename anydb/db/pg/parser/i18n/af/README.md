# anydb_parser

PostgreSQL 19 SQL-voorkant: ’n enkele-aanloop-DFA-leksikalisator, ’n plat `AstArena` en ’n rekursiewe-afdalingsparser.

Dek opvrae, DML, DDL, magte, transaksies, diagnosestatamente, multi-organisasie-uitbreidings en logiese replikasieopdragte; ondersteun uitgebreide heelgetaltipes van `i8` tot `u128` sowel as `$n`- en `:name`-parameters.

Identifiseerders en literale word direk uit die bronkode geleen; sleutelwoorde word deur middel van ’n kompilasietyd-`phf`-tabel geklassifiseer. Statament-, uitdrukkings- en klause-knope bly in ’n aaneenlopende knooppul en word deur `StmtId`, `ExprAstId` en `NodeList` aangespreek; ’n enkele knoop kry nie ’n `Box`-toewysing of ’n geneste `Vec` nie.

## Gebruik

Ontleed opvrae en kontroleer CTE’s en versamelingsoperasies:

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

Ontleed DML en kontroleer botsingshantering en `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Meerdere reëls VALUES, ON CONFLICT en RETURNING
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

## Stellingbedekking

Vrae en data-manipulasie:

- `SELECT`: `WITH [RECURSIVE]`, versamelingsoperasies, groeperingsversamelings, vensters, `ORDER BY`/`LIMIT`/`FETCH`, reëlsvergrendeling, `FROM`-funksies, `WITH ORDINALITY` en `ROWS FROM`.
- Vektoroperatore `<->`, `<=>`, `<#>` en `<+>` word volgens die prioriteit van algemene operatore ontleed en kan in teikenkolomme, `WHERE` en `ORDER BY` voorkom.
- `INSERT`: veelry `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT`-sintraakpoort: ontbrekende `RETURNING`, ontbrekende arbitraseteiken, of ’n `RETURNING WITH`-aliasbotsing sal almal tydens die ontledingsfase `42601` teruggee; wanneer slegs een kant herskryf word, sal ’n eksplisiete alias wat met die ander kant se verstek `old`/`new` bots, eweneens ’n fout veroorsaak.
- `UPDATE`: `SET`-toewysing, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, bronnoppel, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/lêerpad/`PROGRAM`, opvrae as datavoorsieners, en alle opsievorme.

DDL en bevoegdhede:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, asook sessieparameters wat deur `SET`/`SHOW`/`RESET` ingestel word (soos `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kolomkonstraksies, tabelkonstraksies, primêre/vreemde sleutels, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` met `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` en identiteitskolomme.
- `INDEX` met `UNIQUE`, `CONCURRENTLY` en `INCLUDE`, gedeeltelike indekse en toegangsmetodes (insluitend `vector_l2_ops`, `vector_cosine_ops` en `vector_ip_ops`-operatorklasse vir `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (kolomlys en `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: verbindingsstringe, publikasielyste, `REFRESH`, `ENABLE`/`DISABLE` en opsies.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Veiligheid op ryvlak: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Beheer en diagnostiek:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` met `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` en `FORMAT`-opsies, asook `DO $$ ... $$`.
- Nutsstatamente: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-statamente wat nie afsonderlik gemodelleer word nie (byvoorbeeld `REINDEX`) word, nadat hulle deur hakies-ooreenstemming gevalideer is, met hul sleutelwoord en omvang as `Stmt::Generic` behou; ongeldige stamente wat met ’n onbekende woord of syfer begin, word as foute verwerp.

Die walsender-tekstreplikasieprotokol word deur ’n toegespikte toegangspunt ontleed wat die SQL-leksikalisator omseil; dit dek `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` en `START_REPLICATION`.

## Koppelvlakke

### Toegangspunte

- `parse`: Ontleed verskeie stamente wat deur `;` geskei word en gee ’n `Parsed` terug (wat ’n `AstArena` en ’n lys topvlak-`StmtId`-sleutels bevat).
- `parse_with`: Ontleed verskeie stamente volgens `ParseOpt`; kan die limiet vir rekursiediepte verlaag.
- `parse_expression`: Ontleed ’n enkele uitdrukking en gee die arena en ’n `ExprAstId` terug.
- `parse_expression_with`: Ontleed ’n enkele uitdrukking volgens `ParseOpt`.
- `parse_replication_cmd`: Ontleed walsender-replikasieopdragte en gee ’n `ReplicationCmd` terug.
- `Lexer`: Gee `Token`-elemente een vir een uit.
- `lookup`: Vra die kompileertyd-sleutelwoordtabelle na.

### Knoppiespoele

- `AstArena`: ’n enkele knooppul en subknoop-koppelingspulk; bied `push`, `push_expr`, `push_stmt` en `push_list`-metodes.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-indeksafhandelare; `Span` hou die bajtspek by.
- `NodeList`: ’n aaneenlopende subknoopspulspul; `list_slice` en `list_iter` vereis geen geheue-toewysing nie.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` en `Generic`.

### Uitdrukkings

- `Expr`: kolomverwysings, literale, parameters, een- of tweetermoperaasies, `IS`-familiepred
- `TypeName`: Gekwalifiseerde naam, tipe-modifiseerders, reeksdimensies en die ontbinde `SqlType`.

### Diagnostiek

- `Error`: kategorie, boodskap, lynnommer, kolomnommer en byteverskuiwing; `sqlstate` gee `42601`, `54001` of `22025` terug; `to_pg_diag` bevat posisie-inligting.
- Indien die geneste diepte `ParseOpt::max_depth` (standaardwaarde 192; nulwaarde herstel die standaardwaarde) oorskry, word `stack depth limit exceeded` teruggegee.

## Regressiepoort

Integrasietoetse laai alle eerstevlak-toetspakke vanaf `tool/pg_manifest.json` en ontbind elke instruksie in `pg/src/test/regress/sql` een vir een.

Slegs negatiewe voorbeelde wat in `expected` as foute gemerk is word oorgeslaan, asook fixture-fragmente wat nooit na die bediener gestuur word nie (soos psql-variabele-uitbreiding (`:name`) en die `\p`/`\r`-opvraagbuffer-opdraag); alle oorblywende eerstevlak-instruksies moet suksesvol ontbind word, met nul mislukkings.
