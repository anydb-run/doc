# anydb_parser

PostgreSQL 19 rhaglen-frynt SQL: ffurfwr DFA unllwybr, `AstArena` fflat a pharswr disgyn ailadroddol.

Ymchwil, DML, DDL, hawliau, trafodion, ymadroddion diagnosis, ymestyniadau aml-sefydliadol a gorchmynion copïo rhesymegol, gyda chefnogaeth ar gyfer mathau cyfanrhif estynedig o `i8` hyd at `u128` a pharamedrau `$n` / `:name`.

Mae dynodwyr a llythreniadau'n cael eu benthygu yn uniongyrchol o'r cod ffynhonnell; dosbarthir geiriau allweddol drwy dabl `phf` ar adeg cyfieithu. Mae nodau ymadroddion, mynegiadau a chlausa yn aros mewn pwll nodau parhaus, a'u cyfeirio drwy `StmtId`, `ExprAstId` a `NodeList`; ni chaiff un nod `Box` na `Vec` nythol eu neilltuo.

## Defnydd

Parsio ymchwil a gwirio CTE a gweithrediadau casgliad:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Parso CTE ailadroddol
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

Parsio DML a gwirio trin gwrthdaro a `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES aml-llinell, ON CONFLICT a RETURNING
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

Pan fydd dim ond mynegiad yn cael ei pharseio, defnyddiwch `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Mathau estynedig a pharamedrau enwog
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Cwmpas Datganiadau

Ymholiadau a trin data:

- `SELECT`: `WITH [RECURSIVE]`, gweithrediadau casgliad, setiau grwpio, ffenestri, `ORDER BY`/`LIMIT`/`FETCH`, cloi rhesi, ffwythiannau `FROM`, `WITH ORDINALITY` a `ROWS FROM`.
- Mae gweithredyddion fector `<->`, `<=>`, `<#>`, `<+>` yn cael eu parsio yn ôl blaenoriaeth gweithredyddion cyffredinol, a gallant ymddangos yng ngholofnau targed, `WHERE` ac `ORDER BY`.
- `INSERT`: `VALUES` amlres, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Gatiau cystrawen `DO SELECT` PG 19: os yw `RETURNING` ar goll, os yw targed cyfryngu ar goll, neu os oes gwrthdaro enw arall ar gyfer `RETURNING WITH`, bydd y cam parsio yn dychwelyd `42601`; pan fydd dim ond un ochr yn cael ei hailysgrifennu, bydd enwau arall amlwg sy'n gwrthdaro â `old`/`new` rhagosodedig yr ochr arall hefyd yn achosi gwall.
- `UPDATE`: asigneiddio `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, ffynhonnell ymuno, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/llwybr/`PROGRAM`, ffynonellau data ymchwil, a phob ffurf o opsiynau.

DDL a phriodoleddau:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, a pharamedrau sesiwn a osodir drwy `SET`/`SHOW`/`RESET` (fel `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Cyfyngiadau colofn, cyfyngiadau tabl, allweddau prif/fforem, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` gyda `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, a cholofnau hunanyniad.
- `INDEX` gyda `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, mynegai rhannol, a dulliau mynediad (gan gynnwys dosbarthiadau gweithredydd `vector_l2_ops`, `vector_cosine_ops` a `vector_ip_ops` ar gyfer `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (rhestr golofnau a `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: llythreniadau cysylltu, rhestrau cyhoeddi, `REFRESH`, `ENABLE`/`DISABLE`, a opsiynau.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Diogelwch ar lefel rhes: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Rheolaeth a diagnostig:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` gyda opsiynau `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` a `FORMAT`, yn ogystal â `DO $$ ... $$`.
- Ymadroddion defnyddiol: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Mae ymadroddion PostgreSQL nad ydynt wedi'u modelu ar wahân (er enghraifft `REINDEX`) yn cael eu cadw fel `Stmt::Generic` ar ôl gwirio cyfateb cromfachau, gyda'u geiriau allweddol a'u cymysgedd; gwrthodir ymadroddion annilys sy'n dechrau â gair neu rif anhysbys fel gwallau.

Mae protocol copïo testun walsender yn cael ei pharseio drwy bwynt mynediad arbennig sy'n osgoi'r ffurfwr SQL, gan gynnwys `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` a `START_REPLICATION`.

## Rhyngwynebau

### Pwyntiau mynediad

- `parse`: parsio sawl ymadrodd wedi'u gwahanu gan `;`, gan ddychwelyd `Parsed` (sy'n cynnwys `AstArena` a rhestr `StmtId` ar lefel uchaf).
- `parse_with`: parsio sawl ymadrodd yn ôl `ParseOpt`; gall leihau'r terfyn ar ddofn ailadrodd.
- `parse_expression`: parsio un mynegiad, gan ddychwelyd arena ac `ExprAstId`.
- `parse_expression_with`: parsio un mynegiad yn ôl `ParseOpt`.
- `parse_replication_cmd`: parsio gorchmyn copïo walsender, gan ddychwelyd `ReplicationCmd`.
- `Lexer`: allbynnu `Token` un ar y tro.
- `lookup`: Ymchwilio'r tabl allweddau amser cyflwyno.

### Poeli nodau

- `AstArena`: un pwll nodau a phwll cysylltiadau is-nodau; yn darparu dulliau `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: ddalweddau mynegiant `u32`; cofnodir ystodau baitiau gan `Span`.
- `NodeList`: ystod parhaus o is-nodau; nid oes angen neilltuo cof ar gyfer `list_slice` a `list_iter`.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` a `Generic`.

### Mynegiadau

- `Expr`: cyfeiriadau colofnau, gwerthoedd llythrennol, paramedrau, gweithrediadau unedir/dwbl, rhagweithredyddion teulu `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, newid math, mynegai, dewis ffeild, galwadau ffwythiant, `CASE`, array, adeiladwyr rhain, is-gwestiynau, `EXISTS`, `COLLATE`, `AT TIME ZONE` a `DEFAULT`.
- `TypeName`: enwau cyfyngedig, addasyddion mathau, dimensiynau array a `SqlType` wedi'i ddehongli.

### Diagnosteg

- `Error`: categori, neges, rhif llinell, rhif colofn ac ystum byted; mae `sqlstate` yn dychwelyd `42601`, `54001` neu `22025`; mae `to_pg_diag` yn cynnwys gwybodaeth lleoliad.
- Os yw'r dyfnder mewnleoliad yn fwy na `ParseOpt::max_depth` (gwerth rhagosodedig: 192; mae gwerth sero yn adfer y gwerth rhagosodedig), yna dychwelir `stack depth limit exceeded`.

## Porth adferiad

Mae'r profion integreiddio yn llwytho pob set brofion lefel gyntaf o `tool/pg_manifest.json`, ac yn dehongli pob ymadrodd yn `pg/src/test/regress/sql` yn unigol.

Dim ond sacio enghreifftiau negyddol wedi'u nodi camgymeriad yn `expected`, ynghyd â darnau fixture na fyddant byth yn cael eu hanfon i'r gweinydd (e.e. ehangu newidynnau psql (`:name`) a gorchmynion mynegai `\p`/`\r`); rhaid i bob ymadrodd lefel gyntaf arall basio'r dehongliad, heb fethiant o gwbl.
