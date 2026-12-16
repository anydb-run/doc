# anydb_parser

Frontend SQL për PostgreSQL 19: leksikues DFA me një kalim, `AstArena` e sheshtë dhe analizues me zbritje rekursive.

Mbulon kërkesa, DML, DDL, privilegje, transaksione, deklarata diagnostikuese, zgjerime për shumë organizata dhe komanda të replikimit logjik, me lloje të zgjeruara numërore nga `i8`..`u128` dhe parametra `$n` / `:name`.

Identifikuesit dhe literalet huazohen drejtpërdrejt nga burimi; fjalët kyçe klasifikohen përmes një tabele `phf` gjatë kompilimit. Nyjet e deklaratave, shprehjeve dhe klauzoleve ndodhen në një grup të pandarë nyjesh, të adresuara nga `StmtId`, `ExprAstId` dhe `NodeList`; asnjë nyje e veçantë nuk alokon një `Box` apo `Vec` të ngjizur.

## Përdorimi

Analizoni një kërkesë dhe kontrolloni CTE-të si dhe operacionet mbi bashkësi:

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

Përdor `parse_expression` kur parson vetëm shprehje:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Lloje të zgjeruara dhe parametra me emra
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

- `SELECT`: `WITH [RECURSIVE]`, operacionet e varëzave, varëzat e grupimeve, dritaret, `ORDER BY`/`LIMIT`/`FETCH`, bllokim i rreshtave, funksionet `FROM`, `WITH ORDINALITY` dhe `ROWS FROM`.
- Operatorët vektorik `<->`, `<=>`, `<#>`, `<+>` parsohen me përparësi të përgjithshme të operatorëve dhe mund të shfaqen në kolonat e synuara, `WHERE` dhe `ORDER BY`.
- `INSERT`: shumë-rreshta `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Kufizime të sintaksës `DO SELECT` në PG 19: mungesa e `RETURNING`, mungesa e targetut të arbitrazhit ose konflikti i aliasit `RETURNING WITH` kthejnë të gjitha `42601` gjatë kohës së analizimit; kur vetëm njëra anë shkruhet përsëri, një alias i eksplicitë që përplaset me `old`/`new` të paravezuara në anën tjetër gjithashtu shkakton një gabim.
- `UPDATE`: caktimi me `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, burimi i bashkimit (join), `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/shtegu/`PROGRAM`, burimi i pyetjes dhe të gjitha format e opsioneve.

DDL dhe privilegjet:

- `CREATE/ALTER/DROP ORG`, `USE ORG` dhe parametrat e seancës si `org` përmes `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Kufizimet e shtyllës, kufizimet e tabelës, kyçet kryesore/të huaja, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` me `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` dhe shtyllat e identitetit.
- `INDEX` me `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, indekse të pjesshme dhe metoda hyrjeje, duke përfshirë klasat e operatorëve `vector_l2_ops`, `vector_cosine_ops` dhe `vector_ip_ops` për `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (lista e shtyllave dhe `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: vargu i lidhjes, lista e publikimeve, `REFRESH`, `ENABLE`/`DISABLE` dhe opsionet.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Siguria në nivelin e rreshtit: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrolli dhe diagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` me opsionet `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` dhe `FORMAT`, si edhe `DO $$ ... $$`.
- Declarime utility: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Deklaratat e PostgreSQL që nuk modelohen individualisht (p.sh., `REINDEX`) ruajnë keyword-et dhe scope-in e tyre si `Stmt::Generic` pas kalimit të validimit të përputhjes së kllavëve; deklaratat e pavlefshme që fillojnë me një fjalë të panjohur ose me një numër refuzohen si gabime.

Protokoli i replikimit tek të walsender analizohet përmes një pike hyrjeje të përcaktuar që mposht lexuesin SQL, duke përfshirë `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` dhe `START_REPLICATION`.

## Interfaqet

### Pikat e hyrjes

- `parse`: Analizon deklaratat e shumta të ndara me `;` dhe kthen një `Parsed` (një `AstArena` plus një listë `StmtId`-sh me nivel të lartë).
- `parse_with`: Analizon deklaratat e shumta sipas `ParseOpt`; kufi i thellësisë së rekursivit mund të ulset.
- `parse_expression`: Analizon një shprehje të vetme dhe kthen arenën dhe një `ExprAstId`.
- `parse_expression_with`: Analizon një shprehje të vetme sipas `ParseOpt`.
- `parse_replication_cmd`: Analizon një komandë replikimi walsender dhe kthen një `ReplicationCmd`.
- `Lexer`: Emet `Token`-et një nga një.
- `lookup`: Kërkon në tabelën e keyword-eve të kohës së kompjilimit.

### Rezervoare të nyjeve

- `AstArena`: Një rezervoar i vetme nyjesh dhe rezervoar lidhjeje të nën-nyjeve; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: dorëza indeksi `u32`; `Span` regjistron një gamë byte.
- `NodeList`: Një gamë kontigjuese nën-nyjsh; `list_slice` dhe `list_iter` nuk kërkojnë alokim.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` dhe `Generic`.

### Shprehjet

- `Expr`: Referenca të kolonave, literalë, parametra, operime unare/binare, predikate të familjes `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, kaste, indekse, zgjedhje fushash, thirrje funksionesh, `CASE`, array-e, konstruktorë të rresheve, nënpyetjet, `EXISTS`, `COLLATE`, `AT TIME ZONE` dhe `DEFAULT`.
- `TypeName`: Emra të kualifikuar, modifikatorë tipi, dimensione array-esh dhe `SqlType` i analizuar.

### Diagnostika

- `Error`: Kategori, mesazh, rresht, kolonë dhe offset byte; `sqlstate` kthen `42601`, `54001` ose `22025`; `to_pg_diag` përfshin pozicionin online.
- Nëse thellësia e përfshirjes e tejkalo `ParseOpt::max_depth` (defaulti 192; një vlerë zero e rikthen defaultin), kthehet `stack depth limit exceeded`.

## Barrëza e regresionit

Testet e integrimit ngarkojnë të gjitha suitet e nivelit 1 nga `tool/pg_manifest.json` dhe analizojnë çdo deklaratë në `pg/src/test/regress/sql` një nga një.

Vetëm shembujt negativë të shënuar si gabime në `expected`, si dhe fragmentet e fiksureve që nuk dërgohen kurrë te shërbyesi—si p.sh. zgjerimet e variablave psql (`:name`) dhe komandat `\p`/`\r` të buferit të pyetjeve—anashtrohen; të gjitha deklaratat e mbetura të nivelit 1 duhet të analizohen pa asnjë dështim.
