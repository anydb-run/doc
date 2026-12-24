# anydb_parser

PostgreSQL 19 фронтенди SQL: лексикони DFA-и якмарҳилагӣ, `AstArena`-и ҳамвор ва таҳлилгари фаромадани рекурсивӣ.

Пӯшиши суолҳо, DML, DDL, иҷозатҳо, транзаксияҳо, фармонҳои ташхисӣ, васеъкунии бисёрсозмонӣ ва фармонҳои репликасияи мантиқӣ; дастгирии навъҳои ададҳои бутуни васеъшуда аз `i8` то `u128` ва параметрҳои `$n` / `:name`.

Сифатномаҳо ва литералҳо мустақиман аз коди манбаъ иқтибос мегиранд; калимаҳои калидӣ тавассути ҷадвали `phf` дар марҳилаи тарҷума тасниф карда мешаванд. Гиреҳҳои фармонҳо, ифодаҳо ва бахшҳо дар як маҷмӯи пайдарпайи гиреҳҳо ҷойгир шуда, тавассути `StmtId`, `ExprAstId` ва `NodeList` суроғатгирӣ мешаванд; барои як гиреҳ `Box` ё `Vec`-и ҷойгиршуда тақсим намешавад.

## Истифода

Таҳлили суолҳо ва санҷиши CTE ва амалҳои маҷмӯавӣ:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Парсинги CTE-и рекурсивӣ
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

Таҳлили DML ва санҷиши коркарди зиддиятҳо ва `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES-и бисёрсатрӣ, ON CONFLICT ва RETURNING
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

Барои таҳлили танҳо ифодаҳо аз `parse_expression` истифода баред:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Навъҳои васеъшуда ва параметрҳои номгузорӣ
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Фарогирии ифодрои

Соёбҳо ва идоракунии маълумот:

- `SELECT`: `WITH [RECURSIVE]`, амалҳои маҷмӯавӣ, маҷмӯаҳои гурӯҳбандӣ, тирезаҳо, `ORDER BY`/`LIMIT`/`FETCH`, қулфкунии сатрҳо, функсияҳои `FROM`, `WITH ORDINALITY` ва `ROWS FROM`.
- Операторҳои вектории `<->`, `<=>`, `<#>`, `<+>` мувофиқи устувории умумии операторҳо таҳлил шуда, метавонанд дар сутунҳои ҳадаф, `WHERE` ва `ORDER BY` пайдо шаванд.
- `INSERT`: `VALUES` барои чанд қатор, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Дарвозаи синтаксисии `DO SELECT` дар PG 19: номавҷудии `RETURNING`, номавҷудии ҳадафи ҳалли ихтилоф, ё зиддияти тахаллуси `RETURNING WITH` — ҳамаи онҳо дар марҳилаи таҳлил `42601`-ро бармегардонанд; ҳангоми бознависии танҳо як тараф, тахаллуси возеҳе, ки бо `old`/`new`-и пешфарзии тарафи дигар зиддият дорад, низ хаторо ба вуҷуд меорад.
- `UPDATE`: таъиноти `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, манбаи пайвастронӣ, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/пешгузашта/`PROGRAM`, манбаи додаҳои суол, ва ҳамаи шаклҳои вариантҳо.

DDL ва ҳуқуқҳо:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, ва параметрҳои нишаст тавассути `SET`/`SHOW`/`RESET` муқарраршуда (масалан, `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Маҳдудиятҳои сутунҳо, маҳдудиятҳои ҷадвалҳо, калиди асосӣ/калиди хориҷӣ, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` бо `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, ва сутунҳои шиносанда.
- `INDEX` бо `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, индексҳои қисмӣ, ва усулҳои дастрасӣ (аз ҷумла синфҳои операторҳои `vector_l2_ops`, `vector_cosine_ops` ва `vector_ip_ops` барои `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (рӯйхати сутунҳо ва `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: занҷираи пайвасти, рӯйхати нашрҳо, `REFRESH`, `ENABLE`/`DISABLE`, ва вариантҳо.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Амнияти сатҳи қатор: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Мубориза ва ташхис:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` бо вариантҳои `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ва `FORMAT`, инчунин `DO $$ ... $$`.
- Фармонҳои амалӣ: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Фармонҳои PostgreSQL, ки алоҳида моделсозӣ нашудаанд (масалан, `REINDEX`), пас аз гузаштан санҷиши мувофиқати қавсҳо, бо калимаи калидӣ ва доираи амали худ ҳамчун `Stmt::Generic` нигоҳ дошта мешаванд; фармонҳои нодурусте, ки бо калима ё рақами номаълум оғоз мешаванд, ҳамчун хато рад карда мешаванд.

Протоколи репликасияи матнии walsender тавассути нуқтаи махсуси воридшавӣ таҳлил карда мешавад, ки лексикони SQL-ро канор мегузорад ва `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ва `START_REPLICATION`-ро фаро мегирад.

## Интерфейсҳо

### Нуқтаҳои воридшавӣ

- `parse`: чандин фармонеро, ки бо `;` ҷудо шудаанд, таҳлил карда, як `Parsed`-ро (бо як `AstArena` ва рӯйхати `StmtId`-ҳои сатҳи болоӣ) бармегардонад.
- `parse_with`: чандин фармонро мувофиқи `ParseOpt` таҳлил мекунад; ҳадди чуқурии рекурсияро коҳиш додан мумкин аст.
- `parse_expression`: як ифодаро таҳлил карда, arena ва як `ExprAstId`-ро бармегардонад.
- `parse_expression_with`: як ифодаро мувофиқи `ParseOpt` таҳлил мекунад.
- `parse_replication_cmd`: фармони репликасияи walsender-ро таҳлил карда, як `ReplicationCmd`-ро бармегардонад.
- `Lexer`: `Token`-ҳоро якто-якто мебарорад.
- `lookup`: Дар ҷадвали калимаҳои махсуси вақти компилатсия пурсуҷӯӣ мекунад.

### Пулҳои нодаҳо

- `AstArena`: як маҷмӯи ягонаи гиреҳҳо ва маҷмӯи пайвасти зергиреҳҳо; усулҳои `push`, `push_expr`, `push_stmt`, `push_list`-ро пешниҳод мекунад.
- `StmtId`, `ExprAstId`, `NodeId`: дастгирҳои индексии `u32`; `Span` доираи байтҳоро сабт мекунад.
- `NodeList`: доираи пайдарпайи зергиреҳҳо; `list_slice` ва `list_iter` ба тақсими хотира ниёз надоранд.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` ва `Generic`.

### Ифодаҳо

- `Expr`: истиноди сутун, литерал, параметр, амалҳои якӣ/дуӣ, предикатҳои гурӯҳи `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, табдили навъ, индекс, интихоби майдон, талаби функсия, `CASE`, массив, конструктори сатр, зерпурсиш, `EXISTS`, `COLLATE`, `AT TIME ZONE` ва `DEFAULT`.
- `TypeName`: номи муайяншуда, модификаторҳои навъ, андозаҳои массив ва `SqlType`-и пас аз таҳлил.

### Диагностика

- `Error`: категория, паём, рақами сатр, рақами сутун ва ҷойивазкунии байт; `sqlstate` қиматҳои `42601`, `54001` ё `22025`-ро бармегардонад; `to_pg_diag` маълумоти ҷойгиршавиро дар бар мегирад.
- Агар амиқии ҷойивазкунӣ аз `ParseOpt::max_depth` (қимати пешфарз 192; сифр қимати пешфарзро барқарор мекунад) зиёд шавад, паёми `stack depth limit exceeded` бармегардад.

## Дарвозаи регрессия

Санҷиши якҷоя тамоми маҷмӯаҳои санҷишии сатҳи якумро аз `tool/pg_manifest.json` боргузорӣ карда, ҳар як ифодаро дар `pg/src/test/regress/sql` якто-якто таҳлил мекунад.

Танҳо намунаҳои манфие, ки дар `expected` ҳамчун хато нишон дода шудаанд, инчунин порчаҳои fixture, ки ҳеҷ гоҳ ба сервер фиристода намешаванд (масалан, васеъкунии тағйирёбандаҳои psql (`:name`) ва фармонҳои буфери пурсиши `\p`/`\r`), сарфи назар карда мешаванд; ҳамаи ифодаҳои дигари сатҳи якум бояд муваффақона таҳлил шаванд — ҳеҷ як хато иҷозат дода намешавад.
