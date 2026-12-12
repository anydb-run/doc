# anydb_parser

PostgreSQL 19 SQL фронт-энды: бер тапкыр сканерлаулы DFA лексик анализаторы, яссы `AstArena` һәм рекурсив төшү алымлы парсер.

Сорауларны, DML, DDL, хокукларны, транзакцияләрне, диагностика белдерүләрен, күп кулланучылы киңәйтмәләрне һәм логик күчерү командаларын каплый; шулай ук `i8`..`u128` киңәйтелгән бөтен сан типларын, `$n` һәм `:name` параметрларын тәкъдим итә.

Идентификаторлар белән литераллар турыдан-туры чыганак кодтан алына, ачкыч сүзләр исә компиляция вакытындагы `phf` таблицасы ярдәмендә төркемләнә; белдерүләр, аңлатмалар һәм өлешләр төеннәре өзлексез төеннәр пулында саклана һәм `StmtId`, `ExprAstId` белән `NodeList` ярдәмендә адреслана, бер төен дә `Box` яки эчтә эчкә кергән `Vec` барлыкка китерми.

## Куллану

Сорауны парсерлау һәм CTE белән күмәкләштерү гамәлләрен тикшерү:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Рекурсив CTE-ны парсерлау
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

DML-ны парсерлау һәм каршылыкларны хәл итүне, шулай ук `RETURNING`-ны тикшерү:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Берничә юллы VALUES, ON CONFLICT һәм RETURNING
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

Тик аңлатмаларны парсерлаганда `parse_expression` кулланыла:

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

## Белдерүләрне каплау

Сораулар һәм мәгълүматлар белән эш итү:

- `SELECT`: `WITH [RECURSIVE]`, күмәкләштерү гамәлләре, төркемләү җыелмалары, тәрәзәләр, `ORDER BY`/`LIMIT`/`FETCH`, юл бикләүләре, `FROM` функцияләре, `WITH ORDINALITY` һәм `ROWS FROM`.
- Вектор операторлары `<->`, `<=>`, `<#>`, `<+>` гомуми операторлар өстенлеге буенча парсерлана һәм нәтиҗә баганаларында, `WHERE` белән `ORDER BY`-да кулланылырга мөмкин.
- `INSERT`: берничә юллы `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` синтаксисының кереш тикшерүе: `RETURNING` булмаганда, хәл итү максаты булмаганда яки `RETURNING WITH` кушаматлары каршы килгәндә, парсерлау этабында `42601` хатасы кайтарыла; бер якны гына үзгәрткәндә дә, ачык кушаматның икенче якның стандарт `old`/`new` исемнәре белән кабатлануы хата булып санала.
- `UPDATE`: `SET` куелмалары, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, чыганакны тоташтыру, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/юл/`PROGRAM`, сорау чыганаклары һәм барлык опция формалары.

DDL һәм хокуклар:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, шулай ук `SET`/`SHOW`/`RESET` белән `tenant` кебек сессия параметрлары.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Багана чикләүләре, таблица чикләүләре, төп һәм чит ачкычлар, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` өчен `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, идентификатор баганалары.
- `INDEX` өчен `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, өлешле индекслар һәм керү ысуллары, шул исәптән `hnsw`/`ivfflat` өчен `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` оператор класслары.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (баганалар исемлеге һәм `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: тоташу юлламасы, публикацияләр исемлеге, `REFRESH`, `ENABLE`/`DISABLE` һәм опцияләр.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Юл дәрәҗәсендәге иминлек: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Контроль һәм диагностика:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` өчен `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` һәм `FORMAT` опцияләре, шулай ук `DO $$ ... $$`.
- Структуралы корал белдерүләре: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Берәмләп модельләштерелмәгән PostgreSQL белешмәләре (мәсәлән, `REINDEX`) җәяләр парлылыгын тикшерүдән уңышлы үткәч, `Stmt::Generic` рәвешендә ачкыч сүзләрне һәм диапазонны саклый; билгесез сүзләр яки сан белән башланган ярамас белешмәләр турыдан-туры хата бирә.

walsender күчермә текст протоколы аерым керү ноктасы аша аңлаштырыла, SQL сүз аергычы аша үтми; ул `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` һәм `START_REPLICATION` белешмәләрен каплап яза.

## Интерфейс

### Керү нокталары

- `parse`: `;` белән аерылган берничә белешмәне аңлаштыра, `Parsed` (`AstArena` һәм иң өске дәрәҗәдәге `StmtId` исемлеге) кайтара.
- `parse_with`: `ParseOpt` буенча берничә белешмәне аңлаштыра, рекурсия тирәнлеге өстенче чиген көйләргә мөмкин.
- `parse_expression`: бер генә экспрессияне аңлаштыра, arena һәм `ExprAstId` кайтара.
- `parse_expression_with`: `ParseOpt` буенча бер генә экспрессияне аңлаштыра.
- `parse_replication_cmd`: бер walsender күчермә командасын аңлаштыра, `ReplicationCmd` кайтара.
- `Lexer`: берәм-берәм `Token` чыгара.
- `lookup`: компиляция вакытындагы ачкыч сүзләр таблицасыннан мәгълүмат эзли.

### Төеннәр пулы

- `AstArena`: бер төен пулы һәм ас төеннәр сылтамалары пулы; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` индекслы хэндллар; `Span` байтлар диапазонын терки.
- `NodeList`: өзлексез ас төеннәр диапазоны; `list_slice` һәм `list_iter` өчен бүлеп бирү кирәкми.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` һәм `Generic`.

### Экспрессияләр

- `Expr`: багана сылтамасы, литерал, параметр, берле/икеле операцияләр, `IS` сериясендәге предикатлар, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, көчле типлау, индекс, өлкәне сайлау, функция чакыруы, `CASE`, массив, юл төзү, ас-сорав, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: квалификацияләнгән исем, тип модификаторлары, массив үлчәмнәре һәм аңлаштырылганнан соңгы `SqlType`.

### Диагностика

- `Error`: категория, хәбәр, юл, багана һәм байт тайпылышы; `sqlstate` `42601`, `54001` яки `22025` кайтара, `to_pg_diag` исә чыганма координаталарын өсти.
- Үстермә тирәнлеге `ParseOpt::max_depth` (көнүмешкә 192, нуль кыйммәт көнүмешкә кире кайтара) чиге арттырылса, `stack depth limit exceeded` ҡайтарыла.

## Регресс контроль ишеге

Интеграцион тестлар `tool/pg_manifest.json` файлындағы бөтә Tier-1 комплекттарын уҡый, `pg/src/test/regress/sql` каталогындағы буйрыҡтарҙы берәрләп анализлай.

Бары тик `expected` билдәһе хата тип билдәләнгән тискәре осраҡтарҙы, шулай уҡ psql үҙгәрмәләрен асыу (`:name`) һәм `\p`/`\r` сорау буферы кеүек серверға ебәрелмәгән фикстура өлөштәрен генә үткәреп китерә; ҡалған бөтә Tier-1 буйрыҡтарҙа анализ хаталары — ноль.
