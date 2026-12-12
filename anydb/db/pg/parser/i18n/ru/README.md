# anydb_parser

SQL-фронтенд для PostgreSQL 19: однократное сканирование DFA-лексером, плоская `AstArena` и рекурсивный нисходящий парсер.

Охватывает запросы, DML, DDL, права доступа, транзакции, диагностические команды, расширения многоарендной среды и команды логической репликации; предоставляет расширенные целочисленные типы `i8`..`u128`, параметры `$n` и `:name`.

Идентификаторы и литералы заимствуются напрямую из исходного кода, ключевые слова классифицируются через таблицу `phf` на этапе компиляции; узлы команд, выражений и предложений размещаются в непрерывном пуле узлов и адресуются через `StmtId`, `ExprAstId` и `NodeList`, ни один узел не порождает `Box` или вложенный `Vec`.

## Использование

Парсинг запроса и проверка CTE и операций над множествами:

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

Парсинг DML и проверка обработки конфликтов и `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Многострочный VALUES, ON CONFLICT и RETURNING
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

Для парсинга только выражений используйте `parse_expression`:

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

## Покрытие команд

Запросы и операции с данными:

- `SELECT`: `WITH [RECURSIVE]`, операции над множествами, группировочные множества, оконные функции, `ORDER BY`/`LIMIT`/`FETCH`, блокировка строк, функции в `FROM`, `WITH ORDINALITY` и `ROWS FROM`.
- Векторные операторы `<->`, `<=>`, `<#>` и `<+>` парсятся по приоритетам универсальных операторов и могут использоваться в списке целевых столбцов, `WHERE` и `ORDER BY`.
- `INSERT`: многострочный `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Проверка синтаксиса `DO SELECT` в PG 19: отсутствие `RETURNING`, отсутствие целевого значения для разрешения конфликтов или конфликт псевдонимов в `RETURNING WITH` приводят к коду `42601` на этапе парсинга; при преобразовании только одной стороны явный псевдоним, совпадающий с дефолтными `old`/`new` другой стороны, также вызывает ошибку.
- `UPDATE`: присваивания в `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, соединение с источником, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/путь/`PROGRAM`, источник запроса и все формы опций.

DDL и привилегии:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, а также параметры сессии, такие как `tenant` в `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Ограничения столбцов, ограничения таблиц, первичные и внешние ключи, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` в `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, идентифицирующие столбцы.
- Опции `UNIQUE`, `CONCURRENTLY`, `INCLUDE` для `INDEX`, частичные индексы и методы доступа, включая классы операторов `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` для `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (список столбцов и `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: строка подключения, список публикаций, `REFRESH`, `ENABLE`/`DISABLE` и опции.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Безопасность на уровне строк: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Управление и диагностика:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Опции `EXPLAIN`: `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` и `FORMAT`, а также `DO $$ ... $$`.
- Структурные утилитные операторы: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Операции PostgreSQL, не смоделированные по отдельности (например, `REINDEX`), после успешной проверки парности скобок сохраняются как `Stmt::Generic` с ключевым словом и диапазоном; недопустимые операции, начинающиеся с неизвестного слова или цифры, сразу вызывают ошибку.

Текстовый протокол репликации walsender разбирается отдельным входным пунктом, минуя лексический анализатор SQL, и охватывает `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` и `START_REPLICATION`.

## Интерфейс

### Точки входа

- `parse`: разбирает несколько операторов, разделённых `;`, и возвращает `Parsed` (составленный из `AstArena` и списка верхнеуровневых `StmtId`).
- `parse_with`: разбирает несколько операторов в соответствии с `ParseOpt`; позволяет уменьшить максимальную глубину рекурсии.
- `parse_expression`: разбирает одно выражение и возвращает арену и `ExprAstId`.
- `parse_expression_with`: разбирает одно выражение в соответствии с `ParseOpt`.
- `parse_replication_cmd`: разбирает одну команду репликации walsender и возвращает `ReplicationCmd`.
- `Lexer`: последовательно выдаёт `Token`.
- `lookup`: выполняет поиск в таблице ключевых слов, доступной на этапе компиляции.

### Пулы узлов

- `AstArena`: единый пул узлов и пул ссылок на дочерние узлы; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: дескрипторы в виде индексов `u32`; `Span` фиксирует байтовый диапазон.
- `NodeList`: непрерывный диапазон дочерних узлов; `list_slice` и `list_iter` не требуют выделения памяти.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` и `Generic`.

### Выражения

- `Expr`: ссылки на столбцы, литералы, параметры, унарные/бинарные операции, предикаты серии `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, приведение типа, индексы, выбор полей, вызовы функций, `CASE`, массивы, конструкторы строк, подзапросы, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: квалифицированное имя, модификаторы типа, размерности массива и разобранный `SqlType`.

### Диагностика

- `Error`: категория, сообщение, номер строки, столбца и байтовое смещение; `sqlstate` возвращает `42601`, `54001` или `22025`, а `to_pg_diag` дополнительно сообщает позицию в исходном тексте.
- Если вложенность превышает `ParseOpt::max_depth` (по умолчанию 192, нулевое значение восстанавливает значение по умолчанию), возвращается `stack depth limit exceeded`.

## Контрольные проверки регрессии

Интеграционные тесты считывают все наборы Tier-1 из `tool/pg_manifest.json` и поочерёдно разбирают каждый оператор из `pg/src/test/regress/sql`.

Пропускаются только негативные примеры, помеченные в `expected` как ошибочные, а также фрагменты фикстуры, не отправляемые на сервер (развёртывание переменных psql `:name`, буферы запросов `\p`/`\r`); все остальные операторы Tier-1 должны разбираться без единой ошибки.
