# anydb_parser

PostgreSQL 19 aghaidh SQL: clàraiche DFA aon-thuras, `AstArena` cothromach agus parser tuiteam-ath-chuairteach.

Còmhdaich iarrtasan, DML, DDL, ceadan, eagrachd, seudan deuchainneach, leudachadh iomairtean ioma-chompanaidh agus oirdhearsonn dàth-àireamhach, le taic ri seòrsaichean slàn-àireamh leudaichte bho `i8` gu `u128` agus paramadairean `$n` / `:name`.

Tha aithnidhean agus litreachan air an toirt a-mach gu dìreach bho an tùs-còd; tha facalan-rud ga roinn tro thàbhail `phf` aig ùine-chompasaidh. Tha nodan seudan, eabaraidhean agus earrannan ann an aon phonn nodan leanaichte, air an seòladh tro `StmtId`, `ExprAstId` agus `NodeList`; chan eil nod singilth a' caitheamh `Box` no `Vec` neadaichte.

## Cleachdadh

Parse ùidheamh agus sgrùd CTE agus obrachaidhean seata:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Mìneachadh CTE ath-chuingeachail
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

Parse DML agus sgrùd làimhseachadh cunn-ràth agus `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES iomadh-linnte, ON CONFLICT agus RETURNING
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

Cleachd `parse_expression` nuair a tha e a' parsachadh eabaraidhean a-mhàin:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Seòrsaichean leudaichte agus paramadairean air an ainmeachadh
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Còmhdhail abairtean

Cunntasan agus giullachd dàta:

- `SELECT`: `WITH [RECURSIVE]`, obrachaidhean seata, seataichean bunaidh, uinneagan, `ORDER BY`/`LIMIT`/`FETCH`, sùghadh sreathan, gnìomhan `FROM`, `WITH ORDINALITY` agus `ROWS FROM`.
- Tha oibrichean vector `<->`, `<=>`, `<#>`, `<+>` ga parsachadh le prìomh-òrd oibriche coitcheann, faodaidh iad nochdachadh ann an colbhanan targaid, `WHERE` agus `ORDER BY`.
- `INSERT`: `VALUES` ioma-sreath, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Geataing sgrìobhte PG 19 `DO SELECT`: tadhail a dhìth, tarchaid sùghaidh a dhìth, no co-mhacair `RETURNING WITH` — a h-uile sin a' tilleadh `42601` aig an ìre parsachaidh; nuair a thèid taobh a-mhàin ath-sgrìobhadh, bheir co-mhacair sònraichte a' cointinn ris an t-sreath àbhaisteach `old`/`new` air an taobh eile cuideachd mearachd.
- `UPDATE`: luachachaidhean `SET`, `FROM`, `WHERE CURRENT OF` agus `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF` agus `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, tùs ceangailte agus `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/slighe/`PROGRAM`, tùs-dàta ùidhmh, agus gach cumadh roghainnean.

DDL agus còraichean:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, agus paramadairean seisein air an cur le `SET`/`SHOW`/`RESET` (m.e. `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Cuingeachaidhean colbh, cuingeachaidhean clàr, eicseanan prìomhachais/eachtra, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` le `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, agus colbhanan aithne.
- `INDEX` le `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, eisean pàirt, agus dòighean a-staigh (a' gabhail a-steach clasaichean oibriche `vector_l2_ops`, `vector_cosine_ops` agus `vector_ip_ops` airson `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (liosta colbhanan agus `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: sreang-cheangail, liosta fo-sgrìobhaidhean, `REFRESH`, `ENABLE`/`DISABLE`, agus roghainnean.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Sàbhailteachd aig ìre-sreath: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Smachd agus breithneachadh:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` le roghainnean `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` agus `FORMAT`, agus `DO $$ ... $$`.
- Seudan obair: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Seudan PostgreSQL nach eil modailte gu sònraichte (m.e. `REINDEX`) air an cumail mar `Stmt::Generic` le an facal-rud agus an raon dèidh dearbhadh bhracaidean; tha seudan mì-dhligheach a' toiseachadh le facal do-fhios neo àireamh air an dhiùltadh mar mhearachd.

Tha protacal dàth-àireamhach teacsa walsender ga parsachadh tro ionad a-steach sònraichte a bheir seachad an clàraiche SQL, a' còmhdach `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` agus `START_REPLICATION`.

## Eadar-aghaidhean

### Ionadan a-steach

- `parse`: parse iomadh seud air an sgar le `;`, a' tilleadh `Parsed` (a' toirt a-steach `AstArena` agus liosta `StmtId` aig an ìre as àirde).
- `parse_with`: parse iomadh seud a rèir `ParseOpt`; faodaidh e cuingeachadh doimhneachd ath-chuairteach a lughdachadh.
- `parse_expression`: parse aon eabaradh, a' tilleadh arena agus `ExprAstId`.
- `parse_expression_with`: parse aon eabaradh a rèir `ParseOpt`.
- `parse_replication_cmd`: parse oirdhearsonn dàth-àireamhach walsender, a' tilleadh `ReplicationCmd`.
- `Lexer`: a' toirt a-mach `Token` aon nuair air aon.
- `lookup`: lorgaidh e ann an clàr faclan-clàraichte aig àm co-dhèanamh.

### Pulaichean nòdan

- `AstArena`: aon phonn nodan agus aon phonn ceanglaichean nodan-annta; a' toirt seachad modhan `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: làimhseanan innleagsa `u32`; tha `Span` a' coidseachadh raon byte.
- `NodeList`: raon leanaichte nodan-annta; chan fheum `list_slice` agus `list_iter` caitheamh cuimhne.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` agus `Generic`.

### Abairtean

- `Expr`: iomradh colbh, litearail, paramadairean, obrachaidhean aon-eileamaideach/dà-eileamaideach, gutharan `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, tionndadh seòrsa, clàr-amais, taghadh raoin, gairm gnìomh, `CASE`, liosta, cruthadair loidhne, fo-cheist, `EXISTS`, `COLLATE`, `AT TIME ZONE` agus `DEFAULT`.
- `TypeName`: ainm le cuingealachadh, modhachair seòrsa, tomhasan liosta agus `SqlType` an dèidh a pharsadh.

### Breithneachaidhean

- `Error`: roinn, teachdaireachd, àireamh loidhne, àireamh colbh agus eadar-dhealachadh bait; thilleas `sqlstate` `42601`, `54001` no `22025`; tha fiosrachadh suidheachaidh ann an `to_pg_diag`.
- Ma bhios doimhneachd na h-èide nas àirde na `ParseOpt::max_depth` (an luach àbhaisteach 192; ma tha e neoni, thèid an luach àbhaisteach a chleachdadh), thèid `stack depth limit exceeded` a thilleadh.

## Geata Tilleadh

Tha an deuchainn chruinneachaidh a' luchdadh a h-uile sgioba deuchainn den chiad ìre bho `tool/pg_manifest.json`, agus a' parsadh gach abairt fa leth ann an `pg/src/test/regress/sql`.

Cha tèid ach na h-eisimpleirean àicheil a chomharraich mar mhearachd ann an `expected` agus na pìosan fixture nach tèid a chur chun an fhrithealaiche a-riamh (leithid leudachadh chaochladairean psql (`:name`) agus àithnean bufairean ceist `\p`/`\r`) a leigeil seachad; feumaidh a h-uile abairt eile den chiad ìre a dhol seachad air a' pharsadh, gun fhàilligeadh.
