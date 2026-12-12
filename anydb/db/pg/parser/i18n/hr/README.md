# anydb_parser

PostgreSQL 19 SQL sučelje: DFA leksikalizator za jednostruko skeniranje, ravan `AstArena` i parser rekuzivnog spuštanja.

Pokriva upite, DML, DDL, ovlaštenja, transakcije, dijagnostičke naredbe, proširenja za višestruke najamnike i naredbe za logičku replikaciju, a nudi i proširene cjelobrojne tipove `i8`..`u128` te parametre `$n` i `:name`.

Identifikatori i literalni vrijednosti izravno se preuzimaju iz izvornog koda, dok se ključne riječi razvrstavaju pomoću tablice `phf` tijekom kompajliranja; čvorovi naredbi, izraza i klauzula pohranjuju se u kontinuiranom spremištu čvorova te se adresiraju pomoću `StmtId`, `ExprAstId` i `NodeList`, pri čemu pojedinačni čvor ne stvara `Box` niti umnoženu `Vec`.

## Korištenje

Analizirajte upit i provjerite CTE te skupne operacije:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Analizirajte rekurzivni CTE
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

Analizirajte DML i provjerite obradu sukoba te `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Višeredni VALUES, ON CONFLICT i RETURNING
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

Za analizu samo izraza upotrijebite `parse_expression`:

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

## Pokrivenost naredbi

Upiti i manipulacija podacima:

- `SELECT`: `WITH [RECURSIVE]`, skupne operacije, grupirani skupovi, prozori, `ORDER BY`/`LIMIT`/`FETCH`, zaključavanje redaka, funkcije u `FROM`, `WITH ORDINALITY` i `ROWS FROM`.
- Vektorski operatori `<->`, `<=>`, `<#>` i `<+>` analiziraju se prema prioritetu općih operatora te se mogu upotrebljavati u ciljnim stupcima, `WHERE` i `ORDER BY`.
- `INSERT`: višeredni `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]` i `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 provjera sintakse za `DO SELECT`: izostanak `RETURNING`, izostanak cilja za arbitražu ili sukob aliasa u `RETURNING WITH` tijekom analize vraćaju `42601`; pri preoblikovanju samo jedne strane, sukob eksplicitnog aliasa s zadanim `old`/`new` s druge strane također uzrokuje pogrešku.
- `UPDATE`: dodjele u `SET`, `FROM`, `WHERE CURRENT OF` i `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF` i `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, povezani izvor i `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/putanja/`PROGRAM`, izvor upita i svi oblici opcija.

DDL i ovlaštenja:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT` te sesijski parametri poput `tenant` u `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE` i `USER`.
- Ograničenja stupaca, ograničenja tablica, primarni i strani ključevi, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` s `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` i identifikacijski stupci.
- Opcije `INDEX` poput `UNIQUE`, `CONCURRENTLY`, `INCLUDE` i djelomičnih indeksa te pristupnih metoda, uključujući klase operatora `hnsw`/`ivfflat` s `vector_l2_ops`, `vector_cosine_ops` i `vector_ip_ops`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (s popisom stupaca i `WHERE`) te `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: niz veze, popis publikacija, `REFRESH`, `ENABLE`/`DISABLE` i opcije.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON` i `LISTEN`/`NOTIFY`.
- Sigurnost na razini redaka: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY` te `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER` i `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrola i dijagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE` i `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE` te `SET`/`SHOW`/`RESET`.
- Opcije `EXPLAIN` poput `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` i `FORMAT`, kao i `DO $$ ... $$`.
- Strukturirane alatne naredbe: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN` i `DISCARD`.

PostgreSQL naredbe koje nisu pojedinačno modelirane (poput `REINDEX`) nakon uspješne provjere uparivanja zagradica zadržavaju se kao `Stmt::Generic` s ključnom riječi i rasponom; nevaljane naredbe koje počinju nepoznatim riječima ili brojevima odmah daju pogrešku.

Protokol walsendera za kopiranje teksta parsira se iz zasebnog ulaznog bodova, ne prolazi kroz SQL leksikalizator i pokriva `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` i `START_REPLICATION`.

## Interfejs

### Ulazne točke

- `parse`: parsira više naredbi odvojenih znakom `;` i vraća `Parsed` (`AstArena` i popis `StmtId` na vršnoj razini).
- `parse_with`: parsira više naredbi prema `ParseOpt`; gornja granica dubine rekurzije može se smanjiti.
- `parse_expression`: parsira pojedinačni izraz i vraća arenu te `ExprAstId`.
- `parse_expression_with`: parsira pojedinačni izraz prema `ParseOpt`.
- `parse_replication_cmd`: parsira jednu walsender naredbu za kopiranje i vraća `ReplicationCmd`.
- `Lexer`: redom proizvodi `Token`.
- `lookup`: upituje tablicu ključnih riječi na razini kompilacije.

### Bazeni čvorova

- `AstArena`: jedinstveni bazen čvorova i bazen poveznica podčvorova; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: rukovatelji indeksa tipa `u32`; `Span` bilježi raspon bajtova.
- `NodeList`: neprekidni raspon podčvorova; `list_slice` i `list_iter` ne zahtijevaju dodjelu memorije.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` i `Generic`.

### Izrazi

- `Expr`: referencije na stupce, literalne vrijednosti, parametri, unarni/binarni operatori, predikati serije `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, prisilne pretvorbe, indeksiranje, odabir polja, pozivi funkcija, `CASE`, nizovi, konstrukcija redaka, podupiti, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: kvalificirana imena, modifikatori tipova, dimenzije nizova te parsirani `SqlType`.

### Dijagnostika

- `Error`: kategorija, poruka, redak, stupac i pomak u bajtovima; `sqlstate` vraća `42601`, `54001` ili `22025`, a `to_pg_diag` uključuje položaj u izvornom kodu.
- Ako dubina ugniježđivanja premaši `ParseOpt::max_depth` (zadano 192; vrijednost nula vraća zadano), vraća se `stack depth limit exceeded`.

## Vrata za regresiju

Integracijski testovi čitaju sve Tier-1 sklopove iz `tool/pg_manifest.json` i pojedinačno parsiraju naredbe iz `pg/src/test/regress/sql`.

Preskaču se samo negativni primjeri označeni s `expected` kao pogrešni te dijelovi testnih okvira koji se ne šalju na poslužitelj (npr. proširivanje psql varijabli (`:name`) i upiti za prikaz bufera `\p`/`\r`); sve ostale Tier-1 naredbe moraju se parsirati bez ijedne pogreške.
