# anydb_parser

PostgreSQL 19 SQL-преден дел: еднопасен DFA-лексер, сплескан `AstArena` и рекурзивно низходяш парсер.

Покрива претреси, DML, DDL, привилегии, трансакции, изјави за дијагностицирање, проширувања за повеќе организации и команди за логичка репликација; поддржува проширени целобројни типови од `i8` до `u128` и параметри `$n` / `:name`.

Идентификаторите и литералите директно се позајмуваат од изворниот код; клучните зборови се класифицираат преку компилирачка `phf` табела. Јазлите на изјави, изрази и клаузули се сместуваат во континуирана пулска на јазли и се адресираат преку `StmtId`, `ExprAstId` и `NodeList`; за поединечен јазел не се доделува `Box` ниту се користи вгнезден `Vec`.

## Употреба

Парсирање на претреси и проверка на CTE и операции над множества:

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

Парсирање на DML и проверка на обработката на судири и `RETURNING`:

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

## Покриеност на изјави

Прашања и манипулација со податоци:

- `SELECT`: `WITH [RECURSIVE]`, операции над множества, групирачки множества, прозорци, `ORDER BY`/`LIMIT`/`FETCH`, заклучување на редови, функции во `FROM`, `WITH ORDINALITY` и `ROWS FROM`.
- Векторските оператори `<->`, `<=>`, `<#>` и `<+>` се парсираат според приоритетот на општите оператори и може да се појават во списокот на цели, `WHERE` и `ORDER BY`.
- `INSERT`: повеќередни `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 — синтаксички вентил за `DO SELECT`: отсуството на `RETURNING`, отсуството на цел за арбитража или судир на алијаси кај `RETURNING WITH` ќе вратат `42601` на фаза на парсирање; кога се преписува само едната страна, експлицитен алијас што се судира со стандардните `old`/`new` на другата страна исто така предизвикува грешка.
- `UPDATE`: доделување преку `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, извор за спојување, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/патека/`PROGRAM`, извор на податоци преку претрес и сите облици на опции.

DDL и привилегии:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, како и сесиски параметри поставени преку `SET`/`SHOW`/`RESET` (на пример `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Ограничувања на колони, ограничувања на табели, главни/странски клучеви, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` со `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` и идентитетски колони.
- `INDEX` со `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, делумни индекси и пристапни методи (вклучувајќи ги операторските класи `vector_l2_ops`, `vector_cosine_ops` и `vector_ip_ops` за `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (со список на колони и `WHERE`) и `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: конекциски низи, списоци на публикации, `REFRESH`, `ENABLE`/`DISABLE` и опции.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Безбедност на ниво на редици: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Контрола и дијагностика:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` со опции `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` и `FORMAT`, како и `DO $$ ... $$`.
- Уполезни изјави: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-изјавите што не се моделираат одделно (на пример `REINDEX`) се задржуваат како `Stmt::Generic` по проверката за соодветствување на заградите, заедно со нивниот клучен збор и опсег; неважечки изјави што започнуваат со непознат збор или број се одбиваат како грешка.

Текстуалниот протокол за репликација на walsender се парсира преку посебна влезна точка што го заобиколува SQL-лексерот и ги опфаќа `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` и `START_REPLICATION`.

## Интерфејси

### Влезни точки

- `parse`: ги парсира повеќе изјави одделени со `;` и враќа `Parsed` (што содржи `AstArena` и список на врвни `StmtId`).
- `parse_with`: ги парсира повеќе изјави според `ParseOpt`; може да ја намали границата на длабочина на рекурзијата.
- `parse_expression`: го парсира еден израз и враќа arena и `ExprAstId`.
- `parse_expression_with`: го парсира еден израз според `ParseOpt`.
- `parse_replication_cmd`: ги парсира командите за репликација на walsender и враќа `ReplicationCmd`.
- `Lexer`: ги испорачува `Token` еден по еден.
- `lookup`: Консултира табелата на клучни зборови во време на компилација.

### Скршишта за јазли

- `AstArena`: единствена пулска на јазли и пулска за поврзување на подјазлите; ги нуди методите `push`, `push_expr`, `push_stmt` и `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: рачки-индекси од `u32`; `Span` го бележи опсегот во бајти.
- `NodeList`: континуиран опсег на подјазли; `list_slice` и `list_iter` не бараат доделување меморија.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` и `Generic`.

### Изрази

- `Expr`: референци на колони, литерали, параметри, унарни/бинарни операции, предикати од семејството `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, конверзии на типови, индекси, избор на полиња, повици на функции, `CASE`, низи, конструктори на редови, подпрашања, `EXISTS`, `COLLATE`, `AT TIME ZONE` и `DEFAULT`.
- `TypeName`: квалификувани имиња, модификатори на типови, димензии на низи и анализираното `SqlType`.

### Дјагностика

- `Error`: категорија, порака, број на ред, број на колона и бајтовски помак; `sqlstate` враќа `42601`, `54001` или `22025`; `to_pg_diag` содржи информации за позицијата.
- Ако длабочината на вгнездување ја надминува `ParseOpt::max_depth` (стандардна вредност 192; нулта вредност ја враќа стандардната), се враќа `stack depth limit exceeded`.

## Контрола за регресија

Интеграциските тестови ги вчитуваат сите тест-свитчи од првото ниво од `tool/pg_manifest.json` и поединечно ги анализираат сите изјави во `pg/src/test/regress/sql`.

Се прескокнуваат само негативните примери означени како грешки во `expected`, како и фрагментите од фикстури кои никогаш не се испраќаат до серверот (како проширувањето на променливи во psql (":name") и командите за бафер за прашања `\p`/`\r`); сите преостанати изјави од првото ниво мора успешно да поминат анализа, со нула неуспеси.
