# anydb_parser

PostgreSQL 19 SQL алгы өлеше: бер үтешле DFA лексеры, ятыш `AstArena` һәм рекурсив түбәнәү парсеры.

Капланган өлкәләр: соравлар, DML, DDL, хокуклар, транзакцияләр, диагностика укылышлары, күп оешмалы киңәйтүләр һәм логик репликация буйрыклары, шулай ук `i8`..`u128` аралыгында киңәйтелгән бөтен сан төрләре һәм `$n` / `:name` параметрлары.

Идентификаторлар һәм литераллар мәгънә текстыннан турыдан-туры алына; ачкыч сүчләр compile-time `phf` таблицасы аша төркемләнергә. Укылыш, аңлатма һәм клаузалар төеннәре өзлексез төенләр пулында урнашкан, `StmtId`, `ExprAstId` һәм `NodeList` аша адреслана; төеннәрнең берсе дә `Box` яки башка `Vec` бүлми.

## Куллану

Соравны парсларың һәм CTE һәм күмәк операцияләрен тикшер:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Рекурсив CTE парсларың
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

DML парсларың һәм конфликт хәлләүне һәм `RETURNING`ны тикшер:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Күп каторалы VALUES, ON CONFLICT һәм RETURNING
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

Тик аңлатмаларны парсинг иткәндә `parse_expression` кулланыгыз:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Киңәйтелгән төрләр һәм аталган параметрлар
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Әмерләр каплануы

Сораулар һәм мәгълүматларны манипуляция:

- `SELECT`: `WITH [RECURSIVE]`, җыелма операцияләре, төркемнәр җыелмалары, тәрәзәләр, `ORDER BY`/`LIMIT`/`FETCH`, катора бәйләүе, `FROM` функцияләре, `WITH ORDINALITY` һәм `ROWS FROM`.
- Вектор операторлары `<->`, `<=>`, `<#>`, `<+>` гомуми оператор приоритеты белән парсинг ителә һәм максат баганаларында, `WHERE` һәм `ORDER BY`'та очрый ала.
- `INSERT`: берничә рәтле `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` синтаксис чикләүләре: `RETURNING` юклы, арбитрация объекты юклы яки `RETURNING WITH` алиас конфликты — барысы да парсинг вакытында `42601` кире кайтара; бер ян гына яңадан язылганда, икенче яндагы ташлаучы `old`/`new` алиасы белән тугры килгән ачык алиас та хата килеп чыгарга мәҗбүр.
- `UPDATE`: `SET` бәйләү, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, берләштерү чыганагы, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/юл/`PROGRAM`, сорав чыганагы, һәм барлык опция формалары.

DDL һәм хокуклар:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, һәм `org` кебек сессия параметрлары `SET`/`SHOW`/`RESET` аша.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Колонналар чикләүләре, таблицалар чикләүләре, баш/сырт ачкычлары, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` белән `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, һәм үзлек колонналары.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` белән `INDEX`, өлеш индекслары һәм иреп ысуллары, шул исәптән `hnsw`/`ivfflat` өчен `vector_l2_ops`, `vector_cosine_ops` һәм `vector_ip_ops` оператор класслары.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (колонналар исемлеге һәм `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: тоташу юлы, публикация исемлеге, `REFRESH`, `ENABLE`/`DISABLE`, һәм опцияләр.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Рәт дәрәҗәсендәге иминлек: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Идарә итү һәм диагностика:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, һәм `FORMAT` опцияләре белән `EXPLAIN`, шулай ук `DO $$ ... $$`.
- Ютиль амаллар: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL бүтүмнәренең аерым модельләштерелмәгәннәре (мәсәлән, `REINDEX`) кавышларны тигезләү тикшерүеннән узып, `Stmt::Generic` итеп үз төп сүзләрен һәм уңайлылыгын саклыйлар; танылмаган сүз яки сан белән башланган ялгыш бүтүмнәр хата итеп кире бәрелә.

Walsender тексты җыелмасы протоколы SQL лексеры өстеннән китүче аерма керү ноктасы аша парсинглана; ул `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` һәм `START_REPLICATION` ны каплый.

## Интерфейслар

### Керү нокталары

- `parse`: берничә `;` белән аерылган бүтүмнәрне парсинглый һәм `Parsed` кире кайтара (`AstArena` һәм югары дәрәҗәле `StmtId`лар исемлеге).
- `parse_with`: `ParseOpt` буенча берничә бүтүмне парсинглый; рекурсия тирәнлеге чиге киметелергә мөмкин.
- `parse_expression`: бер аңлатманы парсинглый һәм аренаны һәм `ExprAstId` кире кайтара.
- `parse_expression_with`: `ParseOpt` буенча бер аңлатманы парсинглый.
- `parse_replication_cmd`: walsender җыелмасы буйрыгын парсинглый һәм `ReplicationCmd` кире кайтара.
- `Lexer`: `Token`нарны берьюлы чыгара.
- `lookup`: компиляция вакытындагы төп сүзләр җәдвәлен сорый.

### Төгәл пуллары

- `AstArena`: бер төгәл пулы һәм түбән төгәл бәйләнеш пулы; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` индекс кулланмалары; `Span` байт аралыгын теркәли.
- `NodeList`: өзлексез түбән төгәл аралыгы; `list_slice` һәм `list_iter` бүлмәүне таләп итми.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` һәм `Generic`.

### Аңлатмалар

- `Expr`: баганаларга сылтамалар, литераллар, параметрлар, берлекле/икеле амаллар, `IS` гаиләсе предикатлары, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, чылбырлаулар, индекслар, кыр сайлау, функция чакырулары, `CASE`, массивлар, чыгана төзүчеләр, эчке аңлатмалар, `EXISTS`, `COLLATE`, `AT TIME ZONE` һәм `DEFAULT`.
- `TypeName`: тасмалы исемнәр, төр тәэсир итүчеләре, массив үлчәмнәре һәм парсингланган `SqlType`.

### Диагностика

- `Error`: категория, хәбәр, юл, багана һәм байт офст; `sqlstate` `42601`, `54001` яки `22025` кире кайтара; `to_pg_diag` онлайн позицияне үз эченә ала.
- Әгәр өрелү тирәнлеге `ParseOpt::max_depth` тан (баштагысы 192; нуль кыйммәте баштагыны торгыза) артса, `stack depth limit exceeded` кире кайтара.

## Регрессия капкасы

Интеграция тестлары `tool/pg_manifest.json` файлыннан барлык Tier-1 җыентларын йөкли һәм `pg/src/test/regress/sql` эчендәге һәр белгеләмәне аерым торкәй.

Бары тик `expected` файлында хата итеп билгеләнгән тискәре мисаллар һәм серверга җибәрелми торган фикстур фрагментлары — мәсәлән, psql үзгәрүчән киңәйтүләре (`:name`) һәм `\p`/`\r` сорыу-буфер командалары — үткәрелә; калган барлык Tier-1 белгеләмәләре нөл хата белән торкилыр тиеш.
