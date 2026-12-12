# anydb_parser

Kiungo cha PostgreSQL 19 SQL: kifaa cha kutambua maneno cha DFA cha ukaguzi mmoja, `AstArena` iliyolefushwa na uchanganuzi wa kurudi nyuma.

Hujumuisha maombi, DML, DDL, ruhusa, miamala, sentensi za utambuzi, upanuzi wa watajiri wengi na amri za nakala ya kimantiki, pamoja na aina za namba zilizopanuliwa za `i8`..`u128` na vigezo vya `$n` na `:name`.

Vitambulisho na thamani halisi vinakopwa moja kwa moja kutoka kwenye msimbo chanzo, huku maneno muhimu yakigawanywa kwa kutumia jedwali la `phf` la wakati wa ukuzaji; vifungu vya sentensi, usemi na sehemu vinahifadhiwa kwenye bwawa la vifungu lililoendelea, vikirejelewa kwa `StmtId`, `ExprAstId` na `NodeList`, bila kifungu kimoja kuzalisha `Box` au `Vec` iliyofungamana.

## Matumizi

Changanua ombi na ukague CTE na operesheni za seti:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Changanua CTE ya kurudi nyuma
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

Changanua DML na ukague usuluhishaji wa migongano na `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES yenye mistari mingi, ON CONFLICT na RETURNING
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

Unapotumia `parse_expression` ili kuchanganua usemi pekee:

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

## Sentensi zinazofunikwa

Maombi na uendeshaji wa data:

- `SELECT`: `WITH [RECURSIVE]`, operesheni za seti, seti za vikundi, madirisha, `ORDER BY`/`LIMIT`/`FETCH`, vifaa vya kusimamisha safu, funksi za `FROM`, `WITH ORDINALITY` na `ROWS FROM`.
- Opeleta za vekta `<->`, `<=>`, `<#>`, `<+>` zichanganuliwa kulingana na upendeleo wa jumla wa opeleta, na zinaweza kutumika katika safu lengo, `WHERE` na `ORDER BY`.
- `INSERT`: `VALUES` ya mistari mingi, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Kizuizi cha sintaksisi ya `DO SELECT` katika PG 19: kutokupo kwa `RETURNING`, kutokupo kwa lenga la uamuzi, au mgongano wa majina ya kifupi ya `RETURNING WITH`—yote yanarudisha `42601` wakati wa uchanganuzi; wakati upande mmoja tu unapobadilishwa, jina la kifupi lililobainishwa linapokumbana na chaguo-msingi ya `old`/`new` ya upande mwingine pia hutoa hitilafu.
- `UPDATE`: uwekaji wa thamani kwa `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, chanzo cha kiunganisho, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/njia/`PROGRAM`, chanzo cha ombi na maumbo yote ya chaguo.

DDL na idhini:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, pamoja na vigezo vya kikao kama `tenant` katika `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Vizuizi vya safu, vizuizi vya meza, ufunguo kuu na ufunguo wa kigeni, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` ya `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, na safu za utambulisho.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` za `INDEX`, visanduku vya sehemu na mbinu za ufikiaji, ikiwa na aina za opeleta `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` za `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (orodha ya safu na `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: mstari wa kiunganisho, orodha ya machapisho, `REFRESH`, `ENABLE`/`DISABLE` na chaguo.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Usalama wa kiwango cha safu: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Udhibiti na utatuzi:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Chaguo za `EXPLAIN` zinazojumuisha `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` na `FORMAT`, pamoja na `DO $$ ... $$`.
- Amri za zana za kimuundo: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Akiunti za PostgreSQL zisizomodeliwa kwa mstari (kama `REINDEX`) huhifadhiwa kama `Stmt::Generic` na maneno kuu na masafa yake baada ya kuthibitisha upatanisho wa mabano; akiunti zisizovuma zinazoanza na neno lisilojulikana au namba hutoa hitilafu moja kwa moja.

Protokoli ya maandishi ya uandishi wa walsender huchanganuliwa kupitia kiolesura huru, bila kupitia chujio la maneno la SQL, na hujaza `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` na `START_REPLICATION`.

## Vizio

### Sehemu ya kuingilia

- `parse`: Huchanganulia akiunti nyingi zilizotenganishwa kwa `;`, na kurudisha `Parsed` (`AstArena` na orodha ya `StmtId` ya kiwango cha juu).
- `parse_with`: Huchanganulia akiunti nyingi kwa mujibu wa `ParseOpt`; kiwango cha juu cha kina cha urejeshaji kinaweza kupunguzwa.
- `parse_expression`: Huchanganulia usemi mmoja, na kurudisha arena pamoja na `ExprAstId`.
- `parse_expression_with`: Huchanganulia usemi mmoja kwa mujibu wa `ParseOpt`.
- `parse_replication_cmd`: Huchanganulia amri moja ya uandishi wa walsender, na kurudisha `ReplicationCmd`.
- `Lexer`: Hutolea `Token` moja baada ya nyingine.
- `lookup`: Huchunguza orodha ya maneno kuu ya wakati wa kutafsiri.

### Ghala la vifungu

- `AstArena`: Ghala moja la vifungu pamoja na ghala la viungo vya vifungu vya ndani; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: Vitambulisho vya fahirisi vya `u32`; `Span` hurekodi masafa ya baiti.
- `NodeList`: Masafa ya vifungu vya ndani vinavyofuatana; `list_slice` na `list_iter` hazihitaji ugawaji mpya wa nafasi.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` na `Generic`.

### Vielezo

- `Expr`: marejeo ya sura, thamani halisi, vigezo, operesheni za umoja/mbili, vipimo vya `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, ubadilishaji wa aina, kiungo, uchaguzi wa uga, maitikio ya vitendaji, `CASE`, mizani, uundaji wa safu, utarajio mdogo, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: jina linalopungwa, marekebisho ya aina, vipimo vya mizani na `SqlType` iliyochanganuliwa.

### Uchunguzi

- `Error`: kategoria, ujumbe, mstari, sura na uhamisho wa baiti; `sqlstate` hurudisha `42601`, `54001` au `22025`, huku `to_pg_diag` ikiambatisha nafasi ya mstari.
- Kina cha mkondo kinapozidi `ParseOpt::max_depth` (chaguo-msingi 192, thamani ya sifuri inarudisha chaguo-msingi), hurudisha `stack depth limit exceeded`.

## Kizingiti cha urejeshaji

Jaribio la ujumuishaji linasoma seti zote za Tier-1 zilizomo `tool/pg_manifest.json` na linachanganua kila kauli katika `pg/src/test/regress/sql` moja baada ya nyingine.

Kipuuza tu mifano hasi iliyowekewa alama ya `expected` kuwa hitilafu, pamoja na vipande vya fixtures visivyotumwa kwenye huduma kama vile upanuzi wa vigezo vya psql (`:name`) na buffa za ombi za `\p`/`\r`; kauli zote nyingine za Tier-1 hazina hitilafu yoyote ya uchanganuzi.
