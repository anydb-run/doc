# anydb_parser

Frontend PostgreSQL 19 SQL: jednosmerný lexikár DFA, plochá `AstArena` a rekurzívny zostupový parser.

Zahŕňa dotazy, DML, DDL, oprávnenia, transakcie, diagnostické príkazy, rozšírenia pre viaceré organizácie a príkazy logickej replikácie, s rozšírenými celočíselnými typmi od `i8`..`u128` a parametrami `$n` / `:name`.

Identifikátory a literály sa priamo preberajú zo zdroja; kľúčové slová sa klasifikujú pomocou kompilačnej tabuľky `phf`. Uzly príkazov, výrazov a klauzúl sa nachádzajú v súvislom poli uzlov adresovanom pomocou `StmtId`, `ExprAstId` a `NodeList`; žiadny jednotlivý uzol nealokuje `Box` ani vnorený `Vec`.

## Použitie

Analyzujte dotaz a preskúmajte CTE a operácie množín:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Analyzujte rekurzívne CTE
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

Analyzujte DML a preskúmajte spracovanie konfliktov a `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Viacriadkové VALUES, ON CONFLICT a RETURNING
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

Použite `parse_expression` pri analýze iba výrazov:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Rozšírené typy a menované parametre
  let (arena, id) = parse_expression("a::u64 + :delta")?
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Pokrytie vyjadrení

Dopyty a manipulácia s dátami:

- `SELECT`: `WITH [RECURSIVE]`, operácie nad množinami, množiny zoskupovania, okná, `ORDER BY`/`LIMIT`/`FETCH`, zamknutie riadkov, funkcie v klauzuli `FROM`, `WITH ORDINALITY` a `ROWS FROM`.
- Vektorové operátory `<->`, `<=>`, `<#>`, `<+>` sú parsované s obecnou precedenciou operátorov a môžu sa vyskytnúť v cieľových stĺpcoch, v `WHERE` a v `ORDER BY`.
- `INSERT`: viacriadkové `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Syntaxové obmedzenia `DO SELECT` v PG 19: chýbajúce `RETURNING`, chýbajúci cieľ arbitráže alebo konflikt aliasu `RETURNING WITH` všetky vrátia `42601` v čase analýzy syntaxe; keď sa prepíše len jedna strana, explicitný alias, ktorý kolíduje s predvolbaným `old`/`new` na druhej strane, tiež spustí chybu.
- `UPDATE`: priradenie `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, zdroj pripojenia, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/cesta/`PROGRAM`, zdroj dotazu a všetky formy voľieb.

DDL a oprávnenia:

- `CREATE/ALTER/DROP ORG`, `USE ORG` a parametre relácie, napr. `org` cez `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Stĺpcové obmedzenia, tabuľkové obmedzenia, primárne/cudzí kľúče, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` s `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` a stĺpce identity.
- `INDEX` s `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, parciálne indexy a metódy prístupu, vrátane tried operátorov `vector_l2_ops`, `vector_cosine_ops` a `vector_ip_ops` pre `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (zoznam stĺpcov a `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: reťazec pripojenia, zoznam publikácií, `REFRESH`, `ENABLE`/`DISABLE` a možnosti.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Bezpečnosť na úrovni riadkov: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Riadenie a diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` s voľbami `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` a `FORMAT`, ako aj `DO $$ ... $$`.
- Úžitkové príkazy: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL výkazy, ktoré nie sú individuálne modelované (napr. `REINDEX`), si po prechode validáciou zhody zátvoriek zachovávajú svoje kľúčové slová a rozsah ako `Stmt::Generic`; neplatné výkazy začínajúce neznámym slovom alebo číslom sa odmietnu ako chyby.

Textový replikačný protokol walsender sa analyzuje cez vyhradený vstupný bod, ktorý obchádza SQL lexikátor a pokrýva `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` a `START_REPLICATION`.

## Rozhrania

### Vstupné body

- `parse`: Analyzuje viacero výkazov oddelených znakom `;` a vráti `Parsed` (`AstArena` spolu so zoznamom `StmtId` na najvyššej úrovni).
- `parse_with`: Analyzuje viacero výkazov podľa `ParseOpt`; limit hĺbky rekurzie je možné znížiť.
- `parse_expression`: Analyzuje jediný výraz a vráti arenu a `ExprAstId`.
- `parse_expression_with`: Analyzuje jediný výraz podľa `ParseOpt`.
- `parse_replication_cmd`: Analyzuje replikačný príkaz walsender a vráti `ReplicationCmd`.
- `Lexer`: Vydáva `Token`y jeden po druhom.
- `lookup`: Dopytuje tabuľku kľúčových slov v čase kompilácie.

### Pooly uzlov

- `AstArena`: Jeden pool uzlov a pool prepojení poduzlov; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: indexové identifikátory typu `u32`; `Span` zaznamenáva rozsah bajtov.
- `NodeList`: Súvislý rozsah poduzlov; `list_slice` a `list_iter` nevyžadujú alokáciu.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` a `Generic`.

### Výrazy

- `Expr`: odkazy na stĺpce, literály, parametre, unárne/binárne operácie, predikáty rodiny `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, kasty, indexy, výber polí, volania funkcií, `CASE`, polia, generátory riadkov, poddotazy, `EXISTS`, `COLLATE`, `AT TIME ZONE` a `DEFAULT`.
- `TypeName`: kvalifikované názvy, modifikátory typu, rozmery poľ a analyzovaný `SqlType`.

### Diagnostika

- `Error`: kategória, správa, riadok, stĺpec a posun v bajtoch; `sqlstate` vráti `42601`, `54001` alebo `22025`; `to_pg_diag` obsahuje online polohu.
- Ak hĺbka vloženia presiahne `ParseOpt::max_depth` (predvolaná hodnota 192; nulová hodnota obnoví predvolanú), vráti sa `stack depth limit exceeded`.

## Regresná brána

Integračné testy načítajú všetky sady Tier-1 z `tool/pg_manifest.json` a jednotlivé výrazy v `pg/src/test/regress/sql` analyzujú samostatne.

Preskakú sa iba negatívne príklady označené ako chyby v `expected` a fragmety fixture, ktoré sa nikdy neposielajú na server – napr. expanzie premených psql (`:name`) a príkazy buféra dopytov `\p`/`\r`; všetky ostatné výrazy Tier-1 musia prejsť analýzou bez jediného zlyhania.
