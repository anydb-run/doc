# anydb_parser

SQL-frontend voor PostgreSQL 19: single-pass DFA-lexer, platte `AstArena` en recursieve-daaldelingparser.

Ondersteunt queries, DML, DDL, rechten, transacties, diagnostische staten, multi-org-extensies en logische replicatie-opdrachten, met uitgebreide gehele-tal-types van `i8`..`u128` en `$n` / `:name`-parameters.

Identifiers en literals worden rechtstreeks ontleend aan de brontekst; trefwoorden worden geclassificeerd via een compile-time `phf`-tabel. Node-elementen van statements, expressies en clausules bevinden zich in een aaneengesloten node-pool, bereikbaar via `StmtId`, `ExprAstId` en `NodeList`; geen individuele node alloceert een `Box` of genestte `Vec`.

## Gebruik

Een query parsen en CTE's en setoperaties inspecteren:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Een recursieve CTE parsen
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

DML parsen en conflicthantering en `RETURNING` inspecteren:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Multi-rij VALUES, ON CONFLICT en RETURNING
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

Gebruik `parse_expression` wanneer u alleen expressies wilt parsen:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Uitgebreide types en genaaamde parameters
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Statementdekking

Queries en datamanipulatie:

- `SELECT`: `WITH [RECURSIVE]`, setoperaties, groepering-sets, vensters, `ORDER BY`/`LIMIT`/`FETCH`, rijvergrendeling, `FROM`-functies, `WITH ORDINALITY` en `ROWS FROM`.
- Vectoroperatoren `<->`, `<=>`, `<#>`, `<+>` worden geparst met algemene operatorprecedentie en kunnen voorkomen in doelkolommen, `WHERE` en `ORDER BY`.
- `INSERT`: meerrijige `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` syntactische gating: een ontbrekende `RETURNING`, een ontbrekend arbitratiedoel of een `RETURNING WITH`-aliasconflict geeft allemaal `42601` terug op het moment van parsen; wanneer slechts één kant wordt herschreven, roept een expliciete alias die botst met de standaard `old`/`new` aan de andere kant ook een fout op.
- `UPDATE`: `SET`-toewijzing, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, joinsource, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/pad/`PROGRAM`, querysource en alle optievormen.

DDL en rechten:

- `CREATE/ALTER/DROP ORG`, `USE ORG` en sessieparameters zoals `org` via `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kolombeperkingen, tabelbeperkingen, primaire/vreemde sleutels, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` met `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` en identiteitskolommen.
- `INDEX` met `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, partiële indexen en toegangsmanieren, waaronder de `vector_l2_ops`, `vector_cosine_ops` en `vector_ip_ops` operatorklassen voor `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (kollijst en `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: verbindingsreeks, publicatielijst, `REFRESH`, `ENABLE`/`DISABLE` en opties.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Veiligheid op regelniveau: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Besturing en diagnostiek:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` met `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`- en `FORMAT`-opties, evenals `DO $$ ... $$`.
- Hulpmiddelverklaringen: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-statements die niet individueel zijn gemodelleerd (bijv. `REINDEX`) behouden hun trefwoorden en bereik als `Stmt::Generic` nadat ze de haakjesmatching-validatie zijn doorlopen; ongeldige statements die beginnen met een onbekend woord of een getal worden als fouten afgewezen.

Het walsender-tekstreplicatieprotocol wordt geparst via een toegewijd invoerpunt dat de SQL-lexer omzeilt, waarbij `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` en `START_REPLICATION` worden afgedekt.

## Interfaces

### Invoerpunten

- `parse`: Parst meerdere `;`-gescheiden statements en geeft een `Parsed` terug (een `AstArena` plus een lijst van top-level `StmtId`s).
- `parse_with`: Parst meerdere statements volgens `ParseOpt`; de limiet voor de recursiediepte kan verlaagd worden.
- `parse_expression`: Parst een enkele expressie en geeft de arena en een `ExprAstId` terug.
- `parse_expression_with`: Parst een enkele expressie volgens `ParseOpt`.
- `parse_replication_cmd`: Parst een walsender-replicatiecommando en geeft een `ReplicationCmd` terug.
- `Lexer`: Geeft `Token`s één voor één af.
- `lookup`: Raadpleegt de trefwoordentabel van de compileertijd.

### Nodepools

- `AstArena`: Een enkele nodepool en subknooppunt-koppelingspool; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-index-handvatten; `Span` registreert een byterange.
- `NodeList`: Een ononderbroken subknooppuntrange; `list_slice` en `list_iter` vergen geen geheugentoewijzing.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` en `Generic`.

### Expressies

- `Expr`: Kolomverwijzingen, literalen, parameters, unaire/binaire operaties, `IS`-familie predicaten, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, casts, subscripties, veldselectie, functieoproeppen, `CASE`, arrays, rijconstructoren, subqueries, `EXISTS`, `COLLATE`, `AT TIME ZONE` en `DEFAULT`.
- `TypeName`: Gekwalificeerde namen, typeringen, arraydimensionen en de geparste `SqlType`.

### Diagnostiek

- `Error`: Categorie, bericht, regel, kolom en byte-offset; `sqlstate` geeft `42601`, `54001` of `22025` terug; `to_pg_diag` bevat de online positie.
- Als de genestingsdiepte `ParseOpt::max_depth` overschrijdt (standaard 192; een nulwaarde herstelt de standaard), wordt `stack depth limit exceeded` teruggegeven.

## Regressiegat

Integratietests laden alle Tier-1-suites uit `tool/pg_manifest.json` en parsen elk statement in `pg/src/test/regress/sql` individueel.

Alleen negatieve voorbeelden die in `expected` als fouten zijn gemarkeerd, en fixturefragmenten die nooit naar de server worden gestuurd—zoals psql-variabele-expansies (`:name`) en `\p`/`\r` query-buffer-opdrachten—worden overgeslagen; alle overige Tier-1-statements moeten worden geparsed met nul mislukkingen.
