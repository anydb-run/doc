# anydb_parser

PostgreSQL 19 SQL àrd-ghnè: inneal-brathaidh faclan DFA airson aon sgan, `AstArena` rèidh agus mìneachadair sìos-ath-chuingeachail.

Còmhdhail chunntasan, DML, DDL, còraichean, gnothaichean, abairtean breithneachaidh, leudachaidhean ioma-theanta agus òrdughan lethbhreacachd loidsigeach; a' toirt seachdan seòrsaichean slànu-àireamhan leudachail `i8`..`u128` agus nam paramadairean `$n` agus `:name`.

Thathar a' gabhail aithnichearan agus litearailean gu dìreach bhon t-sòrs-chòd; thathar a' seòrsachadh iarrtasan tro chlàr `phf` aig ùine-cho-dhèanaimh. Thathar a' stòradh nódan abairtean, abairtean agus fo-ábharan ann am pùl nódan leantainneach, gan seòladh le `StmtId`, `ExprAstId` agus `NodeList`; cha chruthaich nód fa leth `Box` no `Vec` nestachaidh.

## Cleachdadh

Mìneachadh chunntasan agus sgrùdadh CTE agus obrachaidhean seata:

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

Mìneachadh DML agus sgrùdadh làimhseachaidh choimheadachdan agus `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES ioma-sreath, ON CONFLICT agus RETURNING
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

Nuair a nìthar abairtean a-mhàin a mhìneachadh, cleachd `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Seòrsaichean leudachail agus paramadairean ainmichte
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

- `SELECT`: `WITH [RECURSIVE]`, obrachaidhean seata, seataichean-grùpa, uinneagan, `ORDER BY`/`LIMIT`/`FETCH`, glasadh sreathan, gnìomhan `FROM`, `WITH ORDINALITY` agus `ROWS FROM`.
- Thathar a' mìneachadh nan gnìomhaichean vectar `<->`, `<=>`, `<#>` agus `<+>` a rèir prìomhachas nan gnìomhaichean coitcheann; faodar an cleachdadh anns na colbhan targaid, `WHERE` agus `ORDER BY`.
- `INSERT`: `VALUES` ioma-sreath, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Sgrùdadh teicheadh PG 19 airson `DO SELECT`: ma tha `RETURNING` a dhìth, ma tha an targaid cho-dhùnaidh a dhìth, no ma tha còmhstri ainmean ann an `RETURNING WITH`, thèid `42601` a thilleadh aig ùine-mhìneachaidh; nuair a nìthar aon taobh a-mhàin ath-sgrìobhadh, thèid mearachd a thoirt seachad cuideachd ma tha ainm soilleir co-ionann ris an ainm àbhaisteach `old`/`new` air an taobh eile.
- `UPDATE`: luachachaidhean `SET`, `FROM`, `WHERE CURRENT OF` agus `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF` agus `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, tùs ceangailte agus `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/slighe/`PROGRAM`, tùs cunntais agus cruthan nan roghainnean uile.

DDL agus còraichean:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, agus paramadairean seisein leithid `tenant` ann an `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Cuingealachaidhean colbh, cuingealachaidhean clàir, iuchraichean prìomhach agus ioma-chlàraichte, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` le `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` agus colbhan sònraichte.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` airson `INDEX`, clàran-pàirt agus dòighean ruigsinn, a' gabhail a-steach nan seòrsaichean gnìomhaiche `vector_l2_ops`, `vector_cosine_ops` agus `vector_ip_ops` airson `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (liosta cholbhan agus `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: sreang-cheangail, liosta foillseachaidhean, `REFRESH`, `ENABLE`/`DISABLE` agus roghainnean.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Sàbhailteachd aig ìre-sreath: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Smachd agus breithneachadh:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Roghainnean `EXPLAIN` leithid `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` agus `FORMAT`, cuideachd `DO $$ ... $$`.
- Abairtean innealan structarail: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Thèid abairtean PostgreSQL nach deach a mhòdachadh fa leth (leithid `REINDEX`) a chumail mar `Stmt::Generic` le am facal-clàraichte agus an raon, às dèidh don dearbhadh co-fhreagairt brèidlean a bhitheag; thèid mearachd a thogail sa bhad airson abairtean mì-laghail a thòisicheas le facal neo-aithnichte no àireamh.

Bidh pròtacal teacsa lethbhreacachaidh walsender air a pharsadh tro phuing-inntrigidh fa leth, gun a dhol tro leabharlann-sgaoilte SQL, agus bidh e a' còmhdach `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` agus `START_REPLICATION`.

## Eadar-aghaidhean

### Puingean-inntrigidh

- `parse`: parsaidh e iomadh abairt air an sgaradh le `;` agus tilleadh le `Parsed` (`AstArena` agus liosta `StmtId` aig an ìre as àirde).
- `parse_with`: parsaidh e iomadh abairt a rèir `ParseOpt`; faodar crìoch-dhòigh an doimhneachd ath-chur a lùghdachadh.
- `parse_expression`: parsaidh e aon abairt fhìn agus tilleadh leis an arena agus `ExprAstId`.
- `parse_expression_with`: parsaidh e aon abairt fhìn a rèir `ParseOpt`.
- `parse_replication_cmd`: parsaidh e aon òrdugh lethbhreacachaidh walsender agus tilleadh le `ReplicationCmd`.
- `Lexer`: gineadh e `Token` aon às dèidh a chèile.
- `lookup`: lorgaidh e ann an clàr faclan-clàraichte aig àm co-dhèanamh.

### Pulaichean nòdan

- `AstArena`: aon phulaich nòdan agus pulaich cheangail nòdan fo-cheann; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: làimhseadairean-innleabhaird `u32`; clàraicheas `Span` raon bhitt-bean.
- `NodeList`: raon leantainneach de nòdan fo-cheann; chan eil feum air cothlamachadh airson `list_slice` no `list_iter`.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` agus `Generic`.

### Abairtean

- `Expr`: iomradh colbha, litearal, paramadair, obrachadh aon-argamaid/dà-argamaid, briathran-cumhachais `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, cruth-atharrachadh, fo-chnàirb, taghadh raoin, gairm gnìomh, `CASE`, suim, togail loidhne, fo-cheist, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: ainm cuingichte, modhachaidhean seòrsa, tomhasan suime agus `SqlType` air a pharsadh.

### Breithneachaidhean

- `Error`: roinn, teachdaireachd, loidhne, colbh agus eadar-theachd bhitt-bean; thilleadh le `42601`, `54001` no `22025` airson `sqlstate`, agus cuiridh `to_pg_diag` suidheachadh air-loidhne ris.
- Ma bhios an doimhneachd snàithleach nas àirde na `ParseOpt::max_depth` (192 mar àbhaist, agus ath-nuadhachadh chun an àbhaist ma tha e neoni), thilleadh le `stack depth limit exceeded`.

## Geataichean tilleadh

Leughaidh deuchainnean amalaichte a h-uile seata Tier-1 bho `tool/pg_manifest.json` agus parsaidh iad gach abairt ann an `pg/src/test/regress/sql` fa leth.

Seachain dìreach na h-eisimpleirean àicheil aig a bheil an comharra `expected` mar mhearachd, a bharrachd air pìosan suidheachaidh nach tèid a chur chun an t-seirbheis leithid leudachadh chaochladairean psql (`:name`) agus bufairean ceist `\p`/`\r`; cha bhi mearachd pharsaidh sam bith aig a h-uile abairt Tier-1 eile.
