# anydb_parser

PostgreSQL 19 SQL алгы өлеше: бер үтешле DFA лексик анализаторы, яссы `AstArena` һәм рекурсив төшүле парсер.

Сорауларны, DML, DDL, хокуклар, транзакцияләр, диагностика белдерүләре, күп оешмалы киңәйтмәләр һәм логик репликация командаларын колачлый; `i8`-дән `u128`-гә кадәр киңәйтелгән бөтен сан типларын, шулай ук `$n` / `:name` параметрларын хуплый.

Идентификаторлар һәм литераллар турыдан-туры чыганак кодтан алына; ачкыч сүзләр компиляция вакытындагы `phf` таблицасы аша төркемләнә. Белдерү, экспрессия һәм клауз төеннәре бердәм өзлексез төеннәр пулында урнаша һәм `StmtId`, `ExprAstId` белән `NodeList` аша адреслана; аерым төеннәргә `Box` яки эчкә кергән `Vec` бүленми.

## Куллану

Сорауны парсерлау һәм CTE һәм җыелма операцияләрне тикшерү:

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

DML-ны парсерлау һәм каршылыкларны эшкәртүне һәм `RETURNING`-ны тикшерү:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Күп юллы VALUES, ON CONFLICT һәм RETURNING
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

Экспрессияләрне генә парсерлаганда `parse_expression` кулланыла:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Киңәйтелгән типлар һәм исемле параметрлар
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

- `SELECT`: `WITH [RECURSIVE]`, җыелма операцияләре, төркемләү җыелмалары, тәрәзәләр, `ORDER BY`/`LIMIT`/`FETCH`, юлларны бикләү, `FROM` функцияләре, `WITH ORDINALITY` һәм `ROWS FROM`.
- Вектор операторлары `<->`, `<=`, `<#>`, `<+>` гомуми операторлар өстенлеге буенча парсерлана һәм максат баганаларында, `WHERE` һәм `ORDER BY` эчендә очрый ала.
- `INSERT`: берничә рәтле `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` синтаксик капкасы: `RETURNING` юк, хәл итүче максат юк яки `RETURNING WITH` псевдонимы каршы килү очрагында барысы да парсерлау этабында `42601` кайтара; бер ягы гына яңартылганда, икенче якның стандарт `old`/`new` белән каршы килгән ачык псевдоним да хата китереп чыгара.
- `UPDATE`: `SET` бәйләү, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, берләштерү чыганагы, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/юл/`PROGRAM`, сорау мәгълүмат чыганагы һәм барлык опция формалары.

DDL һәм хокуклар:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, шулай ук `SET`/`SHOW`/`RESET` аша көйләнә торган сессия параметрлары (мәсәлән, `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Баганалар чикләүләре, таблицалар чикләүләре, төп/чит ачкычлар, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` белән `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, шулай ук идентификация баганалары.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` белән `INDEX`, өлешчә индекслар һәм керү ысуллары (шул исәптән `hnsw`/`ivfflat` өчен `vector_l2_ops`, `vector_cosine_ops` һәм `vector_ip_ops` оператор сыйныфлары).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (баганалар исемлеге һәм `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: тоташу юлтамасы, публикацияләр исемлеге, `REFRESH`, `ENABLE`/`DISABLE` һәм опцияләр.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Рәт дәрәҗәсендәге иминлек: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Идарә итү һәм диагностика:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` һәм `FORMAT` опцияләре белән `EXPLAIN`, шулай ук `DO $$ ... $$`.
- Файдалы белдерүләр: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Аерым модельләштерелмәгән PostgreSQL белдерүләре (мәсәлән, `REINDEX`) җәяләр туры килешен тикшергәннән соң, үзләренең ачкыч сүзләре һәм колачлары белән `Stmt::Generic` булып саклана; билгесез сүз яки саннан башланган яраксыз белдерүләр хата буларак кире кагыла.

walsender текст репликация протоколы махсус керү ноктасы аша парсерлана; ул SQL лексик анализаторын урап үтә һәм `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` һәм `START_REPLICATION` командаларын колачлый.

## Интерфейслар

### Керү нокталары

- `parse`: `;` белән аерылган берничә белдерүне парсерлый һәм `Parsed` кайтара (эчендә `AstArena` һәм иң югары дәрәҗәдәге `StmtId` исемлеге).
- `parse_with`: `ParseOpt` нигезендә берничә белдерүне парсерлый; рекурсия тирәнлеге чикләвен киметергә мөмкин.
- `parse_expression`: бер экспрессияне парсерлый, arena һәм `ExprAstId` кайтара.
- `parse_expression_with`: `ParseOpt` нигезендә бер экспрессияне парсерлый.
- `parse_replication_cmd`: walsender репликация командасын парсерлый һәм `ReplicationCmd` кайтара.
- `Lexer`: `Token` объектларын берәм-берәм чыгара.
- `lookup`: компиляция вакытындагы төп сүзләр җәдвәлен сорый.

### Төгәл пуллары

- `AstArena`: бердәм төеннәр пулы һәм аскөеннәр сылтамалары пулы; `push`, `push_expr`, `push_stmt`, `push_list` ысулларын тәкъдим итә.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` индекс хэндллары; `Span` байт диапазонын терки.
- `NodeList`: аскөеннәрнең өзлексез диапазоны; `list_slice` һәм `list_iter` хәтер бүленүен таләп итми.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` һәм `Generic`.

### Аңлатмалар

- `Expr`: багана сылтамасы, литераллар, параметрлар, берәрле/икеәрле гамәлләр, `IS` гаиләсендәге предикатлар, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, типны алмаштыру, индекс, кырны сайлау, функцияләргә чакыру, `CASE`, массивлар, юл конструкторы, эчке соравлар, `EXISTS`, `COLLATE`, `AT TIME ZONE` һәм `DEFAULT`.
- `TypeName`: чикләнгән исемнәр, тип модификаторлары, массив үлчәмнәре һәм анализлаганнан соңгы `SqlType`.

### Диагностика

- `Error`: категория, хәбәр, юл номеры, багана номеры һәм байт тайпылышы; `sqlstate` `42601`, `54001` яки `22025` кайтара; `to_pg_diag` урын турындагы мәгълүматны үз эченә ала.
- Эчтән эчкә тирәнлек `ParseOpt::max_depth`тан (башлангыч кыйммәт 192; нуль кыйммәт башлангычны калдара) артып китсә, `stack depth limit exceeded` кайтарыла.

## Регресс тоткарлау

Интеграция сынавы `tool/pg_manifest.json` дан беренче дәрәҗәдәге барлык сынау җыелмаларын йөкли һәм `pg/src/test/regress/sql` эчендәге һәр соравны аерым-аерым анализлый.

`expected` эчендә хата дип билгеләнгән тискәре мисалларны һәм серверга беркайчан да җибәрелмәячәк fixture фрагментларын (мәсәлән, psql үзгәрмәсен киңәйтү (`:name`) һәм `\p`/`\r` сорав буферы командаларын) гына үткәреп җибәрә; калган беренче дәрәҗәдәге барлык соравлар да анализтан узырга тиеш, хатасыз.
