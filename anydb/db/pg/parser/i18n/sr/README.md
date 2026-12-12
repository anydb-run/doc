# anydb_parser

PostgreSQL 19 SQL предњи део: DFA лексер са једним преласком, равна `AstArena` и парсер методом рекурзивног спуштања.

Обухвата упите, DML, DDL, дозvole, трансакције, дијагностичке изјаве, проширења за више корисника и команде логичке репликације, те нуди проширене цели бројне типове `i8`..`u128` и параметре `$n` и `:name`.

Идентификатори и литерали се директно позајмљују из изворног кода, док се кључне речи класификују преко `phf` табеле у време компилације; чворови изјави, израза и клаузула смештени су у континуирани пул чворова, адресирани кроз `StmtId`, `ExprAstId` и `NodeList`, при чему појединачан чвор не ствара `Box` нити уложено `Vec`.

## Коришћење

Парсирање упита и провера CTE-ова и скупних операција:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Парсирање рекурзивног CTE-а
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

Парсирање DML-а и провера обраде сукоба и `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Вишеразни VALUES, ON CONFLICT и RETURNING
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

За парсирање само израза користити `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Проширени типови и именовани параметри
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Обухват изјави

Упити и операције са подацима:

- `SELECT`: `WITH [RECURSIVE]`, скупне операције, груписани скупови, прозорске функције, `ORDER BY`/`LIMIT`/`FETCH`, закључавања редова, функције у `FROM`, `WITH ORDINALITY` и `ROWS FROM`.
- Векторски оператори `<->`, `<=>`, `<#>` и `<+>` парсирају се према општем приоритету оператора и могу се користити у циљним колонама, `WHERE` и `ORDER BY`.
- `INSERT`: вишеразни `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Синтаксна контрола PG 19 `DO SELECT`: одсуство `RETURNING`, одсуство циља за арбитражу или сукоб алијаса у `RETURNING WITH` враћају `42601` у фази парсирања; при преписивању само једне стране, експлицитни алијас који се подудара са подразумеваним `old`/`new` на другој страни такође даје грешку.
- `UPDATE`: доделе у `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, повезивање извора, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/путања/`PROGRAM`, извор упита и сви облици опција.

DDL и дозvole:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, као и сесијски параметри попут `tenant` у `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Ограничења колона, ограничења табела, главни и страни кључеви, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` у `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, колоне за идентификацију.
- Опције `INDEX`: `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, делимични индекси и приступни методи, укључујући класе оператора `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` за `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (са списком колона и `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: низ за повезивање, списак публикација, `REFRESH`, `ENABLE`/`DISABLE` и опције.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Безбедност на нивоу реда: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Контрола и дијагностика:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Опције за `EXPLAIN`: `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` и `FORMAT`, као и `DO $$ ... $$`.
- Инструменталне изјаве: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL инструкције које нису појединачно моделиране (као што је `REINDEX`) након успешног проверавања упаривања заграда задржавају кључне речи и опсег као `Stmt::Generic`; неважеће инструкције које почињу непознатом речи или бројем одмах резултирају грешком.

walsender протокол репликације текста анализира се преко засебне улазне тачке, без проласка кроз SQL лексички аналитичар, и обухвата `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` и `START_REPLICATION`.

## Интерфејси

### Улазне тачке

- `parse`: анализира више инструкција одвојених са `;` и враћа `Parsed` (`AstArena` и листу врхунских `StmtId`).
- `parse_with`: анализира више инструкција према `ParseOpt`; могуће је смањити горњу границу дубине рекурзије.
- `parse_expression`: анализира један израз и враћа арену и `ExprAstId`.
- `parse_expression_with`: анализира један израз према `ParseOpt`.
- `parse_replication_cmd`: анализира једну walsender команду репликације и враћа `ReplicationCmd`.
- `Lexer`: по један производи `Token`.
- `lookup`: претрагује табелу кључних речи из фазе компилације.

### Базени чворова

- `AstArena`: један базен чворова и базен линкова подчворова; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` индексни хендлови; `Span` бележи интервал бајтова.
- `NodeList`: непрекинути опсег подчворова; `list_slice` и `list_iter` не захтевају алокацију.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` и `Generic`.

### Изрази

- `Expr`: референце на колоне, литерали, параметри, једноарни/двоарни оператори, предикати из серије `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, принудне конверзије, индекси, избор поља, позиви функција, `CASE`, низови, конструкције редова, подупити, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: квалификована имена, модификатори типова, димензије низова и анализиран `SqlType`.

### Дијагностика

- `Error`: категорија, порука, ред, колона и бајтовски помак; `sqlstate` враћа `42601`, `54001` или `22025`, а `to_pg_diag` прилаже положај у изворном коду.
- Ако дубина унаштревања премаши `ParseOpt::max_depth` (подразумевано 192; нула враћа подразумевану вредност), враћа се `stack depth limit exceeded`.

## Регресиони прагови

Интегрисани тестови читају све Tier-1 пакете из `tool/pg_manifest.json` и појединачно анализирају инструкције из `pg/src/test/regress/sql`.

Прескачу се само негативни примери означени као грешка у `expected`, као и фрагменти фикстура који се не шаљу на сервер, попут проширења psql променљивих (`:name`) и бафера упита са `\p`/`\r`; све остале Tier-1 инструкције имају нулу грешака анализе.
