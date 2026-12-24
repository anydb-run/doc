# anydb_parser

PostgreSQL 19 SQL-frontänd: enpass-DFA-ordelare, platt `AstArena` samt parser för rekursiv nedstigning.

Täckerfrågor, DML, DDL, behörigheter, transaktioner, diagnostiska uttalanden, multiorganisationsextensioner samt logiska replikationskommandon; stöder utökade heltalstyper från `i8` till `u128` samt `$n`- och `:name`-parametrar.

Identifierare och literaler lånas direkt från källkoden; nyckelord klassificeras via `phf`-tabeller vid kompileringstid. Uttalandes-, uttrycks- och klauselknodar ligger i en kontinuerlig knodpool och adresseras genom `StmtId`, `ExprAstId` och `NodeList`; en enskild knod allokerar ingen `Box` eller inbäddad `Vec`.

## Användning

Parsea en fråga och kontrollera CTE:er samt mengdeoperationer:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Parsa en rekursiv CTE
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

Parsea DML och kontrollera konflikt hantering samt `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Flerradiga VALUES, ON CONFLICT samt RETURNING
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

Vid enbart parsing av uttryck används `parse_expression`:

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

## Täckning av instruktioner

Frågor och datahantering:

- `SELECT`: `WITH [RECURSIVE]`, mengdeoperationer, gruppingsmengder, fönster, `ORDER BY`/`LIMIT`/`FETCH`, radlåsning, `FROM`-funktioner, `WITH ORDINALITY` samt `ROWS FROM`.
- Vektoroperatorerna `<->`, `<=>`, `<#>` och `<+>` parsas enligt generell operatorprioritet och kan förekomma i målspalter, `WHERE` samt `ORDER BY`.
- `INSERT`: flerradsk `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT`-syntaxport: saknad `RETURNING`, saknat arbitrationsmål eller aliaskonflikt i `RETURNING WITH` ger alla `42601` vid parseringsstadiet; när endast en sida skrivs om utlöser även explicita alias som strider mot den andra sidans standardvärden `old`/`new` ett fel.
- `UPDATE`: `SET`-tilldelning, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, kopplad källa, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/sökväg/`PROGRAM`, frågedatukälla samt alla alternativformer.

DDL och privilegier:

- `CREATE/ALTER/DROP ORG`, `USE ORG` samt sessionsparametrar inställda via `SET`/`SHOW`/`RESET` (t.ex. `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Spaltkonstraints, tabellkonstraints, primär-/framnycklar, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` med `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` samt identitetsspalter.
- `INDEX` med `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, delvisa index samt åtkomstmetoder (inklusive `hnsw`/`ivfflat`-operatorklasserna `vector_l2_ops`, `vector_cosine_ops` och `vector_ip_ops`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (spaltlista samt `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: anslutningssträng, publikationslista, `REFRESH`, `ENABLE`/`DISABLE` samt alternativ.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Radnivåssäkerhet: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontroll och diagnos:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` med `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` samt `FORMAT`-alternativ, liksom `DO $$ ... $$`.
- Verktygsuttalanden: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-uttalanden som inte modelleras enskilt (t.ex. `REINDEX`) behålls som `Stmt::Generic` med sitt nyckelord och omfång efter klammermatchningsvalidering; ogiltiga uttalanden som inleds med ett okändt ord eller en siffra avvisas som fel.

Walsenders textreplikationsprotokoll parsas via en dedikerad ingångspunkt som förbiser SQL-ordelaren och täcker `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` samt `START_REPLICATION`.

## Gränssnitt

### Ingångspunkter

- `parse`: parserar flera `;`-avgränsade uttalanden och returnerar en `Parsed` (innehållande en `AstArena` samt en lista med toppnivå-`StmtId`:er).
- `parse_with`: parserar flera uttalanden enligt `ParseOpt`; kan sänka gränsen för rekursionsdjup.
- `parse_expression`: parserar ett enskilt uttryck och returnerar en arena samt ett `ExprAstId`.
- `parse_expression_with`: parserar ett enskilt uttryck enligt `ParseOpt`.
- `parse_replication_cmd`: parserar walsender-replikationskommandon och returnerar en `ReplicationCmd`.
- `Lexer`: emitterar `Token`:er en och en.
- `lookup`: Slår upp i kompileringsstadiets nyckelordstabell.

### Knutpooler

- `AstArena`: enskil knodpool och länkpulj för barnknodar; tillhandahåller metoderna `push`, `push_expr`, `push_stmt` och `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-indexhandtag; `Span` dokumenterar byteintervall.
- `NodeList`: kontinuerligt intervall av barnknodar; `list_slice` och `list_iter` kräver inga minnesallokeringar.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` och `Generic`.

### Uttryck

- `Expr`: kolumnreferenser, literaler, parametrar, unära/binära operatorer, predikat av `IS`-typ, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, typomvandlingar, indexering, fältval, funktionsanrop, `CASE`, arrayer, radkonstruktorer, subfrågor, `EXISTS`, `COLLATE`, `AT TIME ZONE` och `DEFAULT`.
- `TypeName`: kvalificerade namn, typmodifierare, arraydimensioner samt den analyserade `SqlType`.

### Diagnostik

- `Error`: kategori, meddelande, radnummer, kolumnnummer och byteoffset; `sqlstate` returnerar `42601`, `54001` eller `22025`; `to_pg_diag` innehåller positionsinformation.
- Om nästlingsdjupet överskrider `ParseOpt::max_depth` (standardvärde 192; noll återställer standardvärdet) returneras `stack depth limit exceeded`.

## Återgångsgrind

Integrationstestningen laddar alla testsviter på första nivån från `tool/pg_manifest.json` och analyserar varje instruktion i `pg/src/test/regress/sql` en efter en.

Endast negativa exempel som markerats som fel i `expected` samt fixture-delar som aldrig skickas till servern (t.ex. psql-variabelutvidgningar (`:name`) och kommandon för att hämta/skriva i frågebufferten med `\p`/`\r`) hoppas över; alla övriga instruktioner på första nivån måste kunna analyseras, utan några misslyckanden.
