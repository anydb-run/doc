# anydb_parser

PostgreSQL 19 SQL ճակատային մաս․ մեկանցք DFA լեզվաբան, հարթ `AstArena` և վերադարձային վայրէջքի վերլուծիչ։

Ծածկող հարցումներ, DML, DDL, իրավունքներ, գործարքներ, ախտորոշման հրահանգներ, բազմակազմակերպ ընդլայնումներ և տրամաբանական պատճենման հրահանգներ, աջակցություն `i8`-ից մինչև `u128` ընդլայնված ամբողջ թվերի տիպերին, ինչպես նաև `$n` / `:name` պարամետրերին։

Ծանուցիչներն ու լիտերալներն անմիջապես վերցվում են սկզբնաղբյուրից․ բանալի բառերը դասակարգվում են կոմպիլյացիայի ժամանակի `phf` աղյուսակի միջոցով։ Հրահանգների, արտահայտությունների և կետադրական հատվածների հանգույցները գտնվում են հանգույցների շարունակական պուլում և հասցեավորվում են `StmtId`, `ExprAstId` ու `NodeList` միջոցով․ առանձին հանգույցների համար `Box` կամ ներդրված `Vec` չի հատկացվում։

## Կիրառում

Վերլուծել հարցումը և ստուգել CTE-ներն ու բազմությունների գործողությունները․

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Վերլուծել ռեկուրսիվ CTE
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
  // Բազմատող VALUES, ON CONFLICT և RETURNING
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

## Կարգադրությունների ծածկույթ

Հարցումներ և տվյալների մշակում՝

- `SELECT`․ `WITH [RECURSIVE]`, բազմությունների գործողություններ, խմբավորման բազմություններ, պատուհաններ, `ORDER BY`/`LIMIT`/`FETCH`, տողերի կողպեքներ, `FROM` ֆունկցիաներ, `WITH ORDINALITY` և `ROWS FROM`։
- Վեկտորային գործողությունները `<->`, `<=>`, `<#>`, `<+>` վերլուծվում են ընդհանուր գործողությունների նախապատվության համաձայն և կարող են հայտնվել թիրախային սյունակներում, `WHERE`-ում և `ORDER BY`-ում։
- `INSERT`: բազմաձև `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`։
- PG 19 `DO SELECT` սինտաքսիսի պատուհանակետեր․ `RETURNING`-ի բացակայությունը, հաշտեցման թիրախի բացակայությունը կամ `RETURNING WITH` կեղծանունների հակասությունը վերլուծության փուլում կվերադարձնեն `42601`․ երբ վերագրվում է միայն մեկ կողմը, մյուս կողմի ենթադրյալ `old`/`new`-ի հետ հակասվող հստակ կեղծանունները նույնպես կառաջացնեն սխալ։
- `UPDATE`: `SET` նշանակում, `FROM`, `WHERE CURRENT OF`, `RETURNING`։
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`։
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, միացման աղբյուր, `RETURNING`։
- `COPY`․ `FROM`/`TO`, `STDIN`/`STDOUT`/ուղի/`PROGRAM`, հարցման տվյալների աղբյուրներ և տարբերակների բոլոր ձևերը։

DDL և իրավունքներ:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, ինչպես նաև `SET`/`SHOW`/`RESET` միջոցով սահմանված նստաշրջանային պարամետրերը (օրինակ՝ `org`)։
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`։
- Սյունակների սահմանափակումներ, աղյուսակների սահմանափակումներ, առանցքային/արտաքին բանալիներ, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` հատկանիշներով `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT` և նույնականացման սյունակներ։
- `INDEX`՝ `UNIQUE`, `CONCURRENTLY`, `INCLUDE` հատկանիշներով, մասնակի ինդեքսներ և մուտքի մեթոդներ (ներառյալ `hnsw`/`ivfflat`-ի `vector_l2_ops`, `vector_cosine_ops` և `vector_ip_ops` գործողությունների դասերը)։
- `CREATE/ALTER/DROP PUBLICATION`․ `FOR ALL TABLES`, `FOR TABLE` (սյունակների ցանկ և `WHERE`), `FOR TABLES IN SCHEMA`։
- `CREATE/ALTER/DROP SUBSCRIPTION`․ կապի տողեր, հրապարակումների ցանկեր, `REFRESH`, `ENABLE`/`DISABLE` և տարբերակներ։
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`։
- Ձևի մակարդակի անվտանգություն: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`։
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`։

Վերազդվելի և դիագնոստիկ:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`։
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`։
- `EXPLAIN`՝ `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` և `FORMAT` տարբերակներով, ինչպես նաև `DO $$ ... $$`։
- Գործնական հրահանգներ․ `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`։

Առանձին չմոդելավորված PostgreSQL հրահանգները (օրինակ՝ `REINDEX`) կծպտվում են որպես `Stmt::Generic`՝ կծպտումների համապատասխանությունը ստուգելուց հետո, իսկ անհայտ բառերով կամ թվերով սկսվող անվավեր հրահանգները մերժվում են որպես սխալ։

walsender-ի տեքստային պատճենման արձանագրությունը վերլուծվում է հատուկ մուտքային կետի միջոցով, որն անցնում է SQL-ի լեզվաբանից կողմ և ընդգրկում `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ու `START_REPLICATION`։

## Ինտերֆեյսներ

### Մուտքային կետեր

- `parse`․ վերլուծում է `;`-ով բաժանված մի քանի հրահանգներ և վերադարձնում `Parsed` (ներառյալ `AstArena`-ն ու վերին մակարդակի `StmtId`-ների ցանկը)։
- `parse_with`․ վերլուծում է մի քանի հրահանգներ՝ `ParseOpt`-ի համաձայն․ կարող է նվազեցնել վերադարձային խորության սահմանափակումը։
- `parse_expression`․ վերլուծում է մեկ արտահայտություն և վերադարձնում arena-ն ու `ExprAstId`-ը։
- `parse_expression_with`․ վերլուծում է մեկ արտահայտություն՝ `ParseOpt`-ի համաձայն։
- `parse_replication_cmd`․ վերլուծում է walsender-ի պատճենման հրահանգներ և վերադարձնում `ReplicationCmd`։
- `Lexer`․ մեկ առ մեկ արտադրում է `Token`-ներ։
- `lookup`. Փնտրում է հավաքման պահի բանալի բառերի աղյուսակը։

### Նոդերի ավազաններ

- `AstArena`․ հանգույցների մեկ պուլ և ենթահանգույցների կապի պուլ․ ապահովում է `push`, `push_expr`, `push_stmt`, `push_list` մեթոդները։
- `StmtId`, `ExprAstId`, `NodeId`․ `u32` ինդեքսային ձեռնարկներ․ `Span`-ը գրանցում է բայթային միջակայքը։
- `NodeList`․ ենթահանգույցների շարունակական միջակայք․ `list_slice`-ն ու `list_iter`-ը չեն պահանջում հիշողության հատկացում։
- `Stmt`՝ `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` և `Generic`։

### Արտահայտություններ

- `Expr`՝ սյունակների հղումներ, լիտերալներ, պարամետրեր, միարգ/երկարգ գործողություններ, `IS` ընտանիքի պրեդիկատներ, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, տիպերի փոխակերպումներ, ինդեքսներ, դաշտերի ընտրություն, ֆունկցիաների կանչեր, `CASE`, զանգվածներ, տողերի կոնստրուկտորներ, ենթահարցեր, `EXISTS`, `COLLATE`, `AT TIME ZONE` և `DEFAULT`։
- `TypeName`՝ որակված անուններ, տիպերի մոդիֆիկատորներ, զանգվածի չափումներ և վերլուծված `SqlType`։

### Դիագնոստիկա

- `Error`՝ կատեգորիա, հաղորդագրություն, տողի համար, սյունակի համար և բայթային շեղում․ `sqlstate`-ը վերադարձնում է `42601`, `54001` կամ `22025`․ `to_pg_diag`-ը պարունակում է դիրքի տեղեկություն։
- Եթե ներդրման խորությունը գերազանցում է `ParseOpt::max_depth`-ը (ստանդարտ արժեք՝ 192․ զրոյական արժեքը վերականգնում է ստանդարտը), ապա վերադարձվում է `stack depth limit exceeded`։

## Ռեգրեսիոնային դարպաս

Ինտեգրացիոն թեստերը `tool/pg_manifest.json`-ից բեռնում են առաջին մակարդակի բոլոր թեստային փաթեթները և հերթականությամբ վերլուծում են `pg/src/test/regress/sql`-ում առկա յուրաքանչյուր հրահանգ։

Բաց թողնվում են միայն `expected`-ում սխալ որպես նշված բացասական օրինակները, ինչպես նաև այն fixture հատվածները, որոնք երբեք չեն ուղարկվում սերվերը (օրինակ՝ psql-ի փոփոխականների ընդլայնումները (`:name`) և `\p`/`\r` հարցման բուֆերի հրահանգները)․ մնացած բոլոր առաջին մակարդակի հրահանգները պետք է հաջողությամբ վերլուծվեն, զրո ձախողում։
