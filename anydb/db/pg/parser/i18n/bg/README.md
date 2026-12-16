# anydb_parser

SQL фронтенд за PostgreSQL 19: еднопроходен DFA лексер, равна `AstArena` и рекурсивно-снизходещ парсер.

Покрива запитвания, DML, DDL, привилегии, транзакции, диагностични оператори, многоорганизационни разширения и команди за логическа репликация, с разширени цели числови типове от `i8` до `u128` и параметри `$n` / `:name`.

Идентификаторите и литералите се заемат директно от източника; ключовите думи се класифицират чрез таблица `phf` в момента на компилиране. Възелите на оператори, изрази и клаузи се настаняват в непрекъсната пул за възли, адресирани чрез `StmtId`, `ExprAstId` и `NodeList`; нито един възел не разпределя `Box` или вложено `Vec`.

## Usage

Разпарете запитване и инспектирайте CTE-та и множествените операции:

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

Разпарете DML и инспектирайте обработката на конфликти и `RETURNING`:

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

Използвайте `parse_expression`, когато разпарявате само изрази:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Разширени типове и параметри по име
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

- `SELECT`: `WITH [RECURSIVE]`, множествени операции, групиращи множества, прозорци, `ORDER BY`/`LIMIT`/`FETCH`, заключване на редове, функции в `FROM`, `WITH ORDINALITY` и `ROWS FROM`.
- Векторните оператори `<->`, `<=>`, `<#>`, `<+>` се разпарят с генеричен приоритет на операторите и могат да се появяват в целеви колони, `WHERE` и `ORDER BY`.
- `INSERT`: многоредови `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 синтактичен контрол за `DO SELECT`: липсващ `RETURNING`, липсваща цел на арбитража или конфликт на алиас в `RETURNING WITH` все връщат `42601` при парсиране; когато се препише само една страна, изричен алиас, който конфликува с по подразбиране `old`/`new` на другата страна, също предизвиква грешка.
- `UPDATE`: присъждане с `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, източник на join, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/път/`PROGRAM`, източник на запитване и всички форми на опции.

DDL и права:

- `CREATE/ALTER/DROP ORG`, `USE ORG` и сесийни параметри като `org` чрез `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Колонни ограничения, таблови ограничения, основни/външни ключове, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` с `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` и идентификационни колони.
- `INDEX` с `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, частични индекси и методи за достъп, включително операторните класове `vector_l2_ops`, `vector_cosine_ops` и `vector_ip_ops` за `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (списък с колони и `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: низ за връзка, списък публикации, `REFRESH`, `ENABLE`/`DISABLE` и опции.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Сигурност на ниво ред: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Управление и диагностика:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` с `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` и опции за `FORMAT`, както и `DO $$ ... $$`.
- Утилитни инструкции: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL изричения, които не са моделирани индивидуално (напр. `REINDEX`), запазват ключовите си думи и обхват като `Stmt::Generic` след преминаване на валидацията за съвпадение на скоби; невалидни изричения, започващи с неизвестна дума или цифра, се отхвърлят като грешки.

Протоколът за текстово реплициране на walsender се разпознава чрез посветена входна точка, която заобикаля SQL лексера и покрива `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` и `START_REPLICATION`.

## Интерфейси

### Входни точки

- `parse`: Разпознава множество изричения, разделени с `;`, и връща `Parsed` (обект `AstArena` плюс списък от горно-нивови `StmtId`).
- `parse_with`: Разпознава множество изричения според `ParseOpt`; лимитът за дълбочина на рекурсията може да се намали.
- `parse_expression`: Разпознава отделен израз и връща арената и `ExprAstId`.
- `parse_expression_with`: Разпознава отделен израз според `ParseOpt`.
- `parse_replication_cmd`: Разпознава команда за реплициране на walsender и връща `ReplicationCmd`.
- `Lexer`: Издава `Token` по един наведнъж.
- `lookup`: Извлича данни от таблицата с ключови думи, дефинирана в компилационно време.

### Пулове от възли

- `AstArena`: Единичен пул от възли и пул от връзки към подвъзли; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: дескриптори-индекси от тип `u32`; `Span` записва байтов диапазон.
- `NodeList`: Непреривен диапазон от подвъзли; `list_slice` и `list_iter` не изискват алокиране.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` и `Generic`.

### Изрази

- `Expr`: препратки към колони, литерали, параметри, унарни/бинарни операции, предикати от семейството `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, преобразувания, индексни изрази, избор на полета, повиквания на функции, `CASE`, масиви, конструктори на редове, подзапитвания, `EXISTS`, `COLLATE`, `AT TIME ZONE` и `DEFAULT`.
- `TypeName`: квалифицирани имена, модификатори на типове, размерности на масиви и разпознатият `SqlType`.

### Диагностика

- `Error`: категория, съобщение, ред, колона и байтов офсет; `sqlstate` връща `42601`, `54001` или `22025`; `to_pg_diag` включва текущата позиция.
- Ако дълбочината на вложеност надхвърли `ParseOpt::max_depth` (по подразбиране 192; нулева стойност възстановява стойността по подразбиране), се връща `stack depth limit exceeded`.

## Вратка за регресия

Интеграционните тестове зареждат всички тестови набори от ниво 1 от `tool/pg_manifest.json` и разпарсват всяко изявление в `pg/src/test/regress/sql` индивидуално.

Пропуска се само отрицателните примери, отбелязани като грешки в `expected`, и фрагментите от фикстурите, които никога не се изпращат към сървъра – като разширенията на psql променливи (`:name`) и командите `\p`/`\r` за буфера на запитванията; всички останали изявления от ниво 1 трябва да се разпарсват с нулеви неуспехи.
