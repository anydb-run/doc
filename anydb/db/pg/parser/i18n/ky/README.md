# anydb_parser

PostgreSQL 19 SQL фронтенд: бир өтмөлүү DFA лексер, жалпак `AstArena` жана рекурсивдүү түшүү парсер.

Суроолорду, DML, DDL, укуктарды, транзакцияларды, диагностикалык буйруктарды, көп уюмдук кеңейтүүлөрдү жана логикалык репликация буйруктарын камтыйт; `i8`..`u128` аралыгындагы кеңейтилген бүтүн сан түрлөрү жана `$n` / `:name` параметрлери менен.

Атаймалар жана константтар түз булак кодунан алынат; ачкыч сөздөр компиляция учурундагы `phf` таблицасы аркылуу классификацияланат. Буйрук, туюнтма жана шарт түйүндөрү `StmtId`, `ExprAstId` жана `NodeList` менен даректелген үзгүлтүксүз түйүн пулу жайгашкан; ар бир түйүн жеке `Box` же ички `Vec` бөлбөйт.

## Колдонуу

Суроону парсингдөө жана CTE жана көптүк операцияларын карап көрүү:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Рекурсивдүү CTE парсингдөө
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

DML парсингдөө жана конфликт башкаруу менен `RETURNING`ди карап көрүү:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Көп катарлуу VALUES, ON CONFLICT жана RETURNING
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

Туюнтмаларды гана парсингдөөдө `parse_expression` колдонуңуз:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Кеңейтилген түрлөр жана аталган параметрлер
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Буйруктарды камтылуу

Суроолор жана маалыматтарды иштетүү:

- `SELECT`: `WITH [RECURSIVE]`, көптүк операциялары, топтоо көптүктөрү, терезелер, `ORDER BY`/`LIMIT`/`FETCH`, катарларды блоктоо, `FROM` функциялары, `WITH ORDINALITY` жана `ROWS FROM`.
- Вектордук операторлор `<->`, `<=>`, `<#>`, `<+>` жалпы оператор өңкөрлүгү менен парсингденет жана максаттуу багандарда, `WHERE` жана `ORDER BY` блокторунда колдонулушу мүмкүн.
- `INSERT`: көп саптама `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` синтаксис контролдуу: жок болгон `RETURNING`, жок болгон арбитраж объекти же `RETURNING WITH` алиас тирөөсү баары парсинг учурунда `42601` катасын кайтарат; эгер бир жак гана жазып чыгылса, экинчи жактагы жок дегендеги `old`/`new` алиас менен соошушкан ачык алиас дагы катаны чыгарат.
- `UPDATE`: `SET` ыйгарылышы, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, кошуу булагы, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/жол/`PROGRAM`, сурам булагы жана бардык опция формалары.

DDL жана жетимдиктер:

- `CREATE/ALTER/DROP ORG`, `USE ORG` жана `SET`/`SHOW`/`RESET` аркылуу `org` сыяктуу сессия параметрлери.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Бөлүк чектөөлөрү, таблицанын чектөөлөрү, башкы/сырткы ачкычтар, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` менен `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` жана идентификациялык бөлүктөр.
- `INDEX` менен `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, жалык индекстер жана доступ ыкмалары, ошондой эле `hnsw`/`ivfflat` үчүн `vector_l2_ops`, `vector_cosine_ops` жана `vector_ip_ops` оператор класстары.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (бөлүк тизмеси жана `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: байланыш тизмеги, публикация тизмеси, `REFRESH`, `ENABLE`/`DISABLE` жана опциялар.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Саптама деңгээлдеги коопсуздук: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Башкаруу жана диагностика:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` менен `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` жана `FORMAT` опциялары, ошондой эле `DO $$ ... $$`.
- Утилита буйруктар: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL аныктамалары жеке моделдештирилбегенде (мисалы, `REINDEX`), скоббалардын дал келишин текшерүүдөн өткөндөн кийин алар ачкыч сөздөрүн жана колдонуу аятын `Stmt::Generic` түрүндө сактайт; белгисиз сөз же сан менен башталган жараксыз аныктамалар ката катары четке кагылат.

walsender текст репликация протоколу SQL лексерин эске албаган арналуу кириш чекити аркылуу талданат; бул `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` жана `START_REPLICATION` буйруктарын камтыйт.

## Интерфейстер

### Кириш чекиттери

- `parse`: Бир нече `;`-бөлүнгөн аныктамаларды талдап, `Parsed` (аны `AstArena` жана жогорку деңгээлдүү `StmtId` тизмеси) кайтарат.
- `parse_with`: `ParseOpt` боюнча бир нече аныктаманы талдайт; рекурсия тереңдигинин чектесин төмөндөтүүгө болот.
- `parse_expression`: Бир өлчөмдү талдап, арена жана `ExprAstId` кайтарат.
- `parse_expression_with`: `ParseOpt` боюнча бир өлчөмдү талдайт.
- `parse_replication_cmd`: walsender репликация буйругун талдап, `ReplicationCmd` кайтарат.
- `Lexer`: `Token`дорду бирден чыгарат.
- `lookup`: Компилация учурундагы ачкыч сөздөрдүн таблицасынан издөө жүргүзөт.

### Түндөрдүн пулдары

- `AstArena`: Бир түн пулу жана кичине түндөрдүн байланыш пулу; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` индекси дескрипторлор; `Span` байт аралыгын каттайт.
- `NodeList`: Үзгүлтүксүз кичине түн аралыгы; `list_slice` жана `list_iter` жаңы бөлүштүрүүнү талап кылбайт.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` жана `Generic`.

### Өлчөмдөр

- `Expr`: Тилкелерге сылтамалар, литералдар, параметрлер, бирдик/экилик операциялар, `IS`-тууга таандык предикаттар, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, тип айлануулар, индекстер, талаа тандалуусу, функция чакыруулары, `CASE`, массивдер, жогорко конструкторлор, тилке суроолор, `EXISTS`, `COLLATE`, `AT TIME ZONE` жана `DEFAULT`.
- `TypeName`: Толук аталыштар, тип модификаторлору, массив өлчөмдөрү жана талданган `SqlType`.

### Диагностика

- `Error`: Категория, билдирүү, сап, тилке жана байт жылышы; `sqlstate` `42601`, `54001` же `22025` кайтарат; `to_pg_diag` тексттеги жайгашууну камтыйт.
- Ичмелүүлүк тереңдиги `ParseOpt::max_depth` (түпмөтү 192; нөлдүк маани түпмөттү калыбына келтирет) чектен ашса, `stack depth limit exceeded` кайтарат.

## Регрессия капкасы

Интеграциялык тесттер `tool/pg_manifest.json` файлынан Tier-1 баары тизмектерди жүктөп, `pg/src/test/regress/sql` файлындагы ар бир түйүнтүмдү өзүнчө парсингдейт.

`expected` ичинде ката катары белгиленген терс мисалдар жана серверге эч качан жөнөтүлбөгөн фикстура фрагменттери—мисалы, psql өзгөртмөлөрүнүн кеңейтүүлөрү (`:name`) жана `\p`/`\r` суроо-буфер буйруктары—өткөрүлүп жиберилет; калган баары Tier-1 түйүнтүмдөр нөл катасы менен парсингдеш керек.
