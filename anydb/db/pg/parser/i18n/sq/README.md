# anydb_parser

Interfaca SQL për PostgreSQL 19: leksifikues DFA me një kalim, `AstArena` i sheshtë dhe analizues me zbritje rekursive.

Mbulon pyetjet, DML, DDL, lejet, transaksionet, deklaratat diagnostikuese, zgjerimet me organizata të shumta dhe komandat e replikimit logjik; mbështet llojet e zgjeruara të numrave të plotë nga `i8` deri në `u128`, si edhe parametrat `$n` / `:name`.

Identifikuesit dhe literalet huazohen drejtpërdrejt nga kodi burimor; fjalët kyçe klasifikohen përmes tabelës `phf` gjatë kompilimit. Nyjet e deklaratave, shprehjeve dhe nënpyetjeve qëndrojnë në një rezervuar të vazhdueshëm nyjesh dhe adresohen me `StmtId`, `ExprAstId` dhe `NodeList`; asnjë nyje e vetme nuk alokon `Box` apo `Vec` të ndërthurur.

## Përdorimi

Analizoni pyetjet dhe kontrolloni CTE-të si dhe operacionet mbi koleksione:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Analizoni një CTE rekursive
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

Analizoni DML-në dhe kontrolloni trajtimin e konflikteve si dhe `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES me shumë rreshta, ON CONFLICT dhe RETURNING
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

Përdorni `parse_expression` vetëm kur analizoni shprehje:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Lloje të zgjeruara dhe parametra me emër
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Mbulesa e deklarimeve

Kërkesat dhe manipulimi i të dhënave:

- `SELECT`: `WITH [RECURSIVE]`, operacione mbi koleksione, grupe të grupuara, dritare, `ORDER BY`/`LIMIT`/`FETCH`, bllokimi i rreshtave, funksione në `FROM`, `WITH ORDINALITY` dhe `ROWS FROM`.
- Operatorët vektorialë `<->`, `<=>`, `<#>` dhe `<+>` analizohen sipas përparësisë së përgjithshme të operatorëve dhe mund të shfaqen në kolonat e rezultateve, në `WHERE` dhe në `ORDER BY`.
- `INSERT`: shumë-rreshta `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Porta sintaksore e `DO SELECT` në PG 19: mungesa e `RETURNING`, mungesa e objektit të arbitrazhit ose konflikti i pseudonimit me `RETURNING WITH` do të kthejë `42601` gjatë fazës së analizimit; kur ripërkufizohet vetëm njëra anë, pseudonimet eksplicite që bie ndesh me `old`/`new` parazgjedhur të anës tjetër gjithashtu shkakton gabim.
- `UPDATE`: caktimi me `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, burimi i bashkimit (join), `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/shtigje/`PROGRAM`, burime të dhënash nga pyetjet, si edhe të gjitha format e opsioneve.

DDL dhe privilegjet:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, si edhe parametrat e seancës të vendosur me `SET`/`SHOW`/`RESET` (p.sh. `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kufizimet e kolonave, kufizimet e tabelave, çelësat kryesorë/tehu, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` me `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, si edhe kolonat identifikuese.
- `INDEX` me `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, indekse të pjesshme dhe metoda qasjeje (përfshirë klasat e operatorëve `vector_l2_ops`, `vector_cosine_ops` dhe `vector_ip_ops` për `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (listë kolonash dhe `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: vargu i lidhjes, lista e publikimeve, `REFRESH`, `ENABLE`/`DISABLE`, si edhe opsionet.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Siguria në nivelin e rreshtit: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrolli dhe diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` me opsionet `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` dhe `FORMAT`, si edhe `DO $$ ... $$`.
- Deklarata praktike: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Deklaratat e PostgreSQL që nuk modelohen veçmas (p.sh. `REINDEX`) ruhen si `Stmt::Generic` me fjalën kyçe dhe përhapjen e tyre, pasi kalojnë përmes verifikimit të përputhjes së kllapave; deklaratat e pavlefshme që fillojnë me fjalë ose shifra të panjohura refuzohen si gabim.

Protokollin e replikimit tekstual walsender analizohet përmes një pike hyrëse të posaçme që anashkalon leksifikuesin SQL, duke mbuluar `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` dhe `START_REPLICATION`.

## Interfaqet

### Pikat hyrëse

- `parse`: analizon disa deklaratat të ndara me `;` dhe kthen një `Parsed` (që përmban një `AstArena` dhe një listë `StmtId` në nivel të lartë).
- `parse_with`: analizon disa deklaratat sipas `ParseOpt`; mund të ulë kufirin e thellësisë rekursive.
- `parse_expression`: analizon një shprehje të vetme dhe kthen arenën dhe një `ExprAstId`.
- `parse_expression_with`: analizon një shprehje të vetme sipas `ParseOpt`.
- `parse_replication_cmd`: analizon komandat e replikimit walsender dhe kthen një `ReplicationCmd`.
- `Lexer`: nxjerr `Token` një nga një.
- `lookup`: Kërkon në tabelën e keyword-eve të kohës së kompjilimit.

### Rezervoare të nyjeve

- `AstArena`: një rezervuar i vetëm për nyjet dhe lidhjet e nën-nyjeve; ofron metodat `push`, `push_expr`, `push_stmt` dhe `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: doreza indeksuese `u32`; `Span` regjistron intervalin në bajte.
- `NodeList`: intervale të vazhdueshme të nën-nyjeve; `list_slice` dhe `list_iter` nuk kërkojnë alokim memorie.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` dhe `Generic`.

### Shprehjet

- `Expr`: referenca kolone, letrale, parametra, operacione unare/dyare, predikate të familjes `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, konvertim llojesh, indeksim, zgjedhje fushash, thirrje funksionesh, `CASE`, vektorë, konstruktorë rreshtash, nënpyetje, `EXISTS`, `COLLATE`, `AT TIME ZONE` dhe `DEFAULT`.
- `TypeName`: emra të kualifikuar, modifikues llojesh, dimensione të vektorëve dhe `SqlType`-i i analizuar.

### Diagnostika

- `Error`: kategoria, mesazhi, numri i rreshtit, numri i kolonës dhe zhvendosja në baitë; `sqlstate` kthen `42601`, `54001` ose `22025`; `to_pg_diag` përmban informacione mbi pozicionin.
- Nëse thellësia e ngulitjes e kalon `ParseOpt::max_depth` (vlera parazgjedhëse 192; vlera zero e rikthen vlerën parazgjedhëse), kthehet `stack depth limit exceeded`.

## Kontrolli i rikthimit

Testet e integruara ngarkojnë të gjitha grupet e testeve të nivelit të parë nga `tool/pg_manifest.json` dhe i analizojnë një nga një të gjitha deklaratat në `pg/src/test/regress/sql`.

Anashkalojnë vetëm shembujt negativë të shënuar si gabime në `expected`, si dhe fragmentet e fiksimit që nuk dërgohen kurrë në server (p.sh., zgjerimi i ndryshoreve psql (`:name`) dhe komandat e tamimit të pyetjeve `\p`/`\r`); të gjitha deklaratat e tjera të nivelit të parë duhet të kalojnë analizimin, pa asnjë dështim.
