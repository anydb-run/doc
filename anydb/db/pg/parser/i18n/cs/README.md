# anydb_parser

SQL frontend PostgreSQL 19: DFA lexikér pro jediné proieskávání, plochá `AstArena` a rekurzivně sestupující parser.

Pokrývá dotazy, DML, DDL, oprávnění, transakce, diagnostické příkazy, rozšíření pro více tenantů a příkazy logické replikace; poskytuje rozšířené celočíselné typy `i8`..`u128` a parametry `$n` i `:name`.

Identifikátory a literály se přímo zapůjčují ze zdrojového kódu, klíčová slova se klasifikují pomocí tabulky `phf` v době kompilace; uzly příkazů, výrazů a klauzulí se ukládají do souvislého fondu uzlů a adresují pomocí `StmtId`, `ExprAstId` a `NodeList`. Jednotlivý uzel nevytváří `Box` ani vložený `Vec`.

## Použití

Parsovat dotaz a zkontrolovat CTE a množinové operace:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Parsovat rekurzivní CTE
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

Parsovat DML a zkontrolovat řešení konfliktů a `RETURNING`:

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

Při parsování pouze výrazů použijte `parse_expression`:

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

Dotazy a operace s daty:

- `SELECT`: `WITH [RECURSIVE]`, množinové operace, grupovací množiny, okna, `ORDER BY`/`LIMIT`/`FETCH`, zamykání řádků, funkce v `FROM`, `WITH ORDINALITY` a `ROWS FROM`.
- Vektorové operátory `<->`, `<=>`, `<#>` a `<+>` se parsovali dle priority obecných operátorů a lze je použít v seznamu cílů, `WHERE` i `ORDER BY`.
- `INSERT`: víceřádkové `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]` a `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Kontrola syntaxe `DO SELECT` v PG 19: chybějící `RETURNING`, chybějící cíl rozhodování nebo konflikt aliasů v `RETURNING WITH` vrací v době parsování chybu `42601`; při úpravě pouze jedné strany je chyba vyvolána i v případě, že se explicitní alias shoduje s výchozím `old`/`new` na druhé straně.
- `UPDATE`: přiřazení pomocí `SET`, `FROM`, `WHERE CURRENT OF` a `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF` a `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, zdroj pro propojení a `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/cesta/`PROGRAM`, zdroj v podobě dotazu a všechny varianty možností.

DDL a oprávnění:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT` a sesijní parametry jako `tenant` u `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Omezení sloupců, omezení tabulek, primární a cizí klíče, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` s `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` a identity sloupce.
- Možnosti `INDEX` včetně `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, částečných indexů a přístupových metod, včetně kategorií operátorů `vector_l2_ops`, `vector_cosine_ops` a `vector_ip_ops` pro `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (seznam sloupců a `WHERE`) a `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: připojovací řetězec, seznam publikací, `REFRESH`, `ENABLE`/`DISABLE` a možnosti.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Bezpečnost na úrovni řádků: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY` a `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER` a `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Řízení a diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE` a `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE` a `SET`/`SHOW`/`RESET`.
- Možnosti `EXPLAIN` včetně `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` a `FORMAT`, stejně jako `DO $$ ... $$`.
- Strukturované nástrojové příkazy: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN` a `DISCARD`.

Výrazy PostgreSQL, které nebyly modelovány jednotlivě (např. `REINDEX`), se po úspěšné kontrole párování závorek zachovají jako `Stmt::Generic` s klíčovým slovem a rozsahem; neplatné výrazy začínající neznámým slovem nebo číslem vyvolají chybu.

Textový protokol replikace walsender se analyzuje nezávislým vstupním bodem, aniž by procházel lexikálním analyzátorem SQL, a pokrývá `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` a `START_REPLICATION`.

## Rozhraní

### Vstupní body

- `parse`: Analyzuje více výrazů oddělených `;` a vrací `Parsed` (`AstArena` a seznam `StmtId` na nejvyšší úrovni).
- `parse_with`: Analyzuje více výrazů dle `ParseOpt` a umožňuje snížit horní mez rekurzivní hloubky.
- `parse_expression`: Analyzuje jediný výraz a vrací arénu a `ExprAstId`.
- `parse_expression_with`: Analyzuje jediný výraz dle `ParseOpt`.
- `parse_replication_cmd`: Analyzuje jeden příkaz replikace walsender a vrací `ReplicationCmd`.
- `Lexer`: Postupně generuje jednotlivé `Token`.
- `lookup`: Vyhledávání v tabulce klíčových slov z fáze kompilace.

### Pool uzlů

- `AstArena`: Jediný pool uzlů a pool propojení poduzlů; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: Descriptory s indexem `u32`; `Span` zaznamenává bajtový rozsah.
- `NodeList`: Souvislý interval poduzlů; `list_slice` a `list_iter` nevyžadují alokaci.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` a `Generic`.

### Výrazy

- `Expr`: Odkazy na sloupce, literály, parametry, unární/binární operátory, predikáty řady `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, nutné převody, indexování, výběr polí, volání funkcí, `CASE`, pole, řádové konstrukce, poddotazy, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: Kvalifikovaný název, modifikátory typu, rozměr pole a analyzovaný `SqlType`.

### Diagnostika

- `Error`: Kategorie, zpráva, řádek, sloupec a bajtový posun; `sqlstate` vrací `42601`, `54001` nebo `22025`, `to_pg_diag` zahrnuje umístění ve zdrojovém textu.
- Když hloubka vnoření překročí `ParseOpt::max_depth` (výchozí hodnota 192, nulová hodnota obnoví výchozí hodnotu), vrátí se `stack depth limit exceeded`.

## Regresní brána

Integrační testy načtou všechny Tier-1 sady ze souboru `tool/pg_manifest.json` a po jedné analyzují příkazy ve `pg/src/test/regress/sql`.

Přeskočí se pouze negativní případy označené jako chyba v `expected` a fragmenty fixture neposílané na server, jako je rozbalování proměnných psql (`:name`) a vyrovnávací paměť dotazu `\p`/`\r`; všechny ostatní Tier-1 příkazy se analyzují bez jediné chyby.
