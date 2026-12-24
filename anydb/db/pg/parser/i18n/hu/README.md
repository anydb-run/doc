# anydb_parser

PostgreSQL 19 SQL-frontend: egymenetes DFA-szótárazó, lapos `AstArena` és lecsengőeséses elemző.

Lekérdezéseket, DML-, DDL-, jogosultsági-, tranzakció- és diagnosztikai utasításokat, többszervezeti bővítményeket és logikai replikációs parancsokat támogat; az `i8`-tól `u128`-ig terjedő bővített egész típusokat, valamint a `$n` / `:name` paramétereket is kezeli.

Az azonosítók és literálok közvetlenül a forráskódból kerülnek kölcsönzésre; a kulcsszavakat fordítási idejű `phf`-táblázat osztályozza. Az utasítások, kifejezések és záradékok csomópontjai egy folyamatos csomópontpoolban helyezkednek el, és `StmtId`, `ExprAstId` illetve `NodeList` alapján érhetők el; egyetlen csomóponthoz sem jut `Box` vagy ágyazott `Vec` allokáció.

## Használat

Lekérdezés elemzése és a CTE-k, illetve a halmazműveletek ellenőrzése:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Rekurzív CTE elemzése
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

DML elemzése és az ütközéskezelés, valamint a `RETURNING` ellenőrzése:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Több soros VALUES, ON CONFLICT és RETURNING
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

Kizárólag kifejezések elemzéséhez `parse_expression` használata:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Bővített típusok és névvel ellátott paraméterek
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Nyilatkozati lefedettség

Lekérdezések és adatmanipuláció:

- `SELECT`: `WITH [RECURSIVE]`, halmazműveletek, csoportosítási halmazok, ablakfüggvények, `ORDER BY`/`LIMIT`/`FETCH`, sorzárak, `FROM`-függvények, `WITH ORDINALITY` és `ROWS FROM`.
- A `<->`, `<=>`, `<#>`, `<+>` vektoroperátorok az általános operátorprecedencia szerint elemződnének, megjelenhetnek a kimeneti oszlopokban, a `WHERE`-ben, valamint az `ORDER BY`-ben.
- `INSERT`: többsoros `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- A PG 19 `DO SELECT` szintaxis kapuzása: hiányzó `RETURNING`, hiányzó választási célpont, illetve `RETURNING WITH`-alias ütközés esetén az elemzési szakasz `42601` hibát ad vissza; ha csak az egyik oldalt írják át, akkor a másik oldal alapértelmezett `old`/`new`-jével ütköző explicit alias szintén hibát vált ki.
- `UPDATE`: `SET` értékadás, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, illesztési forrás, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/útvonal/`PROGRAM`, lekérdezéses adatkészlet, valamint az összes opció formája.

DDL és jogosultságok:

- A `CREATE/ALTER/DROP ORG`, az `USE ORG`, valamint a `SET`/`SHOW`/`RESET` parancsokkal beállított munkamenet-paraméterek (például `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Oszlopkorlátozások, táblakorlátozások, elsődleges/külső kulcsok, `CHECK`, `DEFAULT`, a `STORED`/`VIRTUAL` kulcsszavakkal ellátott `GENERATED ... AS (...)`, az `UNIQUE NULLS [NOT] DISTINCT`, valamint az azonosító oszlopok.
- `INDEX` az `UNIQUE`, `CONCURRENTLY` és `INCLUDE` kulcsszavakkal, részleges indexek, valamint hozzáférési módszerek (beleértve a `hnsw`/`ivfflat` esetén használt `vector_l2_ops`, `vector_cosine_ops` és `vector_ip_ops` operátorosztályokat).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (oszloplista és `WHERE`), valamint `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: kapcsolati karakterlánc, kiadási lista, `REFRESH`, `ENABLE`/`DISABLE`, valamint opciók.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Sorszintű biztonság: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Vezérlés és diagnosztika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Az `EXPLAIN` az `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` és `FORMAT` opciókkal, valamint a `DO $$ ... $$`.
- Segédparancsok: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

A PostgreSQL olyan parancsai, amelyek nem kapnak külön modellt (például `REINDEX`), zárójelillesztéses ellenőrzés után kulcsszavukkal és hatókörükkel együtt `Stmt::Generic` típusként maradnak fenn; az ismeretlen szavakkal vagy számokkal kezdődő érvénytelen parancsok pedig hibaüzenettel elutasításra kerülnek.

A walsender szöveges replikációs protokollt egy speciális belépési pont elemzi, amely megkerüli az SQL-lexikális elemzőt, és az `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` valamint `START_REPLICATION` parancsokat foglalja magában.

## Felületek

### Belépési pontok

- `parse`: több, `;` karakterrel elválasztott parancs elemzése, amely egy `Parsed` objektumot ad vissza (amely tartalmaz egy `AstArena`-t és a legfelső szintű `StmtId`-ek listáját).
- `parse_with`: több parancs elemzése a `ParseOpt` alapján; csökkentheti a rekurziós mélység korlátját.
- `parse_expression`: egyetlen kifejezés elemzése, amely az arénát és egy `ExprAstId`-et ad vissza.
- `parse_expression_with`: egyetlen kifejezés elemzése a `ParseOpt` alapján.
- `parse_replication_cmd`: a walsender replikációs parancsainak elemzése, amely egy `ReplicationCmd` objektumot ad vissza.
- `Lexer`: egyesével adja vissza a `Token` objektumokat.
- `lookup`: Lekérdezi a fordításkori kulcsszótáblázatot.

### Csomópont-tárak

- `AstArena`: egyetlen csomópont- és alcsomópont-link-pool; a `push`, `push_expr`, `push_stmt` és `push_list` metódusokat biztosítja.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` indexű kezelők; a `Span` a bájttartományt rögzíti.
- `NodeList`: folyamatos alcsomópont-tartomány; a `list_slice` és a `list_iter` nem igényel memóriafoglalást.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` és `Generic`.

### Kifejezések

- `Expr`: oszlophivatkozás, literál, paraméter, unér/biner operáció, az `IS` predikátumcsalád, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, típuskonverzió, indexelés, mezőkiválasztás, függvényhívás, `CASE`, tömb, sor-konstruktor, allekérdezés, `EXISTS`, `COLLATE`, `AT TIME ZONE` és `DEFAULT`.
- `TypeName`: minősített név, típusmódosító, tömbdimenzió, valamint a feldolgozott `SqlType`.

### Diagnosztika

- `Error`: kategória, üzenet, sorszáma, oszlopszáma és bájtolvasása; a `sqlstate` a(z) `42601`, `54001` vagy `22025` értéket adja vissza; a `to_pg_diag` helyinformációkat tartalmaz.
- Ha a beágyazottsági mélység meghaladja a `ParseOpt::max_depth` értékét (alapértelmezett: 192; nullánál visszaáll az alapértelmezés), a(z) `stack depth limit exceeded` üzenet kerül visszaadásra.

## Regressziós kapu

Az integrációs teszt a `tool/pg_manifest.json` fájlból betölti az összes első szintű tesztkészletet, majd sorra elemzi a `pg/src/test/regress/sql` könyvtárban található egyes utasításokat.

Kizárólag azokat a negatív példákat hagyja ki, amelyeket az `expected` hibásnak jelöl, valamint azokat a fixture-részeket, amelyek soha nem kerülnek a szerverhez (pl. a psql változó-kiterjesztések (`:name`), illetve a `\p`/`\r` lekérdezési-puffer-parancsok); az összes többi első szintű utasításnak sikeresen át kell mennie a feldolgozáson, zéró hibaszámmal.
