# anydb_parser

Интерфейси SQL-и PostgreSQL 19: DFA-лексер барои як гузар, `AstArena`-и ҳамвор ва таҳлилгари коҳиши рекурсивӣ.

Пӯшонидани запросҳо, DML, DDL, иҷозатҳо, транзаксияҳо, фармонҳои ташхисӣ, васеъкунии бисёрмуштариӣ ва фармонҳои репликасияи мантиқӣ; инчунин навъҳои тавсеаёфтаи бутунҳои `i8`..`u128` ва параметрҳои `$n` ва `:name`.

Идентификаторҳо ва литералҳо мустақиман аз коди манбаъ оварда шуда, калимаҳои калидӣ бо ёрии ҷадвали `phf`-и давраи тарҷума тасниф мешаванд; гиреҳҳои фармонҳо, ифодаҳо ва бахшҳо дар ҳовзаи пайдарпайи гиреҳҳо ҷойгир шуда, бо `StmtId`, `ExprAstId` ва `NodeList` суроға мегарданд; як гиреҳ на `Box` ва на `Vec`-и даруниро ба вуҷуд намеорад.

## Истифода

Таҳлили запрос ва санҷиши CTE ва амалҳои маҷмӯавӣ:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Таҳлили CTE-и рекурсивӣ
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

Ҳангоми танҳо таҳлили ифодаҳо аз `parse_expression` истифода баред:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Навъҳои тавсеаёфта ва параметрҳои номгузорӣ
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Пӯшонидани фармонҳо

Запросҳо ва амалҳои додаҳо:

- `SELECT`: `WITH [RECURSIVE]`, амалҳои маҷмӯавӣ, маҷмӯаҳои гурӯҳбандӣ, тирезаҳо, `ORDER BY`/`LIMIT`/`FETCH`, қулфи сатрҳо, функсияҳо дар `FROM`, `WITH ORDINALITY` ва `ROWS FROM`.
- Операторҳои вектории `<->`, `<=>`, `<#>`, `<+>` мувофиқи устувории операторҳои умумӣ таҳлил шуда, барои сутунҳои ҳадаф, `WHERE` ва `ORDER BY` истифода мешаванд.
- `INSERT`: `VALUES`-и бисёрсатрӣ, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Маҳдудияти синтаксиси `DO SELECT` дар PG 19: номавҷудияти `RETURNING`, номавҷудияти ҳадафи ҳалли ихтилоф ё зиддияти алиасҳо дар `RETURNING WITH` ҳама дар давраи таҳлил `42601`-ро бармегардонанд; ҳангоми тағйир додани танҳо як тараф, якхела шудани алиаси ошкор бо `old`/`new`-и пешфарзи тарафи дигар низ хато медиҳад.
- `UPDATE`: таъиноти `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, пайвасткунии манбаъ, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/масир/`PROGRAM`, манбаи запрос ва ҳамаи шаклҳои вариантҳо.

DDL ва иҷозатҳо:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, инчунин параметрҳои нишасти `tenant` ва ғайра барои `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Маҳдудиятҳои сутунӣ, маҳдудиятҳои ҷадвалӣ, калидҳои асосӣ ва хориҷӣ, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` бо `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` ва сутунҳои идентификаторӣ.
- Барои `INDEX` — `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, индексҳои қисмӣ ва усулҳои дастрасӣ, аз ҷумла синфҳои операторҳои `hnsw`/`ivfflat` бо `vector_l2_ops`, `vector_cosine_ops` ва `vector_ip_ops`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (бо рӯйхати сутунҳо ва `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: занҷири пайвастшавӣ, рӯйхати нашрҳо, `REFRESH`, `ENABLE`/`DISABLE` ва вариантҳо.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Бехатарии сатҳи сатр: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Контрол ва ташхис:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Барои `EXPLAIN` — вариантҳои `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ва `FORMAT`, инчунин `DO $$ ... $$`.
- Фармонҳои утилитавии сохторӣ: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Дастурҳои PostgreSQL, ки як-як моделсозӣ нашудаанд (масалан, `REINDEX`), пас аз тасдиқони санҷиши ҷуфтшавии қавсҳо калимаҳои калидӣ ва доираи онҳоро дар `Stmt::Generic` нигоҳ медоранд; дастурҳои нодуруст бо калимаҳои ношинос ё рақам дар аввал бевосита хатогӣ медиҳанд.

Протоколи навиштани матнии walsender аз нуқтаи вуруди алоҳида таҳлил мешавад ва лексери SQL-ро нагузашта, `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ва `START_REPLICATION`-ро фаро мегирад.

## Интерфейс

### Нуқтаи вуруд

- `parse`: чанд дастуреро, ки бо `;` ҷудо шудаанд, таҳлил карда, `Parsed`-ро бармегардонад (`AstArena` ва рӯйхати `StmtId`-ҳои сатри болоӣ).
- `parse_with`: чанд дастурро мувофиқи `ParseOpt` таҳлил карда, ҳадди болоии умқи рекурсияро хурд кардан мумкин аст.
- `parse_expression`: як ифодаро таҳлил карда, arena ва `ExprAstId`-ро бармегардонад.
- `parse_expression_with`: як ифодаро мувофиқи `ParseOpt` таҳлил мекунад.
- `parse_replication_cmd`: як фармони репликасионии walsender-ро таҳлил карда, `ReplicationCmd`-ро бармегардонад.
- `Lexer`: як-як `Token`-ҳоро истеҳсол мекунад.
- `lookup`: аз ҷадвали калимаҳои калидии давраи компилятсия меҷӯяд.

### Хазинаи гиреҳҳо

- `AstArena`: як хазинаи ягонаи гиреҳҳо ва хазинаи пайвасткуниҳои гиреҳҳои зерӣ; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: дастакҳои индексии `u32`; `Span` доираи байтҳоро сабт мекунад.
- `NodeList`: доираи пайдарпайи гиреҳҳои зерӣ; `list_slice` ва `list_iter` ба тақсимоти хотира ниёз надоранд.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` ва `Generic`.

### Ифодаҳо

- `Expr`: истинод ба сутун, литерал, параметр, амалҳои якҷоя/дуҷоя, предикатҳои силсилаи `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, табдили маҷбурии навъ, индекс, интихоби майдон, баррасии функсия, `CASE`, массив, сохтори сатр, зерпурсиш, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: номи муайяншуда, тавсифгари навъ, андозаи массив ва `SqlType`-и пас аз таҳлил.

### Ташхис

- `Error`: категория, паём, сатр, сутун ва ҷойивазкунии байт; `sqlstate` қиматҳои `42601`, `54001` ё `22025`-ро бармегардонад, `to_pg_diag` ҷойгиршавии хаттиро ҳамроҳ мекунад.
- Агар умқи қабатбандӣ аз `ParseOpt::max_depth` (дар ҳолати пешфарз 192, қимати сифр пешфарзро барқарор мекунад) зиёд шавад, паёми `stack depth limit exceeded` бармегардад.

## Санҷиши баргашт

Санҷиши якҷоя тамоми маҷмӯаҳои Tier-1-ро аз `tool/pg_manifest.json` мехонад ва дастурҳои `pg/src/test/regress/sql`-ро як-як таҳлил мекунад.

Танҳо мисолҳои манфие, ки дар `expected` ҳамчун хато нишон дода шудаанд, инчунин қитъаҳои санҷишӣ, ки ба сервер фиристода намешаванд — васеъкунии тағйирёбандаҳои psql (`:name`) ва буферҳои пурсиши `\p`/`\r` — сарфи назар карда мешаванд; ҳамаи дастурҳои боқимондаи Tier-1 бояд бе ягон нокомии таҳлил иҷро шаванд.
