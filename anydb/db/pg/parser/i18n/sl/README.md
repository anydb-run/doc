# anydb_parser

PostgreSQL 19 SQL-vmesnik: DFA-leksikalizator z enim samim prebrskavanjem, sploščena `AstArena` in parser z rekurzivnim spustom.

Pokriva poizvedbe, DML, DDL, pravice, transakcije, diagnostična navodila, razširitve za večnajemniško okolje in ukaze za logično replikacijo; ponuja tudi razširjene celoštevilske tipe `i8`..`u128` ter parametre `$n` in `:name`.

Identifikatorji in literalne vrednosti se neposredno izposojajo iz izvorne kode, ključne besede pa se razvrščajo prek tabele `phf` na stopnji prevajanja; vozlišča navodil, izrazov in stavkov so shranjena v neprekinjenem skladišču vozlišč ter se naslavljajo z `StmtId`, `ExprAstId` in `NodeList`, pri čemer posamezno vozlišče ne ustvari `Box` ali gnezdenega `Vec`.

## Uporaba

Analizirajte poizvedbo in preverite CTE ter množične operacije:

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

Analizirajte DML in preverite obravnavo konfliktov ter `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Večvrstični VALUES, ON CONFLICT in RETURNING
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

Za analizo zgolj izrazov uporabite `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Razširjeni tipi in imenovani parametri
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Pokritost navodil

Poizvedbe in manipulacija s podatki:

- `SELECT`: `WITH [RECURSIVE]`, množične operacije, grupirane množice, okna, `ORDER BY`/`LIMIT`/`FETCH`, zaklepanje vrstic, funkcije v `FROM`, `WITH ORDINALITY` in `ROWS FROM`.
- Vektorski operatorji `<->`, `<=>`, `<#>` in `<+>` se analizirajo glede na prednostnost splošnih operatorjev; uporabljajo se lahko v ciljnih stolpcih, `WHERE` in `ORDER BY`.
- `INSERT`: večvrstični `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]` in `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 nadzor sintakse `DO SELECT`: manjkajoče `RETURNING`, manjkajoči cilj arbitražnega postopka ali konflikt imen pri `RETURNING WITH` se že med analiziranjem vrnejo kot `42601`; če se prepiše le ena stran, je napaka tudi, če se eksplicitno ime ujame s privzetim `old`/`new` na drugi strani.
- `UPDATE`: dodelitve v `SET`, `FROM`, `WHERE CURRENT OF` in `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF` in `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, povezani vir in `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/pot/`PROGRAM`, vira poizvedb in vse oblike možnosti.

DDL in pravice:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT` ter sejni parametri, kot so `tenant`, za `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE` in `USER`.
- Omejitve stolpcev, omejitve tabel, primarni in tuji ključi, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` pri `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT` in identifikacijski stolpci.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` in delni indeksi pri `INDEX`, ter metode dostopa, vključno s razredi operatorjev `vector_l2_ops`, `vector_cosine_ops` in `vector_ip_ops` za `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (seznam stolpcev in `WHERE`) ter `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: niz za povezavo, seznam publikacij, `REFRESH`, `ENABLE`/`DISABLE` in možnosti.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON` ter `LISTEN`/`NOTIFY`.
- Varnost na ravni vrstic: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY` in `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER` in `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Nadzor in diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE` in `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE` ter `SET`/`SHOW`/`RESET`.
- Možnosti za `EXPLAIN`: `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` in `FORMAT`, ter `DO $$ ... $$`.
- Strukturirana orodna navodila: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN` in `DISCARD`.

Stavki PostgreSQL, ki niso posamično modelirane (npr. `REINDEX`), po uspešni preveritvi ujemanja oklepajev ohranijo ključno besedo in obseg kot `Stmt::Generic`; nezakonita stavka, ki se začne z neznano besedo ali številko, povzročijo neposredno napako.

Besedilni protokol za kopiranje walsender se razčlenjuje prek neodvisne vhodne točke, obidejoč SQL leksikalizator, in obsega `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` in `START_REPLICATION`.

## Vmesniki

### Vhodne točke

- `parse`: razčleni več stavk, ločenih s `;`, in vrne `Parsed` (`AstArena` ter seznam `StmtId` na najvišji ravni).
- `parse_with`: razčleni več stavk v skladu z `ParseOpt` in omogoča zmanjšanje zgornje meje rekurzivne globine.
- `parse_expression`: razčleni en sam izraz in vrne areno ter `ExprAstId`.
- `parse_expression_with`: razčleni en sam izraz v skladu z `ParseOpt`.
- `parse_replication_cmd`: razčleni en ukaz za kopiranje walsender in vrne `ReplicationCmd`.
- `Lexer`: po vrsti proizvaja `Token`.
- `lookup`: poizveduje po seznamu ključnih besed na stopnji prevajanja.

### Skladišča vozlišč

- `AstArena`: eno skladišče vozlišč in skladišče povezav med podvozlišči; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: ročaji indeksov tipa `u32`; `Span` beleži območje bajtov.
- `NodeList`: zaporedno območje podvozlišč; `list_slice` in `list_iter` ne zahtevata alokacije.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` in `Generic`.

### Izrazi

- `Expr`: sklici na stolpce, literalni vrednosti, parametri, enarni/dvorni operaterji, predikati serije `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, siljena pretvorba tipa, indeksiranje, izbiranje polj, klici funkcij, `CASE`, matrike, konstrukcija vrstic, podvprašanja, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: kvalificirano ime, modifikatorji tipa, dimenzije matrike in razčlenjeni `SqlType`.

### Diagnoza

- `Error`: kategorija, sporočilo, vrstica, stolpec in premik bajta; `sqlstate` vrne `42601`, `54001` ali `22025`, `to_pg_diag` pa priloži lokacijo v izvorni kodi.
- Če gnezdena globina preseže `ParseOpt::max_depth` (privzeto 192; ničelna vrednost obnovi privzeto), se vrne `stack depth limit exceeded`.

## Regresivni pregledi

Integracijski test prebere vse sklope Tier-1 iz `tool/pg_manifest.json` in posamično razčleni stavke v `pg/src/test/regress/sql`.

Preskoči se le negativni primeri, ki jih `expected` označi kot napake, ter deli testnih okvirjev, ki se ne pošljejo strežniku, kot so razširitve spremenljivk psql (`:name`) in predpomnilniki poizvedb `\p`/`\r`; vse preostale stavke Tier-1 morajo biti razčlenjene brez napak.
