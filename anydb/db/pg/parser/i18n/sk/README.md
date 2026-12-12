# anydb_parser

PostgreSQL 19 predné SQL rozhranie: DFA lexikár na jedno prečítanie, plochý `AstArena` a rekurzívny zostupový parser.

Pokrýva dotazy, DML, DDL, oprávnenia, transakcie, diagnostické príkazy, rozšírenia pre viacerých zákazníkov a príkazy logického kopírovania; ponúka rozšírené celočíselné typy `i8`..`u128` a parametre `$n` a `:name`.

Identifikátory a literály sa priamo preberajú zo zdrojového kódu, kľúčové slová sa klasifikujú cez kompilačnú `phf` tabuľku; uzly príkazov, výrazov a klauzúl sa ukladajú do spojitého poľa uzlov a adresujú pomocou `StmtId`, `ExprAstId` a `NodeList`, pričom jediný uzol nevytvára `Box` ani vnorený `Vec`.

## Použitie

Parsovanie dotazu a kontrola CTE a množinových operácií:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Parsovanie rekurzívneho CTE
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

Parsovanie DML a kontrola riešenia konfliktov a `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Viacriadlové VALUES, ON CONFLICT a RETURNING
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

Pri parsovaní iba výrazov použite `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Rozšírené typy a menované parametre
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Podporované príkazy

Dotazy a manipulácia s údajmi:

- `SELECT`: `WITH [RECURSIVE]`, množinové operácie, skupinové množiny, okná, `ORDER BY`/`LIMIT`/`FETCH`, zamykanie riadkov, funkcie v `FROM`, `WITH ORDINALITY` a `ROWS FROM`.
- Vektorové operátory `<->`, `<=>`, `<#>` a `<+>` sa parsujú podľa priority všeobecných operátorov a dajú použiť v cieľových stĺpcoch, `WHERE` aj `ORDER BY`.
- `INSERT`: viacriadlové `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]` a `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 syntaktická kontrola `DO SELECT`: chýbajúci `RETURNING`, chýbajúci cieľ rozhodnutia alebo konflikt aliasov v `RETURNING WITH` vracia počas parsovania chybu `42601`; pri úprave iba jednej strany je chyba aj vtedy, keď sa explicitný alias zhoduje s predvoleným `old`/`new` druhej strany.
- `UPDATE`: priradenia v `SET`, `FROM`, `WHERE CURRENT OF` a `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF` a `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, zdroj spojenia a `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/cesta/`PROGRAM`, zdroj z dotazu a všetky varianty možností.

DDL a oprávnenia:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT` a relačné parametre ako `tenant` v `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE` a `USER`.
- Obmedzenia stĺpcov a tabuľiek, primárne a cudzie kľúče, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` s `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` a identitné stĺpce.
- Možnosti `INDEX` vrátane `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, čiastočných indexov a metód prístupu, vrátane operátorových tried `vector_l2_ops`, `vector_cosine_ops` a `vector_ip_ops` pre `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (zoznam stĺpcov a `WHERE`) a `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: pripojovací reťazec, zoznam publikácií, `REFRESH`, `ENABLE`/`DISABLE` a možnosti.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Bezpečnosť na úrovni riadkov: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Ovládanie a diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE` a `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Možnosti `EXPLAIN` vrátane `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` a `FORMAT`, ako aj `DO $$ ... $$`.
- Štruktúrované nástrojové príkazy: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN` a `DISCARD`.

PostgreSQL výrazy, ktoré nie sú modelované jednotlivo (napr. `REINDEX`), sa po úspešnej kontrole párovania zátvoriek zachovajú ako `Stmt::Generic` vrátane kľúčového slova a rozsahu; neznáme výrazy alebo neplatné výrazy začínajúce číslicou okamžite vyvolajú chybu.

Protokol textovej replikácie walsender sa analyzuje samostatným vstupným bodom, bez prechodu cez SQL lexikálny analyzátor, a pokrýva `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` a `START_REPLICATION`.

## Rozhranie

### Vstupné body

- `parse`: Analyzuje viacero výrazov oddelených znakom `;` a vráti `Parsed` (zoznam `AstArena` a `StmtId` na najvyššej úrovni).
- `parse_with`: Analyzuje viacero výrazov podľa `ParseOpt` a umožňuje znížiť hornú hranicu hĺbky rekurzie.
- `parse_expression`: Analyzuje jeden výraz a vráti arénu a `ExprAstId`.
- `parse_expression_with`: Analyzuje jeden výraz podľa `ParseOpt`.
- `parse_replication_cmd`: Analyzuje jeden príkaz replikácie walsender a vráti `ReplicationCmd`.
- `Lexer`: Postupne generuje `Token`.
- `lookup`: Vyhľadáva v tabuľke kľúčových slov z času kompilácie.

### Pool uzlov

- `AstArena`: Jednotný pool uzlov a pool prepojení poduzlov; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: Ukazovateľ na index typu `u32`; `Span` zaznamenáva bajtový rozsah.
- `NodeList`: Súvislý rozsah poduzlov; `list_slice` a `list_iter` nevyžadujú alokáciu.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` a `Generic`.

### Výrazy

- `Expr`: Odkazy na stĺpce, literály, parametre, unárne/binárne operácie, predikáty radu `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, explicitné prevody, indexovanie, výber polí, volania funkcií, `CASE`, polia, konštrukcia riadka, podvyrazy, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: Kvalifikované meno, modifikátory typu, rozmery poľa a analyzovaný `SqlType`.

### Diagnostika

- `Error`: Kategória, správa, riadok, stĺpec a bajtový posun; `sqlstate` vráti `42601`, `54001` alebo `22025`, `to_pg_diag` pridá informáciu o polohe v súbore.
- Ak hĺbka vnorenia prekročí `ParseOpt::max_depth` (predvolene 192, nula obnoví predvolenú hodnotu), vráti sa `stack depth limit exceeded`.

## Regresná brána

Integrované testy načítajú všetky sady Tier-1 zo súboru `tool/pg_manifest.json` a analyzujú výrazy v `pg/src/test/regress/sql` jeden po druhom.

Prepíšané sú iba negatívne prípady označené v `expected` ako chybové a fragmenty testov, ktoré sa neposielajú na server – rozbaľovanie premenných psql (`:name`) a vyrovnávacie pamäte dotazov `\p`/`\r`; všetky ostatné výrazy Tier-1 musia prejsť analýzou bez jedinej chyby.
