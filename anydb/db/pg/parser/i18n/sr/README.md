# anydb_parser

PostgreSQL 19 SQL prednji deo: jednoprolazni DFA lematizator, ravni `AstArena` i rekurzivni silazni analizer.

Obuhvata upite, DML, DDL, privilegije, transakcije, dijagnostičke izjave, višestruke organizacione ekstenzije i komande logičke replikacije, sa proširenim celobrojnim tipovima od `i8` do `u128` i parametrima `$n` / `:name`.

Identifikatori i literali se pozajmljuju direktno iz izvora; ključne reči se klasifikuju preko `phf` tabela u vreme kompajliranja. Čvorovi izjava, izraza i klauzula nalaze se u neprekidnom bazenu čvorova adresiranom pomoću `StmtId`, `ExprAstId` i `NodeList`; nijedan pojedinačni čvor ne alokira `Box` ni ugnježdeni `Vec`.

## Upotreba

Parsirajte upit i pregledajte CTE-ove i operacije nad skupovima:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Parsiranje rekurzivnog CTE-a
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

Parsirajte DML i pregledajte obradu konflikata i `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Višeredske VALUES vrednosti, ON CONFLICT i RETURNING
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

Koristite `parse_expression` kada se parsiraju isključivo izrazi:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Prošireni tipovi i imenovani parametri
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Pokrivenost izjava

Upiti i manipulacija podacima:

- `SELECT`: `WITH [RECURSIVE]`, operacije nad skupovima, skupovi grupisanja, prozori, `ORDER BY`/`LIMIT`/`FETCH`, zaključavanje redova, funkcije u `FROM`, `WITH ORDINALITY` i `ROWS FROM`.
- Vektori operatori `<->`, `<=>`, `<#>`, `<+>` se parsiraju sa generalnim prioritetom operatera i mogu se pojaviti u ciljnim kolonama, `WHERE` i `ORDER BY`.
- `INSERT`: više redova `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Provera sintakse PG 19 `DO SELECT`: nedostajuće `RETURNING`, nedostajuća arbitražna meta ili konflikt aliasa u `RETURNING WITH` vraćaju `42601` u trenutku parsiranja; kada se prepiše samo jedna strana, eksplicitan alias koji koliduje sa podrazumevanim `old`/`new` na drugoj strani takođe izaziva grešku.
- `UPDATE`: dodela `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, izvor za spajanje, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/putanja/`PROGRAM`, izvor upita i svi oblici opcija.

DDL i privilegije:

- `CREATE/ALTER/DROP ORG`, `USE ORG` i sesijski parametri poput `org` putem `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Restrikcije kolona, restrikcije tabela, primarni/strani ključevi, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` sa `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` i kolone identiteta.
- `INDEX` sa `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, delimični indeksi i metodi pristupa, uključujući operatorske klase `vector_l2_ops`, `vector_cosine_ops` i `vector_ip_ops` za `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (lista kolona i `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: niska za povezivanje, lista publikacija, `REFRESH`, `ENABLE`/`DISABLE` i opcije.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Bezbednost na nivou redova: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrole i dijagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` sa opcijama `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` i `FORMAT`, kao i `DO $$ ... $$`.
- Pomoćne izjave: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL изјаве које нису појединачно моделиране (нпр. `REINDEX`) задржавају своје кључне речи и опсег као `Stmt::Generic` након проласка валидације поклопања заграда; невалидне изјаве које почињу непознатим словом или бројем одбијају се као грешке.

Протокол текст-репликације walsender се парсира преко посвећене тачке улаза која заобилази SQL лексер, покривајући `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` и `START_REPLICATION`.

## Интерфејси

### Тачке улаза

- `parse`: Парсира више изјава раздвојених `;` и враћа `Parsed` (један `AstArena` плус листа врхних `StmtId`-а).
- `parse_with`: Парсира више изјава у складу са `ParseOpt`; лимит дубине рекурзије може се смањити.
- `parse_expression`: Парсира један израз и враћа арену и `ExprAstId`.
- `parse_expression_with`: Парсира један израз у складу са `ParseOpt`.
- `parse_replication_cmd`: Парсира walsender команду за репликацију и враћа `ReplicationCmd`.
- `Lexer`: Издаје `Token`-е један по један.
- `lookup`: Упитка табелу кључних речи у време компилације.

### Скупови чворова

- `AstArena`: Један скуп чворова и скуп повезања под-чворова; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` индексне референце; `Span` забележава опсег бајтова.
- `NodeList`: Континуални опсег под-чворова; `list_slice` и `list_iter` не захтевају алокацију.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` и `Generic`.

### Изрази

- `Expr`: Референце на колоне, литерали, параметри, унарне/бинарне операције, предикати из породице `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, кастови, индекси, избор поља, позиви функција, `CASE`, низови, конструктори редова, подупити, `EXISTS`, `COLLATE`, `AT TIME ZONE` и `DEFAULT`.
- `TypeName`: Квалификована имена, модификатори типова, димензије низова и парсиран `SqlType`.

### Дијагностика

- `Error`: Категорија, порука, линија, колона и померај бајта; `sqlstate` враћа `42601`, `54001` или `22025`; `to_pg_diag` укључује позицију у линији.
- Ако дубина увучења претекне `ParseOpt::max_depth` (подразумевана вредност 192; нулта вредност враћа подразумевану), враћа се `stack depth limit exceeded`.

## Регресијски праг

Testovi integracija učitavaju sve Tier-1 suite iz `tool/pg_manifest.json` i pojedinačno parsiraju svaku izjavu u `pg/src/test/regress/sql`.

Prijaju se samo negativni primeri označeni kao greške u `expected`, kao i fragmenti fikstura koji se nikada ne šalju na server — poput ekspanzija psql promenljivih (`:name`) i komandi bufera upita `\p`/`\r`; sve preostale Tier-1 izjave moraju se parsirati bez ijedne greške.
