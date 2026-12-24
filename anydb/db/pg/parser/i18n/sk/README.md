# anydb_parser

PostgreSQL 19 SQL frontend: jednoprechodový DFA lexikálny analyzátor, plochá `AstArena` a rekurzívny zostupový parser.

Pokrýva dopyty, DML, DDL, oprávnenia, transakcie, diagnostické výzvy, rozšírenia viacerých organizácií a príkazy logického replikovania, podporuje rozšírené celočíselné typy od `i8` po `u128` ako aj parametre `$n` / `:name`.

Identifikátory a literály sa priamo požičiavajú zo zdrojového kódu; kľúčové slová sa klasifikujú pomocou kompilačnej `phf` tabuľky. Uzly výziev, výrazov a satzie sa nachádzajú v jednej súvislej pooli uzlov, adresovateľnej prostredníctvom `StmtId`, `ExprAstId` a `NodeList`; pre jednotlivý uzel sa nealokuje `Box` ani vnoorené `Vec`.

## Použitie

Rozobrať dopyt a overiť CTE a operácie s množinami:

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

Rozobrať DML a overiť spracovanie konfliktov a `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Viacriadkove VALUES, ON CONFLICT a RETURNING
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

Pri analýze výrazov len sám použite `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Rozšírené typy a pomenované parametre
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

- `SELECT`: `WITH [RECURSIVE]`, operácie s množinami, množiny skupín, okna, `ORDER BY`/`LIMIT`/`FETCH`, uzamykanie riadkov, funkcie v `FROM`, `WITH ORDINALITY` a `ROWS FROM`.
- Vektorové operátory `<->`, `<=>`, `<#>`, `<+>` sa rozoberajú podľa všeobecnej priority operátorov a môžu sa vyskytnúť v cieľových stĺpcoch, v `WHERE` aj v `ORDER BY`.
- `INSERT`: viacriadkové `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Syntaktické ohraničenie PG 19 `DO SELECT`: chýbajúce `RETURNING`, chýbajúci rozhodovací cieľ alebo konflikt aliasov `RETURNING WITH` sa v etape analýzy vráti ako `42601`; ak sa prepíše len jedna strana, explícitný alias, ktorý koliduje so štandardným `old`/`new` na druhej strane, tiež spustí chybu.
- `UPDATE`: priradenie `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, zdroj pripojenia, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/cesta/`PROGRAM`, zdroj údajov z dopytu a všetky formy volieb.

DDL a oprávnenia:

- `CREATE/ALTER/DROP ORG`, `USE ORG` aj parametre relácie nastavené prostredníctvom `SET`/`SHOW`/`RESET` (napr. `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Stĺpcové obmedzenia, tabuľkové obmedzenia, primárne/externé kľúče, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` s `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` a identifikátorové stĺpce.
- Indexy s `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, čiastočné indexy a prístupové metódy (vrátane tried operátorov `vector_l2_ops`, `vector_cosine_ops` a `vector_ip_ops` pre `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (zoznam stĺpcov a `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: reťazec pripojenia, zoznam publikácií, `REFRESH`, `ENABLE`/`DISABLE` a možnosti.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Bezpečnosť na úrovni riadkov: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Riadenie a diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` s možnosťami `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` a `FORMAT`, ako aj `DO $$ ... $$`.
- Servisné príkazy: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Príkazy PostgreSQL, ktoré nie sú modelované samostatne (napr. `REINDEX`), sa po overení zhody zátvoriek zachovajú ako `Stmt::Generic` spolu s kľúčovým slovom a rozsahom; neplatné príkazy začínajúce neznámym slovom alebo číslicou sa odmietnu ako chyba.

Textový replikačný protokol walsender sa analyzuje prostredníctvom špecializovaného vstupného bodu, ktorý obchádza SQL lexikálny analyzátor a zahŕňa `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` a `START_REPLICATION`.

## Rozhrania

### Vstupné body

- `parse`: analyzuje viacero príkazov oddelených znakom `;` a vráti `Parsed` (obsahujúci `AstArena` a zoznam `StmtId` na najvyššej úrovni).
- `parse_with`: analyzuje viacero príkazov podľa `ParseOpt`; umožňuje znížiť obmedzenie hĺbky rekurzie.
- `parse_expression`: analyzuje jeden výraz a vráti arénu a `ExprAstId`.
- `parse_expression_with`: analyzuje jeden výraz podľa `ParseOpt`.
- `parse_replication_cmd`: analyzuje walsender replikačný príkaz a vráti `ReplicationCmd`.
- `Lexer`: postupne emituje `Token`.
- `lookup`: Dopytuje tabuľku kľúčových slov v čase kompilácie.

### Pooly uzlov

- `AstArena`: jediný pool uzlov a pool odkazov na poduzly; poskytuje metódy `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: indexové handle typu `u32`; `Span` zaznamenáva rozsah bajtov.
- `NodeList`: súvislý rozsah poduzlov; `list_slice` a `list_iter` nevyžadujú alokáciu pamäte.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` a `Generic`.

### Výrazy

- `Expr`: odkazy na stĺpce, literály, parametre, unárne a binárne operácie, predikáty radu `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, konverzie typov, indexovanie, výber polí, volania funkcií, `CASE`, pole, tvorcovia riadkov, poddopyty, `EXISTS`, `COLLATE`, `AT TIME ZONE` a `DEFAULT`.
- `TypeName`: kvalifikované názvy, modifikátory typov, rozmery polí a analyzovaný `SqlType`.

### Diagnostika

- `Error`: kategória, správa, číslo riadka, číslo stĺpca a bajtový posun; `sqlstate` vráti `42601`, `54001` alebo `22025`; `to_pg_diag` obsahuje informácie o polohe.
- Ak hĺbka vnorenia prekročí `ParseOpt::max_depth` (predvolená hodnota 192; nula obnoví predvolenú hodnotu), vráti sa `stack depth limit exceeded`.

## Regresná brána

Integračný test načíta všetky testovacie sady prvej úrovne zo súboru `tool/pg_manifest.json` a postupne analyzuje každý príkaz v priečinku `pg/src/test/regress/sql`.

Preskakuje sa iba negatívne príklady označené ako chyby v súbore `expected` a fragmenty fixture, ktoré sa nikdy neodosielajú na server (napr. rozbaľovanie premenných psql (`:name`) a príkazy vyrovnávacej pamäte dotazov `\p`/`\r`); všetky ostatné príkazy prvej úrovne musia prejsť analýzou bez jediného zlyhania.
