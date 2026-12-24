# anydb_parser

SQL фронтенд за PostgreSQL 19: еднопасов DFA лексикален анализатор, плосък `AstArena` и рекурсивен низходящ синтактичен анализатор.

Обхваща заявки, DML, DDL, права, транзакции, диагностични инструкции, разширения за множество организации и команди за логическо репликиране; поддържа разширени целочислени типове от `i8` до `u128` и параметри `$n` / `:name`.

Идентификаторите и литералите се заимстват директно от изходния код; ключовите думи се класифицират чрез таблица `phf` на етапа на компилиране. Възлите на инструкции, изрази и клаузи се настаняват в непрекъснат пул от възли и се адресират чрез `StmtId`, `ExprAstId` и `NodeList`; отделният възел не аллокира `Box` или вложен `Vec`.

## Използване

Анализира заявки и проверява CTE и множествови операции:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Разпаряне на рекурсивен CTE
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

Анализира DML и проверява обработката на конфликти и `RETURNING`:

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

## Statement Coverage

Запитвания и манипулация на данни:

- `SELECT`: `WITH [RECURSIVE]`, множествови операции, групиращи множества, прозорци, `ORDER BY`/`LIMIT`/`FETCH`, заключване на редове, функции във `FROM`, `WITH ORDINALITY` и `ROWS FROM`.
- Векторните оператори `<->`, `<=>`, `<#>`, `<+>` се анализират според общия приоритет на операторите и могат да се появяват в целевите колонки, `WHERE` и `ORDER BY`.
- `INSERT`: многоредови `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Вентил за синтаксиса PG 19 `DO SELECT`: липса на `RETURNING`, липса на цел за арбитраж или конфликт на псевдоним при `RETURNING WITH` водят до връщане на `42601` на етапа на анализиране; когато се пренаписва само едната страна, явният псевдоним, който противоречи на стандартните `old`/`new` от другата страна, също поражда грешка.
- `UPDATE`: присъждане с `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, източник на join, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/път/`PROGRAM`, източник на данни чрез заявка и всички форми на опции.

DDL и права:

- `CREATE/ALTER/DROP ORG`, `USE ORG` и сесийни параметри, задавани чрез `SET`/`SHOW`/`RESET` (напр. `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Ограничения на колонки, ограничения на таблици, първични/външни ключове, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` с `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` и идентифициращи колонки.
- `INDEX` с `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, частични индекси и методи за достъп (включително операторните класове `vector_l2_ops`, `vector_cosine_ops` и `vector_ip_ops` за `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (списък на колонки и `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: конекционна строка, списък с публикации, `REFRESH`, `ENABLE`/`DISABLE` и опции.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Сигурност на ниво ред: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Управление и диагностика:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` с опции `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` и `FORMAT`, както и `DO $$ ... $$`.
- Служебни инструкции: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Инструкции на PostgreSQL, които не са моделирани отделно (напр. `REINDEX`), след проверка чрез съпоставяне на скоби се запазват като `Stmt::Generic` с ключовата дума и обхвата си; невалидни инструкции, започващи с неизвестна дума или цифра, се отхвърлят като грешки.

Протоколът за текстово репликиране на walsender се анализира чрез специална входна точка, която заобикаля SQL лексикалния анализатор и обхваща `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` и `START_REPLICATION`.

## Интерфейси

### Входни точки

- `parse`: анализира множество инструкции, разделени с `;`, и връща `Parsed` (съдържащ `AstArena` и списък от върхови `StmtId`).
- `parse_with`: анализира множество инструкции според `ParseOpt`; може да понижи ограничението за дълбочина на рекурсията.
- `parse_expression`: анализира един израз и връща арената и `ExprAstId`.
- `parse_expression_with`: анализира един израз според `ParseOpt`.
- `parse_replication_cmd`: анализира команда за репликиране на walsender и връща `ReplicationCmd`.
- `Lexer`: изпуска `Token` по един.
- `lookup`: Извлича данни от таблицата с ключови думи, дефинирана в компилационно време.

### Пулове от възли

- `AstArena`: единичен пул от възли и пул от връзки към подвъзли; предоставя методите `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` индексни дескриптори; `Span` записва байтов диапазон.
- `NodeList`: непрекъснат диапазон от подвъзли; `list_slice` и `list_iter` не изискват аллокация на памет.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` и `Generic`.

### Изрази

- `Expr`: препратки към колони, литерали, параметри, едноарни/двоарни операции, предикати от семейството `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, преобразувания на типове, индекси, избор на полета, извиквания на функции, `CASE`, масиви, конструктори на редове, подзапитвания, `EXISTS`, `COLLATE`, `AT TIME ZONE` и `DEFAULT`.
- `TypeName`: квалифицирани имена, модификатори на типове, размерности на масиви и разпознатият `SqlType`.

### Диагностика

- `Error`: категория, съобщение, номер на реда, номер на колоната и байтово отместване; `sqlstate` връща `42601`, `54001` или `22025`; `to_pg_diag` съдържа информация за местоположението.
- Ако дълбочината на вложеност надвишава `ParseOpt::max_depth` (стойност по подразбиране 192; нулева стойност възстановява стойността по подразбиране), се връща `stack depth limit exceeded`.

## Регресионна врата

Интеграционното тестване зарежда всички тестови набори от първо ниво от `tool/pg_manifest.json` и поотделно парсира всяка инструкция в `pg/src/test/regress/sql`.

Пропускат се само негативните примери, отбелязани като грешки в `expected`, както и фикстурните фрагменти, които никога няма да бъдат изпратени до сървъра (напр. разгъване на променливи в psql (`:name`) и команди за буфера на запитванията `\p`/`\r`); всички останали инструкции от първо ниво трябва успешно да се парсират — нулев брой неуспехи.
