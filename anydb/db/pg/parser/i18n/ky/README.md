# anydb_parser

PostgreSQL 19 SQL фронтенди: бир өтүүчү DFA лексикалык талдоочусу, жалпак `AstArena` жана рекурсивдүү түшүүчү парсер.

Суроолор, DML, DDL, укуктар, транзакциялар, диагностикалык буйруктар, көп уюмдуу кеңейтүүлөр жана логикалык репликация командаларын камтыйт; `i8`ден `u128`ге чейинки кеңейтилген бүтүн сан түрлөрүн жана `$n` / `:name` параметрлерин колдойт.

Идентификаторлор жана литералдар түздөн-түз булак коддон карыз алынат; ачкыч сөздөр компиляция учурундагы `phf` таблицасы аркылуу классификацияланат. Буйруктардын, туюнтмалардын жана бөлүктөрдүн түйүндөрү үзгүлтүксүз түйүн пулунда ж

## Колдонуу

Суроолорду чечмелеп, CTE жана топтомдук амалдарды текшерүү:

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

DMLни чечмелеп, кагылышууну иштетүүнү жана `RETURNING`ди текшерүү:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Көп саптуу VALUES, ON CONFLICT жана RETURNING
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

Өтмүр гана чечмелегенде `parse_expression` колдонуу:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Кеңейтилген типтер жана аталган параметрлер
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

- `SELECT`: `WITH [RECURSIVE]`, топтомдук амалдар, топтомдук жыйынтыктар, терезелер, `ORDER BY`/`LIMIT`/`FETCH`, сап блокировкасы, `FROM` функциялары, `WITH ORDINALITY` жана `ROWS FROM`.
- Вектордук операторлор `<->`, `<=>`, `<#>`, `<+>` жалпы оператор басымдуулугу боюнча чечмеленет, максат жылдарында, `WHERE` жана `ORDER BY` ичинде колдонулушу мүмкүн.
- `INSERT`: көп саптама `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` синтаксис дарбазасы: `RETURNING` жок болсо, арбитраж максаты жок болсо, же `RETURNING WITH` алиас кагылышуусу болсо, чечмелөө фазасында `42601` кайтарылат; бир жактын гана жазылышында, экинчи жактын боштондуктуу `old`/`new` менен кагылышкан так алиас да катага алып келет.
- `UPDATE`: `SET` ыйгарылышы, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, кошуу булагы, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/жол/`PROGRAM`, суроо маалымат булагы жана бардык опция формалары.

DDL жана жетимдиктер:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, ошондой эле `SET`/`SHOW`/`RESET` аркылуу коюлган сессия параметрлери (м
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Бага чектөөлөр, таблица чектөөлөрү, негизги/сырткы ачкычтар, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` белгиси бар `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, ошондой эле аныктайгыч багалар.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` белгилери бар `INDEX`, бөлүкчөлүү индекстер, ошондой эле кирүү ыкмалары (`hnsw`/`ivfflat` үчүн `vector_l2_ops`, `vector_cosine_ops` жана `vector_ip_ops` оператордук классдарын кошкондо).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (бага тизмеси жана `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: байланыш түтүнү, жарыялоо тизмеси, `REFRESH`, `ENABLE`/`DISABLE`, ошондой эле опциялар.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Саптама деңгээлдеги коопсуздук: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Башкаруу жана диагностика:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` жана `FORMAT` опциялары бар `EXPLAIN`, ошондой эле `DO $$ ... $$`.
- Пайдалуу айкалымдар: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Жекече моделдештилбеген PostgreSQL айкалымдары (мисалы, `REINDEX`) кашаа дал келиш текшерүүсүнө өткөндөн кийин, өзүнүн ачкыч сөзү жана арагысы менен `Stmt::Generic` катары сакталат; белгисиз сөз же сан менен башталган жараксыз айкалымдар ката катары четтетилет.

walsender тексттик репликация протоколу SQL лексикалык талдоочуну айланып өткөн арнаоу кирүү чекити аркылуу талданат; ал `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` жана `START_REPLICATION` буйруктарын камтыйт.

## Интерфейстер

### Кирүү чекиттери

- `parse`: `;` аркылуу бөлүнгөн бир нече айкалымды талдап, `AstArena` жана жогорку деңгээлдеги `StmtId` тизмесин камтыган `Parsed` кайтарат.
- `parse_with`: `ParseOpt` боюнча бир нече айкалымды талдайт; рекурсия тереңдигинин чегин азайтууга мүмкүндүк берет.
- `parse_expression`: бир гана туюнтманы талдап, arena жана `ExprAstId` кайтарат.
- `parse_expression_with`: `ParseOpt` боюнча бир гана туюнтманы талдайт.
- `parse_replication_cmd`: walsender репликация буйрутмасын чечмелейт жана `ReplicationCmd` кайтарат.
- `Lexer`: `Token` дончо-дончо чыгарат.
- `lookup`: Компилация учурундагы ачкыч сөздөрдүн таблицасынан издөө жүргүзөт.

### Түндөрдүн пулдары

- `AstArena`: жалгыз түйүн пулу жана бала түйүн шилтемелеринин пулу; `push`, `push_expr`, `push_stmt`, `push_list` ыкмаларын камсыздойт.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` индекс колдоочулары; `Span` байт аралыгын каттайт.
- `NodeList`: түтөн бала түйүн аралыгы; `list_slice` жана `list_iter` эс тутуму бөлүштүрүү талап кылбайт.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` жана `Generic`.

### Өлчөмдөр

- `Expr`: колонкага шилтеме, литерал, параметр, бир/эки термдүү операция, `IS` үй-бүлөлүүк предикаттар, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, тип которуу, индекс, талаа тандоо, функция чакыруу, `CASE`, массив, сап конструктору, кошума суроо, `EXISTS`, `COLLATE`, `AT TIME ZONE` жана `DEFAULT`.
- `TypeName`: чектелген ат, тип модификаторлору, массив өлчөмдүүлүгү жана чечмеленген `SqlType`.

### Диагностика

- `Error`: класс, билдирүү, сап номери, колонка номери жана байт ыдырышы; `sqlstate` `42601`, `54001` же `22025` кайтарат; `to_pg_diag` жайгашуу маалыматын камтыйт.
- Кабылуу тереңдиги `ParseOpt::max_depth` (болжолдуу мааниси 192; нөл мааниси болжолдууну калыбына келтирет) ашканда, `stack depth limit exceeded` кайтарылат.

## Регрессиялык бөгөт

Интеграциялык тесттер `tool/pg_manifest.json` дан бардык биринчи деңгээлдик тест киттерин жүктөп, `pg/src/test/regress/sql` дегендеги ар бир тилкенди бөлүп чечмелейт.

`expected` деги ката деп белгиленген терс мисалдарды жана эч качан серверге жиберилбей турган fixture бөлүкчөлөрүн (мисалы, psql өзгөрмө кеңейтүүсү (`:name`) жана `\p`/`\r` суроо буфер буйруктары) гана өткөрүп жөнөтөт; калган бардык биринчи деңгээлдик тилкелер чечмелөөдөн өтүшү керек, нөл кетчирөө менен.
