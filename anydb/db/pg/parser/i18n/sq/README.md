# anydb_parser

PostgreSQL 19 frontend SQL: skaner DFA me skanim të vetëm, `AstArena` e sheshtë dhe analizues me zbritje rekursive.

Mbulon kërkesat, DML, DDL, lejet, transaksionet, deklaratat diagnostikuese, zgjerimet e shumëqirësisë dhe komandat e replikimit logjik; ofron llojet e zgjeruara të numrave të plotë `i8`..`u128` dhe parametrat `$n` me `:name`.

Identifikuesit dhe literalet merren drejtpërdrejt nga kodi burimor, ndërsa fjalët kyçe klasifikohen përmes tabelës `phf` gjatë kompilimit; nyjet e deklaratave, shprehjeve dhe nënklauzave ruhen në një grup të vazhdueshëm nyjesh dhe adresohen me `StmtId`, `ExprAstId` dhe `NodeList`; asnjë nyje e vetmuar nuk krijon `Box` apo `Vec` të ngjizur.

## Përdorimi

Analizoni kërkesat dhe kontrolloni CTE-të si dhe operacionet mbi koleksione:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Analizoni CTE-në rekursive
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

Për të analizuar vetëm shprehjet, përdorni `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Llojet e zgjeruara dhe parametrat me emër
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Mbulimi i deklaratave

Kërkesat dhe manipulimi i të dhënave:

- `SELECT`: `WITH [RECURSIVE]`, operacione mbi koleksione, grupe agregimi, dritare, `ORDER BY`/`LIMIT`/`FETCH`, bllokime rreshtash, funksione në `FROM`, `WITH ORDINALITY` dhe `ROWS FROM`.
- Operatorët vektorialë `<->`, `<=>`, `<#>`, `<+>` analizohen sipas përparësisë së përgjithshme të operatorëve dhe mund të përdoren në kolonat e synuara, `WHERE` dhe `ORDER BY`.
- `INSERT`: `VALUES` me shumë rreshta, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Kontrolli i sintaksës `DO SELECT` në PG 19: mungesa e `RETURNING`, mungesa e objektit të arbitrazhit ose konflikti i emërtimit me `RETURNING WITH` kthejnë `42601` gjatë analizimit; kur ndryshohet vetëm njëra anë, em
- `UPDATE`: caktimi me `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, burimi i lidhjes, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/shtegu/`PROGRAM`, burimi i pyetjes dhe të gjitha format e opsioneve.

DDL dhe lejet:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, si dhe parametrat e seancës si `tenant` me `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kufizimet e kolonave, kufizimet e tabelave, çelësat kryesorë dhe të huaj, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` të `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, kolonat identifikuese.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` të `INDEX`, indekset e pjesshme dhe metodat e qasjes, duke përfshirë llojet e operatorëve `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` të `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (lista e kolonave dhe `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: vargu i lidhjes, lista e publikimeve, `REFRESH`, `ENABLE`/`DISABLE` dhe opsionet.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Siguria në nivel rreshti: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrolli dhe diagnostikimi:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Opsionet e `EXPLAIN` me `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` dhe `FORMAT`, si dhe `DO $$ ... $$`.
- Udhëzimet strukturore të mjeteve: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Declaratat PostgreSQL që nuk modelohen një nga një (si `REINDEX`), pasi kalojnë verifikimin e çiftimit të kllapave, ruhen si `Stmt::Generic` me fjalën kyçe dhe diapazonin e tyre; deklaratat e pavlefshme me fjalë të panjohura ose që fillojnë me shifra shkaktojnë direkt një gabim.

Protokolli i kopjimit me tekst i walsender analizohet përmes një hyrjeje të pavarur, pa kaluar përmes leksifikuesit SQL, duke mbuluar `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` dhe `START_REPLICATION`.

## Interfaçet

### Hyrjet

- `parse`: Analizon shumë deklaratat e ndara me `;` dhe kthen `Parsed` (`AstArena` dhe listën e `StmtId`-ve të nivelit të lartë).
- `parse_with`: Analizon shumë deklaratat sipas `ParseOpt`; mund të zvogëlojë kufirin e thellësisë rekursive.
- `parse_expression`: Analizon një shprehje të vetme dhe kthen arenën dhe `ExprAstId`.
- `parse_expression_with`: Analizon një shprehje të vetme sipas `ParseOpt`.
- `parse_replication_cmd`: Analizon një komandë kopjimi walsender dhe kthen `ReplicationCmd`.
- `Lexer`: Prodhon një nga një `Token`.
- `lookup`: Kërkon në tabelën e fjalëve kyçe të kohës së kompilimit.

### Grupet e nyjeve

- `AstArena`: Një grup i vetëm nyjesh dhe një grup lidhjesh për nyjet nëntare; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: Përdorues të indeksit `u32`; `Span` regjistron diapazonin e byte-ve.
- `NodeList`: Diapazoni i vazhdueshëm i nyjeve nëntare; `list_slice` dhe `list_iter` nuk kërkojnë alokim.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` dhe `Generic`.

### Shprehjet

- `Expr`: Referenca kolonash, letrale, parametra, operacione njëre/dyre argumente, predikate të serisë `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, konvertime të forcuara, indeksim, zgjedhje fushash, thirrje funksionesh, `CASE`, vektorë, ndërtim rreshtash, nënpyetje, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: Emra të kualifikuar, modifikues llojesh, dimensione të vektorëve dhe `SqlType`-i i analizuar.

### Diagnostikimi

- `Error`: Kategoria, mesazhi, rreshti, kolona dhe zhvendosja në byte; `sqlstate` kthen `42601`, `54001` ose `22025`, ndërsa `to_pg_diag` përfshin pozicionin në linjë.
- Nëse thellësia e ngulmimit e kalon `ParseOpt::max_depth` (vlera e paracaktuar 192; vlera zero e rikthen vlerën e paracaktuar), kthehet `stack depth limit exceeded`.

## Kontrolli i regresit

Testet e integruara lexojnë të gjitha paketat Tier-1 nga `tool/pg_manifest.json` dhe i analizojnë një nga një deklaratat në `pg/src/test/regress/sql`.

Anashkalojnë vetëm rastet negative me etiketën `expected` si gabim, si dhe fragmentet e testimit që nuk dërgohen te shërbimi, si zgjerimi i ndryshoreve psql (`:name`) dhe tamponët e pyetjeve `\p`/`\r`; të gjitha deklaratat e tjera Tier-1 duhet të analizohen pa asnjë dështim.
