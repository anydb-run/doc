# anydb_parser

PostgreSQL 19 SQL sprednji konec: enoprehodni DFA-leksikalizator, ravna `AstArena` in parser z rekurzivnim spustom.

Obravnava poizvedbe, DML, DDL, privilegije, transakcije, diagnostične stavke, razširitve za več organizacij in ukaze logične replikacije, vključno z razširjenimi celoštevinskimi tipi od `i8`..`u128` ter parametri `$n` / `:name`.

Identifikatorji in literalni podatki se neposredno izposojajo iz izvorne kode; ključne besede se razvrščajo prek tabele `phf` na stopnji prevajanja. Vozlišča stavkov, izrazov in stavčnih delov so v neprekinjenem skladišču vozlišč, naslovljenem prek `StmtId`, `ExprAstId` in `NodeList`; nobeno posamezno vozlišče ne priredi `Box` ali gnezdenega `Vec`.

## Uporaba

Obravnava poizvedbe in pregled CTE-jev ter množičnih operacij:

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

Obravnava DML-ja in pregled obravnave konfliktov ter `RETURNING`:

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

Uporaba `parse_expression` pri obravnavi zgolj izrazov:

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

## Pokritost stavkov

Poizvedbe in manipulacija podatkov:

- `SELECT`: `WITH [RECURSIVE]`, množične operacije, množice grupiranja, okna, `ORDER BY`/`LIMIT`/`FETCH`, zaklepanje vrstic, funkcije v `FROM`, `WITH ORDINALITY` in `ROWS FROM`.
- Vektorski operatorji `<->`, `<=>`, `<#>`, `<+>` se obravnavajo z generično prednostjo operatorjev in se lahko pojavijo v ciljnih stolpcih, `WHERE` ter `ORDER BY`.
- `INSERT`: večvrstni `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` – sintaktno nadziranje: manjkajoča `RETURNING`, manjkajoč ciljni predmet arbitraže ali konflikt aliassa v `RETURNING WITH` vseh vrne `42601` ob razreševanju; ko se prepisuje le ena stran, tudi izrecni aliass, ki se na drugi strani ujema s privzetim `old`/`new`, sproži napako.
- `UPDATE`: dodelitev `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, povezovanje vira, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/pot/`PROGRAM`, vir poizvedbe ter vse oblike možnosti.

DDL in pooblastila:

- `CREATE/ALTER/DROP ORG`, `USE ORG` ter parametri seje, na primer `org`, prek `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Omejitve stolpcev, omejitve tabel, ključni/tuji ključi, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` s `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` ter identitete stolpce.
- `INDEX` z `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, delnimi indeksi in dostopnimi metodami, vključno z razredi operatorjev `vector_l2_ops`, `vector_cosine_ops` in `vector_ip_ops` za `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (sestavljena iz seznama stolpcev in `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: niz za povezavo, seznam publikacij, `REFRESH`, `ENABLE`/`DISABLE` ter možnosti.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Varnost na ravni vrstic: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Upravljanje in diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` z `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` in možnostmi `FORMAT`, ter tudi `DO $$ ... $$`.
- Pomožni stavki: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL izjave, ki niso posamezno modelirane (npr. `REINDEX`), po prehodovanju preverjanja usklajenosti oklepajev ohranijo svoje ključne besede in obseg kot `Stmt::Generic`; neveljavne izjave, ki se začnejo z neznano besedo ali s številko, so zavržene kot napake.

Besedilni protokol replikacije walsenderja se razčleni prek namenske točke za vstop, ki obide SQL-leser, in pokriva `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` in `START_REPLICATION`.

## Vmesniki

### Točke za vstop

- `parse`: Razčleni več izjav, ločenih s `;`, in vrne `Parsed` (`AstArena` skupaj s seznamom vrhovnih `StmtId`-jev).
- `parse_with`: Razčleni več izjav v skladu s `ParseOpt`; omejitev globine rekurzije se lahko zmanjša.
- `parse_expression`: Razčleni posamezen izraz in vrne aren ter `ExprAstId`.
- `parse_expression_with`: Razčleni posamezen izraz v skladu s `ParseOpt`.
- `parse_replication_cmd`: Razčleni ukaz replikacije walsenderja in vrne `ReplicationCmd`.
- `Lexer`: Izdaja `Token`-e en po en.
- `lookup`: Poisče v tabeli ključnih besed ob preklopu.

### Skupine vozlišč

- `AstArena`: Ena skupina vozlišč in skupina povezav podvozlišč; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: roči – indeksi tipa `u32`; `Span` zabeleži byte razpon.
- `NodeList`: Zvezni razpon podvozlišč; `list_slice` in `list_iter` ne zahtevata dodelitve pomnilnika.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` in `Generic`.

### Izrazi

- `Expr`: Sklici na stolpce, litali, parametri, unarni in binarni operacije, predikati družine `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, pretvorbe tipov, podindeksi, izbira polj, klici funkcij, `CASE`, nizi, konstruktorji vrstic, podizpisi, `EXISTS`, `COLLATE`, `AT TIME ZONE` in `DEFAULT`.
- `TypeName`: Kvalificirana imena, modifikatorji tipov, dimenzije nizov in razčlanjeni `SqlType`.

### Diagnostika

- `Error`: Kategorija, sporočilo, vrstica, stolpec in byte odmik; `sqlstate` vrne `42601`, `54001` ali `22025`; `to_pg_diag` vsebuje pozicijo v vnosnem besedilu.
- Če globina gnezdenja preseže `ParseOpt::max_depth` (privzeto 192; ničelna vrednost obnovi privzeto vrednost), se vrne `stack depth limit exceeded`.

## Regresijska vrata

Integracijski testi naložijo vse Tier-1 testne nize iz `tool/pg_manifest.json` in posamično razčlenijo vsako izjavo v `pg/src/test/regress/sql`.

Preskočijo se samo negativni primeri, označeni kot napake v `expected`, in delci testnih postav, ki se nikoli ne pošljejo na strežnik – kot so razširitve psql spremenljivk (`:name`) in ukazi vmesnega seznama vprašanj `\p`/`\r`; vse preostale Tier-1 izjave se morajo razčleniti brez napak.
