# anydb_parser

PostgreSQL 19 SQL фронтенд: лексер со едно поминување DFA, рамен `AstArena` и парсер со рекурзивно спуштање.

Опфаќа прашања, DML, DDL, привилегии, трансакции, дијагностички изјави, екстензии за повеќе организации и команди за логичка репликација, со проширени целобројни типови од `i8`..`u128` и параметри `$n` / `:name`.

Идентификаторите и литералите се позајмени директно од изворот; клучните зборови се класифицираат преку табела `phf` во време на компајлирање. Јазлите за изјави, изрази и клаузули се наоѓаат во континуиран базен на јазли адресиран со `StmtId`, `ExprAstId` и `NodeList`; ниту еден поединечен јазол не алоцира `Box` или вгнезден `Vec`.

## Употреба

Парсирајте прашање и проверете CTE и операции со множества:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Парсирај рекурзивен CTE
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

Парсирајте DML и проверете ракување со конфликти и `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Повеќередни VALUES, ON CONFLICT и RETURNING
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

Користете `parse_expression` кога парсирате само изрази:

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

## Покриеност на изјави

Прашања и манипулација со податоци:

- `SELECT`: `WITH [RECURSIVE]`, операции со множества, групирачки множества, прозорци, `ORDER BY`/`LIMIT`/`FETCH`, заклучување на редови, функции во `FROM`, `WITH ORDINALITY` и `ROWS FROM`.
- Векторските оператори `<->`, `<=>`, `<#>`, `<+>` се парсираат со генеричка предност на операторите и може да се појават во целните колони, `WHERE` и `ORDER BY`.
- `INSERT`: повеќередни `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Ограничувања на синтаксата на `DO SELECT` во PG 19: недостигот на `RETURNING`, недостигот на цел за арбитража или судирот на алијасот во `RETURNING WITH` сите враќаат `42601` при парсирање; кога е преработена само едната страна, експлицитен алијас што се судира со стандардните `old`/`new` на другата страна исто така предизвикува грешка.
- `UPDATE`: доделување преку `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, извор за спојување, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/патека/`PROGRAM`, извор на прашање и сите облици на опции.

DDL и привилегии:

- `CREATE/ALTER/DROP ORG`, `USE ORG` и сесиски параметри како што е `org` преку `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Ограничувања на колоните, ограничувања на табелите, главни/туѓи клучеви, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` со `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` и идентитетски колони.
- `INDEX` со `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, делумни индекси и методи за пристап, вклучувајќи ги класите на оператори `vector_l2_ops`, `vector_cosine_ops` и `vector_ip_ops` за `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (листа на колони и `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: низа за поврзување, листа на публикации, `REFRESH`, `ENABLE`/`DISABLE` и опции.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Безбедност на ниво на редици: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Контрола и дијагностика:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` со опциите `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` и `FORMAT`, како и `DO $$ ... $$`.
- Утилитарни изјави: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL изјави што не се моделирани поединечно (на пр. `REINDEX`) ги задржуваат нивните клучни зборови и опсег како `Stmt::Generic` по поминување на валидацијата за совпадување на загради; невалидните изјави што започнуваат со непознат збор или број се одбиваат како грешки.

Текстуалниот репликациски протокол на walsender се парсира преку посветена влезна точка што го заобиколува SQL лексерот, покривајќи го `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` и `START_REPLICATION`.

## Интерфејси

### Влезни точки

- `parse`: Парсира повеќе изјави одвоени со `;` и враќа `Parsed` (еден `AstArena` плус листа на врвни `StmtId`s).
- `parse_with`: Парсира повеќе изјави според `ParseOpt`; лимитот за длабочина на рекурзија може да се намали.
- `parse_expression`: Парсира единечен израз и враќа арената и `ExprAstId`.
- `parse_expression_with`: Парсира единечен израз според `ParseOpt`.
- `parse_replication_cmd`: Парсира walsender репликациска команда и враќа `ReplicationCmd`.
- `Lexer`: Емитува `Token`s поединечно.
- `lookup`: Консултира табелата на клучни зборови во време на компилација.

### Скршишта за јазли

- `AstArena`: Едно скршиште за јазли и скршиште за врски на под-јазли; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` индексни рачки; `Span` забележува опсег на бајти.
- `NodeList`: Континуиран опсег на под-јазли; `list_slice` и `list_iter` не бараат алокација.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` и `Generic`.

### Изрази

- `Expr`: Референци на колони, литерали, параметри, униарни/бинарни операции, предикати од `IS`-семеството, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, кастињања, субскриптии, селектирање на полиња, повикувања на функции, `CASE`, арејии, конструктори на редуви, подизпрашања, `EXISTS`, `COLLATE`, `AT TIME ZONE` и `DEFAULT`.
- `TypeName`: Квалифицирани имиња, модификатори на типови, димензии на арејии и парсираното `SqlType`.

### Дјагностика

- `Error`: Категорија, порака, линија, колона и бајт-одмествање; `sqlstate` враќа `42601`, `54001` или `22025`; `to_pg_diag` ја вклучува позицијата во изворот.
- Ако длабочината на вложување ја надминува `ParseOpt::max_depth` (по основно 192; нулта вредност го вратува основното), се враќа `stack depth limit exceeded`.

## Регресиска контрола

Интегриските тестови ги вчитуваат сите Tier-1 колекции од `tool/pg_manifest.json` и поединечно ги анализираат сите изјави во `pg/src/test/regress/sql`.

Само негативни примери означени како грешки во `expected`, и фрагменти од fixture што никогаш не се праќаат на серверот — како psql проширувања на променливи (`:name`) и `\p`/`\r` команди за буфер на упити — се прескачуваат; сите преостанати Tier-1 изјави мора да се анализираат со нула неуспеси.
