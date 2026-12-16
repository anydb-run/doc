# anydb_parser

SQL-фронтэнд для PostgreSQL 19: аднапраходны DFA-лексікаразборшчык, плоская `AstArena` і парсер рэкурсіўнага спуска.

Ахоплівае запыты, DML, DDL, правы, транзакцыі, дыягнастычныя каманды, мнагаарганізацыйныя пашырэнні і каманды лагічнай рэплікацыі, з расшырэннем цэлых тыпаў ад `i8` да `u128` і параметрамі `$n` / `:name`.

Ідэнтыфікатары і літаралы забіраюцца непасрэмна з крыніцы; ключавыя словы класіфікуюцца праз табліцу `phf` часам кампіляцыі. Вузлы вынікаў, выразў і клаўзаў знаходзяцца ў суціскім пуле вузлоў, да якіх адкрываецца доступ праз `StmtId`, `ExprAstId` і `NodeList`; ніводны вузел не вылучае `Box` або ўбудаваны `Vec`.

## Выкарыстанне

Спарсіце запыт і праверце CTE і множнічныя аперцы:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Спарсіць рэкурсіўны CTE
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

Спарсіце DML і праверце апрацоўку канфліктаў і `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES з некалькімі радамі, ON CONFLICT і RETURNING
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

Выкарыстоўвайце `parse_expression`, калі неабходна спарсіць толькі выраз:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Расшырэнныя тыпы і іменаваныя параметры
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Пакрыццё каманд

Запыты і маніпуляцыя данымі:

- `SELECT`: `WITH [RECURSIVE]`, множнічныя аперцы, сеты групоўкі, акны, `ORDER BY`/`LIMIT`/`FETCH`, блакіроўка радоў, функцыі ў `FROM`, `WITH ORDINALITY` і `ROWS FROM`.
- Вектарныя аператары `<->`, `<=>`, `<#>`, `<+>` парсаюцца з агульным прынцытам перавагі аператараў і могуць з'яўляцца ў мэтавых калонках, `WHERE` і `ORDER BY`.
- `INSERT`: шматрадавыя `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Кантроль сінтаксісу PG 19 `DO SELECT`: адсутнасць `RETURNING`, адсутнасць мэта арбітражу або супяркасць псеўданімкаў у `RETURNING WITH` — усё гэта вяртае `42601` на этапе разбору; калі перапісваецца толькі адзін бака, яўны псеўданімік, які супяркае зыходнаму `old`/`new` на іншым баку, таксама выклікае памылку.
- `UPDATE`: прызначэнне `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, злучэнне крыніцы, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/шлях/`PROGRAM`, крыніца запиту і ўсе фармат опцый.

DDL і правы:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, а таксама параметры сесіі, напрыклад `org`, праз `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Абмежаванні слупкоў, таблічныя абмежаванні, першасныя/знешнія ключы, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` з `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, а таксама ідэнтыфікацыйныя слупкі.
- `INDEX` з `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, частковыя індэксы і метады доступу, у тым ліку класы аператараў `vector_l2_ops`, `vector_cosine_ops` і `vector_ip_ops` для `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (списак слупкоў і `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: раптоўнік злучэння, спіс публікацый, `REFRESH`, `ENABLE`/`DISABLE` і опцыі.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Бяспека на ўзроўні радкоў: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Кіраванне і дыягностыка:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` з `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` і опцыі `FORMAT`, а таксама `DO $$ ... $$`.
- Прыказанні утыліт: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Аператары PostgreSQL, якія не мадэлююцца асобна (напр., `REINDEX`), захоўваюць свае ключавыя словы і абсяг у якасці `Stmt::Generic` пасля праходжання праверкі супадзення дужак; некарэктныя аператары, якія пачынаюцца з неведомага слова ці лічбы, адхіляюцца як памылкі.

Пратакол тэкставай рэплікацыі walsender апрацоўваецца праз асобную кропку ўваходу, якая абыходзіць лексічны аналізатар SQL, і ўключае `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` і `START_REPLICATION`.

## Інтэрфейсы

### Кропкі ўваходу

- `parse`: аналізуе некалькі аператараў, размечаных `;`, і вяртае `Parsed` (аб'ект `AstArena` і спіс аператараў вышэйшага ўзроўню `StmtId`).
- `parse_with`: аналізуе некалькі аператараў паводле `ParseOpt`; абмежаванне глыбіні рэкурсіі можна знізіць.
- `parse_expression`: аналізуе адзін выраз і вяртае арэну і `ExprAstId`.
- `parse_expression_with`: аналізуе адзін выраз паводле `ParseOpt`.
- `parse_replication_cmd`: аналізуе каманду рэплікацыі walsender і вяртае `ReplicationCmd`.
- `Lexer`: выдае `Token` па адным за раз.
- `lookup`: запытае кампіляцыйную табліцу ключавых слоў.

### Пулы вузлоў

- `AstArena`: адна пула вузлоў і пула сувязяў падавузлоў; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: рукі індыксаў `u32`; `Span` запісвае байтавы дыяпазон.
- `NodeList`: бесперапыўны дыяпазон падавузлоў; `list_slice` і `list_iter` не патрабуюць выдзялення памяці.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` і `Generic`.

### Выразы

- `Expr`: звярненні да слупкоў, літаралы, параметры, аднарэнныя/дваярэнныя аперацыі, прэдыкаты сям'і `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, пераўтыпы, індыксы, выбар палёў, выкліканні функцый, `CASE`, масівы, канструктары радкоў, падзапыты, `EXISTS`, `COLLATE`, `AT TIME ZONE` і `DEFAULT`.
- `TypeName`: кваліфікаваныя назвы, мадыфікатары тыпаў, вымярэнні масіваў і пабудаваны `SqlType`.

### Дыягныстыка

- `Error`: катэгорыя, паведамленне, радок, слупок і байтавы зрух; `sqlstate` вяртае `42601`, `54001` або `22025`; `to_pg_diag` уключае пазіцыю ў ісходным тэксце.
- Калі глыбіня ўгнейванняў перавышае `ParseOpt::max_depth` (па ўхвал 192; нулявое значэнне аднаўляе значэнне па ўхвал), вяртаецца `stack depth limit exceeded`.

## Рэгрэсійная брама

Інтэграцыйныя тэсты загружаюць усе наборы Tier-1 з `tool/pg_manifest.json` і разбіраюць кожны выраз у `pg/src/test/regress/sql` індывідуальна.

Толькі адмоўныя прыклады, пазначаныя як памылкі ў `expected`, і фрагменты фікс, якія ніколі не адпраўляюцца на сервер—напрыклад, пашырэнні зменных psql (`:name`) і каманды буфера запытаў `\p`/`\r`—прапушчаюцца; усё астатнія выразы Tier-1 павінны разбірацца без адзінай памылкі.
