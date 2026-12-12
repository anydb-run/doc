# anydb_parser

PostgreSQL 19 SQL фронтенди: бир жолку сканерлөөчү DFA лексикалык талдоочусу, жалпак `AstArena` жана рекурсивдүү түшүүчү парсер.

Суроолорду, DML, DDL, укуктарды, транзакцияларды, диагностикалык буйруктарды, көп кардарлуу кеңейтүүлөрдү жана логикалык репликация командаларын камтыйт; ошондой эле `i8`..`u128` кеңейтилген бүтүн сан түрлөрүн, `$n` жана `:name` параметрлерин сунуштайт.

Идентификаторлор жана литералдар түз эле булак коддон алынат, ачкыч сөздөр болсо компиляция учурундагы `phf` таблицасы аркылуу классификацияланат; буйруктардын, туюнтмалардын жана сүйлөмдөрдүн түйүндөрү үзгүлтүксүз түйүн пулунда сакталып, `StmtId`, `ExprAstId` жана `NodeList` аркылуу дарегиленет, бир түйүн да `Box` же ички `Vec` түзбөйт.

## Колдонуу

Суроону талдап, CTE жана топтук операцияларды текшерүү:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Рекурсивдүү CTEни талдоо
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

DMLни талдап, кагылышууну чечүүнү жана `RETURNING`ди текшерүү:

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

Тек туюнтмаларды гана талдоодо `parse_expression` колдонулат:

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

## Буйруктардын камтылышы

Суроолор жана маалыматтарды иштетүү:

- `SELECT`: `WITH [RECURSIVE]`, топтук операциялар, топтоштуруу топтомдору, терезелер, `ORDER BY`/`LIMIT`/`FETCH`, саптык кулпулоо, `FROM` функциялары, `WITH ORDINALITY` жана `ROWS FROM`.
- Вектордук операторлор `<->`, `<=>`, `<#>`, `<+>` жалпы операторлордун артыкчылык эрежелери боюнча талданып, максаттуу баганаларда, `WHERE` жана `ORDER BY` бөлүктөрүндө колдонулушу мүмкүн.
- `INSERT`: көп саптуу `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` синтаксисинин бөгөттөө эрежеси: `RETURNING` жок болсо, талашты чечүүчү максат жок болсо же `RETURNING WITH` алиасы кагылышса, талдоо баскычында `42601` кайтарылат; бир гана тарап кайра жазылганда, ачык алиас менен экинчи тараптын демейки `old`/`new` алиастарынын аты дал келсе да ката кайтарылат.
- `UPDATE`: `SET` аркылуу маани берүү, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, туташтырылган булак, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/жол/`PROGRAM`, суроо булагы жана бардык параметрлердин формалары.

DDL жана укуктар:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, ошондой эле `SET`/`SHOW`/`RESET` аркылуу башкарылуучу `tenant` сыяктуу сессиялык параметрлер.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Багана чектөөлөрү, таблица чектөөлөрү, негизги жана сырткы ачкычтар, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` ичиндеги `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, идентификациялык баганалар.
- `INDEX` үчүн `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, бөлүктүк индекстер жана кирүү ыкмалары; анын ичинде `hnsw`/`ivfflat` үчүн `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` операторлор классы.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (баганалардын тизмеси жана `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: туташуу сабы, жарыялоо тизмеси, `REFRESH`, `ENABLE`/`DISABLE` жана параметрлер.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Сап деңгээлиндеги коопсуздук: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Башкаруу жана диагностика:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` үчүн `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` жана `FORMAT` параметрлери, ошондой эле `DO $$ ... $$`.
- Структуралык көмөкчү буйруктар: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL сүйлөмдөрүнүн бир-бирин моделирленбегендери (мисалы, `REINDEX`) кашаа жуптарын текшерүүдөн өткөндөн кийин `Stmt::Generic` түрүндө ачкыч сөздөрү менен диапазонун сактайт; белгисиз сөздөр же сан менен башталган мыйзамсыз сүйлөмдөр түз ката катат.

walsender тексттик репликация протоколу өзүнчө кирүү чекити аркылуу талданат жана SQL сөз бөлүүчүдөн өтпөйт; ал `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` жана `START_REPLICATION` командаларын камтыйт.

## Интерфейстер

### Кирүү чекиттери

- `parse`: `;` белгиси менен бөлүнгөн бир нече сүйлөмдү талдап, `Parsed` объектисин (`AstArena` жана жогорку деңгээлдеги `StmtId` тизмеси) кайтарат.
- `parse_with`: `ParseOpt` боюнча бир нече сүйлөмдү талдайт; рекурсиянын тереңдигинин жогорку чегин кесиптерүүгө мүмкүн.
- `parse_expression`: бир туюнтманы талдап, arena жана `ExprAstId` кайтарат.
- `parse_expression_with`: `ParseOpt` боюнча бир туюнтманы талдайт.
- `parse_replication_cmd`: бир walsender репликация командасын талдап, `ReplicationCmd` кайтарат.
- `Lexer`: `Token` объектилесин бирден чыгарат.
- `lookup`: компиляция учурундагы ачкыч сөздөр таблицасынан издейт.

### Түйүн пулдору

- `AstArena`: бирдиктүү түйүн пулу жана балдар түйүндөрүн байланыштыруу пулу; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` индекстүү колдонуучу identifierлер; `Span` байттар диапазонун каттайт.
- `NodeList`: катарлаш жайгашкан балдар түйүндөрүнүн диапазону; `list_slice` жана `list_iter` кошумча эстелик бөлүштүрүүнү талап кылбайт.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` жана `Generic`.

### Туюнтмалар

- `Expr`: маалыматтар тизмесине кайрылуу, литералдар, параметрлер, бирдиктүү/экидик операциялар, `IS` сериясындагы предикаттар, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, түрдү күчөтүп которуу, индекс, талаа тандоо, функция чакыруу, `CASE`, массивдер, сап түзүү, субсуроолор, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: квалификацияланган аталыш, тип модификаторлору, массив өлчөмдөрү жана талдангандан кийинки `SqlType`.

### Диагностика

- `Error`: категория, билдирүү, сап, багана жана байт жылышы; `sqlstate` `42601`, `54001` же `22025` маанисин кайтарат, `to_pg_diag` жол жайгашуусун кошумча билдирет.
- Катуулашуу тереңдиги `ParseOpt::max_depth` маанисинен ашса (дефолттуу 192, нөл мааниси дефолттууну калыбына келтирет), `stack depth limit exceeded` катасы кайтарылат.

## Регрессиялык дарбазасы

Интеграциялык тесттер `tool/pg_manifest.json` файлындагы бардык Tier-1 топтомдорун окуйтуруп, `pg/src/test/regress/sql` ичиндеги ар бир буйрукту өзүнчө талдайт.

`expected` белгиси ката экенин көрсөткөн терс учурларды, ошондой эле серверге жөнөтүлбөгөн тесттик элементтерди (psql өзгөрмөлөрүн кеңейтүү (`:name`), `\p`/`\r` издөө буфери ж.б.) гана өткөрүп жиберет; калган бардык Tier-1 буйруктар үчүн нөл талдоо катасы.
