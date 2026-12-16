# anydb_parser

SQL-фронтенд PostgreSQL 19: однопрохідний DFA-лексер, плоский `AstArena` та рекурсивний спусковий парсер.

Покриває запити, DML, DDL, привілеї, транзакції, діагностичні оператори, розширення для кількох організацій та команди логічного реплікування, із розширеними цілочисловими типами від `i8`..`u128` і параметрами `$n` / `:name`.

Ідентифікатори та літерали запозичуються безпосередньо з вихідного коду; ключові слова класифікуються за допомогою компілюованої таблиці `phf`. Вузли операторів, виразів та клаузул розміщуються в безперервному пулі вузлів і адресуються за допомогою `StmtId`, `ExprAstId` і `NodeList`; жоден окремий вузол не виділяє `Box` або вкладений `Vec`.

## Використання

Парсуйте запит та огляньте CTE й операції з наборами:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Парсимо рекурсивний CTE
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

Парсуйте DML та огляньте обробку конфліктів і `RETURNING`:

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

Використовуйте `parse_expression`, коли парсите лише вирази:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Розширені типи та іменовані параметри
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Покриття операторів

Запити та маніпулювання даними:

- `SELECT`: `WITH [RECURSIVE]`, операції з наборами, групи наборів, вікна, `ORDER BY`/`LIMIT`/`FETCH`, блокування рядків, функції в `FROM`, `WITH ORDINALITY` та `ROWS FROM`.
- Векторні оператори `<->`, `<=>`, `<#>`, `<+>` парсуються за загальним пріоритетом операторів і можуть з'являтися в цільових стовпцях, умовах `WHERE` та `ORDER BY`.
- `INSERT`: багаторядковий `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Обмеження синтаксису `DO SELECT` у PG 19: відсутній `RETURNING`, відсутній об'єкт арбітражу або конфлікт псевдоніма `RETURNING WITH` — усе це повертає `42601` на етапі обробки синтаксису; коли переписано лише один бік, явний псевдонім, що конфліктує зі стандартними `old`/`new` на іншому боці, також спричиняє помилку.
- `UPDATE`: призначення `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, джерело з'єднання, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/шлях/`PROGRAM`, джерело запиту та усі форми параметрів.

DDL та привілеї:

- `CREATE/ALTER/DROP ORG`, `USE ORG` та сесійні параметри, наприклад `org`, через `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Обмеження для стовпців, обмеження для таблиць, ключі (головні/зовнішні), `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` з `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` та стовпці з ідентичністю.
- `INDEX` з `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, часткові індекси та методи доступу, зокрема класи операторів `vector_l2_ops`, `vector_cosine_ops` і `vector_ip_ops` для `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (список стовпців і `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: рядок з'єднання, список публікацій, `REFRESH`, `ENABLE`/`DISABLE` та параметри.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Безпека на рівні рядків: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Керування та діагностика:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` з опціями `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` та `FORMAT`, а також `DO $$ ... $$`.
- Службові оператори: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Оператори PostgreSQL, не моделювані окремо (напр., `REINDEX`), зберігають свої ключові слова та область видимості як `Stmt::Generic` після проходження перевірки відповідності дужок; недійсні оператори, що починаються з невідомого слова чи числа, відхиляються як помилки.

Протокол текстової реплікації walsender обробляється через призначену точку входу, що обходить SQL-лексер, і включає `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` та `START_REPLICATION`.

## Інтерфейси

### Точки входу

- `parse`: Парсить кілька операторів, розділених `;`, і повертає `Parsed` (`AstArena` та список верхньорівневих `StmtId`).
- `parse_with`: Парсить кілька операторів згідно з `ParseOpt`; межу глибини рекурсії можна зменшити.
- `parse_expression`: Парсить один вираз і повертає арену та `ExprAstId`.
- `parse_expression_with`: Парсить один вираз згідно з `ParseOpt`.
- `parse_replication_cmd`: Парсить команду реплікації walsender і повертає `ReplicationCmd`.
- `Lexer`: Видає `Token` по одному.
- `lookup`: Довідка у таблицю ключових слів, сформовану на етапі компіляції.

### Пули вузлів

- `AstArena`: Єдина пула вузлів та пула зв'язків підвузлів; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: дескриптори індексів `u32`; `Span` зберігає діапазон байтів.
- `NodeList`: Безперервний діапазон підвузлів; `list_slice` та `list_iter` не вимагають виділення пам'яті.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` та `Generic`.

### Вирази

- `Expr`: посилання на стовпці, літерали, параметри, унарні/бінарні операції, предикати сімейства `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, приведення типів, індекси, вибір полів, виклики функцій, `CASE`, масиви, конструктори рядків, підзапити, `EXISTS`, `COLLATE`, `AT TIME ZONE` та `DEFAULT`.
- `TypeName`: кваліфіковані імена, модифікатори типів, розмірності масивів та розпарений `SqlType`.

### Діагностика

- `Error`: категорія, повідомлення, рядок, стовпець та байтове зміщення; `sqlstate` повертає `42601`, `54001` або `22025`; `to_pg_diag` включає позицію у джерелі.
- Якщо глибина вкладеності перевищує `ParseOpt::max_depth` (типово 192; нульове значення відновлює типове), повертається `stack depth limit exceeded`.

## Регресійний шлюз

Інтеграційні тести завантажують усі комплекси Tier-1 з `tool/pg_manifest.json` та окремо аналізують кожен запит у `pg/src/test/regress/sql`.

Пропускаються лише негативні приклади, позначені як помилки в `expected`, а також фрагменти фікстури, які ніколи не надсилаються на сервер, — наприклад, розгортання змінних psql (`:name`) та команди буфера запиту `\p`/`\r`; усі інші запити Tier-1 мають аналізуватися без жодних помилок.
