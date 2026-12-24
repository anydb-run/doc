# anydb_parser

PostgreSQL 19 SQL-frontend: een DFA-lexer in één pass, een platte `AstArena` en een recursief-dalende parser.

Dekt queries, DML, DDL, rechten, transacties, diagnostische instructies, multi-organisatie-uitbreidingen en logische replicatiecommando's; ondersteunt uitgebreide gehele getaltypen van `i8` tot `u128` en `$n`-/`:name`-parameters.

Identificatoren en literalen worden rechtstreeks uit de broncode geleend; trefwoorden worden geclassificeerd via een compileertijd-`phf`-tabel. Instructie-, expressie- en clausulenodes bevinden zich in een aaneengesloten nodepool en worden geadresseerd via `StmtId`, `ExprAstId` en `NodeList`; voor een afzonderlijke node wordt geen `Box` of geneste `Vec` toegewezen.

## Gebruik

Parse een query en controleer CTE's en verzamelingenoperaties:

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

Parse DML en controleer conflictafhandeling en `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES met meerdere rijen, ON CONFLICT en RETURNING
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

Gebruik `parse_expression` wanneer u alleen expressies parset:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Uitgebreide typen en benoemde parameters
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

- `SELECT`: `WITH [RECURSIVE]`, verzamelingenoperaties, groeperingssets, vensters, `ORDER BY`/`LIMIT`/`FETCH`, rijvergrendeling, `FROM`-functies, `WITH ORDINALITY` en `ROWS FROM`.
- Vectoroperatoren `<->`, `<=>`, `<#>` en `<+>` worden geparsed volgens de prioriteit van algemene operatoren en kunnen voorkomen in selectiekolommen, `WHERE` en `ORDER BY`.
- `INSERT`: meerrijige `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Syntaxiscontrole voor PG 19 `DO SELECT`: ontbrekende `RETURNING`, ontbrekend arbitratiedoel of een aliasconflict bij `RETURNING WITH` leveren allemaal `42601` op tijdens het parsen. Wanneer slechts één kant wordt overschreven, wordt een expliciete alias die in conflict komt met de standaard `old`/`new` van de andere kant eveneens als fout behandeld.
- `UPDATE`: `SET`-toewijzing, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, joinsource, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/paden/`PROGRAM`, query-gegevensbronnen en alle optievormen.

DDL en rechten:

- `CREATE/ALTER/DROP ORG`, `USE ORG` en sessieparameters die via `SET`/`SHOW`/`RESET` worden ingesteld (zoals `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kolombeperkingen, tabelbeperkingen, primaire/externe sleutels, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` met `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` en identiteitskolommen.
- `INDEX` met `UNIQUE`, `CONCURRENTLY` en `INCLUDE`, gedeeltelijke indexen en toegangsmechanismen (inclusief de operatorklassen `vector_l2_ops`, `vector_cosine_ops` en `vector_ip_ops` voor `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (kolomlijst en `WHERE`) en `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: verbindingsstrings, publicatielijsten, `REFRESH`, `ENABLE`/`DISABLE` en opties.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Veiligheid op regelniveau: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Besturing en diagnostiek:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` met de opties `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` en `FORMAT`, evenals `DO $$ ... $$`.
- Praktische instructies: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN` en `DISCARD`.

PostgreSQL-instructies die niet afzonderlijk worden gemodelleerd (zoals `REINDEX`) worden, na verificatie via haakjesmatching, met hun trefwoord en scope behouden als `Stmt::Generic`; ongeldige instructies die beginnen met een onbekend woord of getal worden geweigerd als fouten.

Het walsender-tekstreplicatieprotocol wordt geparsed via een speciaal invoerpunt dat de SQL-lexer omzeilt en `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` en `START_REPLICATION` omvat.

## Interfaces

### Invoerpunten

- `parse`: parseert meerdere, door `;` gescheiden instructies en retourneert een `Parsed` (met een `AstArena` en een topniveau-`StmtId`-lijst).
- `parse_with`: parseert meerdere instructies op basis van `ParseOpt`; kan de limiet voor de recursiediepte verlagen.
- `parse_expression`: parseert een enkele expressie en retourneert een arena en een `ExprAstId`.
- `parse_expression_with`: parseert een enkele expressie op basis van `ParseOpt`.
- `parse_replication_cmd`: parseert een walsender-replicatiecommando en retourneert een `ReplicationCmd`.
- `Lexer`: geeft `Token`-objecten één voor één door.
- `lookup`: Raadpleegt de trefwoordentabel van de compileertijd.

### Nodepools

- `AstArena`: een enkele nodepool en een subnode-linkpool; biedt de methoden `push`, `push_expr`, `push_stmt` en `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-indexhandles; `Span` legt het bytebereik vast.
- `NodeList`: een aaneengesloten bereik van subnodes; `list_slice` en `list_iter` vereisen geen geheugentoewijzing.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` en `Generic`.

### Expressies

- `Expr`: kolomverwijzingen, literalen, parameters, unaire/binaire operatoren, `IS`-familiepredicaten, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, typeconversies, indexering, veldselectie, functieaanroepen, `CASE`, arrays, rijconstructors, subqueries, `EXISTS`, `COLLATE`, `AT TIME ZONE` en `DEFAULT`.
- `TypeName`: gekwalificeerde namen, typemodificatoren, arraydimensies en de geparseerde `SqlType`.

### Diagnostiek

- `Error`: categorie, bericht, regelnummer, kolomnummer en byte-offset; `sqlstate` geeft `42601`, `54001` of `22025` terug; `to_pg_diag` bevat locatie-informatie.
- Als de genestingsdiepte `ParseOpt::max_depth` overschrijdt (standaardwaarde 192; een nulwaarde herstelt de standaardwaarde), wordt `stack depth limit exceeded` geretourneerd.

## Regressiegating

De integratietest laadt alle testpakketten op het hoogste niveau in van `tool/pg_manifest.json` en parseert elke instructie in `pg/src/test/regress/sql` afzonderlijk.

Alleen negatieve voorbeelden die in `expected` als fout zijn gemarkeerd, en fixture-fragmenten die nooit naar de server worden verzonden (zoals psql-variabele-expansie (`:name`) en de `\p`/`\r`-commando's voor het opvragen van de querybuffer) worden overgeslagen. Alle overige instructies op het hoogste niveau moeten succesvol worden geparst, zonder enige fout.
