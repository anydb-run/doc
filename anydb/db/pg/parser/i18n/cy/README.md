# anydb_parser

Rhyngwyneb SQL PostgreSQL 19: lexer DFA un-bas, `AstArena` fflat, a pharswr disgyn ailadroddol.

Yn cwmpasu ymholiadau, DML, DDL, prerogatifau, trafodion, datganiadau diagnostig, ymestyniadau aml-sefydliad, a gorchmynion atgynhyrchu rhesymegol, gyda mathau cyfanrif estynedig o `i8`..`u128` a pharamedrau `$n` / `:name`.

Mae enwau nodyn a gwerthoedd llythrennol yn cael eu benthyg yn uniongyrchol o'r ffynhonnell; dosbarthir geir allweddol drwy dabl `phf` ar adeg ymgodi. Mae nodau datganiad, mynegiad a chlaws yn gorwedd mewn pwll nodau cydlynol a geir hwynt drwy `StmtId`, `ExprAstId`, a `NodeList`; nid yw unrhyw nod unigol yn neilltuo `Box` na `Vec` nythol.

## Defnydd

Parso ymholiad ac archwilio CTEau a gweithrediadau set:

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

Parso DML ac archwilio trin gwrthdaro a `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES aml-rhes, ON CONFLICT, a RETURNING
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

Defnyddiwch `parse_expression` wrth farso mynegiadau yn unig:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Mathau estynedig a pharamedrau enwedig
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

- `SELECT`: `WITH [RECURSIVE]`, gweithrediadau set, setiau grwpio, ffenestri, `ORDER BY`/`LIMIT`/`FETCH`, cloi rhesi, ffwythiannau `FROM`, `WITH ORDINALITY`, a `ROWS FROM`.
- Parsoir gweithredyddion fector `<->`, `<=>`, `<#>`, `<+>` yn ôl blaenoriaeth gweithredyddion cyffredinol, a gallant ymddangos mewn colofnau targed, `WHERE`, a `ORDER BY`.
- `INSERT`: `VALUES` amlres, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Rheoleiddio cystrawen `DO SELECT` PG 19: mae diffyg `RETURNING`, diffyg targed cyfryngu, neu wrthdaro enw cyfatebol `RETURNING WITH` bob un yn dychwelyd `42601` ar adeg ychydig; pan adferir un ochr yn unig, mae enw cyfatebol eglur sy'n gwrthdaro â'r rhagosodedig `old`/`new` ar yr ochr arall hefyd yn codi camgymeriad.
- `UPDATE`: asigneiddio `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, ffynhonnell ymuno, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/llwybr/`PROGRAM`, ffynhonnell ymholiad, a phob ffurf opsiwn.

DDL a phriodoleddau:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, a pharamedrau sesiwn fel `org` drwy `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Cyfyngiadau colofnau, cyfyngiadau tablau, allweddi cynradd/cyforeign, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` gyda `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, a cholofnau hunanyniad.
- `INDEX` gyda `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, mynegai rhannol, a dulliau mynediad, gan gynnwys dosbarthiadau gweithredydd `vector_l2_ops`, `vector_cosine_ops`, a `vector_ip_ops` ar gyfer `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (rhestr golofnau a `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: linell gysylltu, rhestr cyhoeddiadau, `REFRESH`, `ENABLE`/`DISABLE`, ac opsiynau.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Diogelwch ar lefel rhes: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Rheolaeth a diagnostig:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` gyda opsiynau `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, a `FORMAT`, yn ogystal â `DO $$ ... $$`.
- Datganiadau defnyddiol: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Datganiadau PostgreSQL nad eu modelu'n unigol (e.e., `REINDEX`) sydd wedi cadw eu allweddau a'u amrediad fel `Stmt::Generic` ar ôl pasio dilysiad cydweddu parannau; gwrthodir datganiadau annilys sy'n dechrau gydag air anadnabyddus neu rif fel gwallau.

Mae protocol dyblygu testun walsender yn cael ei darllen trwy bwynt mynedu pwrposol sy'n osgor y lecsor SQL, gan gynnwys `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, a `START_REPLICATION`.

## Rhyngwynebau

### Pwyntiau mynedu

- `parse`: Darllen nifer o ddatganiadau wedi'u gwahanu gan `;` a dychwelyd `Parsed` (un `AstArena` ynghyd â rhestr o `StmtId`s ar lefel uwch).
- `parse_with`: Darllen nifer o ddatganiadau yn unol â `ParseOpt`; gellir leihau'r terfyn dyfnder cydwthio.
- `parse_expression`: Darllen un mynegiad a dychwelyd yr arfaint a `ExprAstId`.
- `parse_expression_with`: Darllen un mynegiad yn unol â `ParseOpt`.
- `parse_replication_cmd`: Darllen gorchymyn dyblygu walsender a dychwelyd `ReplicationCmd`.
- `Lexer`: Cyhoeddi `Token`au un ar y tro.
- `lookup`: Ymchwilio'r tabl allweddau amser cyflwyno.

### Poeli nodau

- `AstArena`: Un poel nodau a phoel dolenau tan-nodau; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: dolydd dosbarth `u32`; cofnod `Span` ystod beid.
- `NodeList`: Ystod tan-nodau cydlynol; does `list_slice` na `list_iter` anghenrhoi leoliad.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, a `Generic`.

### Mynegiadau

- `Expr`: Cyfeiriadau colofn, llythrennau, paramedrau, gweithrediadau un-rydlog/deugweithredol, rhagdybiaethau teulu `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, castio, is-ysgrifennau, dewis maes, galwadau ffwythiannol, `CASE`, araeau, cydffurddwyr rhes, is-ychweliadau, `EXISTS`, `COLLATE`, `AT TIME ZONE`, a `DEFAULT`.
- `TypeName`: Enwau cymhlyg, modfyddwyr math, maint arae, a'r `SqlType` a darllenwyd.

### Diagnosteg

- `Error`: Categori, neges, llinell, colofn, a ymahoriad beid; `sqlstate` yn dychwelyd `42601`, `54001`, neu `22025`; mae `to_pg_diag` yn cynnwys y safle ar-lein.
- Os yw'r dyfnder cydwthio yn mynd y tu hwnt i `ParseOpt::max_depth` (rhagosodiad 192; mae gwerth sero yn adfer y rhagosodiad), dychwelyd `stack depth limit exceeded`.

## Porth adgollygu

Mae profion integreiddio yn llwytho pob set Gradd-1 o `tool/pg_manifest.json` ac yn dadansoddi pob datganiad yn `pg/src/test/regress/sql` yn unigol.

Dim ond enghreifftiau negatif a nodir fel gwallau yn `expected`, a darnau gosodi nad ydynt byth yn cael eu hanfon i'r gweinydd—fel ehangu newidynnau psql (`:name`) a gorchmynion buffr ymholiad `\p`/`\r`—sy'n cael eu hysblydian; rhaid i bob datganiad Gradd-1 sy'n ar ôl gael ei dadansoddi heb unrhyw wall.
