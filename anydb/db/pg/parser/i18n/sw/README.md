# anydb_parser

Kiungo cha mbele cha PostgreSQL 19 SQL: kitengeneza maneno cha DFA cha safari moja, `AstArena` iliyoepukishwa na kitenganua cha kushuka kwa urudi.

Inafunika uchunguzi, DML, DDL, idara, shughuli, amri za utambuzi, upanduzi wa mashirika mengi na amri za nakala ya kimantiki; inasaidia aina za nambari zilizopanuliwa kutoka `i8` hadi `u128` pamoja na vigezo vya `$n` / `:name`.

Vitambulisho na thamani halisi vinakopwa moja kwa moja kutoka kwenye msimbo wa chanzo; maneno muhimu huainishwa kwa kutumia jedwali la `phf` la wakati wa usindikaji. Vista vya amri, usemi na sehemu vimewekwa kwenye bwawa mfululizo la vista na kurejelewa kwa kutumia `StmtId`, `ExprAstId` na `NodeList`; vista binafsi halitengeni `Box` wala `Vec` zinazofungamana.

## Matumizi

Changanua uchunguzi na ukagua CTE na vitendo vya makus

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Tambua CTE ya kurudi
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

Changanua DML na ukaguzi wa usuluhishaji wa migongano na `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES za mistari mingi, ON CONFLICT na RETURNING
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

Tumia `parse_expression` wakati wa kuchanganua usemi tu:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Aina zilizopanuliwa na vigezo vilivyo na majina
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Ufunuo wa Vitamshi

Uakilishi na usimamizi wa data:

- `SELECT`: `WITH [RECURSIVE]`, matokeo ya seti, seti za kikundi, madaisha, `ORDER BY`/`LIMIT`/`FETCH`, ulinzi wa mistari, kazi za `FROM`, `WITH ORDINALITY` na `ROWS FROM`.
- Viendeshaji vya vekta `<->`, `<=>`, `<#>`, `<+>` huchanganuliwa kulingana na utaratibu wa kawaida wa viendeshaji, na vinaweza kuonekana katika safu za lengo, `WHERE` na `ORDER BY`.
- `INSERT`: safari nyingi za `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Udhibiti wa sintaksisi ya `DO SELECT` ya PG 19: ukosefu wa `RETURNING`, ukosefu wa lengo la uadhibishaji, au mgongano wa jina la kifupi la `RETURNING WITH` — yote yatarudisha `42601` katika hatua ya uchanganuzi; wakati upande mmoja tu unapobadilishwa, majina ya kifupi yaliyo wazi ambayo yanagongana na `old`/`new` za kawaida za upande mwingine pia yatasababisha hitilafu.
- `UPDATE`: uwandishaji wa `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, muungano wa chanzo, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/njia/`PROGRAM`, chanzo cha data ya uhoja, pamoja na maumbo yote ya chaguo.

DDL na haki:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, pamoja na vigezo vya kikao vilivyowekwa kwa `SET`/`SHOW`/`RESET` (kama `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Vizuizi vya safu, vizuizi vya meza, ufunguo mkuu/ufunguo wa nje, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` yenye `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, na safu za utambulisho.
- `INDEX` yenye `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, fahirisi sehemu, na mbinu za ufikiaji (ikiwemo madarasa ya viendeshaji `vector_l2_ops`, `vector_cosine_ops` na `vector_ip_ops` ya `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (orodha ya safu na `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: mstari wa uunganisho, orodha ya machapisho, `REFRESH`, `ENABLE`/`DISABLE`, na chaguo.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Usalama wa kiwango cha safu: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Udhibiti na utambuzi:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` yenye chaguo za `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` na `FORMAT`, pamoja na `DO $$ ... $$`.
- Kauli za vitendo: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Kauli za PostgreSQL zisizopewa modeli tofauti (kwa mfano `REINDEX`) zinaachwa kuwa `Stmt::Generic` kwa neno lake kuu na upeo wake baada ya kuthibitishwa kwa kupangana kwa mabano; kauli zisizofaa zinazoanza kwa neno au namba isiyojulikana zikatazwa kama kosa.

Protokoli ya nakasi ya maandishi ya walsender inachanganuliwa kupitia sehemu maalumu ya kuingilia ambayo inapita lexika ya SQL, na kuhusisha `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` na `START_REPLICATION`.

## Vikao

### Sehemu za kuingilia

- `parse`: huchanganua kauli kadhaa zilizotenganishwa kwa `;` na kurudisha `Parsed` (yenye `AstArena` moja na orodha ya `StmtId` za kiwango cha juu).
- `parse_with`: huchanganua kauli kadhaa kwa mujibu wa `ParseOpt`; inaweza kupunguza kikomo cha kina cha urejeshaji.
- `parse_expression`: huchanganua usemi mmoja na kurudisha arena na `ExprAstId`.
- `parse_expression_with`: huchanganua usemi mmoja kwa mujibu wa `ParseOpt`.
- `parse_replication_cmd`: huchanganua amri za nakasi za walsender na kurudisha `ReplicationCmd`.
- `Lexer`: hutolea `Token` moja baada ya nyingine.
- `lookup`: Huchunguza jedwali la maneno ya msingi la wakati wa kusawazishia.

### Vikundi vya nodi

- `AstArena`: hifadhi moja ya nodi na hifadhi ya viungo vya nodi chakavu; hutoa mbinu za `push`, `push_expr`, `push_stmt` na `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: vidhibiti vya fahirisi vya `u32`; `Span` inarekodi masafa ya baiti.
- `NodeList`: masafa ya nodi chakavu zinazofuatana; `list_slice` na `list_iter` hazihitaji ugawaji wa kumbukumbu.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` na `Generic`.

### Mifumo

- `Expr`: marejeo ya safu, thamani za halisi, vigezo, mizunguko ya moja/ya pili, sifa za familia ya `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, kubadilisha aina, viainisho, uchaguzi wa sehemu, kuita vitendo, `CASE`, mfululizo, muundo wa mstari, uhusika wa chini, `EXISTS`, `COLLATE`, `AT TIME ZONE` na `DEFAULT`.
- `TypeName`: jima lililotajwa kikamilifu, viwize vya aina, vigeu vya mfululizo na `SqlType` iliyofafanuliwa.

### Matoleo

- `Error`: kundi, ujumbe, nambari ya mstari, nambari ya safu na off-set ya baiti; `sqlstate` inarudisha `42601`, `54001` au `22025`; `to_pg_diag` inaandaa taarifa za mahali.
- Ikiwa kina cha mjumemaji kinazidi `ParseOpt::max_depth` (thamani ya chaguo-msingi 192; thamani ya sifuri inarejesha chaguo-msingi), inarudisha `stack depth limit exceeded`.

## Migo ya mrejesho

Vihujande vya muunganisho vinavuta vitufe vyote vya uzoefu cha ngazi ya kwanza kutoka `tool/pg_manifest.json`, na kufafanua kila hotuba kimoja kwa kimoja katika `pg/src/test/regress/sql`.

Kosa tu mifano isiyofaa iliyotajwa kama makosa katika `expected`, na vipande vya fixture ambavyo havitumwi kwenye server kamwe (kama vile kutanisha vigezo vya psql (`:name`) na amri za kumbukumbu ya uhusika za `\p`/`\r`); hotuba zote nyingine za ngazi ya kwanza lazima zifafanuliwe, makosa sifuri.
