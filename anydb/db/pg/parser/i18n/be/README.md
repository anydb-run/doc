# anydb_parser

Перадняя частка SQL для PostgreSQL 19: аднапраходны DFA-лексер, плоская `AstArena` і рэкурсіўны спускальны аналізатар.

Пакрыццёвыя запыты, DML, DDL, правы, транзакцыі, інструкцыі дыягностыкі, пашырэнні для некалькіх арганізацый і каманды лагічнага рэплікавання; падтрымліваюцца пашыраныя цэлачысленныя тыпы ад `i8` да `u128`, а таксама параметры `$n` / `:name`.

Ідэнтыфікатары і літаралы запазычаны непасрэдна з зыходнага кода; ключавыя словы класіфікуюцца праз кампіляцыйную табліцу `phf`. Вузлы інструкцый, выразаў і сказоў размяшчаюцца ў адным суцэльным пуле вузлоў і адрасуюцца праз `StmtId`, `ExprAstId` і `NodeList`; для аднаго вузла не выдзяляецца ні `Box`, ні ўкладзеная `Vec`.

## Выкарыстанне

Аналіз запыту і праверка CTE ды аперацый над мноствамі:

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

Аналіз DML і праверка апрацоўкі канфліктаў ды `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES з некалькімі радкамі, ON CONFLICT і RETURNING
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

Для аналізу толькі выразаў выкарыстоўвайце `parse_expression`:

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

## Пакрыццё каманд

Запыты і маніпуляцыя данымі:

- `SELECT`: `WITH [RECURSIVE]`, аперацыі над мноствамі, групавыя мноствы, вокны, `ORDER BY`/`LIMIT`/`FETCH`, блакіраванне радкоў, функцыі ў `FROM`, `WITH ORDINALITY` і `ROWS FROM`.
- Вектарныя аператары `<->`, `<=>`, `<#>`, `<+>` аналізуюцца паводле агульнага прыярытэту аператараў і могуць сустракацца ў слупках выбаркі, `WHERE` і `ORDER BY`.
- `INSERT`: шматрадавыя `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Кантроль сінтаксісу `DO SELECT` у PG 19: адсутнасць `RETURNING`, адсутнасць мэты арбітражу або канфлікт псеўданімаў у `RETURNING WITH` — усё гэта на этапе аналізу прыводзіць да вяртання `42601`; калі перапісваецца толькі адзін бок, яўны псеўданім, які канфліктуе з дэфолтным `old`/`new` другога боку, таксама выклікае памылку.
- `UPDATE`: прызначэнне `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, злучэнне крыніцы, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/шлях/`PROGRAM`, крыніца даных у выглядзе запыту, а таксама ўсе формы параметраў.

DDL і правы:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, а таксама сеансавыя параметры, зададзеныя праз `SET`/`SHOW`/`RESET` (напрыклад, `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Абмежаванні слупкоў, абмежаванні табліц, першасныя/знешнія ключы, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` з `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, а таксама калонкі-ідэнтыфікатары.
- `INDEX` з `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, частковыя індексы, а таксама метады доступу (уключаючы класы аператараў `vector_l2_ops`, `vector_cosine_ops` і `vector_ip_ops` для `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (списак слупкоў і `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: канэкт-стрынг, спіс публікацый, `REFRESH`, `ENABLE`/`DISABLE`, а таксама параметры.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Бяспека на ўзроўні радкоў: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Кіраванне і дыягностыка:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` з параметрамі `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` і `FORMAT`, а таксама `DO $$ ... $$`.
- Дапаможныя інструкцыі: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Інструкцыі PostgreSQL, якія не мадэлююцца асобна (напрыклад, `REINDEX`), пасля праверкі супастаўлення скобак захоўваюцца як `Stmt::Generic` разам з іх ключавым словам і вобласцю дзеяння; няправільныя інструкцыі, якія пачынаюцца з невядомага слова або ліку, адхіляюцца як памылкі.

Тэкставы пратакол рэплікацыі walsender аналізуецца праз спецыяльны пункт уваходу, які абыходзіць лексэр SQL і ахоплівае `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` і `START_REPLICATION`.

## Інтэрфейсы

### Пункты ўваходу

- `parse`: аналізуе некалькі інструкцый, падзеленых `;`, і вяртае `Parsed` (які змяшчае `AstArena` і спіс `StmtId` верхняга ўзроўню).
- `parse_with`: аналізуе некалькі інструкцый з улікам `ParseOpt`; дазваляе знізіць абмежаванне на глыбіню рэкурсіі.
- `parse_expression`: аналізуе адзін выраз і вяртае arena і `ExprAstId`.
- `parse_expression_with`: аналізуе адзін выраз з улікам `ParseOpt`.
- `parse_replication_cmd`: аналізуе каманды рэплікацыі walsender і вяртае `ReplicationCmd`.
- `Lexer`: паслядоўна выдае `Token`.
- `lookup`: запытае кампіляцыйную табліцу ключавых слоў.

### Пулы вузлоў

- `AstArena`: адзіны пул вузлоў і пул спасылак на даччыныя вузлы; прадастаўляе метады `push`, `push_expr`, `push_stmt` і `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: дескриптары ў выглядзе індэксаў `u32`; `Span` фіксуе дыяпазон байтаў.
- `NodeList`: суцэльны дыяпазон даччыных вузлоў; `list_slice` і `list_iter` не патрабуюць выдзялення памяці.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` і `Generic`.

### Выразы

- `Expr`: спасылкі на слупкі, літаралы, параметры, аднаарныя/двухарныя аперацыі, прэдыкаты сямейства `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, пераўтварэнне тыпаў, індэксаванне, выбар палёў, выклікі функцый, `CASE`, масівы, канструктары радкоў, падзапысы, `EXISTS`, `COLLATE`, `AT TIME ZONE` і `DEFAULT`.
- `TypeName`: кваліфікаваныя назвы, мадыфікатары тыпаў, вымярэнні масіваў і разабраны `SqlType`.

### Дыягныстыка

- `Error`: катэгорыя, паведамленне, нумар радка, нумар слупка і байтавы зрух; `sqlstate` вяртае `42601`, `54001` або `22025`; `to_pg_diag` змяшчае інфармацыю пра пазіцыю.
- Калі глыбіня ўкладання перавышае `ParseOpt::max_depth` (значэнне па змаўчанні — 192; нуль вяртае значэнне па змаўчанні), вяртаецца `stack depth limit exceeded`.

## Брама рэгрэсіі

Інтэграцыйныя тэсты загружаюць усе тэставыя пакеты першага ўзроўню з `tool/pg_manifest.json` і паасобку разбіраюць кожнае сказанне ў `pg/src/test/regress/sql`.

Прапускаюцца толькі негатыўныя прыклады, пазначаныя як памылкі ў `expected`, а таксама фрагменты fixture, якія ніколі не адпраўляюцца на сервер (напрыклад, разгортванне зменных psql (`:name`) і каманды буфера запытаў `\p`/`\r`); усе астатнія сказанні першага ўзроўню павінны паспяхова разбірацца, нуль няўдач.
