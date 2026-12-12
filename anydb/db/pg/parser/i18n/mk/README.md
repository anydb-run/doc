# anydb_parser

PostgreSQL 19 SQL-преден дел: DFA-лексер за еден претекст, рамна `AstArena` и рекурзивен низходящ парсер.

Покрива прашања, DML, DDL, дозволи, трансакции, дијагностички изјави, проширувања за повеќекориснички и команди за логичко реплицирање, и обезбедува проширени целобројни типови `i8`..`u128` и параметри `$n` и `:name`.

Идентификаторите и литералите директно се позајмуваат од изворниот код, клучните зборови се класифицираат преку табела `phf` на време на компајлирање; јазлите на изјави, изрази и клаузули се чуваат во непрекинат пул од јазли и се адресираат со `StmtId`, `ExprAstId` и `NodeList`, а еден јазол не создава `Box` ни вгнездено `Vec`.

## Употреба

Парсирајте прашања и проверете CTE и операции со множества:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Парсирање на рекурзивен CTE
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

Парсирајте DML и проверете обработка на судири и `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES со повеќе реда, ON CONFLICT и RETURNING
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

Кога се парсираат само изрази, користете `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Проширени типови и именувани параметри
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Покритие на изјави

Прашања и операции со подато

- `SELECT`: `WITH [RECURSIVE]`, множества операции, групирачки множества, прозорци, `ORDER BY`/`LIMIT`/`FETCH`, заклучување редови, функции во `FROM`, `WITH ORDINALITY` и `ROWS FROM`.
- Векторските оператори `<->`, `<=>`, `<#>`, `<+>` се толкуваат со општата приоритетност на операторите и можат да се користат во целни колонки, `WHERE` и `ORDER BY`.
- `INSERT`: повеќередовни `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Синтаксиска вратила за `DO SELECT` во PG 19: недосташка на `RETURNING`, недосташка на арбитражна цел или судир на алијаси кај `RETURNING WITH` — сето тоа дава `42601` во фаза на толкување; при преработка на само една страна, експлицитен алијас што се судури со стандардните `old`/`new` од другата страна исто така дава грешка.
- `UPDATE`: доделување преку `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, извор за спој, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/патека/`PROGRAM`, извор од прашање и сите облици на опции.

DDL и дозволи:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, како и сесијски параметри како `tenant` преку `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Ограничувања на колонки, ограничувања на табели, главни и странски клучеви, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` кај `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, идентитетски колони.
- Кај `INDEX`: `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, делумни индекси и методи за пристап, вклучително класи на оператори `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` за `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (список на колони и `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: низа за поврзување, список на публикации, `REFRESH`, `ENABLE`/`DISABLE` и опции.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Безбедност на ниво на редови: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Контрола и дијагностика:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Опции `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` и `FORMAT` кај `EXPLAIN`, како и `DO $$ ... $$`.
- Структурирани алатнички изјави: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Изјавите во PostgreSQL што не се моделираат поединечно (како `REINDEX`) се зачувуваат како `Stmt::Generic` со клучниот збор и опсегот, откако ќе поминат проверка за усогласеност на заградите; неважечките изјави што започнуваат со непознат збор или број веднаш предизвикуваат грешка.

Протоколот за текст на walsender репликација се анализира преку посебен влезна точка, без да поминува низ SQL лексикер, и ги опфаќа `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` и `START_REPLICATION`.

## Интерфејси

### Влезни точки

- `parse`: ги анализира изјавите одделени со `;` и враќа `Parsed` (`AstArena` и листа на врвни `StmtId`).
- `parse_with`: ги анализира изјавите според `ParseOpt`, при што може да се намали горната граница на длабочината на рекурзијата.
- `parse_expression`: го анализира еден израз и враќа arena и `ExprAstId`.
- `parse_expression_with`: го анализира еден израз според `ParseOpt`.
- `parse_replication_cmd`: ја анализира една команда за walsender репликација и враќа `ReplicationCmd`.
- `Lexer`: поединечно ги произведува `Token`.
- `lookup`: бара во табелата со клучни зборови на време на компајлирање.

### Базени на јазли

- `AstArena`: единствен базен за јазли и базен за врски меѓу подјазли; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` индексни рачки; `Span` го бележи интервалот во бајтови.
- `NodeList`: непрекинат интервал на подјазли; `list_slice` и `list_iter` не бараат алокација.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` и `Generic`.

### Изрази

- `Expr`: референци за колони, литерали, параметри, унарни/бинарни операции, предикати од серијата `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, принудно преобразување, индексирање, избор на поле, повикување функција, `CASE`, низи, конструирање редови, подпрашања, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: квалификувано име, модификатори на типот, димензии на низа и анализиран `SqlType`.

### Дијагностика

- `Error`: категорија, порака, ред, колона и бајтовско поместување; `sqlstate` враќа `42601`, `54001` или `22025`, а `to_pg_diag` додава позиција на линијата.
- Кога длабочината на вгнездување ја надминува `ParseOpt::max_depth` (стандардно 192, нула ја враќа стандардната вредност), се враќа `stack depth limit exceeded`.

## Регресиони контроли

Интеграциските тестови го читаат целиот Tier-1 пакет од `tool/pg_manifest.json` и ги анализираат поединечно изјавите од `pg/src/test/regress/sql`.

Се прескокнуваат само негативните примери означени со `expected` како грешки, како и фрагментите од тестови што не се испраќаат до серверот (проширување на psql променливи `:name`, бафери за прашања со `\p`/`\r`); сите останати Tier-1 изјави поминуваат без ниту една грешка при анализа.
