# anydb_parser

PostgreSQL 19 SQL-фронтенд: однопрохідний DFA-лексер, плоский `AstArena` та рекурсивний спусковий парсер.

Покриває запити, DML, DDL, права доступу, транзакції, діагностичні оператори, розширення для кількох організацій і команди логічного реплікування; підтримує розширені цілочислові типи від `i8` до `u128` та параметри `$n` / `:name`.

Ідентифікатори та літерали запозичуються безпосередньо з вихідного коду; ключові слова класифікуються за допомогою компіляційної таблиці `phf`. Вузли операторів, виразів і пропозицій розміщуються в безперервному пулі вузлів і адресуються через `StmtId`, `ExprAstId` та `NodeList`; для окремих вузлів не виділяються `Box` і не використовуються вкладені `Vec`.

## Застосування

Парсинг запиту та перевірка CTE й операцій над наборами:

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

Парсинг DML та перевірка обробки конфліктів і `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES з кількома рядками, ON CONFLICT та RETURNING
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

- `SELECT`: `WITH [RECURSIVE]`, операції над наборами, групи з агрегатними функціями, вікна, `ORDER BY`/`LIMIT`/`FETCH`, блокування рядків, функції в `FROM`, `WITH ORDINALITY` та `ROWS FROM`.
- Векторні оператори `<->`, `<=>`, `<#>`, `<+>` парсуються за пріоритетом універсальних операторів і можуть використовуватися у списку вибраних стовпців, `WHERE` та `ORDER BY`.
- `INSERT`: багаторядковий `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Синтаксичний поріг `DO SELECT` у PG 19: відсутність `RETURNING`, відсутність цілі для арбітражу або конфлікт псевдонімів у `RETURNING WITH` — усе це спричиняє повернення `42601` на етапі парсин
- `UPDATE`: призначення `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, джерело з'єднання, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/шлях/`PROGRAM`, джерело даних запиту, а також усі форми опцій.

DDL та привілеї:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, а також параметри сеансу, встановлені через `SET`/`SHOW`/`RESET` (напр., `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- обмеження стовпців, обмеження таблиць, первинні/зовнішні ключі, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` із `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, а також ідентифікаційні стовпці.
- `INDEX` із `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, часткові індекси, а також методи доступу (включно з класами операторів `vector_l2_ops`, `vector_cosine_ops` і `vector_ip_ops` для `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (список стовпців та `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: рядок з'єднання, список публікацій, `REFRESH`, `ENABLE`/`DISABLE`, а також опції.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Безпека на рівні рядків: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Керування та діагностика:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` із опціями `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` та `FORMAT`, а також `DO $$ ... $$`.
- Утилітарні оператори: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Оператори PostgreSQL, які не моделюються окремо (напр., `REINDEX`), після перевірки відповідності дужок зберігаються як `Stmt::Generic` зі своїм ключовим словом і областю дії; невалідні оператори, що починаються з невідомого слова або цифри, відхиляються як помилка.

Протокол текстової реплікації walsender обробляється через спеціальну точку входу, яка обходить лексичний аналізатор SQL і охоплює `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` та `START_REPLICATION`.

## Інтерфейси

### Точки входу

- `parse`: розбирає кілька операторів, розділених `;`, і повертає `Parsed` (містить один `AstArena` та список `StmtId` верхнього рівня).
- `parse_with`: розбирає кілька операторів відповідно до `ParseOpt`; може знижувати обмеження глибини рекурсії.
- `parse_expression`: розбирає один вираз і повертає arena та `ExprAstId`.
- `parse_expression_with`: розбирає один вираз відповідно до `ParseOpt`.
- `parse_replication_cmd`: розбирає команду реплікації walsender і повертає `ReplicationCmd`.
- `Lexer`: виводить `Token` по одному.
- `lookup`: Довідка у таблицю ключових слів, сформовану на етапі компіляції.

### Пули вузлів

- `AstArena`: єдиний пул вузлів і пул посилань на дочірні вузли; надає методи `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: індексні дескриптори типу `u32`; `Span` фіксує діапазон байтів.
- `NodeList`: безперервний діапазон дочірніх вузлів; `list_slice` і `list_iter` не потребують виділення пам'яті.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` та `Generic`.

### Вирази

- `Expr`: посилання на стовпець, літерали, параметри, унарні/бінарні операції, предикати родини `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, перетворення типів, індексація, вибір поля, виклики функцій, `CASE`, масиви, конструктори рядків, підзапити, `EXISTS`, `COLLATE`, `AT TIME ZONE` та `DEFAULT`.
- `TypeName`: кваліфіковане ім'я, модифікатори типу, виміри масиву та розібраний `SqlType`.

### Діагностика

- `Error`: категорія, повідомлення, номер рядка, номер стовпця та байтове зміщення; `sqlstate` повертає `42601`, `54001` або `22025`; `to_pg_diag` містить інформацію про позицію.
- Якщо глибина вкладеності перевищує `ParseOpt::max_depth` (значення за замовчуванням — 192; нульове значення відновлює значення за замовчуванням), повертається `stack depth limit exceeded`.

## Регресійна воротка

Інтеграційні тести завантажують усі тестові набори першого рівня з `tool/pg_manifest.json` і по черзі розбирають кожну інструкцію з `pg/src/test/regress/sql`.

Пропускаються лише негативні приклади, позначені як помилкові в `expected`, а також фрагменти фіксатур, які ніколи не надсилаються на сервер (наприклад, розгортання змінних psql (`:name`) та команди буфера запитів `\p`/`\r`); усі інші інструкції першого рівня мають успішно пройти розбір — нуль помилок.
