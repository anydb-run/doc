# anydb_parser

PostgreSQL 19 SQL előfelület: egy áthaláshatású DFA lexikai elemző, sík `AstArena` és rekurzív leszállásos szintaktikai elemző.

Lekerzi a lekérdezéseket, DML-t, DDL-t, jogosultságokat, tranzakciókat, diagnosztikai nyilatkozatokat, több szervezeti egységet kezelő kiterjesztéseket és logikai replikációs parancsokat, kiterjesztett egész típusokkal `i8`..`u128` tartományban, valamint `$n` / `:name` paraméterekkel.

Az azonosítók és literálok közvetlenül a forrásból kölcsönözöttek; a kulcsszavakat egy fordítási időszaki `phf` táblázat alapján besoroljuk. A nyilatkozat-, kifejezés- és mondatrész-csomópontok egy egybefüggő csomópont-tárolóban helyezkednek el, amelyhez `StmtId`, `ExprAstId` és `NodeList` azonosítókkal lehet hozzáférni; egyetlen csomópont sem allokal `Box`-ot vagy rekurzív `Vec`-t.

## Használat

Lekérdezés elemzése, CTE-k és halmazműveletek megvizsgálása:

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

DML elemzése, ütközéskezelés és `RETURNING` megvizsgálása:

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

Kifejezések elemzésekor használja a `parse_expression` függvényt:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Kiterjesztett típusok és elnevezett paraméterek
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

- `SELECT`: `WITH [RECURSIVE]`, halmazműveletek, csoportosítási halmazok, ablakok, `ORDER BY`/`LIMIT`/`FETCH`, sorzárolás, `FROM` függvények, `WITH ORDINALITY`, valamint `ROWS FROM`.
- A `<->`, `<=>`, `<#>`, `<+>` vektoroperátorokat általános operátorprioritással értelmezik, ezért célmezőkben, `WHERE`-ben és `ORDER BY`-ben is megjelenhetnek.
- `INSERT`: többsoros `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` szintaxis-kapuzás: a hiányzó `RETURNING`, a hiányzó ütközési célpont vagy a `RETURNING WITH` aliasütközés mind `42601`-et ad vissza elemzési időben; ha csak az egyik oldal kerül átírásra, a másik oldali alapértelmezett `old`/`new` névvel ütköző explicit alias szintén hibát vált ki.
- `UPDATE`: `SET` értékadás, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, illesztési forrás, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/útvonal/`PROGRAM`, lekérdezésforrás és minden opcióforma.

DDL és jogosultságok:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, valamint munkamenet-paraméterek, például az `org`, `SET`/`SHOW`/`RESET` útján.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Oszlopmegkötések, táblamegkötések, elsődleges/külső kulcsok, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` `STORED`/`VIRTUAL` módban, `UNIQUE NULLS [NOT] DISTINCT` és identitásoszlopok.
- `INDEX` a `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, részleges indexek és hozzáférési módszerek támogatásával, beleértve a `vector_l2_ops`, `vector_cosine_ops` és `vector_ip_ops` operátorosztályokat a `hnsw`/`ivfflat` esetén.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (oszloplista és `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: kapcsolódási karakterlánc, publikációs lista, `REFRESH`, `ENABLE`/`DISABLE` és opciók.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Sorszintű biztonság: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Vezérlés és diagnosztika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` az `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` és `FORMAT` opciókkal, valamint a `DO $$ ... $$` utasítással.
- Segédutasítások: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

A nem egyénileg modellezett PostgreSQL-nyilatkozatok (pl. `REINDEX`) a zárójelek párosításának ellenőrzését követően `Stmt::Generic`ként megőrzik a kulcsszavaikat és hatástartományukat; a nem ismert szóval vagy számmal kezdődő érvénytelen nyilatkozatok hibaként kerülnek elutasításra.

A walsender szöveges replikációs protokoll elemzése egy dedikált belépési ponton keresztül történik, amely megkerüli a SQL-lexikát, és lefedi az `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` és `START_REPLICATION` parancsokat.

## Felületek

### Belépési pontok

- `parse`: Több, `;`-vel elválasztott nyilatkozatot elemz, és egy `Parsed`-et (egy `AstArena` és egy felsőszintű `StmtId`-lista) ad vissza.
- `parse_with`: Több nyilatkozatot elemz a `ParseOpt` szerint; a rekurzió mélységkorlátja csökkenthető.
- `parse_expression`: Egyetlen kifejezést elemz, és az arénát valamint egy `ExprAstId`-t ad vissza.
- `parse_expression_with`: Egyetlen kifejezést elemz a `ParseOpt` szerint.
- `parse_replication_cmd`: A walsender replikációs parancsot elemz, és egy `ReplicationCmd`-et ad vissza.
- `Lexer`: `Token`-okat ad ki egyszerre egyenként.
- `lookup`: Lekérdezi a fordításkori kulcsszótáblázatot.

### Csomópont-tárak

- `AstArena`: Egyetlen csomópont-tár és alcsomópont-link-tár; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` index-kezelők; a `Span` egy bájtartományt jegyez fel.
- `NodeList`: Folytonos alcsomópont-tartomány; a `list_slice` és a `list_iter` nem igényel memóriafoglalást.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` és `Generic`.

### Kifejezések

- `Expr`: Oszlop-hivatkozások, литерálok, paraméterek, unáris/bináris műveletek, `IS`-csoport predicátumok, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, alakítások, indexek, mezőválasztás, függvényhívások, `CASE`, tömbök, sor-konstruktorok, részkérdezések, `EXISTS`, `COLLATE`, `AT TIME ZONE` és `DEFAULT`.
- `TypeName`: Minősített nevek, típusmodifikátorok, tömbdimenziók és az elemezett `SqlType`.

### Diagnosztika

- `Error`: Kategória, üzenet, sor, oszlop és bájt-eltolás; a `sqlstate` `42601`-et, `54001`-et vagy `22025`-t ad vissza; a `to_pg_diag` tartalmazza a soron belüli pozíciót.
- Amennyiben a beágyazódási mélység túllépi a `ParseOpt::max_depth` (alapérték 192; a nulla érték visszaállítja az alapértéket) határt, a `stack depth limit exceeded` üzenet kerül visszaszállításra.

## Regressziós kapu

Az integrációs tesztek betöltik az összes 1. szintű (Tier-1) tesztcsomagot a `tool/pg_manifest.json` fájlból, és egyenként elemezik a `pg/src/test/regress/sql` könyvtárban található minden utasítást.

Csak az `expected` mappában hibaként jelölt negatív példák, valamint a szervernek sosem továbbított tesztadatok (fixture) töredékei – például a psql változó kiterjesztései (`:name`) és a `\p`/`\r` lekérdezési puffert parancsok – kerülnek kihagyásra; az összes maradt 1. szintű (Tier-1) utasításnak hiba nélkül kell feldolgozódni.
