# anydb_parser

Blaen-dorn SQL PostgreSQL 19: gair-dadansoddwr DFA un-scan, `AstArena` fflat a dadansoddwr disgyn adaelol.

Ymdawyd ag ymholiadau, DML, DDL, awdurdodaeth, traffigion, datganiadau diagnostig, ehangu lluosog-denant a gorchymynau copïo rhagosodol, gyda mathau cyfanrif ystod `i8`..`u128` a pharamedrau `$n` a `:name`.

Mae dynodwyr a literau yn cael eu gollwng yn union o'r côd ffynhonnell, a geiriau allweddol yn cael eu dosbarthu drwy dabl `phf` amser cyfryngu; mae nodau datganiad, mynegiad a chlustwr wedi'u cadw mewn pŵl nodau cynullus, wedi'u cyfeirio gan `StmtId`, `ExprAstId` a `NodeList`, nid yw unig nod yn cynhyrchu `Box` na `Vec` nythiedig.

## Defnydd

Dadansoddu ymholiad a gwireddu CTE a gweithrediadau set:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Dadansoddu CTE rhychlyd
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

Dadansoddu DML a gwireddu trin gwrthdrodd a `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES lluosog linell, ON CONFLICT a RETURNING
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

Defnyddiwch `parse_expression` pan fo'n dadansoddi mynegiad yn unig:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Mathau ehangu a pharamedrau enwedig
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Gwmpasu datganiadau

Ymholiadau a gweithrediadau data:

- `SELECT`: `WITH [RECURSIVE]`, gweithrediadau set, setiau grŵp, ffenestri, `ORDER BY`/`LIMIT`/`FETCH`, cloi rhesi, ffwythiannau `FROM`, `WITH ORDINALITY` a `ROWS FROM`.
- Mae gweithiadau fector `<->`, `<=>`, `<#>`, `<+>` yn cael eu dadansoddu yn ôl blaenoriaeth weithiadau cyffredin, ac yn defnyddiol mewn colofnau targed, `WHERE` a `ORDER BY`.
- `INSERT`: `VALUES` lluosog linell, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Pwympwynt synanteg PG 19 `DO SELECT`: tynnu `RETURNING`, tynnu targed oeser, na gwrthdrodd aliau `RETURNING WITH` – pob un yn dychwelyd `42601` yn ystod dadansoddi; pan fo'n ailadrodd un ochr yn unig, mae aliau esblyg yn rhannu enw â'r `old`/`new` rhagosodol ar yr ochr arall yn achosi'r un gwall.
- `UPDATE`: gansoddiad `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, ffynhonnell cysylltu, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/llwybr/`PROGRAM`, ffynhonnell ymholiad a phob fath o opsiynau.

DDL a gwerthddeb:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, a phamedrau sesiwn megis `tenant` gyda `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Rhwymau colofn, rhwymau tabl, allwedd bennaf ac allwedd allanol, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` o `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, colofn dynod.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, index rhannol a method gweithgawrdd o `INDEX`, gan gynnwys dosbarthiadau gweithiadau `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` ar gyfer `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (rhiant colofnau a `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: nifer cysylltiad, rhestr cyhoeddiad, `REFRESH`, `ENABLE`/`DISABLE` a opsiynau.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Diogelwch lefel rhes: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Rheoli a diagnosis:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Opsiynau `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` a `FORMAT` ar gyfer `EXPLAIN`, yn ogystal â `DO $$ ... $$`.
- Datganiadau offerynnau strwctirol: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Mae datganiadau PostgreSQL nad ydynt wedi'u modelu unigol (fel `REINDEX`) yn cadw allweddeiriau a ystod fel `Stmt::Generic` ar ôl pasio gwirio paru cyffion; mae datganiadau anghyfreithlon sy'n dechrau â gair anhysbys neu rif yn adrodd camgymeriad yn uniongyrchol.

Dehonglir protocol copïo testun walsender drwy fynedfa annibynnol, heb fynd trwy'r geiriedydd SQL, ac yn drosi `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` a `START_REPLICATION`.

## Rhyngwyneb

### Pwynt mynediad

- `parse`: dehongli sawl datganiad wedi'u gwahanu gan `;`, yn dychwelyd `Parsed` (`AstArena` a rhestr o `StmtId` ar lefel uchaf).
- `parse_with`: dehongli sawl datganiad yn ôl `ParseOpt`, gyda terfyn arddwysedd ailadroddol y gellir ei leihau.
- `parse_expression`: dehongli un mynegiad, yn dychwelyd yr arena a `ExprAstId`.
- `parse_expression_with`: dehongli un mynegiad yn ôl `ParseOpt`.
- `parse_replication_cmd`: dehongli un gorchymyn copïo walsender, yn dychwelyd `ReplicationCmd`.
- `Lexer`: cynhyrchu `Token` un ar ôl y llall.
- `lookup`: ymholi'r tabl allweddeiriau ar adeg ymgodymu.

### Pwll nodau

- `AstArena`: pwll nodau unigol a phwll cysylltiadau nodau is; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: cloriau mynediad `u32`; cofnodir ystod beitiau gan `Span`.
- `NodeList`: ystod o nodau is cydlynol, heb angen neilltuo ar gyfer `list_slice` a `list_iter`.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` a `Generic`.

### Mynegiadau

- `Expr`: cyfeiriadau colofnau, llythreniadau, paramedrau, gweithrediadau uned/dufed, rhagolygon `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, trosglwyddiad gorfodol, mynegiant, dewis maes, galwadau ffwythiant, `CASE`, arrayau, adeiladu rhes, ymholiad is, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: enwau cyfyngedig, addasyddion mathau, dimensiynau array a `SqlType` wedi'i ddehongli.

### Ddiagnosteg

- `Error`: dosbarthiad, neges, llinell, colofn ac ystum beitiau; mae `sqlstate` yn dychwelyd `42601`, `54001` neu `22025`, ac mae `to_pg_diag` yn cynnwys y lleoliad ar-lein.
- Os yw'r dyfnder mewnbynnu'n fwy na `ParseOpt::max_depth` (192 yn ddiofyn; mae gwerth sero yn adfer y rhagosodedig), dychwelir `stack depth limit exceeded`.

## Rheol mynediad ad-dro

Darllenir yr holl setiau Tier-1 o `tool/pg_manifest.json` gan y profion integreiddio, a dehonglir pob datganiad yn `pg/src/test/regress/sql` un ar ôl y llall.

Dim ond yr enghreifftiau negyddol wedi'u labelu gyda `expected` fel camgymeriad, ynghyd â rhannau clampio nad ydynt yn cael eu hanfon i'r gwasanaeth (megis ehangu newidynnau psql (`:name`) a byfferiadau ymholiad `\p`/`\r`), y caiff eu hepgor; mae'r gweddill o ddatganiadau Tier-1 i gyd heb fethiant dehongli.
