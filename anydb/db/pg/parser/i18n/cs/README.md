# anydb_parser

SQL frontend pro PostgreSQL 19: jednoprocházecí DFA lexikální analyzátor, plochá `AstArena` a rekurzivně sestupný parser.

Pokrývá dotazy, DML, DDL, oprávnění, transakce, diagnostické příkazy, rozšíření pro více organizací a příkazy logické replikace; podporuje rozšířené celočíselné typy od `i8` do `u128` i parametry `$n` / `:name`.

Identifikátory a literály jsou přímo vypůjčovány ze zdrojového kódu; klíčová slova se klasifikují pomocí tabulky `phf` sestavené v době kompilace. Uzly příkazů, výrazů a klauzulí sídlí v souvislé uzlové poloze adresované pomocí `StmtId`, `ExprAstId` a `NodeList`; jednotlivý uzel nealokuje `Box` ani vnořené `Vec`.

## Použití

Parsování dotazu a kontrola CTE a množinových operací:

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

Parsování DML a kontrola řešení konfliktů a `RETURNING`:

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

Při parsování pouze výrazu použijte `parse_expression`:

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

- `SELECT`: `WITH [RECURSIVE]`, množinové operace, GROUPING SETS, okenní funkce, `ORDER BY`/`LIMIT`/`FETCH`, uzamykání řádků, funkce v `FROM`, `WITH ORDINALITY` a `ROWS FROM`.
- Vektorové operátory `<->`, `<=>`, `<#>`, `<+>` se analyzují podle obecné precedence operátorů a mohou se vyskytovat v cílových sloupcích, v `WHERE` i v `ORDER BY`.
- `INSERT`: víceřádkové `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Syntaktická kontrola `DO SELECT` v PG 19: chybějící `RETURNING`, chybějící cíl rozhodování nebo konflikt aliasů u `RETURNING WITH` vrací v fázi analýzy chybu `42601`; pokud se přepíše pouze jedna strana, explicitní alias v rozporu s výchozím `old`/`new` druhé strany rovněž vyvolá chybu.
- `UPDATE`: přiřazování `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, zdroj spojení, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/cesta/`PROGRAM`, zdroj dat z dotazu a všechny formy možností.

DDL a oprávnění:

- `CREATE/ALTER/DROP ORG`, `USE ORG` a parametry relace nastavené pomocí `SET`/`SHOW`/`RESET` (např. `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Omezení sloupců, omezení tabulek, primární klíče/externí klíče, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` s `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` a identitní sloupce.
- `INDEX` s `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, částečné indexy a přístupové metody (včetně operátorových tříd `vector_l2_ops`, `vector_cosine_ops` a `vector_ip_ops` pro `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (seznam sloupců a `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: řetězec připojení, seznam publikací, `REFRESH`, `ENABLE`/`DISABLE` a možnosti.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Zabezpečení na úrovni záznamu: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Řízení a diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` s možnostmi `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` a `FORMAT`, jakož i `DO $$ ... $$`.
- Utilitní příkazy: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Příkazy PostgreSQL, které nejsou modelovány samostatně (např. `REINDEX`), zůstanou po ověření souladu závorek jako `Stmt::Generic` se svým klíčovým slovem a rozsahem; neplatné příkazy začínající neznámým slovem nebo číslem budou zamítnuty jako chyba.

Textový protokol replikace walsender se analyzuje přes specializovaný vstupní bod, který obchází lexikální analyzátor SQL, a zahrnuje `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` a `START_REPLICATION`.

## Rozhraní

### Vstupní body

- `parse`: Analyzuje více příkazů oddělených `;` a vrátí jeden `Parsed` (obsahující jeden `AstArena` a seznam `StmtId` na vrchní úrovni).
- `parse_with`: Analyzuje více příkazů podle `ParseOpt`; lze snížit limit hloubky rekurze.
- `parse_expression`: Analyzuje jeden výraz a vrátí arénu a jeden `ExprAstId`.
- `parse_expression_with`: Analyzuje jeden výraz podle `ParseOpt`.
- `parse_replication_cmd`: Analyzuje příkaz replikace walsender a vrátí jeden `ReplicationCmd`.
- `Lexer`: Vydává `Token` postupně po jednom.
- `lookup`: Dotazuje tabulku klíčových slov definovanou v čase kompilace.

### Bazény uzlů

- `AstArena`: Jediný pool uzlů a pool odkazů na poduzly; nabízí metody `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: indexové úchyty typu `u32`; `Span` zaznamenává rozsah v bytech.
- `NodeList`: Souvislý rozsah poduzlů; `list_slice` a `list_iter` nevyžadují alokaci paměti.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` a `Generic`.

### Výrazy

- `Expr`: odkazy na sloupce, literály, parametry, unární/binární operace, predikáty z rodiny `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, převýd typu, indexy, výběr pole, volání funkcí, `CASE`, pole, konstruktory řádků, poddotazy, `EXISTS`, `COLLATE`, `AT TIME ZONE` a `DEFAULT`.
- `TypeName`: kvalifikovaný název, modifikátory typu, rozměry pole a vyhodnocený `SqlType`.

### Diagnostika

- `Error`: kategorie, zpráva, číslo řádku, číslo sloupce a posun v bytech; `sqlstate` vrací `42601`, `54001` nebo `22025`; `to_pg_diag` obsahuje polohové informace.
- Pokud hloubka zanoření překročí `ParseOpt::max_depth` (výchozí hodnota 192; nulová hodnota obnoví výchozí hodnotu), vrátí se `stack depth limit exceeded`.

## Regresní brána

Integrační testy načítají všechny testovací sady první úrovně ze souboru `tool/pg_manifest.json` a postupně parsují každou větu ve složce `pg/src/test/regress/sql`.

Přeskočí se pouze negativní příklady označené jako chybové v `expected` a fragmenty fixture, které se nikdy neodesílají na server (např. expanze proměnných psql (`:name`) a příkazy `\p`/`\r` pro buffer dotazu); všechny zbývající věty první úrovně musí projít analýzou s nulovým počtem chyb.
