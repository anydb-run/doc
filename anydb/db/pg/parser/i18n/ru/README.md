# anydb_parser

SQL-фронтенд PostgreSQL 19: однопроходный DFA-лексер, плоская `AstArena` и рекурсивный нисходящий парсер.

Покрытие запросов, DML, DDL, прав доступа, транзакций, диагностических операторов, расширений для нескольких организаций и команд логической репликации; поддержка расширенных целочисленных типов от `i8` до `u128` и параметров `$n` / `:name`.

Идентификаторы и литералы заимствуются непосредственно из исходного кода; ключевые слова классифицируются с помощью таблицы `phf` на этапе компиляции. Узлы операторов, выражений и конструкций размещаются в непрерывном пуле узлов и адресуются через `StmtId`, `ExprAstId` и `NodeList`; для отдельных узлов не выделяются `Box` и не используются вложенные `Vec`.

## Применение

Парсинг запроса и проверка CTE и операций над множествами:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Разбор рекурсивного CTE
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

Парсинг DML и проверка обработки конфликтов и `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Многострочные VALUES, ON CONFLICT и RETURNING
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

При парсинге только выражений используйте `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Расширенные типы и именованные параметры
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Покрытие операторов

Запросы и манипуляции с данными:

- `SELECT`: `WITH [RECURSIVE]`, операции над множествами, группировочные множества, оконные функции, `ORDER BY`/`LIMIT`/`FETCH`, блокировка строк, функции в `FROM`, `WITH ORDINALITY` и `ROWS FROM`.
- Векторные операторы `<->`, `<=>`, `<#>`, `<+>` парсятся в соответствии с приоритетом универсальных операторов и могут использоваться в списке целевых столбцов, `WHERE` и `ORDER BY`.
- `INSERT`: многострочный `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Гейтирование синтаксиса `DO SELECT` в PG 19: отсутствие `RETURNING`, отсутствие целевого значения для арбитража или конфликт псевдонимов в `RETURNING WITH` приводят к возврату кода `42601` на этапе парсинга; при переписывании только одной стороны явный псевдоним, конфликтующий с дефолтными `old`/`new` другой стороны, также вызывает ошибку.
- `UPDATE`: присваивание в `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, источник соединения, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/путь/`PROGRAM`, источники данных для запросов и все варианты опций.

DDL и привилегии:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, а также сеансовые параметры, задаваемые через `SET`/`SHOW`/`RESET` (например, `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Ограничения столбцов, ограничения таблиц, первичные/внешние ключи, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` с `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, а также идентификаторные столбцы.
- `INDEX` с `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, частичные индексы и методы доступа (включая классы операторов `vector_l2_ops`, `vector_cosine_ops` и `vector_ip_ops` для `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (со списком столбцов и `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: строка подключения, список публикаций, `REFRESH`, `ENABLE`/`DISABLE` и опции.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Безопасность на уровне строк: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Управление и диагностика:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` с опциями `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` и `FORMAT`, а также `DO $$ ... $$`.
- Вспомогательные операторы: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Операторы PostgreSQL, не имеющие отдельной модели (например, `REINDEX`), после проверки соответствия скобок сохраняются как `Stmt::Generic` вместе с их ключевым словом и областью видимости; недопустимые операторы, начинающиеся с неизвестного слова или цифры, отклоняются как ошибки.

Протокол текстовой репликации walsender парсится через специальную точку входа, которая обходит SQL-лексер и охватывает `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` и `START_REPLICATION`.

## Интерфейсы

### Точки входа

- `parse`: парсит несколько операторов, разделённых `;`, и возвращает `Parsed` (содержащий `AstArena` и список `StmtId` верхнего уровня).
- `parse_with`: парсит несколько операторов в соответствии с `ParseOpt`; позволяет снизить ограничение на глубину рекурсии.
- `parse_expression`: парсит одно выражение и возвращает arena и `ExprAstId`.
- `parse_expression_with`: парсит одно выражение в соответствии с `ParseOpt`.
- `parse_replication_cmd`: парсит команды репликации walsender и возвращает `ReplicationCmd`.
- `Lexer`: последовательно выводит `Token`.
- `lookup`: Обращается к таблице ключевых слов времени компиляции.

### Пулы узлов

- `AstArena`: единый пул узлов и пул ссылок на дочерние узлы; предоставляет методы `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: дескрипторы-индексы типа `u32`; `Span` фиксирует диапазон байтов.
- `NodeList`: непрерывный диапазон дочерних узлов; `list_slice` и `list_iter` не требуют выделения памяти.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` и `Generic`.

### Выражения

- `Expr`: ссылки на столбцы, литералы, параметры, унарные/бинарные операции, предикаты семейства `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, приведение типов, индексы, выбор полей, вызовы функций, `CASE`, массивы, конструкторы строк, подзапросы, `EXISTS`, `COLLATE`, `AT TIME ZONE` и `DEFAULT`.
- `TypeName`: квалифицированные имена, модификаторы типов, размерности массивов и разобранный `SqlType`.

### Диагностика

- `Error`: категория, сообщение, номер строки, номер столбца и байтовое смещение; `sqlstate` возвращает `42601`, `54001` или `22025`; `to_pg_diag` содержит информацию о местоположении.
- если глубина вложенности превышает `ParseOpt::max_depth` (значение по умолчанию — 192; нулевое значение восстанавливает значение по умолчанию), возвращается `stack depth limit exceeded`.

## Вентиль регрессии

интеграционные тесты загружают все тестовые наборы первого уровня из `tool/pg_manifest.json` и поочерёдно разбирают каждое выражение из `pg/src/test/regress/sql`.

пропускаются только негативные примеры, помеченные как ошибочные в `expected`, а также фрагменты фикстур, которые никогда не отправляются на сервер (например, развёртывание переменных psql (`:name`) и команды буфера запросов `\p`/`\r`); все остальные выражения первого уровня должны пройти разбор без ошибок — ноль провалов.
