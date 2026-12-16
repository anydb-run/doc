# anydb_parser

SQL-фронтенд PostgreSQL 19: односторонний DFA-лексер, плоская `AstArena` и рекурсивный нисходящий парсер.

Покрывает запросы, DML, DDL, привилегии, транзакции, диагностические операторы, расширения мультиорганайзаций и команды логической репликации, а также расширенные целочисленные типы от `i8` до `u128` и параметры `$n` / `:name`.

Идентификаторы и литералы заимствуются непосредственно из исходного текста; ключевые слова классифицируются через компилируемую в рантайме `phf`-таблицу. Узлы операторов, выражений и клаузул размещаются в непрерывном пуле узлов, адресуемом через `StmtId`, `ExprAstId` и `NodeList`; ни один узел не выделяет `Box` или вложенный `Vec`.

## Использование

Разберите запрос и исследуйте CTE и операции над множествами:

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

Разберите DML и исследуйте обработку конфликтов и `RETURNING`:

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

Используйте `parse_expression`, когда нужно разобрать только выражения:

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

- `SELECT`: `WITH [RECURSIVE]`, операции над множествами, наборы группировки, окна, `ORDER BY`/`LIMIT`/`FETCH`, блокировка строк, функции в `FROM`, `WITH ORDINALITY` и `ROWS FROM`.
- Векторные операторы `<->`, `<=>`, `<#>`, `<+>` разбираются по общему приоритету операторов и могут использоваться в целевых столбцах, `WHERE` и `ORDER BY`.
- `INSERT`: многострочный `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Контроль синтаксиса `DO SELECT` в PG 19: отсутствие `RETURNING`, отсутствие цели арбитража или конфликт алиасов в `RETURNING WITH` возвращают ошибку `42601` на этапе разбора; если переписана только одна сторона, явный алиас, конфликтующий с умолчанными `old`/`new` на другой стороне, также вызывает ошибку.
- `UPDATE`: присваивание в `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, источник соединения, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/путь/`PROGRAM`, источник запроса и все формы опций.

DDL и привилегии:

- `CREATE/ALTER/DROP ORG`, `USE ORG` и параметры сессии, например `org`, через `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Ограничения столбцов, ограничения таблиц, первичные/внешние ключи, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` с `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` и столбцы-идентификаторы.
- `INDEX` с `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, частичные индексы и методы доступа, включая классы операторов `vector_l2_ops`, `vector_cosine_ops` и `vector_ip_ops` для `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (список столбцов и `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: строка подключения, список публикаций, `REFRESH`, `ENABLE`/`DISABLE` и параметры.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Безопасность на уровне строк: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Управление и диагностика:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` с опциями `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` и `FORMAT`, а также `DO $$ ... $$`.
- Вспомогательные команды: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Утверждения PostgreSQL, не моделируемые по отдельности (например, `REINDEX`), сохраняют свои ключевые слова и область видимости как `Stmt::Generic` после прохождения валидации соответствия скобок; невалидные утверждения, начинающиеся с неизвестного слова или числа, отклоняются как ошибки.

Протокол текстовой репликации walsender разбирается через выделенную точку входа, обходящую SQL-лексер, покрывающую `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` и `START_REPLICATION`.

## Интерфейсы

### Точки входа

- `parse`: Разбирает несколько утверждений, разделённых `;`, и возвращает `Parsed` (`AstArena` и список верхнеуровневых `StmtId`).
- `parse_with`: Разбирает несколько утверждений согласно `ParseOpt`; предел глубины рекурсии можно снизить.
- `parse_expression`: Разбирает одно выражение и возвращает арену и `ExprAstId`.
- `parse_expression_with`: Разбирает одно выражение согласно `ParseOpt`.
- `parse_replication_cmd`: Разбирает команду репликации walsender и возвращает `ReplicationCmd`.
- `Lexer`: Последовательно выдает `Token` по одному.
- `lookup`: Обращается к таблице ключевых слов времени компиляции.

### Пулы узлов

- `AstArena`: Единый пул узлов и пул связей дочерних узлов; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: индексные дескрипторы `u32`; `Span` записывает байтовый диапазон.
- `NodeList`: Непрерывный диапазон дочерних узлов; `list_slice` и `list_iter` не требуют выделения памяти.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` и `Generic`.

### Выражения

- `Expr`: Ссылки на столбцы, литералы, параметры, унарные/бинарные операции, предикаты семейства `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, приведения типов, индексы, выбор полей, вызовы функций, `CASE`, массивы, конструкторы строк, подзапросы, `EXISTS`, `COLLATE`, `AT TIME ZONE` и `DEFAULT`.
- `TypeName`: Квалифицированные имена, модификаторы типов, размерности массивов и разобранный `SqlType`.

### Диагностика

- `Error`: Категория, сообщение, строка, столбец и байтовое смещение; `sqlstate` возвращает `42601`, `54001` или `22025`; `to_pg_diag` включает онлайн-позицию.
- Если глубина вложенности превышает `ParseOpt::max_depth` (по умолчанию 192; нулевое значение восстанавливает значение по умолчанию), возвращается `stack depth limit exceeded`.

## Контроль регрессии

Интеграционные тесты загружают все наборы Tier-1 из `tool/pg_manifest.json` и по отдельности разбирают каждый оператор в `pg/src/test/regress/sql`.

Пропускаются только отрицательные примеры, помеченные как ошибки в `expected`, и фрагменты фикстур, которые никогда не отправляются на сервер — такие как раскрытие переменных psql (`:name`) и команды `\p`/`\r` буфера запросов; все оставшиеся операторы Tier-1 должны разбираться без единой ошибки.
