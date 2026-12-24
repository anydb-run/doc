# anydb_parser

PostgreSQL 19 SQL sučelje: jednoprolazni DFA leksikalizator, ravni `AstArena` i parser rekurzivnog spuštanja.

Pokriva upite, DML, DDL, ovlasti, transakcije, dijagnostičke naredbe, proširenja za više organizacija i naredbe za logičku replikaciju; podržava proširene cijelobrojne tipove od `i8` do `u128` te parametre `$n` / `:name`.

Identifikatori i literalne vrijednosti posuđuju se izravno iz izvornog koda; ključne riječi razvrstavaju se pomoću tablice `phf` na vrijeme kompajliranja. Čvorovi naredbi, izraza i klauzula smješteni su u kontinuiranom spremištu čvorova te se adresiraju pomoću `StmtId`, `ExprAstId` i `NodeList`; za pojedinačne čvorove ne dodjeljuju se `Box` niti se koriste ugniježđeni `Vec`.

## Upotreba

Parsiraj upit i provjeri CTE-ove te skupne operacije:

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

Parsiraj DML i provjeri obradu sukoba te `RETURNING`:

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

Za parsiranje samo izraza upotrijebi `parse_expression`:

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

- `SELECT`: `WITH [RECURSIVE]`, skupne operacije, skupovi grupiranja, prozori, `ORDER BY`/`LIMIT`/`FETCH`, zaključavanje redaka, funkcije u `FROM`, `WITH ORDINALITY` i `ROWS FROM`.
- Vektorski operatori `<->`, `<=>`, `<#>` i `<+>` parsiraju se prema prioritetu univerzalnih operatora te se mogu pojaviti u ciljanim stupcima, `WHERE` i `ORDER BY`.
- `INSERT`: višeredni `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 sintaktička kontrola za `DO SELECT`: izostanak `RETURNING`, izostanak cilja za arbitražu ili sukob aliasa u `RETURNING WITH` dovest će do povratne vrijednosti `42601` tijekom parsiranja; kada se prepiše samo jedna strana, eksplicitni alias koji se sukobljava s zadanim `old`/`new` s druge strane također će izazvati pogrešku.
- `UPDATE`: dodjela u `SET`-u, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, izvor spaja, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`, putanje/`PROGRAM`, izvori podataka za upite te svi oblici opcija.

DDL i privilegije:

- `CREATE/ALTER/DROP ORG`, `USE ORG` te sesijski parametri postavljeni pomoću `SET`/`SHOW`/`RESET` (poput `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Ograničenja stupaca, ograničenja tablica, primarni/strani ključevi, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` s `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` te identifikacijski stupci.
- Indeksi s `UNIQUE`, `CONCURRENTLY` i `INCLUDE`, djelomični indeksi te pristupne metode (uključujući operatorske klase `vector_l2_ops`, `vector_cosine_ops` i `vector_ip_ops` za `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (s popisom stupaca i `WHERE`) te `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: nizovi za povezivanje, popisi publikacija, `REFRESH`, `ENABLE`/`DISABLE` te opcije.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Sigurnost na razini retka: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Upravljanje i dijagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` s opcijama `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` i `FORMAT`, kao i `DO $$ ... $$`.
- Naredbe praktične namjene: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN` i `DISCARD`.

PostgreSQL naredbe koje nisu zasebno modelirane (primjerice `REINDEX`) nakon provjere podudaranja zagradki zadržavaju se kao `Stmt::Generic` zajedno sa svojom ključnom riječju i opsegom; nevaljane naredbe koje počinju nepoznatom riječju ili brojem odbit će se kao pogreška.

Tekstualni protokol replikacije walsender parsira se putem posebne ulazne točke koja zaobilazi SQL leksikalizator i obuhvaća `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` i `START_REPLICATION`.

## Sučelja

### Ulazne točke

- `parse`: parsira više naredbi odvojenih znakom `;` i vraća `Parsed` (koji sadržava `AstArena` i popis `StmtId` na najvišoj razini).
- `parse_with`: parsira više naredbi prema `ParseOpt`; može smanjiti ograničenje dubine rekurzije.
- `parse_expression`: parsira jedan izraz i vraća spremište te `ExprAstId`.
- `parse_expression_with`: parsira jedan izraz prema `ParseOpt`.
- `parse_replication_cmd`: parsira naredbe za replikaciju walsendera i vraća `ReplicationCmd`.
- `Lexer`: redom ispisuje `Token`.
- `lookup`: Upituje tablicu ključnih riječi iz vremena kompajliranja.

### Skupovi čvorova

- `AstArena`: jedno spremište čvorova i spremište poveznica među podčvorovima; pruža metode `push`, `push_expr`, `push_stmt` i `push_list`.
- `StmtId`, `ExprAstId` i `NodeId`: rukovatelji indeksirani s `u32`; `Span` bilježi raspon bajtova.
- `NodeList`: kontinuirani raspon podčvorova; `list_slice` i `list_iter` ne zahtijevaju dodjelu memorije.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` i `Generic`.

### Izrazi

- `Expr`: referencije stupaca, literalne vrijednosti, parametri, jedno-/dvostruki operatori, predikati obitelji `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, pretvorbe tipova, indeksiranje, odabir polja, pozivi funkcija, `CASE`, nizovi, konstruktori redaka, podupiti, `EXISTS`, `COLLATE`, `AT TIME ZONE` i `DEFAULT`.
- `TypeName`: kvalificirana imena, modifikatori tipova, dimenzije nizova te analizirani `SqlType`.

### Dijagnostika

- `Error`: kategorija, poruka, broj retka, broj stupca i bajtovni pomak; `sqlstate` vraća `42601`, `54001` ili `22025`; `to_pg_diag` sadrži informacije o položaju.
- Ako dubina ugniježdenosti premaši `ParseOpt::max_depth` (zadana vrijednost 192; nulta vrijednost vraća zadanu), vraća se `stack depth limit exceeded`.

## Regresijski prag

Integracijski test učitava sve testne sklopove prve razine iz `tool/pg_manifest.json` te redom analizira svaku instrukciju u `pg/src/test/regress/sql`.

Preskaču se samo negativni primjeri označeni kao pogreške u `expected` te fixture fragmenti koji se nikada ne šalju poslužitelju (poput proširivanja psql varijabli (`:name`) i naredbi bafera upita `\p`/`\r`); sve ostale instrukcije prve razine moraju uspješno proći analizu, bez ijednog neuspjeha.
