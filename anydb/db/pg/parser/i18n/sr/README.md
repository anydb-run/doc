# anydb_parser

PostgreSQL 19 SQL фронтенд: једнопролазни DFA лексер, равна `AstArena` и рекурзивни низлазни парсер.

Обухвата упите, DML, DDL, дозволе, трансакције, дијагностичке инструкције, проширења за више организација и команде логичке репликације; подржава проширене цеобројне типове од `i8` до `u128` и параметре `$n` / `:name`.

Идентификатори и литерали директно се позајмљују из изворног кода; кључне речи се класификују преко `phf` табеле израчунате при компајлирању. Чворови инструкција, израза и клаузула смештени су у непрекидном базену чворова и адресирају се помоћу `StmtId`, `ExprAstId` и `NodeList`; за појединачни чвор не додељује се `Box` нити уложено `Vec`.

## Употреба

Парсирање упита и провера CTE-ова и скупних операција:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Parsiranje rekurzivnog CTE-a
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
  // VALUES са више редова, ON CONFLICT и RETURNING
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

За парсирање само израза користи `parse_expression`:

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

## Pokrivenost izjava

Upiti i manipulacija podacima:

- `SELECT`: `WITH [RECURSIVE]`, скупне операције, скупови груписања, прозор, `ORDER BY`/`LIMIT`/`FETCH`, закључавање редова, функције у `FROM`, `WITH ORDINALITY` и `ROWS FROM`.
- Векторски оператори `<->`, `<=>`, `<#>` и `<+>` парсирају се према приоритету уопштених оператора и могу се појавити у циљним колонама, `WHERE` и `ORDER BY`.
- `INSERT`: više redova `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 гејтовање синтаксе `DO SELECT`: одсуство `RETURNING`, одсуство циља за арбитражу или сукоб алијаса у `RETURNING WITH` доводе до враћања кода грешке `42601` током парсирања; када се преразује само једна страна, експлицитни алијас који се сукобљава са подразумеваним `old`/`new` са друге стране такође изазива грешку.
- `UPDATE`: dodela `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, izvor za spajanje, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/путања/`PROGRAM`, извор података упита и сви облици опција.

DDL i privilegije:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, као и сесиони параметри подешени помоћу `SET`/`SHOW`/`RESET` (нпр. `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Ограничења колона, ограничења табела, примарни/страни кључеви, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` са `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` и идентитетске колоне.
- `INDEX` са `UNIQUE`, `CONCURRENTLY` и `INCLUDE`, делимични индекси и приступни методи (укључујући операторске класе `vector_l2_ops`, `vector_cosine_ops` и `vector_ip_ops` за `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (са списком колона и `WHERE`) и `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: низ за повезивање, списак публикација, `REFRESH`, `ENABLE`/`DISABLE` и опције.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Bezbednost na nivou redova: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Kontrole i dijagnostika:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` са опцијама `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` и `FORMAT`, као и `DO $$ ... $$`.
- Утилитарне инструкције: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL инструкције које нису засебно моделиране (нпр. `REINDEX`) задржавају се као `Stmt::Generic` након провере подударања заграда; неважеће инструкције које почињу непознатом речи или бројем одбијају се као грешке.

Текстуални протокол репликације walsender парсира се преко посвећене улазне тачке која заобилази SQL лексер и обухвата `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` и `START_REPLICATION`.

## Интерфејси

### Улазне тачке

- `parse`: парсира више инструкција одвојених тачком-зарезом и враћа `Parsed` (који садржи `AstArena` и листу врхунских `StmtId`).
- `parse_with`: парсира више инструкција према `ParseOpt`; може да смањи ограничење дубине рекурзије.
- `parse_expression`: парсира један израз и враћа арену и `ExprAstId`.
- `parse_expression_with`: парсира један израз према `ParseOpt`.
- `parse_replication_cmd`: парсира команду репликације walsender и враћа `ReplicationCmd`.
- `Lexer`: излази по један `Token`.
- `lookup`: Упитка табелу кључних речи у време компилације.

### Скупови чворова

- `AstArena`: један базен чворова и један базен линкова за подчворе; пружа методе `push`, `push_expr`, `push_stmt` и `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` индексни хендлови; `Span` бележи распон бајтова.
- `NodeList`: непрекидни распон подчворова; `list_slice` и `list_iter` не захтевају доделу меморије.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` i `Generic`.

### Изрази

- `Expr`: referenciranje kolona, literalne vrednosti, parametri, unarni/binarni operatori, predikati porodice `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, konverzija tipova, indeksiranje, izbor polja, pozivi funkcija, `CASE`, nizovi, konstruktori redova, podupiti, `EXISTS`, `COLLATE`, `AT TIME ZONE` i `DEFAULT`.
- `TypeName`: kvalifikovana imena, modifikatori tipova, dimenzije nizova i analizirani `SqlType`.

### Дијагностика

- `Error`: kategorija, poruka, broj reda, broj kolone i bajtovski pomak; `sqlstate` vraća `42601`, `54001` ili `22025`; `to_pg_diag` sadrži informacije o položaju.
- Ako dubina ugnežđavanja prekorači `ParseOpt::max_depth` (podrazumevana vrednost 192; nula vraća podrazumevanu vrednost), vraća se `stack depth limit exceeded`.

## Kontrola regresije

Integritetni testovi učitavaju sve testne pakete prvog nivoa iz `tool/pg_manifest.json` i redom analiziraju svaku instrukciju u `pg/src/test/regress/sql`.

Preskaču se samo negativni primeri označeni kao greške u `expected`, kao i delovi fixture-a koji se nikada ne šalju serveru (poput proširivanja psql promenljivih (`:name`) i komandi za upitni bafer `\p`/`\r`); sve ostale instrukcije prvog nivoa moraju uspešno proći analizu, bez ijednog neuspeha.
