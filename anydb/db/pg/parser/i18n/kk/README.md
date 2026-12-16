# anydb_parser

PostgreSQL 19 SQL фронтенді: бір өткізулі DFA лексері, жай `AstArena` және рекурсивті түсіру парсері.

Сұрауларды, DML, DDL, рұқсаттарды, транзакцияларды, диагностикалық жазбаларды, көп ұйымдық кеңейтулерді және логикалық репликация бұйырықтарын қамтиды; кеңейтілген бүтін сандық типтер `i8`..`u128` аралығында, ал `$n` / `:name` параметрлері қолданылады.

Атаулар мен тіркестік мәндер бастапқы дереккөден тікелей алынады; кілт сөздер жинау кезіндегі `phf` кесте арқылы жіктеледі. Жазба, өрнек және тарау түйіндері үздіксіз түйін пулында сақталады және `StmtId`, `ExprAstId`, `NodeList` арқылы мекен-адресленеді; ешбір жеке түйін `Box` немесе ішкі `Vec` бөлмейді.

## Қолдану

Сұрауды талдап, CTE мен жиынтық операцияларды тексеру:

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

DML-ді талдап, конфликтті өңдеу мен `RETURNING`-ті тексеру:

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
  // Кеңейтілген типтер мен атты параметрлер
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

- `SELECT`: `WITH [RECURSIVE]`, жиынтық операциялар, топтастыру жиынтықтары, терезелер, `ORDER BY`/`LIMIT`/`FETCH`, жолдарды құлыптау, `FROM` функциялары, `WITH ORDINALITY` және `ROWS FROM`.
- Векторлық операторлар `<->`, `<=>`, `<#>`, `<+>` жалпы оператор басымдылығымен талданады және нәтижелік бағаналарда, `WHERE` және `ORDER BY`-да кездесуі мүмкін.
- `INSERT`: көп жолды `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` синтаксистік бақылау: `RETURNING` жетіспеуі, арбитрдік мақсаттың жетіспеуі немесе `RETURNING WITH` алиастың қақтығысуы — бәрі парсинг кезінде `42601` қатесін қайтарады; тек бір жақ қайта жазылғанда, екінші жақтағы әртіп `old`/`new` алиастармен қақтығысатын нақты алиас да қатені тудырады.
- `UPDATE`: `SET` тағайындау, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, қосылу дереккөзі, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/жол/`PROGRAM`, сұрау дереккөзі және барлық опция формалары.

DDL және рұқсаттар:

- `CREATE/ALTER/DROP ORG`, `USE ORG` және `SET`/`SHOW`/`RESET` арқылы `org` секілді сессия параметрлері.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Баған шектеулері, кесте шектеулері, басты/сыртқы кілттер, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` қосылған `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT` және identity бағандары.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, бөлімше индекстері және қолжетімділік тәсілдері бар `INDEX`, соның ішінде `hnsw`/`ivfflat` үшін `vector_l2_ops`, `vector_cosine_ops` және `vector_ip_ops` оператор тапсырмалары.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (баған тізімі және `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: байланыс жолы, жариялау тізімі, `REFRESH`, `ENABLE`/`DISABLE` және опциялар.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Қатар деңгейлі қауіпсіздік: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Басқару және диагностика:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` және `FORMAT` опциялары бар `EXPLAIN`, сондай-ақ `DO $$ ... $$`.
- Көмекші сөзбе-сөздер: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-дің жекелей модельденбеген анықтамалары (мысалы, `REINDEX`) жақша сәйкестілігін тексеруден өткен соң сөздері мен аясы `Stmt::Generic` ретінде сақталады; танымал емес сөз немесе санмен басталатын жарамсыз анықтамалар қате деп анықталады.

walsender мәтін репликациясы хабарласу протоколы SQL лексерін байпас ететін арналай кіру нүктесі арқылы талданады, ол `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` және `START_REPLICATION` бұйрықтарын қамтиды.

## Интерфейстер

### Кіру нүктелері

- `parse`: Бірнеше `;` таңбасымен бөлінген анықтамаларды талдап, `Parsed` (яғни `AstArena` және жоғарғы деңгейдегі `StmtId` тізімі) қайтарады.
- `parse_with`: `ParseOpt` бойынша бірнеше анықтаманы талдайды; рекурсия тереңдігі шектесін төмендетуге болады.
- `parse_expression`: Бір ғана өрнекті талдап, арена мен `ExprAstId` қайтарады.
- `parse_expression_with`: `ParseOpt` бойынша бір ғана өрнекті талдайды.
- `parse_replication_cmd`: walsender репликация бұйрығын талдап, `ReplicationCmd` қайтарады.
- `Lexer`: `Token`-тарды бір-бірлеп шығарады.
- `lookup`: Компиляция кезіндегі кілт сөздер кестесін сұрайды.

### Түйіндер пулдары

- `AstArena`: Біртұтас түйіндер пулы және алт түйіндер байланыстар пулы; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` индекс өткізгіштері; `Span` байт ауқымын жазып алады.
- `NodeList`: Үздіксіз алт түйіндер ауқымы; `list_slice` және `list_iter` жады бөлуін талап етпейді.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` және `Generic`.

### Өрнектер

- `Expr`: Баған сілтемелері, литералдар, параметрлер, бір өрісті/екі өрісті амалдар, `IS` отбасы болжамдары, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, түрлендірулер, индекстер, өріс таңдау, функция шақырулары, `CASE`, массивтер, жол құрылыстары, ішкі сұраулар, `EXISTS`, `COLLATE`, `AT TIME ZONE` және `DEFAULT`.
- `TypeName`: Квалификацияланған аттар, тип өзгертушілері, массив өлшемдері және талданған `SqlType`.

### Диагностика

- `Error`: Санат, хабарлама, жол, баған және байт ығысуы; `sqlstate` `42601`, `54001` немесе `22025` қайтарады; `to_pg_diag` текст позициясын қамтиды.
- Егер қабаттасу тереңдігі `ParseOpt::max_depth` (бастапқы 192; нөл мәні бастапқыны қалпына келтіреді) асып кетсе, `stack depth limit exceeded` қайтарылады.

## Регрессия қақпасы

Интеграциялық тесттер `tool/pg_manifest.json` файлынан барлық Tier-1 жиынтықтарын жүктеп, `pg/src/test/regress/sql` жолындағы әр сипаттаманы жеке-жеке талдайды.

`expected` файлдарында қате ретінде белгіленген теріс мысалдар мен серверге ешқашан жіберілмейтін fixture бөлшектері — мысалы, psql айнымалыларын кеңейту (`:name`) және `\p`/`\r` сұраныс буфері командалары — ғана өткізіп жіберіледі; қалған барлық Tier-1 сипаттамалар нөлдік сәтсіздікпен талдануы тиіс.
