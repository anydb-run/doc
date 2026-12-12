# anydb_parser

PostgreSQL 19 SQL-frontend: DFA-lexer voor een enkele scan, een platte `AstArena` en een recursief-afdalende parser.

Ondersteunt queries, DML, DDL, rechten, transacties, diagnostische instructies, multi-tenant-uitbreidingen en logische replicatiecommando's, en biedt de uitgebreide gehelegetaltypen `i8`..`u128` en de parameters `$n` en `:name`.

Identificatoren en literalen worden rechtstreeks uit de broncode overgenomen; trefwoorden worden via een `phf`-tabel op compileertijd geclassificeerd. Instructie-, expressie- en clausulenodes worden opgeslagen in een aaneengesloten nodepool en geadresseerd met `StmtId`, `ExprAstId` en `NodeList`; een enkele node genereert geen `Box` of geneste `Vec`.

## Gebruik

Parse een query en controleer CTE's en verzamelingenoperaties:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Parse een recursieve CTE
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
  // Meerdere rijen met VALUES, ON CONFLICT en RETURNING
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

## Instructiedekking

Queries en datamanipulatie:

- `SELECT`: `WITH [RECURSIVE]`, verzamelingenoperaties, groeperingssets, windowing, `ORDER BY`/`LIMIT`/`FETCH`, rijvergrendelingen, `FROM`-functies, `WITH ORDINALITY` en `ROWS FROM`.
- De vectoroperatoren `<->`, `<=>`, `<#>` en `<+>` worden geparsed volgens de prioriteit van algemene operatoren en kunnen worden gebruikt in de selectielijst, `WHERE` en `ORDER BY`.
- `INSERT`: meerdere rijen met `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]` en `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Syntaxcontrole voor PG 19 `DO SELECT`: ontbrekende `RETURNING`, ontbrekend arbitratiedoel of een aliassenconflict met `RETURNING WITH` leveren tijdens het parsen een `42601`-fout op; wanneer slechts één kant wordt herschreven, leidt een expliciete alias die dezelfde naam heeft als de standaard `old`/`new` van de andere kant eveneens tot een fout.
- `UPDATE`: `SET`-toewijzingen, `FROM`, `WHERE CURRENT OF` en `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF` en `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, een join-bron en `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/paden/`PROGRAM`, querybronnen en alle mogelijke opties.

DDL en rechten:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT` en sessieparameters zoals `tenant` met `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE` en `USER`.
- Kolom- en tabelbeperkingen, primaire en externe sleutels, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` met `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` en geïdentificeerde kolommen.
- Beperkingen voor `INDEX` zoals `UNIQUE`, `CONCURRENTLY`, `INCLUDE` en gedeeltelijke indexen, inclusief de access methods `hnsw`/`ivfflat` en de operatorklassen `vector_l2_ops`, `vector_cosine_ops` en `vector_ip_ops`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (met een lijst van kolommen en `WHERE`) en `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: verbindingsstrings, een lijst met publicaties, `REFRESH`, `ENABLE`/`DISABLE` en opties.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Rijveiligheid: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY` en `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER` en `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Beheer en diagnostiek:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE` en `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE` en `SET`/`SHOW`/`RESET`.
- Opties voor `EXPLAIN` zoals `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` en `FORMAT`, evenals `DO $$ ... $$`.
- Structurele hulpinstructies: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN` en `DISCARD`.

PostgreSQL-instructies die niet één voor één worden gemodelleerd (zoals `REINDEX`) behouden na geslaagde haakjesparencontrole hun trefwoord en bereik als `Stmt::Generic`; ongeldige instructies die beginnen met een onbekend woord of een cijfer veroorzaken direct een fout.

Het walsender-replicatietekstprotocol wordt via een apart invoerpunt geanalyseerd, zonder de SQL-lexer te passeren, en dekt `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` en `START_REPLICATION`.

## Interfaces

### Invoerpunten

- `parse`: analyseert door `;` gescheiden instructies en geeft `Parsed` terug (`AstArena` en een lijst met topniveau-`StmtId`'s).
- `parse_with`: analyseert meerdere instructies volgens `ParseOpt`; de maximale recursiediepte kan worden verlaagd.
- `parse_expression`: analyseert een enkel expression en geeft de arena en `ExprAstId` terug.
- `parse_expression_with`: analyseert een enkel expression volgens `ParseOpt`.
- `parse_replication_cmd`: analyseert één walsender-replicatiecommando en geeft `ReplicationCmd` terug.
- `Lexer`: produceert `Token`'s één voor één.
- `lookup`: zoekt in de compilatiefase-trefwoordentabel.

### Nodepools

- `AstArena`: een enkele nodepool en een subnode-koppelingpool; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-indexhandles; `Span` registreert byteintervallen.
- `NodeList`: opeenvolgende subnode-intervallen; `list_slice` en `list_iter` vereisen geen allocatie.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` en `Generic`.

### Expressies

- `Expr`: kolomverwijzingen, literalen, parameters, unaire/binaire operatoren, `IS`-predicaatreeksen, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, casts, indexering, veldselectie, functieaanroepen, `CASE`, arrays, rijconstructoren, subqueries, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: gekwalificeerde namen, typemodificatoren, arraydimensies en de geanalyseerde `SqlType`.

### Diagnose

- `Error`: categorie, bericht, regel, kolom en byte-afschauf; `sqlstate` retourneert `42601`, `54001` of `22025`, `to_pg_diag` voegt de onlinepositie toe.
- Wanneer de genestingsdiepte `ParseOpt::max_depth` overschrijdt (standaard 192, nulwaarde herstelt de standaard) wordt `stack depth limit exceeded` geretourneerd.

## Regressiegat

Integratietests lezen alle Tier-1-suites uit `tool/pg_manifest.json` en analyseren de instructies in `pg/src/test/regress/sql` één voor één.

Enkel negatieve gevallen met het `expected`-label `error` worden overgeslagen, evenals psql-variabelexpansies (`:name`) en fixturefragmenten zoals `\p`/`\r`-querybuffers die niet naar de server worden verzonden; alle overige Tier-1-instructies kennen nul analysefouten.
