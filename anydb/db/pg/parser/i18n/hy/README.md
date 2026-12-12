# anydb_parser

PostgreSQL 19 SQL-ի ճակատային մասը․ մեկանգամյա անցման DFA բառային վերլուծիչ, հարթ `AstArena` և ռեկուրսիվ վայրացման վերլուծիչ։

Ընդգրկում է հարցումներ, DML, DDL, իրավունքներ, գործարքներ, ախտորոշման հրահանգներ, բազմաժամանակ ընդլայնումներ և տրամաբանական կրկնօրինակման հրահանգներ, ինչպես նաև ապահովում է `i8`..`u128` ընդլայնված ամբողջ թվային տիպեր, `$n` և `:name` պարամետրեր։

Ծանուցիչներն ու լիտերալներն ուղղակիորեն վերցվում են սկզբնաղբյուրից, իսկ բանալի բառերը դասակարգվում են կոմպիլյացիայի ժամանակի `phf` աղյուսակով․ հրահանգների, արտահայտությունների և կետադրական հատվածների հանգույցները պահվում են շարունակական հանգույցների պուլում և հասցեագրվում են `StmtId`, `ExprAstId` ու `NodeList` միջոցով․ առանձին հանգույցում `Box` կամ ներդրված `Vec` չի առաջանում։

## Օգտագործում

Վերլուծել հարցումը և ստուգել CTE-ներն ու բազմությունների գործողությունները․

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Վերլուծել ռեկուրսիվ CTE-ն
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

Վերլուծել DML-ը և ստուգել հակասությունների մշակումն ու `RETURNING`-ը․

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Բազմատողանի VALUES, ON CONFLICT և RETURNING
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

Միայն արտահայտությունները վերլուծելիս օգտագործել `parse_expression`-ը․

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Ընդլայնված տիպեր և անվանված պարամետրեր
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Հրահանգների ընդգրկում

Հարցումներ և տվյալների մշակում․

- `SELECT`․ `WITH [RECURSIVE]`, բազմությունների գործողություններ, խմբավորման բազմություններ, պատուհաններ, `ORDER BY`/`LIMIT`/`FETCH`, տողերի կողպեքներ, `FROM` ֆունկցիաներ, `WITH ORDINALITY` և `ROWS FROM`։
- Վեկտորային `<->`, `<=>`, `<#>`, `<+>` օպերատորները վերլուծվում են ընդհանուր օպերատորների նախապատվության համաձայն և կարող են օգտագործվել թիրախային սյունակներում, `WHERE`-ում և `ORDER BY`-ում։
- `INSERT`․ բազմատողանի `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`։
- PG 19-ի `DO SELECT` սինտաքսիսի ստուգում․ `RETURNING`-ի բացակայությունը, հաշվարկի թիրախի բացակայությունը կամ `RETURNING WITH`-ի կեղծանունների հակասությունը վերլուծման փուլում հանգեցնում են `42601` սխալի․ երբ վերաձևակերպվում է միայն մեկ կողմը, ցուցադրված կեղծանունի և մյուս կողմի լռելյայն `old`/`new`-ի համընկնումը նույնպես համարվում է սխալ։
- `UPDATE`․ `SET` արժեքավորում, `FROM`, `WHERE CURRENT OF`, `RETURNING`։
- `DELETE`․ `USING`, `WHERE CURRENT OF`, `RETURNING`։
- `MERGE`․ `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, աղբյուրի միացում, `RETURNING`։
- `COPY`․ `FROM`/`TO`, `STDIN`/`STDOUT`/ուղի/`PROGRAM`, հարցման աղբյուր և տարբերակների բոլոր ձևերը։

DDL և իրավունքներ․

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, ինչպես նաև `SET`/`SHOW`/`RESET`-ի `tenant` և այլ նստաշրջանային պարամետրեր։
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`։
- Սյունակի սահմանափակումներ, աղյուսակի սահմանափակումներ, առանցքային և օտար առանցքներ, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)`-ի `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, ինքնաճանաչող սյունակներ։
- `INDEX`-ի `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, մասնակի ինդեքսներ և մուտքի մեթոդներ, ներառյալ `hnsw`/`ivfflat`-ի `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` օպերատորների դասերը։
- `CREATE/ALTER/DROP PUBLICATION`․ `FOR ALL TABLES`, `FOR TABLE` (սյունակների ցանկ և `WHERE`), `FOR TABLES IN SCHEMA`։
- `CREATE/ALTER/DROP SUBSCRIPTION`․ կապի տող, հրապարակումների ցանկ, `REFRESH`, `ENABLE`/`DISABLE` և տարբերակներ։
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`։
- Տողերի մակարդակի անվտանգություն․ `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`։
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`։

Կառավարում և ախտորոշում․

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`։
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`։
- `EXPLAIN`-ի `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` և `FORMAT` տարբերակները, ինչպես նաև `DO $$ ... $$`։
- Կառուցվածքային գործիքային հրահանգներ․ `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`։

PostgreSQL-ի այն հրահանգները, որոնք առանձին մոդելավորված չեն (օրինակ՝ `REINDEX`), կոճղերի զուգորդման ստուգումն անցնելուց հետո պահպանվում են որպես `Stmt::Generic`՝ կարևոր բառերն ու տիրույթը պահպանելով. անհայտ բառով կամ թվով սկսվող անօրինական հրահանգներն անմիջապես սխալ են առաջացնում։

walsender-ի տեքստային պատճենման արձանագրությունը վերլուծվում է առանձին մուտքային կետով՝ չանցնելով SQL-ի բառերի վերլուծիչի միջով, և ծածկում է `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ու `START_REPLICATION` հրահանգները։

## Միջերեսներ

### Մուտքային կետեր

- `parse`՝ վերլուծում է `;`-ով բաժանված մի քանի հրահանգ և վերադարձնում է `Parsed`-ը (`AstArena`-ն ու վերին մակարդակի `StmtId`-երի ցանկը)։
- `parse_with`՝ `ParseOpt`-ի համաձայն վերլուծում է մի քանի հրահանգ. կարելի է նվազեցնել ռեկուրսիայի խորության վերին սահմանը։
- `parse_expression`՝ վերլուծում է մեկ արտահայտություն և վերադարձնում է arena-ն ու `ExprAstId`-ը։
- `parse_expression_with`՝ `ParseOpt`-ի համաձայն վերլուծում է մեկ արտահայտություն։
- `parse_replication_cmd`՝ վերլուծում է walsender-ի պատճենման մեկ հրահանգ և վերադարձնում է `ReplicationCmd`-ը։
- `Lexer`՝ հերթականությամբ արտադրում է `Token`-ներ։
- `lookup`՝ որոնում է կոմպիլյացիայի ժամանակ կազմված կարևոր բառերի աղյուսակում։

### Հանգույցների պուլեր

- `AstArena`՝ մեկ հանգույցների պուլ և ենթահանգույցների կապերի պուլ. `push`, `push_expr`, `push_stmt`, `push_list`։
- `StmtId`, `ExprAstId`, `NodeId`՝ `u32` ինդեքսային հղումներ. `Span`-ը գրանցում է բայթերի միջակայքը։
- `NodeList`՝ շարունակական ենթահանգույցների միջակայք. `list_slice`-ն ու `list_iter`-ը պահանջում չեն հատկացում։
- `Stmt`՝ `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` և `Generic`։

### Արտահայտություններ

- `Expr`՝ սյունակի հղում, լիտերալ, պարամետր, մեկանդամ/երկանդամ գործողություններ, `IS` շարքի պատկերումներ, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, ուժեղացված փոխակերպում, ինդեքս, դաշտի ընտրություն, ֆունկցիայի կանչ, `CASE`, զանգված, տողի կառուցում, ենթահարցում, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`։
- `TypeName`՝ որակված անուն, տիպի ձևափոխիչներ, զանգվածի չափումներ և վերլուծված `SqlType`։

### Ախտորոշում

- `Error`՝ կատեգորիա, հաղորդագրություն, տող, սյունակ և բայթային շեղում. `sqlstate`-ը վերադարձնում է `42601`, `54001` կամ `22025`, իսկ `to_pg_diag`-ը ներառում է տեղայնացման տվյալները։
- Եթե ներդրվածության խորությունը գերազանցում է `ParseOpt::max_depth`-ը (ընդունված՝ 192, զրոյի դեպքում վերականգնվում է ընդունված արժեքը), վերադարձվում է `stack depth limit exceeded`։

## Վերադարձի ստուգման պահանջներ

Ինտեգրված թեստերը կարդում են `tool/pg_manifest.json`-ում նշված բոլոր Tier-1 հավաքածուները և հերթականությամբ վերլուծում `pg/src/test/regress/sql`-ի հրահանգները։

Բաց են թողնվում միայն `expected`-ում սխալ նշված բացասական օրինակները, ինչպես նաև psql-ի փոփոխականների ընդլայնումները (`:name`), `\p`/`\r` հարցումների բուֆերները և սերվերին չուղարկվող մյուս փորձարկման օգնական հատվածները. մնացած բոլոր Tier-1 հրահանգները պետք է վերլուծվեն առանց ձախողման։
