# anydb_parser

SQL-фронтэнд PostgreSQL 19: DFA-лексер для аднаразовага сканавання, плоская `AstArena` і рэкурсіўны спускавы аналізатар.

Падтрымліваюцца запыты, DML, DDL, правы доступу, транзакцыі, дыягнастычныя інструкцыі, пашырэнні шматкарыстальніцтва і каманды лагічнага рэплікавання; таксама даступныя пашыраныя цэлачысленныя тыпы ад `i8` да `u128` і параметры `$n` ды `:name`.

Ідэнтыфікатары і літаралы пераняваюцца непасрэдна з зыходнага кода, ключавыя словы класіфікуюцца з дапамогай кампіляцыйнай табліцы `phf`; вузлы інструкцый, выразоў і канструкцый размяшчаюцца ў суцэльным пуле вузлоў і адрасуюцца праз `StmtId`, `ExprAstId` і `NodeList`, прычым адзін вузел не стварае ні `Box`, ні ўкладзенага `Vec`.

## Выкарыстанне

Разбор запыту і праверка CTE ды аперацый над мноствамі:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Разбор рэкурсіўнага CTE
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

Разбор DML і праверка апрацоўкі канфліктаў ды `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Шматрадковыя VALUES, ON CONFLICT і RETURNING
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

Калі неабходна разабраць толькі выраз, выкарыстоўвайце `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Пашыраныя тыпы і іменаваныя параметры
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Падтрымліваныя інструкцыі

Запыты і аперацыі з данымі:

- `SELECT`: `WITH [RECURSIVE]`, мнажынныя аперацыі, групавыя мнажыні, вокны, `ORDER BY`/`LIMIT`/`FETCH`, блакіроўкі радкоў, функцыі ў `FROM`, `WITH ORDINALITY` і `ROWS FROM`.
- Вектарныя аператары `<->`, `<=>`, `<#>`, `<+>` разбіраюцца паводле агульнага прыярытэта аператараў і могуць выкарыстоўвацца ў мэтавых слупках, `WHERE` і `ORDER BY`.
- `INSERT`: шматрадковыя `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Сінтаксічныя абмежаванні `DO SELECT` у PG 19: адсутнасць `RETURNING`, адсутнасць мэтавага аб'екта арбітражу або канфлікт псеўданімаў у `RETURNING WITH` — усё гэта на этапе разбору вяртае `42601`; пры змене толькі аднаго боку яўны псеўданім, які супадае з дэфолтным `old`/`new` другога боку, таксама выклікае памылку.
- `UPDATE`: прысваенне праз `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, злучэнне крыніц, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/шлях/`PROGRAM`, запітныя крыніцы і ўсе формы параметраў.

DDL і правы:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, а таксама сесійныя параметры, напрыклад `tenant` у `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Абмежаванні слупкоў, абмежаванні табліц, галоўныя і знешнія ключы, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` у `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, слупкі-ідэнтыфікатары.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` для `INDEX`, частковыя індексы і метады доступу, уключаючы класы аператараў `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` для `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (списак слупкоў і `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: строка падключэння, спіс публікацый,
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Бяспека на ўзроўні радкоў: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Кантроль і дыягностыка:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Опцыі `EXPLAIN`: `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` і `FORMAT`, а таксама `DO $$ ... $$`.
- Структурныя службовыя інструкцыі: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-стаўменты, якія не мадэляваліся паасобку (напр., `REINDEX`), пасля праходжання праверкі супражнення дужак захоўваюцца ў выглядзе `Stmt::Generic` разам з ключавым словам і дыяпазонам; нелегальныя стаўменты, якія пачынаюцца з невядомага слова або лічбы, выклікаюць памылку безпосрэдна.

Тэкстава пратака рэплікацыі walsender разбіраецца праз незалежную ўваходную кропку, не праходзіць праз SQL-ляксар, і пакрывае `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` і `START_REPLICATION`.

## Інтэрфейс

### Уваходныя кропкі

- `parse`: разбірае некалькі стаўментаў, аддзеленых `;`, вяртае `Parsed` (`AstArena` і спіс верхняга ўзроўню `StmtId`).
- `parse_with`: разбірае некалькі стаўментаў паводле `ParseOpt`, можна знізіць верхнюю мяжу глыбіні рэкурсіі.
- `parse_expression`: разбірае адзін выраз, вяртае арэну і `ExprAstId`.
- `parse_expression_with`: разбірае адзін выраз паводле `ParseOpt`.
- `parse_replication_cmd`: разбірае адну каманду рэплікацыі walsender, вяртае `ReplicationCmd`.
- `Lexer`: паслядоўна генеруе `Token`.
- `lookup`: пошук у кампіляцыйнай табліцы ключавых слоў.

### Пул вузлоў

- `AstArena`: адзіны пул вузлоў і пул спасылак на дачыных вузлоў; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: індыксныя саравочкі тыпу `u32`; `Span` запісвае байтавы інтэрвал.
- `NodeList`: бесперапынны інтэрвал дачыных вузлоў; `list_slice`, `list_iter` не патрабуюць алкацацыі.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` і `Generic`.

### Выразы

- `Expr`: спасылка на слупок, літаралы, параметры, аднааргументныя/дваяаргументныя аперацыі, прадзеатыныя выразы серыі `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, вымушаны перавод тыпу, індэкс, выбар поля, выклік функцыі, `CASE`, масіў, канструктар радка, падспытанне, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: кваліфікаваная назва, мадыфікатары тыпу, памеры масіва і распарсаваны `SqlType`.

### Дыягнастыка

- `Error`: катэгорыя, паведамленне, радок, слупок і байтавы зрух; `sqlstate` вяртае `42601`, `54001` або `22025`, `to_pg_diag` дадае пазіцыю ў лініі.
- Глыбіня ўкладанасці, якая перавышае `ParseOpt::max_depth` (значэнне па ўмоўным — 192, нуль адновіць значэнне па ўмоўным), вяртае `stack depth limit exceeded`.

## Рэгрэсійныя брамы

Інтэграцыйныя тэсты чытаюць усе Tier-1 сюіты з `tool/pg_manifest.json` і разбіраюць кожны стаўмент з `pg/src/test/regress/sql`.

Правіскаюцца толькі адмоўныя прыклады, дзе `expected` пазначана як памылка, а таксама расшырэнне змennых psql (`:name`) і фрагменты фіксцюр з буферам запытаў `\p`/`\r`, якія не адпраўляюцца на сервер; астатнія ўсе Tier-1 стаўменты разбіраюцца без жадных памылак разбору.
