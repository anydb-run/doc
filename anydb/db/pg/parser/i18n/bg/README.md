# anydb_parser

SQL фронтенд за PostgreSQL 19: DFA лексикатор за еднократно сканиране, плосък `AstArena` и рекурсивен низходящ анализатор.

Обхваща заявки, DML, DDL, разрешения, транзакции, диагностични инструкции, разширения за многопотребителска среда и команди за логическа репликация, като предоставя разширени целочислени типове `i8`..`u128` и параметри `$n` и `:name`.

Идентификаторите и литералите се заемат директно от изходния код, а ключовите думи се категоризират чрез компилационна таблица `phf`; възлите на инструкции, изрази и клаузи се съхраняват в непрекъснат пул от възли и се адресират чрез `StmtId`, `ExprAstId` и `NodeList`, като отделен възел не създава `Box` или вложен `Vec`.

## Използване

Анализ на заявки и проверка на CTE и операции с множества:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Анализ на рекурсивен CTE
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

Анализ на DML и проверка на обработката на конфликти и `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Многоредови VALUES, ON CONFLICT и RETURNING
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

При анализ само на изрази използвайте `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Разширени типове и именувани параметри
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Покритие на инструкциите

Заявки и операции с данни:

- `SELECT`: `WITH [RECURSIVE]`, операции с множества, множества за групиране, прозорци, `ORDER BY`/`LIMIT`/`FETCH`, блокиране на редове, функции във `FROM`, `WITH ORDINALITY` и `ROWS FROM`.
- Векторните оператори `<->`, `<=>`, `<#>` и `<+>` се анализират според приоритета на общите оператори и могат да се използват в целевия списък, `WHERE` и `ORDER BY`.
- `INSERT`: многоредови `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Синтаксисна валидация на `DO SELECT` в PG 19: липсата на `RETURNING`, липсата на арбитърска цел или конфликт на псевдонима в `RETURNING WITH` водят до грешка `42601` по време на анализа; при преписване само на едната страна явният псевдоним, който съвпада по име с дефолтните `old`/`new` от другата страна, също поражда грешка.
- `UPDATE`: присвоявания чрез `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, свързване с източник, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/път/`PROGRAM`, източник на заявка и всички форми на опции.

DDL и разрешения:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, както и сесийни параметри като `tenant` при `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Ограничения на колони и таблици, първични и чужди ключове, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` със `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` и идентифициращи колони.
- Опции на `INDEX` — `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, частични индекси и методи за достъп, включително класовете оператори `vector_l2_ops`, `vector_cosine_ops` и `vector_ip_ops` за `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (списък на колони и `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: свързващи низове, списък с публикации, `REFRESH`, `ENABLE`/`DISABLE` и опции.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Безопасност на ниво редове: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Контрол и диагностика:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Опции на `EXPLAIN` — `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` и `FORMAT`, както и `DO $$ ... $$`.
- Инструкции за структурни инструменти: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL изреченията, които не са моделирани поотделно (например `REINDEX`), запазват ключовата дума и обхвата като `Stmt::Generic` след като преминат проверката за съответствие на скоби; невалидни изречения, започващи с неизвестна дума или цифра, генерират грешка директно.

Текстовият протокол за репликация на walsender се анализира от отделен входен пункт, без да преминава през лексикалния анализатор на SQL, и обхваща `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` и `START_REPLICATION`.

## Интерфейс

### Входен пункт

- `parse`: Анализира множество изречения, разделени с `;`, и връща `Parsed` (`AstArena` и списък с `StmtId` на най-високо ниво).
- `parse_with`: Анализира множество изречения според `ParseOpt`; горната граница на дълбочината на рекурсията може да се намали.
- `parse_expression`: Анализира един израз и връща арена и `ExprAstId`.
- `parse_expression_with`: Анализира един израз според `ParseOpt`.
- `parse_replication_cmd`: Анализира една команда за репликация на walsender и връща `ReplicationCmd`.
- `Lexer`: Последователно генерира `Token`.
- `lookup`: Извършва търсене в таблицата с ключови думи на етапа на компилиране.

### Басейни за възли

- `AstArena`: Единен басейн за възли и басейн за връзки между подвъзли; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: Дръжки с индекси от тип `u32`; `Span` записва байтовия диапазон.
- `NodeList`: Непрекъснат диапазон от подвъзли; `list_slice` и `list_iter` не изискват аллокация.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` и `Generic`.

### Изрази

- `Expr`: Препратки към колони, литерали, параметри, едноарни/двоарни операции, предикати от серията `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, принудително преобразуване, индексация, избор на полета, извикване на функции, `CASE`, масиви, конструирани редове, подзапитвания, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: Квалифицирани имена, типове модификатори, размерности на масиви и анализиран `SqlType`.

### Диагностика

- `Error`: Категория, съобщение, ред, колона и байтово отместване; `sqlstate` връща `42601`, `54001` или `22025`, а `to_pg_diag` включва позицията в кода.
- Ако дълбочината на вложеност надхвърли `ParseOpt::max_depth` (по подразбиране 192; нулева стойност възстановява стойността по подразбиране), се връща `stack depth limit exceeded`.

## Контрол за регресионни тестове

Интеграционните тестове четат всички пакети от Tier-1 в `tool/pg_manifest.json` и анализират изреченията от `pg/src/test/regress/sql` поотделно.

Пропускат се единствено отрицателните примери, отбелязани с `expected` като грешка, както и фрагментите от приспособления, които не се изпращат към сървъра — разгръщане на променливи на psql (`:name`) и буфери за запитвания чрез `\p`/`\r`; всички останали изречения от Tier-1 се анализират без грешки.
