# anydb_parser

PostgreSQL 19 SQL-frontend: en DFA-lexer med ett genomlopp, en platt `AstArena` och en rekursiv nedstigningsparser.

Omfattar frågor, DML, DDL, behörigheter, transaktioner, diagnostiska instruktioner, tillägg för flera organisationer samt kommandon för logisk replikering, med utökade heltalstyper från `i8`..`u128` och `$n` / `:name`-parametrar.

Identifierare och literaler lånas direkt från källan; nyckelord klassificeras via en `phf`-tabell vid kompilering. Noder för instruktioner, uttryck och klausuler placeras i en sammanhängande nodpool och adresseras med `StmtId`, `ExprAstId` och `NodeList`; ingen enskild nod allokerar en `Box` eller en nästlad `Vec`.

## Användning

Parsa en fråga och inspektera CTE:er och mängdoperationer:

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

Parsa DML och inspektera konfliktbehandling samt `RETURNING`:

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

Använd `parse_expression` när endast uttryck ska parsas:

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

- `SELECT`: `WITH [RECURSIVE]`, mängdoperationer, grupperingssamlingar, fönster, `ORDER BY`/`LIMIT`/`FETCH`, radlåsning, `FROM`-funktioner, `WITH ORDINALITY` samt `ROWS FROM`.
- Vektoroperatorerna `<->`, `<=>`, `<#>`, `<+>` parsas med generisk operatorprioritet och kan förekomma i målkolumner, `WHERE` samt `ORDER BY`.
- `INSERT`: flerradsk `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` syntaxgräns: avsaknad `RETURNING`, avsaknande arbitrationmål, eller en `RETURNING WITH`-aliaskonflikt returnerar alla `42601` vid parstid; när endast en sida omritsas, ger även en explicit alias som kolliderar med standard-`old`/`new` på den andra sidan ett fel.
- `UPDATE`: `SET`-tilldelning, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, kopplad källa, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/sökväg/`PROGRAM`, källfråga och alla optionformer.

DDL och privilegier:

- `CREATE/ALTER/DROP ORG`, `USE ORG` samt sessionparametrar såsom `org` via `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kolumnvillkor, tabellvillkor, primärnycklar/frammande nycklar, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` med `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` samt identitetskolumner.
- `INDEX` med `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, partella index och åtkomstmetoder, inklusive operatorklasserna `vector_l2_ops`, `vector_cosine_ops` och `vector_ip_ops` för `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (kolumnlista och `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: anslutningsträng, publikationslista, `REFRESH`, `ENABLE`/`DISABLE` samt alternativ.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Radnivåssäkerhet: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontroll och diagnos:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` med `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` och `FORMAT`-alternativ, samt `DO $$ ... $$`.
- Verktygsinstruktioner: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-anvisningar som inte modelleras individuellt (t.ex. `REINDEX`) behåller sina nyckelord och räckvidd som `Stmt::Generic` efter att ha passerat klammermatchningsvalideringen; ogiltiga anvisningar som inleds med ett okänt ord eller ett tal avvisas som fel.

Walsender-textreplikationsprotokollet analyseras genom en dedikerad inmatningspunkt som kringgår SQL-lexikern och täcker `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` samt `START_REPLICATION`.

## Gränssnitt

### Inmatningspunkter

- `parse`: Analyserar flera `;`-avskilda anvisningar och returnerar ett `Parsed` (en `AstArena` samt en lista över toppnivå-`StmtId`:ar).
- `parse_with`: Analyserar flera anvisningar enligt `ParseOpt`; gränsvärdet för rekursionsdjup kan sänkas.
- `parse_expression`: Analyserar ett enskilt uttryck och returnerar arenan samt en `ExprAstId`.
- `parse_expression_with`: Analyserar ett enskilt uttryck enligt `ParseOpt`.
- `parse_replication_cmd`: Analyserar ett walsender-replikationskommando och returnerar ett `ReplicationCmd`.
- `Lexer`: Ger ut `Token`:ar en i taget.
- `lookup`: Slår upp i kompileringsstadiets nyckelordstabell.

### Knutpooler

- `AstArena`: En enda knutpool och en pool för underknutslänkar; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-indexhandtag; `Span` registrerar ett byteintervall.
- `NodeList`: Ett sammanhängande underknutspann; `list_slice` och `list_iter` kräver ingen minnesallokering.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` samt `Generic`.

### Uttryck

- `Expr`: Spårreferenser, literaler, parametrar, unära/binära operationer, `IS`-familjens predikater, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, typomkastningar, index, fältval, funktionsanrop, `CASE`, arrayer, radkonstruktorer, subanvisningar, `EXISTS`, `COLLATE`, `AT TIME ZONE` samt `DEFAULT`.
- `TypeName`: Kvalificerade namn, typmodifierare, arraydimensioner samt den analyserade `SqlType`.

### Diagnostik

- `Error`: Kategori, meddelande, rad, kolumn och byteoffset; `sqlstate` returnerar `42601`, `54001` eller `22025`; `to_pg_diag` inkluderar onlinepositionen.
- Om nästningsdjupet överstiger `ParseOpt::max_depth` (standardvärde 192; ett nollvärde återställer standardvärdet) returneras `stack depth limit exceeded`.

## Regressionsspär

Integrationstesterna läser in alla Tier-1-sviter från `tool/pg_manifest.json` och parserar varje instruktion i `pg/src/test/regress/sql` individuellt.

Endast negativa exempel som är markerade som fel i `expected` och fixturefragment som aldrig skickas till servern—såsom psql-variablexpansioner (`:name`) och `\p`/`\r` frågebuffertkommandon—hoppas över; alla återstående Tier-1-instruktioner måste parseras med noll fel.
