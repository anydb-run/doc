# anydb_parser

PostgreSQL 19 SQL фронтенді: бір өткіш DFA лексері, жалпақ `AstArena` және рекурсивті түсу парсері.

Сұраныстарды, DML, DDL, рұқсаттарды, транзакцияларды, диагностикалық тұжырымдарды, көп ұйымды кеңейтуді және логикалық репликация бұйрықтарын қамтиды; `i8`-тен `u128`-ге дейін кеңейтілген бүтін сандық типтерді және `$n` / `:name` параметрлерін қолдайды.

Аталымдар мен сөзбе-сөз мәндер тікелей дереккөз кодан алынады; кілт сөздер компиляция кезіндегі `phf` кестесі арқылы жіктеледі. Тұжырымдар, өрнектер мен клаузула түйіндері бір үздіксіз түйін пулында орналасып, `StmtId`, `ExprAstId` және `NodeList` арқылы адресленеді; жекелеген түйін `Box` немесе ішкі `Vec` тағайындамайды.

## Қолдану

Сұранысты талдап CTE мен жиі операцияларын тексеру:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Рекурсивті CTE-ні талдау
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

DML-ді талдап қақтығыс шешу мен `RETURNING`-ті тексеру:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Көп жолды VALUES, ON CONFLICT және RETURNING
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

Тек өрнектерді талдағанда `parse_expression` қолдану:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Кеңейтілген типтер мен атаулы параметрлер
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Жазбаларды қамту

Сұраулар мен деректерді басқару:

- `SELECT`: `WITH [RECURSIVE]`, жиі операциялары, топтастыру жиі, терезе, `ORDER BY`/`LIMIT`/`FETCH`, жолды қамқордау, `FROM` функциясы, `WITH ORDINALITY` және `ROWS FROM`.
- Векторлық операторлар `<->`, `<=>`, `<#>`, `<+>` жалпы операторлар басымдылығы бойынша талданып, мақсат бағанында, `WHERE` және `ORDER BY`-де болуы мүмкін.
- `INSERT`: көп жолды `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` синтаксис талдауы: `RETURNING`-тің жоқтығы, арбитраш мақсатының жоқтығы немесе `RETURNING WITH` алиастың қақтығысуы талдау кезеңінде `42601` қатесін қайтарады; тек бір жағын қайта жазғанда, екінші жақтағы әдепкі `old`/`new`-мен қақтығысатын әсерлі алиас та қатені тудырады.
- `UPDATE`: `SET` тағайындау, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, қосылу дереккөзі, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/жол/`PROGRAM`, сұраныс дереккөзі, сондай-ақ барлық опция формалары.

DDL және рұқсаттар:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, сондай-ақ `SET`/`SHOW`/`RESET` арқылы орнатылатын сессия параметрлері (мысалы, `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Баған шектеулері, кесте шектеулері, басты/сыртқы кілті, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` бар `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, сондай-ақ идентификатор баған.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` бар `INDEX`, бөлшекті индекстер, сондай-ақ қолжетімділік әдістері (ішінде `hnsw`/`ivfflat`-тың `vector_l2_ops`, `vector_cosine_ops` және `vector_ip_ops` оператор класстары).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (баған тізімі және `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: қосылу жолы, жариялау тізімі, `REFRESH`, `ENABLE`/`DISABLE`, сондай-ақ опциялар.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Қатар деңгейлі қауіпсіздік: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Басқару және диагностика:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` және `FORMAT` опциялары бар `EXPLAIN`, сондай-ақ `DO $$ ... $$`.
- Қолданбалы тұжырымдар: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Жеке модельденбеген PostgreSQL тұжырымдары (мысалы, `REINDEX`) жақша сәйкестігін тексеруден кейін өз кілт сөзі мен қолданыс аясымен `Stmt::Generic` ретінде сақталады; белгісіз сөз немесе санмен басталатын жарамсыз тұжырым қате ретінде бапталады.

walsender мәтіндік репликация протоколы арнайы кіру нүктесі арқылы талданып, бұл кіру нүктесі SQL лексерін айналып өтіп, `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` және `START_REPLICATION`-ті қамтиды.

## Интерфейстер

### Кіру нүктелері

- `parse`: `;`-мен бөлінген бірнеше тұжырымды талдап, бір `Parsed` (ішінде бір `AstArena` және жоғарғы деңгейлі `StmtId` тізімі) қайтарады.
- `parse_with`: `ParseOpt` бойынша бірнеше тұжырымды талдайды; рекурсия тереңдік шектеуін төмендетуге болады.
- `parse_expression`: бір өрнекті талдап, арена мен бір `ExprAstId` қайтарады.
- `parse_expression_with`: `ParseOpt` бойынша бір өрнекті талдайды.
- `parse_replication_cmd`: walsender репликация бұйрығын талдап, бір `ReplicationCmd` қайтарады.
- `Lexer`: `Token`-ді бір-бірліктен шығарады.
- `lookup`: Компиляция кезіндегі кілт сөздер кестесін сұрайды.

### Түйіндер пулдары

- `AstArena`: жалғыз түйін пулы және бастапқы түйін шолу пулы; `push`, `push_expr`, `push_stmt`, `push_list` әдістерін ұсынады.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` индекс саппалары; `Span` байт ауқымын жазып қалады.
- `NodeList`: үздіксіз бастапқы түйін ауқымы; `list_slice` және `list_iter` жады тағайындауды талап етпейді.
- `Stmt`：`Select`、`Insert`、`Update`、`Delete`、`Merge`、`Copy`、`Create`、`Alter`、`Drop`、`Grant`、`Truncate`、`Comment`、`Transaction`、`Prepare`、`Execute`、`Deallocate`、`Set`、`Show`、`Reset`、`Explain`、`Do`、`UseOrg`、`Vacuum`、`Analyze`、`Call`、`RefreshMaterializedView`、`Unlisten`、`Discard`、`Listen`、`Notify` және `Generic`。

### Өрнектер

- `Expr`：бағана сілтемесі, литерал, параметр, бір/екілік операциялар, `IS` тобындағы предикаттар, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, типке түрлендіру, индекс, өрісті таңдау, функция шақыруы, `CASE`, массив, жол конструкторы, ішкі сұрау, `EXISTS`, `COLLATE`, `AT TIME ZONE` және `DEFAULT`。
- `TypeName`：шектеулі атау, тип модификаторлары, массив өлшемдері және талданғаннан кейінгі `SqlType`。

### Диагностика

- `Error`：санаты, хабарламасы, жол нөмірі, баған нөмірі және байттық ығысуы; `sqlstate` `42601`, `54001` немесе `22025` мәнін қайтарады; `to_pg_diag` орналасу туралы ақпаратты қамтиды。
- Егер қабаттастыру тереңдігі `ParseOpt::max_depth` (дефолттық мәні 192; нөл мәні дефолттық мәнді қалпына келтіреді) шамасынан асса, `stack depth limit exceeded` қайтарылады。

## Регрессиялық бақылау қақпасы

Жинақтамалық тест `tool/pg_manifest.json` файлынан барлық бірінші деңгейлі тест жиынтықтарын жүктейді және `pg/src/test/regress/sql` ішіндегі әрбір операторды жекелеп талдайды。

`expected` ішінде қате деп белгіленген теріс мысалдарды, сондай-ақ серверге ешқашан жіберілмейтін fixture үзінділерін (мысалы, psql айнымалыларын кеңейту (`:name`) және `\p`/`\r` сұрау буфері командалары) ғана өткізіп жібереді; қалған барлық бірінші деңгейлі операторлар сәтті талдануы керек, бірде-бір қате болмауы тиіс。
