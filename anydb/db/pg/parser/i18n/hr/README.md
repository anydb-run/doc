# anydb_parser

PostgreSQL 19 SQL prednji sloj: jednoprolazni DFA leksički analizator, ravna `AstArena` i rekurzivni silazni sintaktički analizator.

Pokriva upite, DML, DDL, ovlasti, transakcije, dijagnostičke izjave, proširenja s više organizacija i naredbe logičke replikacije, s proširenim cjelobrojnim tipovima od `i8` do `u128` i `$n` / `:name` parametrima.

Identifikatori i doslovke posuđuju se izravno iz izvornog koda; ključne riječi klasificiraju se pomoću tablice `phf` u vrijeme kompilacije. Chvori izjava, izraza i klauzula nalaze se u kontinuiranom poolu chvora na kojim se adresira pomoću `StmtId`, `ExprAstId` i `NodeList`; nijedan pojedinačni chvor ne dodjeljuje `Box` ni ugnježdeni `Vec`.

## Upotreba

Analizirajte upit i pregledajte CTE-jeve i skupne operacije:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Analiziranje rekurzivnog CTE-ja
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

Analizirajte DML i pregledajte obradu sukoba i `RETURNING`:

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

Koristite `parse_expression` kada analizirate isključivo izraze:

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

- `SELECT`: `WITH [RECURSIVE]`, skupne operacije, skupine grupiranja, prozori, `ORDER BY`/`LIMIT`/`FETCH`, zaključavanje redova, funkcije u `FROM`, `WITH ORDINALITY` i `ROWS FROM`.
- Vektorski operatori `<->`, `<=>`, `<#>`, `<+>` analiziraju se s općim prioritetom operatora i mogu se pojaviti u ciljanim stupcima, `WHERE` i `ORDER BY`.
- `INSERT`: višeredni `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Ograničenja sintakse `DO SELECT` u PG 19: nedostajući `RETURNING`, nedostajući cilj arbitraže ili sukob pseudonima u `RETURNING WITH` svi vraćaju `42601` u trenutku parsiranja; kad se prepisuje samo jedna strana, eksplicitni pseudonim koji sudari s podrazumijevanim `old`/`new` na drugoj strani također izaziva pogrešku.
- `UPDATE`: dodjela u `SET`-u, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, izvor spaja, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/putanja/`PROGRAM`, izvor upita te svi oblici opcija.

DDL i privilegije:

- `CREATE/ALTER/DROP ORG`, `USE ORG` te sesijski parametri poput `org` preko `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Stupčana ograničenja, tabelna ograničenja, primarni/strani ključevi, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` uz `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` te stupci identiteta.
- `INDEX` uz `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, djelični indeksi te metode pristupa, uključujući klase operatera `vector_l2_ops`, `vector_cosine_ops` i `vector_ip_ops` za `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (popis stupaca i `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: spojna niska, popis publikacija, `REFRESH`, `ENABLE`/`DISABLE` te opcije.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Sigurnost na razini retka: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Upravljanje i dijagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` uz `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` te `FORMAT` opcije, kao i `DO $$ ... $$`.
- Pomoćne izjave: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL izjave koje nisu pojedinačno modelirane (npr. `REINDEX`) zadržavaju svoje ključne riječi i opseg kao `Stmt::Generic` nakon prolaska validacije usklađivanja zagrljaja; nevažeće izjave koje počinju nepoznatom riječju ili brojem odbijaju se kao greške.

walsender tekstualni protokol replikacije analizira se kroz posvećenu ulaznu točku koja zaobilazi SQL leksičar, pokrivajući `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` i `START_REPLICATION`.

## Sučelja

### Ulazne točke

- `parse`: Analizira više izjava odvojenih znakovima `;` i vraća `Parsed` (jedan `AstArena` te popis vršnih `StmtId`ova).
- `parse_with`: Analizira više izjava prema `ParseOpt`; ograničenje dubine rekurencije može se smanjiti.
- `parse_expression`: Analizira jedan izraz i vraća arenu te `ExprAstId`.
- `parse_expression_with`: Analizira jedan izraz prema `ParseOpt`.
- `parse_replication_cmd`: Analizira walsender komandu za replikaciju i vraća `ReplicationCmd`.
- `Lexer`: Izdaje `Token`ove jedan po jedan.
- `lookup`: Upituje tablicu ključnih riječi iz vremena kompajliranja.

### Skupovi čvorova

- `AstArena`: Jedan skup čvorova i skup veza potčinjenih čvorova; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` indeksi; `Span` bilježi raspon bajtova.
- `NodeList`: Neprekidni raspon potčinjenih čvorova; `list_slice` i `list_iter` ne zahtijevaju alokaciju.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` i `Generic`.

### Izrazi

- `Expr`: Referencije stupaca, literalne vrijednosti, parametri, unarne/binarne operacije, predikati obitelji `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, castovi, podindeksi, odabir polja, pozivi funkcija, `CASE`, matrice, konstruktori redova, potizrazi, `EXISTS`, `COLLATE`, `AT TIME ZONE` i `DEFAULT`.
- `TypeName`: Kualificirana imena, modifikatori tipova, dimenzije matrica te analizirani `SqlType`.

### Dijagnostika

- `Error`: Kategorija, poruka, redak, stupac i pomak u bajtovima; `sqlstate` vraća `42601`, `54001` ili `22025`; `to_pg_diag` uključuje položaj u upitu.
- Ako dubina ugnjezdavanja premašuje `ParseOpt::max_depth` (zadano 192; vrijednost nula vraća zadanu vrijednost), vraća se `stack depth limit exceeded`.

## Regresijska vrata

Integracijski testovi učitavaju sve Tier-1 skupove iz `tool/pg_manifest.json` i pojedinačno parsiraju svaku naredbu u `pg/src/test/regress/sql`.

Preskaču se isključivo negativni primjeri označeni kao pogreške u `expected` te fragmenti postavki koji se nikada ne šalju na poslužitelj—poput proširenja psql varijabli (`:name`) i naredbi za upravljanje spremištem upita `\p`/`\r`—dok sve preostale Tier-1 naredbe moraju biti uspješno parsirane bez ijedne pogreške.
