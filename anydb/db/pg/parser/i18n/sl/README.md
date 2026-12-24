# anydb_parser

PostgreSQL 19 SQL-frontend: enoprehodni DFA-leksikalizator, sploščena `AstArena` in rekurzivni spustni parser.

Pokriva poizvedbe, DML, DDL, pravice, transakcije, diagnostične instrukcije, razširitve za več organizacij ter ukaze za logično replikacijo; podprte so tudi razširjene celoštevilske vrste od `i8` do `u128` ter parametri `$n` / `:name`.

Identifikatorji in literalne vrednosti se neposredno izposojajo iz izvorne kode; ključne besede se razvrščajo s tabelo `phf` na stopnji prevajanja. Vozlišča instrukcij, izrazov in stavkov živijo v neprekinjenem bazenu vozlišč ter se naslavljajo prek `StmtId`, `ExprAstId` in `NodeList`; za posamezna vozlišča se ne dodeljujejo `Box` ali gnezdeni `Vec`.

## Uporaba

Parsovanje poizvedb in preverjanje CTE ter množičnih operacij:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Obravnava rekurzivnega CTE-ja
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

Parsovanje DML in preverjanje obravnave konfliktov ter `RETURNING`:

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

Za parsovanje zgolj izrazov uporabite `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Razširjene vrste in imenovani parametri
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Pokritost stavkov

Poizvedbe in manipulacija podatkov:

- `SELECT`: `WITH [RECURSIVE]`, množične operacije, grupirni množici, okna, `ORDER BY`/`LIMIT`/`FETCH`, zaklepanje vrstic, funkcije v `FROM`, `WITH ORDINALITY` in `ROWS FROM`.
- Vektorski operatorji `<->`, `<=>`, `<#>` in `<+>` se parsovajo glede na splošne prioritete operatorjev ter se lahko pojavijo v seznamu izbranih stolpcev, `WHERE` in `ORDER BY`.
- `INSERT`: večvrstni `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 vrata za sintakso `DO SELECT`: če manjkata `RETURNING` ali cilj arbitraže oziroma pride do konflikta s psevdonimom `RETURNING WITH`, parser vrne `42601`; če se prepiše le ena stran, se izrecni psevdonim, ki je v konfliktu z privzetima `old`/`new` druge strani, prav tako konča z napako.
- `UPDATE`: dodelitev `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, povezovanje vira, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/pot/`PROGRAM`, vir podatkov poizvedbe ter vse oblike možnosti.

DDL in pooblastila:

- `CREATE/ALTER/DROP ORG`, `USE ORG` in sejni parametri, ki jih nastavite s `SET`/`SHOW`/`RESET` (npr. `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Omejitve stolpcev, omejitve tabel, primarni/tuji ključi, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` s `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` ter identifikacijski stolpci.
- Indeksi `INDEX` s `UNIQUE`, `CONCURRENTLY` in `INCLUDE`, delni indeksi ter metode dostopa (vključno s `vector_l2_ops`, `vector_cosine_ops` in `vector_ip_ops` operaterskimi razredi za `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (seznam stolpcev in `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: niz za povezavo, seznam publikacij, `REFRESH`, `ENABLE`/`DISABLE` ter možnosti.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Varnost na ravni vrstic: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Upravljanje in diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` s `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` in `FORMAT` možnostmi ter `DO $$ ... $$`.
- Praktični izrazi: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL izrazi, ki niso posamično modelirani (npr. `REINDEX`), se po preverjanju ujemanja oklepajev ohranijo kot `Stmt::Generic` s ključno besedo in obsegom; neveljavni izrazi, ki se začnejo z neznano besedo ali številko, se zavrnejo kot napaka.

Besedilni protokol za replikacijo walsender se parsira prek posvetilne vhodne točke, ki zaobide leksikalni analizator SQL in obsega `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ter `START_REPLICATION`.

## Vmesniki

### Vhodne točke

- `parse`: parsira več izrazov, ločenih z `;`, in vrne `Parsed` (ki vsebuje `AstArena` in seznam `StmtId` na vrhnji ravni).
- `parse_with`: parsira več izrazov glede na `ParseOpt`; lahko zmanjša omejitev globine rekurzije.
- `parse_expression`: parsira en sam izraz in vrne areno ter `ExprAstId`.
- `parse_expression_with`: parsira en sam izraz glede na `ParseOpt`.
- `parse_replication_cmd`: parsira ukaze za replikacijo walsender in vrne `ReplicationCmd`.
- `Lexer`: zaporedoma izdaja `Token`.
- `lookup`: Poisče v tabeli ključnih besed ob preklopu.

### Skupine vozlišč

- `AstArena`: enoten bazen vozlišč in bazen povezav podvozlišč; zagotavlja metode `push`, `push_expr`, `push_stmt` in `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: indeksni ročaji tipa `u32`; `Span` beleži obseg bajtov.
- `NodeList`: neprekinjen obseg podvozlišč; `list_slice` in `list_iter` ne zahtevata dodelitve pomnilnika.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` in `Generic`.

### Izrazi

- `Expr`: sklici na stolpce, literalne vrednosti, parametri, enarni/dvorni operaterji, predikati družine `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, pretvorbe tipov, indeksiranje, izbiranje polj, klici funkcij, `CASE`, nizi, konstruktorji vrstic, podpoizvedbe, `EXISTS`, `COLLATE`, `AT TIME ZONE` in `DEFAULT`.
- `TypeName`: kvalificirana imena, modifikatorji tipov, dimenzije nizov ter analiziran `SqlType`.

### Diagnostika

- `Error`: kategorija, sporočilo, številka vrstice, številka stolpca in bajtni premik; `sqlstate` vrne `42601`, `54001` ali `22025`; `to_pg_diag` vsebuje informacije o položaju.
- Če globina gnezdenja preseže `ParseOpt::max_depth` (privzeta vrednost 192; ničelna vrednost obnovi privzeto vrednost), se vrne `stack depth limit exceeded`.

## Regresijska vrata

Integracijski testi naložijo vse testne sklope prve ravni iz `tool/pg_manifest.json` in po vrsti analizirajo vsako navodilo v `pg/src/test/regress/sql`.

Preskočijo se le negativni primeri, označeni kot napake v `expected`, ter fixture fragmenti, ki se nikoli ne pošljejo strežniku (npr. razširjanje spremenljivk psql (`:name`) in ukazi za predpomnilnik poizvedb `\p`/`\r`); vsa preostala navodila prve ravni morajo uspešno prestati analizo, brez neuspehov.
