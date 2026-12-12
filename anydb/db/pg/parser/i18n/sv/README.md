# anydb_parser

PostgreSQL 19 SQL-frontend: en DFA-lexare för enstaka genomsökningar, en platt `AstArena` och en rekursiv nedstigningsparser.

Täckning av frågor, DML, DDL, behörigheter, transaktioner, diagnostiska satser, fleranvändarutökningar och kommandon för logisk replikering, samt utökade heltalstyper `i8`..`u128` och parametrar `$n` och `:name`.

Identifierare och literaler lånas direkt från källkoden; nyckelord klassificeras via en `phf`-tabell vid kompilering. Noder för satser, uttryck och klausuler lagras i en kontinuerlig nodpool och adresseras med `StmtId`, `ExprAstId` och `NodeList`; en enskild nod skapar varken `Box` eller nästlade `Vec`.

## Användning

Parsera frågor och kontrollera CTE samt mängdoperationer:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Parsera rekursiv CTE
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

Parsera DML och kontrollera konfliktbehandling samt `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Flerradiga VALUES, ON CONFLICT och RETURNING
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

När endast uttryck ska parsas, använd `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Utökade typer och namngivna parametrar
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Täckning av satser

Frågor och dataoperationer:

- `SELECT`: `WITH [RECURSIVE]`, mängdoperationer, grupperingsmängder, fönsterfunktioner, `ORDER BY`/`LIMIT`/`FETCH`, radlås, `FROM`-funktioner, `WITH ORDINALITY` och `ROWS FROM`.
- Vektoroperatorerna `<->`, `<=>`, `<#>` och `<+>` parsas enligt den allmänna operatorprioriteten och kan användas i målkolumner, `WHERE` och `ORDER BY`.
- `INSERT`: flerradiga `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]` och `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19-syntaxkontroll för `DO SELECT`: saknad `RETURNING`, saknat konfliktlösningsmål eller namnkonflikt med `RETURNING WITH`-alias returnerar alla `42601` under parsning. Om endast en sida skrivs om ger en namnkonflikt mellan ett explicit alias och den andra sidans standardalias `old`/`new` likaså ett fel.
- `UPDATE`: `SET`-tilldelningar, `FROM`, `WHERE CURRENT OF` och `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF` och `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, källkoppling och `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/sökväg/`PROGRAM`, frågekällor samt alla optionsformat.

DDL och behörigheter:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT` samt sessionsparametrar som `tenant` med `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE` och `USER`.
- Kolumnbegränsningar, tabellbegränsningar, primär- och främmande nycklar, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` med `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` samt identifierarkolumner.
- `INDEX` med `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, partiella index och åtkomstmetoder, inklusive vektoroperatorklasserna `vector_l2_ops`, `vector_cosine_ops` och `vector_ip_ops` för `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (med kolumnlista och `WHERE`) samt `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: anslutningssträngar, publikationslistor, `REFRESH`, `ENABLE`/`DISABLE` och alternativ.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Radnivåsäkerhet: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY` samt `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER` samt `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Styrning och diagnostik:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE` och `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE` samt `SET`/`SHOW`/`RESET`.
- Alternativ för `EXPLAIN` inklusive `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` och `FORMAT`, samt `DO $$ ... $$`.
- Strukturerade verktygssatser: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN` och `DISCARD`.

PostgreSQL-satser som inte modelleras en efter en (t.ex. `REINDEX`) behålls som `Stmt::Generic` med nyckelord och span efter att parentesparets validering godkänts; ogiltiga satser som börjar med ett okänt ord eller en siffra ger direkt fel.

walsenders replikeringstextprotokoll parsas av en separat ingångspunkt utan att gå igenom SQL-lexnorn och täcker `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` samt `START_REPLICATION`.

## Gränssnitt

### Ingångspunkter

- `parse`: parserar `;`-separerade satser och returnerar `Parsed` (`AstArena` samt en lista över toppnivå-`StmtId`).
- `parse_with`: parserar flera satser enligt `ParseOpt`; kan sänka den övre gränsen för rekursionsdjupet.
- `parse_expression`: parserar ett enskilt uttryck och returnerar en arena samt `ExprAstId`.
- `parse_expression_with`: parserar ett enskilt uttryck enligt `ParseOpt`.
- `parse_replication_cmd`: parserar ett walsender-replikationskommando och returnerar `ReplicationCmd`.
- `Lexer`: producerar `Token` en efter en.
- `lookup`: slå upp i kompiletidsnyckelordstabellen.

### Nodpool

- `AstArena`: en enda nodpool samt en undernodslänkpoo; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-indexhanterare; `Span` registrerar byteintervall.
- `NodeList`: sammanhängande intervall av undernoder; `list_slice` och `list_iter` kräver ingen allokering.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` samt `Generic`.

### Uttryck

- `Expr`: kolumnreferens, literaler, parametrar, unära/binära operationer, `IS`-predikatserien, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, tvångskastning, indexreferens, fältval, funktionsanrop, `CASE`, arrayer, radkonstruktion, subfrågor, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: kvalificerade namn, typmodifierare, arraydimensioner samt den parsnade `SqlType`.

### Diagnostik

- `Error`: kategori, meddelande, rad, kolumn och byteoffset; `sqlstate` returnerar `42601`, `54001` eller `22025`, `to_pg_diag` bifogar radposition.
- Om nästningsdjupet överskrider `ParseOpt::max_depth` (standard 192; noll återställer standardvärdet) returneras `stack depth limit exceeded`.

## Regressionsgrind

Integrationstesterna läser alla Tier-1-paket i `tool/pg_manifest.json` och parserar satserna i `pg/src/test/regress/sql` en efter en.

Endast negativa fall där `expected` är markerat som fel samt psql-variabelexpansion (`:name`) och `\p`/`\r` frågebuffertar – klipp som inte skickas till servern – hoppas över; alla övriga Tier-1-satser ger noll parsningsfel.
