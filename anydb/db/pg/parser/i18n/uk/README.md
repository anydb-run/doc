# anydb_parser

SQL-фронтенд PostgreSQL 19: DFA-лексер з одноразовим скануванням, плоский `AstArena` та рекурсивний спусковий парсер.

Покриває запити, DML, DDL, керування правами доступу, транзакції, діагностичні оператори, розширення багатокористувацького режиму та команди логічного реплікування; також надає розширені цілочислові типи від `i8` до `u128` і параметри `$n` та `:name`.

Ідентифікатори та літерали безпосередньо запозичено з початкового коду; ключові слова класифіковано за допомогою компіляційної таблиці `phf`; вузли операторів, виразів і пропозицій зберігаються в безперервному пулі вузлів і адресуються за допомогою `StmtId`, `ExprAstId` та `NodeList`; жоден окремий вузол не породжує `Box` чи вкладений `Vec`.

## Використання

Парсинг запиту та перевірка CTE й операцій над множинами:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Парсинг рекурсивного CTE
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

Парсинг DML та перевірка обробки конфліктів і `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Багаторядкові VALUES, ON CONFLICT та RETURNING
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

Для парсингу лише виразів використовуйте `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Розширен
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Покриття операторів

Запити та операції з даними:

- `SELECT`: `WITH [RECURSIVE]`, операції з множинами, групові множини, вікна, `ORDER BY`/`LIMIT`/`FETCH`, блокування рядків, функції у `FROM`, `WITH ORDINALITY` та `ROWS FROM`.
- Векторні оператори `<->`, `<=>`, `<#>`, `<+>` розбираються за пріоритетом універсальних операторів і можуть використовуватися в цільових стовпцях, `WHERE` та `ORDER BY`.
- `INSERT`: многородкові `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Синтаксичний контроль `DO SELECT` у PG 19: відсутність `RETURNING`, відсутність цільового об'єкта арбітражу або конфлікт псевдонімів у `RETURNING WITH` повертають `42601` на етапі розбору; якщо змінюється лише один бік, явний псевдонім, що збігається з типовими `old`/`new` іншого боку, також спричиняє помилку.
- `UPDATE`: присвоєння через `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, джерело з'єднання, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/шлях/`PROGRAM`, джерело у вигляді запиту та всі варіанти опцій.

DDL та права доступу:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, а також сеансові параметри, зокрема `tenant`, у `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Обмеження стовпців, обмеження таблиць, первинні та зовнішні ключі, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` у `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, ідентифікаційні стовпці.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` в `INDEX`, часткові індекси та методи доступу, зокрема класи операторів `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` для `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (список стовпців та `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: рядок підключення, список публікацій, `REFRESH`, `ENABLE`/`DISABLE` та опції.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Безпека на рівні рядків: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Керування та діагностика:

- `BEGIN`/`START TRANSACTION`、`COMMIT`、`ROLLBACK`、`SAVEPOINT`、`RELEASE`、`ROLLBACK TO`。
- `PREPARE`/`EXECUTE`/`DEALLOCATE`、`SET`/`SHOW`/`RESET`。
- Опції `EXPLAIN`: `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` та `FORMAT`, а також `DO $$ ... $$`.
- Оператори структурних інструментів: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Оператори PostgreSQL, які не моделюються поелементно (напр. `REINDEX`), після успішного звірення дужок зберігаються як `Stmt::Generic` із ключовим словом та діапазоном; некоректні оператори, що починаються з невідомого слова чи цифри, одразу спричиняють помилку.

Текстовий протокол копіювання walsender розбирається незалежною точкою входу, минаючи лексичний аналізатор SQL; охоплює `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` та `START_REPLICATION`.

## Інтерфейси

### Точки входу

- `parse`: розбирає кілька операторів, розділених `;`, і повертає `Parsed` (`AstArena` та список `StmtId` верхнього рівня).
- `parse_with`: розбирає кілька операторів відповідно до `ParseOpt`; можна зменшити верхню межу глибини рекурсії.
- `parse_expression`: розбирає один вираз і повертає arena та `ExprAstId`.
- `parse_expression_with`: розбирає один вираз відповідно до `ParseOpt`.
- `parse_replication_cmd`: розбирає одну команду копіювання walsender і повертає `ReplicationCmd`.
- `Lexer`: по черзі генерує `Token`.
- `lookup`: виконує пошук у таблиці ключових слів, скомпонованій на етапі компіляції.

### Пули вузлів

- `AstArena`: єдина пула вузлів та пула посилань на дочірні вузли; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: дескриптори індексу `u32`; `Span` фіксує байтовий діапазон.
- `NodeList`: безперервний діапазон дочірніх вузлів; `list_slice` та `list_iter` не потребують виділення пам'яті.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` та `Generic`.

### Вирази

- `Expr`: посилання на стовпець, літерали, параметри, унарні/бінарні операції, предикати серії `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, примусове перетворення, індексація, вибір поля, виклик функції, `CASE`, масиви, конструктор рядків, підзапити, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: кваліфіковане ім'я, модифікатори типу, розмірності масиву та розібраний `SqlType`.

### Діагностика

- `Error`: категорія, повідомлення, рядок, стовпець та зміщення в байтах; `sqlstate` повертає `42601`, `54001` або `22025`, `to_pg_diag` додає позицію в коді.
- Якщо глибина вкладеності перевищує `ParseOpt::max_depth` (типово 192; нуль відновлює типове значення), повертається `stack depth limit exceeded`.

## Регресійний контроль

Інтеграційні тести читають усі набори Tier-1 з `tool/pg_manifest.json` і по черзі розбирають оператори з `pg/src/test/regress/sql`.

Пропускаються лише негативні приклади, позначені в `expected` як помилкові, а також фрагменти фікс-даних, що не надсилаються на сервер, зокрема розгортання змінних psql (`:name`) та буфери запитів `\p`/`\r`; решта операторів Tier-1 розбираються без жодної помилки.
