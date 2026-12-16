# anydb_parser

Frontend PostgreSQL 19 SQL: jednopřechodový DFA lexikátor, plochá `AstArena` a rekurzivní sestupový parser.

Zahrnuje dotazy, DML, DDL, oprávnění, transakce, diagnostické příkazy, rozšíření pro více organizací a příkazy logické replikace, s rozšířenými celočíselnými typy od `i8`..`u128` a parametry `$n` / `:name`.

Identifikátory a literály jsou převzaty přímo ze zdroje; klíčová slova jsou klasifikována pomocí kompilační tabulky `phf`. Uzly příkazů, výrazů a klauzulí se nacházejí v souvislém poli uzlů, které jsou adresovány pomocí `StmtId`, `ExprAstId` a `NodeList`; žádný jednotlivý uzel nealokuje `Box` ani vložený `Vec`.

## Použití

Zaparsejte dotaz a prozkoumejte CTE a množinové operace:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Zaparsejte rekurzivní CTE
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

Zaparsejte DML a prozkoumejte zpracování konfliktů a `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Víceřádkové VALUES, ON CONFLICT a RETURNING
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

Použijte `parse_expression` při parsování pouze výrazů:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Rozšířené typy a jmenované parametry
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Pokrytí příkazů

Dotazy a manipulace s daty:

- `SELECT`: `WITH [RECURSIVE]`, množinové operace, skupinové množiny, okna, `ORDER BY`/`LIMIT`/`FETCH`, uzamčení řádků, funkce v `FROM`, `WITH ORDINALITY` a `ROWS FROM`.
- Vektorové operátory `<->`, `<=>`, `<#>`, `<+>` jsou parsovány s obecnou předností operátorů a mohou se objevit v cílových sloupcích, `WHERE` a `ORDER BY`.
- `INSERT`: víceřádkové `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Syntaxová kontrola PG 19 pro `DO SELECT`: chybějící `RETURNING`, chybějící arbitrizační cíl nebo konflikt aliasů v `RETURNING WITH` vrací při parsaci chybu `42601`; pokud je přepsána pouze jedna strana, explicitní alias, který kolizuje s výchozím `old`/`new` na druhé straně, také vyvolá chybu.
- `UPDATE`: přiřazování `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, zdroj spojení, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/cesta/`PROGRAM`, zdroj dotazu a všechny formy voleb.

DDL a oprávnění:

- `CREATE/ALTER/DROP ORG`, `USE ORG` a parametry relace, např. `org`, přes `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Sloupcová omezení, tabulková omezení, primární a cizí klíče, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` s `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` a identitní sloupce.
- `INDEX` s `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, částečné indexy a přístupové metody, včetně tříd operátorů `vector_l2_ops`, `vector_cosine_ops` a `vector_ip_ops` pro `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (seznam sloupců a `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: spojující řetězec, seznam publikací, `REFRESH`, `ENABLE`/`DISABLE` a volby.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Zabezpečení na úrovni záznamu: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Řízení a diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` s volbami `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` a `FORMAT`, stejně jako `DO $$ ... $$`.
- Údržbové příkazy: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL příkazy, které nejsou modelovány jednotlivě (např. `REINDEX`), si po projití validace odpovídajících závorků zachovávají svá klíčová slova a rozsah jako `Stmt::Generic`; neplatné příkazy začínající neznámým slovem nebo číslem jsou odmítnuty jako chyby.

Protokol textové replikace walsender je analyzován přes dedikovaný vstupní bod, který obchází SQL lexikátor a pokrývá `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` a `START_REPLICATION`.

## Rozhraní

### Vstupní body

- `parse`: Analyzuje více příkazů oddělených `;` a vrátí `Parsed` (objekt `AstArena` a seznam horních `StmtId`ů).
- `parse_with`: Analyzuje více příkazů dle `ParseOpt`; limit hloubky rekurze lze snížit.
- `parse_expression`: Analyzuje jeden výraz a vrátí arenu a `ExprAstId`.
- `parse_expression_with`: Analyzuje jeden výraz dle `ParseOpt`.
- `parse_replication_cmd`: Analyzuje příkaz replikace walsender a vrátí `ReplicationCmd`.
- `Lexer`: Vydává `Token`y po jednom.
- `lookup`: Dotazuje tabulku klíčových slov definovanou v čase kompilace.

### Bazény uzlů

- `AstArena`: Jednotný bazén uzlů a bazén odkazů na poduzly; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` indexové identifikátory; `Span` eviduje rozmezí bajtů.
- `NodeList`: Souvislé rozmezí poduzlů; `list_slice` a `list_iter` nevyžadují alokaci.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` a `Generic`.

### Výrazy

- `Expr`: Odkazy na sloupce, literály, parametry, unární/binární operace, predikáty rodiny `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, přetypování, indexy, výběr polí, volání funkcí, `CASE`, pole, konstruktory řádků, poddotazy, `EXISTS`, `COLLATE`, `AT TIME ZONE` a `DEFAULT`.
- `TypeName`: Kvalifikované názvy, modifikátory typů, rozměry polí a analyzované `SqlType`.

### Diagnostika

- `Error`: Kategorie, zpráva, řádek, sloupec a posun v bajtech; `sqlstate` vrací `42601`, `54001` nebo `22025`; `to_pg_diag` obsahuje pozici ve vstupu.
- Pokud hloubka vnoření překročí `ParseOpt::max_depth` (výchozí 192; hodnota nula obnoví výchozí), je vráceno `stack depth limit exceeded`.

## Regresní brána

Integrační testy načítají všechny sady Tier-1 ze souboru `tool/pg_manifest.json` a jednotlivě parsovaly každý příkaz v `pg/src/test/regress/sql`.

Přeskakují se pouze negativní příklady označené jako chyby v `expected` a fragmenty fixture, které se nikdy neposílají na server—například expandice proměnných psql (`:name`) a příkazy dotazového bufferu `\p`/`\r`—; všechny zbývající příkazy Tier-1 se musí parsovat bez jediného selhání.
