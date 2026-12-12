# anydb_parser

PostgreSQL 19 SQL-frontend: egyszeri beolvasású DFA szavalószer, lapos `AstArena` és lefelé rekurzív elemző.

Lekérdezések, DML, DDL, jogosultságok, tranzakciók, diagnosztikai utasítások, multitenancy-bővítmények és logikai replikációs parancsok lefedezése; `i8`..`u128` kiterjesztett egész típusok, valamint `$n` és `:name` paraméterek biztosítása.

Az azonosítók és literálok közvetlenül a forráskódból kerülnek kölcsönzésre, a kulcsszavakat fordítási idejű `phf` táblázat osztályozza; az utasítás-, kifejezés- és záradékkcsomópontok folyamatos csomópont-pultban tárolódnak, `StmtId`, `ExprAstId` és `NodeList` címzéssel; egy csomópont sem hoz létre `Box`-ot vagy beágyazott `Vec`-et.

## Használat

Lekérdezés elemzése, CTE és halmazműveletek ellenőrzése:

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

DML elemzése, ütközéskezelés és `RETURNING` ellenőrzése:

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

Kifejezés elemzéséhez kizárólag a `parse_expression` használata:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Kiterjesztett típusok és névvel ellátott paraméterek
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Utasításlefedettség

Lekérdezések és adatműveletek:

- `SELECT`: `WITH [RECURSIVE]`, halmazműveletek, csoportosítási halmazok, ablakok, `ORDER BY`/`LIMIT`/`FETCH`, sorzárak, `FROM`-függvények, `WITH ORDINALITY` és `ROWS FROM`.
- A `<->`, `<=>`, `<#>` és `<+>` vektoroperátorok az általános operátorprecedencia szerint elemzendők, használhatók céloszlopokban, `WHERE`-ben és `ORDER BY`-ban.
- `INSERT`: több soros `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` szintaxis-kapu: hiányzó `RETURNING`, hiányzó döntéscél vagy `RETURNING WITH` alias-ütközés esetén az elemzési fázisban `42601` hibaüzenetet ad; ha csak az egyik oldalt írják át, a kifejezetten megadott alias és a másik oldal alapértelmezett `old`/`new` azonos név is hibát eredményez.
- `UPDATE`: `SET`-értékelések, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, forráscsatolás, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/útvonal/`PROGRAM`, lekérdezésforrás és minden opcióforma.

DDL és jogosultságok:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, valamint `SET`/`SHOW`/`RESET` munkamenetparaméterek, pl. `tenant`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Oszlopkorlátozások, táblakorlátozások, elsődleges- és idegenkulcsok, `CHECK`, `DEFAULT`, a `GENERATED ... AS (...)` `STORED`/`VIRTUAL` módjai, `UNIQUE NULLS [NOT] DISTINCT`, azonosító-oszlopok.
- `INDEX`: `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, részindexek és hozzáférési módszerek, a `hnsw`/`ivfflat` `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` operátorosztályokkal.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (oszloplista és `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: kapcsolati karakterlánc, publikációs lista, `REFRESH`, `ENABLE`/`DISABLE` és opciók.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Soronkénti biztonsági szabályozás: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Vezérlés és diagnosztika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN`: `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` és `FORMAT` opciók, valamint `DO $$ ... $$`.
- Strukturált segédutasítások: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Azok a PostgreSQL-utasítások, amelyek nincsenek egyenként modellezve (például a `REINDEX`), a zárójelek párosításának ellenőrzésén való áthaladás után `Stmt::Generic` formában megőrzik a kulcsszavakat és a hatókört; az ismeretlen szavakkal vagy számokkal kezdődő érvénytelen utasítások közvetlenül hibát jeleznek.

A walsender szövegformátumú replikációs protokollt külön bejárati pont elemzi, az SQL-szótanalisátoron nem halad át; lefedése: `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` és `START_REPLICATION`.

## Interfészek

### Bejárati pontok

- `parse`: elemzi az `;` karakterrel elválasztott több utasítást, és `Parsed` objektumot ad vissza (`AstArena` és a felső szintű `StmtId`-ek listája).
- `parse_with`: a `ParseOpt` szerint elemz több utasítást, a rekurziós mélység felső határa csökkenthető.
- `parse_expression`: egyetlen kifejezést elemz, és az arénát, valamint az `ExprAstId`-t adja vissza.
- `parse_expression_with`: a `ParseOpt` szerint elemz egyetlen kifejezést.
- `parse_replication_cmd`: egyetlen walsender-replikációs parancsot elemz, és `ReplicationCmd` objektumot ad vissza.
- `Lexer`: egyenként állít elő `Token` objektumokat.
- `lookup`: lekérdezi a fordítási idejű kulcsszótáblát.

### Csomópont-poolok

- `AstArena`: egyetlen csomópont-pool és alcsomópont-láncolati pool; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` indexhivatkozások; a `Span` bájtintervallumot rögzít.
- `NodeList`: folytonos alcsomópont-intervallum; a `list_slice` és a `list_iter` nem igényel allokációt.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` és `Generic`.

### Kifejezések

- `Expr`: oszlophivatkozás, literál, paraméter, egy-/kétargumentumos művelet, `IS`-sorozatú predikátumok, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, erőltetett konverzió, indexelés, mezőkiválasztás, függvényhívás, `CASE`, tömb, sor-konstrukció, részlekérdezés, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: minősített név, típusmódosító, tömbdimenzió és az elemzett `SqlType`.

### Hibajelzés

- `Error`: kategória, üzenet, sor, oszlop és bájteltolódás; az `sqlstate` értéke `42601`, `54001` vagy `22025`, a `to_pg_diag` pedig online helyinformációt is mellékel.
- Ha a beágyazottsági mélység meghaladja a `ParseOpt::max_depth` értékét (alapértelmezés: 192, nulla esetén az alapértelmezés áll vissza), a rendszer `stack depth limit exceeded` hibát ad vissza.

## Regressziós kapu

Az integrált tesztek betöltik a `tool/pg_manifest.json` fájl összes Tier-1 tesztpakettjét, majd az `pg/src/test/regress/sql` könyvtár utasításait egyenként elemzik.

Csak a `expected` címkével hibásnak jelölt negatív eseteket, valamint a psql-változók kibontását (`:name`), a `\p`/`\r` lekérdezési pufferrel kapcsolatos, a kiszolgálóhoz nem továbbított segédletdarabokat hagyja figyelmen kívül; a fennmaradó összes Tier-1 utasítás elemzése zéró hibával sikeres.
