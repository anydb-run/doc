# anydb_parser

PostgreSQL 19 SQL-undirlagi: einu skrefi skanneðr DFA-orðaskilari, flött `AstArena` og endurkvæmur niðurbrjótandi greinir.

Þekkir fyrirspurnir, DML, DDL, heimildir, viðskipti, greiningarsetningar, fjölnotendaútvíkkun og rökfræðilega afritunarskipanir, og veitir útvíkaðar heiltölugerðir frá `i8`..`u128` ásamt ` $n`- og `:name`-breytum.

Auðkenni og fastir lána beint úr frumkóðanum, en lykilorð flokkast með `phf`-tafli á þýðingartíma; setninga-, tjáninga- og liðhnútar eru geymdir í samfelldum hnútasafni og aðgengildið með `StmtId`, `ExprAstId` og `NodeList`; enginn einstakur hnútur býr til `Box` eða innfelldan `Vec`.

## Notkun

Greinið fyrirspurn og athugið CTE og mengisreikninga:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Greina endurkvæmt CTE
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

Greinið DML og athugið árekstrarhöndlun og `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Fjölraðað VALUES, ON CONFLICT og RETURNING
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

Notið `parse_expression` þegar aðeins er greint tjáningu:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Útvíkaðar gerðir og nafngreindar breytur
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Þekking setninga

Fyrirspurnir og gagnaviðgerðir:

- `SELECT`: `WITH [RECURSIVE]`, mengisreikningar, hópsetningar, gluggar, `ORDER BY`/`LIMIT`/`FETCH`, röðulás, `FROM`-föll, `WITH ORDINALITY` og `ROWS FROM`.
- Vektaraðgerðirnar `<->`, `<=>`, `<#>` og `<+>` eru greindar samkvæmt almennu forgangi aðgerða og má nota í útkomudálka,
- `INSERT`: fjölröð `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Málfræðihömlun fyrir `DO SELECT` í PG 19: vantar `RETURNING`, vantar árekstramark eða gildar árekstur við `RETURNING WITH` – öll skila `42601` á greiningartíma; þegar aðeins ein hlið er breytt skilar skýrt gildi sem ber sama nafn og sjálfgefið `old`/`new` á hinari hlið einnig villu.
- `UPDATE`: `SET`-verðmætaskipti, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, tenging við uppsprettu, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/slóð/`PROGRAM`, uppspretta með spurningu og allir valkostir.

DDL og heimildir:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT` og umslutbreytur á borð við `tenant` í `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Dálakröfur, töflukröfur, aðallyklar og framlyklar, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` með `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, auðkennidalar.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` fyrir `INDEX`, hlutvísar og aðgangsaðferðir, þar á meðal samrunuflokkar `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` hjá `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (dálkalisti og `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: tengingarrás, lista yfir birtingar, `REFRESH`, `ENABLE`/`DISABLE` og valkostir.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Öryggi á röðastigi: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Stýring og greining:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Valkostir `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` og `FORMAT` fyrir `EXPLAIN`, auk `DO $$ ... $$`.
- Úthlutunarskipanir: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-setningar sem ekki eru mótaðar hvor fyrir sig (eins og `REINDEX`) varðveita lykilorð og umfang með `Stmt::Generic` eftir að staðfesting á samþættingu svigrúma gengur fyrir sig; ólögmætar setningar sem byrja á óþekktu orði eða tölusetti valda beint villu.

Textasamskiptareglan hjá walsender er greind með sjálfstæðum aðgöngupunkti, án þess að fara í gegnum SQL-orðaskipti, og yfirskrifar `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` og `START_REPLICATION`.

## Viðmót

### Aðgöngupunktar

- `parse`: Greinir fleiri setningar sem aðskildar eru með `;` og skilar `Parsed` (`AstArena` og lista yfir `StmtId` á efsta stigi).
- `parse_with`: Greinir fleiri setningar samkvæmt `ParseOpt`; hægt er að lækka hámarksdýpt endurkvæmdar.
- `parse_expression`: Greinir eina tjáningu og skilar vettvang og `ExprAstId`.
- `parse_expression_with`: Greinir eina tjáningu samkvæmt `ParseOpt`.
- `parse_replication_cmd`: Greinir eina afritunarskipun frá walsender og skilar `ReplicationCmd`.
- `Lexer`: Framleiðir `Token` eitt af öðru.
- `lookup`: Leitar í lykilorðaskrá sem er gerð við þýðingartíma.

### Hnútapollur

- `AstArena`: Einn hnútapollur og undirhnútatengipollur; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32`-vísahandföng; `Span` skráir bætisbil.
- `NodeList`: Samfelld bil undirhnúta; `list_slice` og `list_iter` þurfa enga úthlutun.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` og `Generic`.

### Tjáningar

- `Expr`: Dálktilvísunir, fastar, breytur, ein- eða tvístiga aðgerðir, `IS`-forsendir, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, styrkt skipting, vísar, sviðsval, fallkall, `CASE`, fylki, röðunarmyndun, undirspurning, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: Afmörkuð heiti, tegundarbreytir, víddir fylkis og greindur `SqlType`.

### Greiningarupplýsingar

- `Error`: Flokkur, skilaboð, lína, dálkur og bætisfjarlægð; `sqlstate` skilar `42601`, `54001` eða `22025`, `to_pg_diag` með staðsetningu á netinu.
- Ef innfelld dýpt fer yfir `ParseOpt::max_depth` (sjálfgefið 192, núll virkjar sjálfgefið) skilar `stack depth limit exceeded`.

## Endurkomugát

Samþættingarprófanir lesa öll Tier-1-prófunarsöfn úr `tool/pg_manifest.json` og greina setningar í `pg/src/test/regress/sql` hverja fyrir sig.

Aðeins er sleppt neikvæðum dæmum sem `expected` merkir sem villur, auk psql-breytuútvíkkana (`:name`) og klóma eins og `\p`/`\r` fyrir fyrirspurnarminni sem sendast ekki til þjónsins; allar hinar Tier-1-setningar greinast án mistaka.
