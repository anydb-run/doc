# anydb_parser

PostgreSQL 19 SQL-ի մուտքային մաս՝ մեկանցքային DFA քսիչ, հարթ `AstArena` և ռեկուրսիվ իջնողական վերլույծ։

Պարփակում է հարցումներ, DML, DDL, իրավունքներ, գործարքներ, դիագնոստիկ հրամաններ, բազմաօրգանական ընդլայնումներ և խոսքի խտանալիության հրամաններ՝ ընդլայնված ամբողջիչ տիպերով `i8`-ից մինչև `u128` և `$n` / `:name` պարամետրերով։

Նույնանիշները և լիտերալները փոխառվում են ուղղակիորեն աղբյուրից. բանաբառերը դասակարգվում են հավաքույթի պահին `phf` աղյուսակի միջոցով։ Կարգադրությունների, արտահայտությունների և պայմանաղյուսակների հանգույցները գտնվում են անընդհատ հանգույցների ջրաբաշխության մեջ, հասանելի `StmtId`, `ExprAstId` և `NodeList` ցուցիչներով. որևէ առանձին հանգույց չի հատկացնում `Box` կամ ներսային `Vec`։

## Օգտագործում

Վերլուծեք հարցումը և քննեք CTE-ներն ու բազմության գործողությունները՝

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

Վերլուծեք DML-ը և քննեք հակասությունների մշակումը և `RETURNING`-ը՝

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Քանակական VALUES, ON CONFLICT և RETURNING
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

Օգտագործեք `parse_expression`-ը, երբ վերլուծում եք միայն արտահայտություններ։

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Ընդլայնված տիպեր և անունով պարամետրեր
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

- `SELECT`՝ `WITH [RECURSIVE]`, բազմության գործողություններ, խմբավորման բազմություններ, պատուհաններ, `ORDER BY`/`LIMIT`/`FETCH`, տողային փակում, `FROM` ֆունկցիաներ, `WITH ORDINALITY` և `ROWS FROM`։
- Բեկորային օպերատորները՝ `<->`, `<=>`, `<#>`, `<+>`, վերլուծվում են ընդհանուր օպերատորների առաջնահառությամբ և կարող են հանդիպել նպատակային սյուներում, `WHERE`-ում և `ORDER BY`-ում։
- `INSERT`: բազմաձև `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`։
- PG 19-ի `DO SELECT` սինտակսի վերլուծման սահմանափակումները. `RETURNING`-ի բացակայությունը, միջնորդի նպատակի բացակայությունը կամ `RETURNING WITH`-ի ալիասի հակադարձությունը բոլորը մեկարկման ժամանակ վերադարձնում են `42601`: երբ վերաընդունվում է միայն մեկ կողմը, ամբողջական ալիասը, որը հակասում է հակադարձի `old`/`new`-ին մյուս կողմում, նույնպես բերում է սխալի:
- `UPDATE`: `SET` նշանակում, `FROM`, `WHERE CURRENT OF`, `RETURNING`։
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`։
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, միացման աղբյուր, `RETURNING`։
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/ճանապարհ/`PROGRAM`, հարցման աղբյուր և բոլոր տարբերակների ձևերը:

DDL և իրավունքներ:

- `CREATE/ALTER/DROP ORG`, `USE ORG` և նիստի պարամետրեր, ինչպիսիք են `org`-ը՝ `SET`/`SHOW`/`RESET`-ի միջոցով:
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`։
- Փոփոխականների սահմանափակումներ, աղյուսի սահմանափակումներ, պայմանական/արտաքին բանալիներ, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)`՝ `STORED`/`VIRTUAL`-ով, `UNIQUE NULLS [NOT] DISTINCT` և նույնականության փոփոխականներ:
- `INDEX`՝ `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, մասնակի ինդեքսներ և հասանելիության մեթոդներ, ներառյալ `hnsw`/`ivfflat`-ի համար `vector_l2_ops`, `vector_cosine_ops` և `vector_ip_ops` օպերատորների դասերը:
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (փոփոխականների ցուցակ և `WHERE`), `FOR TABLES IN SCHEMA`։
- `CREATE/ALTER/DROP SUBSCRIPTION`: կապի գլոս, տարածումների ցուցակ, `REFRESH`, `ENABLE`/`DISABLE` և տարբերակներ:
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`։
- Ձևի մակարդակի անվտանգություն: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`։
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`։

Վերազդվելի և դիագնոստիկ:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`։
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`։
- `EXPLAIN`՝ `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` և `FORMAT` տարբերակներով, ինչպես նաև `DO $$ ... $$`։
- Օգտակար հրամաններ: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`։

PostgreSQL-ի այն հրամանները, որոնք առանձին մոդելավորված չեն (օրինակ՝ `REINDEX`), փակագծերի համընկնման ստուգումը անցնելուց հետո պահպանում են իրենց բանալի բառերն ու տիրույթը՝ որպես `Stmt::Generic`. Անվավեր հրամանները, որոնք սկսվում են անհայտ բառով կամ թվով, մերժվում են որպես սխալներ։

walsender տեքստային կրկնօրինման պրոտոկոլը վերլուծվում է նպատակային մուտքի կետի միջոցով, որը կրճատում է SQL-ի լեքսերը, և ներառում է `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` և `START_REPLICATION`։

## Ինտերֆեյսներ

### Մուտքի կետեր

- `parse`. Վերլուծում է մի քանյակ `;`-ով բաժանված հրամաններ և վերադարձնում է `Parsed` (`AstArena` և վերին մակարդակի `StmtId`-ների ցուցակ)։
- `parse_with`. Վերլուծում է մի քանյակ հրամաններ `ParseOpt` համաձայն. ռեկուրսիայի խորության սահմանը կարող է փոքրացվել։
- `parse_expression`. Վերլուծում է մեկ արտահայտություն և վերադարձնում է ավազանը և `ExprAstId`։
- `parse_expression_with`. Վերլուծում է մեկ արտահայտություն `ParseOpt` համաձայն։
- `parse_replication_cmd`. Վերլուծում է walsender կրկնօրինման հրաման և վերադարձնում է `ReplicationCmd`։
- `Lexer`. Արտադրում է `Token`-ները մեկ-մեկ։
- `lookup`. Փնտրում է հավաքման պահի բանալի բառերի աղյուսակը։

### Նոդերի ավազաններ

- `AstArena`. Մեկ նոդերի ավազան և ենթանոդերի կապերի ավազան. `push`, `push_expr`, `push_stmt`, `push_list`։
- `StmtId`, `ExprAstId`, `NodeId`. `u32` ինդեքսային զեկուծյացույցներ. `Span`-ը գրանցում է բայտերի տիրույթ։
- `NodeList`. Շարունակական ենթանոդերի տիրույթ. `list_slice` և `list_iter` պահանջում չեն ալոկացիա։
- `Stmt`. `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` և `Generic`։

### Արտահայտություններ

- `Expr`. Սյունակների հղումներ, արժեքներ, պարամետրեր, մեզական/երկարգանի օպերացիաներ, `IS` ընտանիքի կուրիերներ, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, տիպերի փոխարկումներ, ենթանիշեր, դաշտի ընտրություն, ֆունկցիաների հրավերներ, `CASE`, զանգվածներ, տողերի կոնստրուկտորներ, ենթագործողություններ, `EXISTS`, `COLLATE`, `AT TIME ZONE` և `DEFAULT`։
- `TypeName`. Ամբողջացված անուններ, տիպի մոդիֆիկատորներ, զանգվածի չափսեր և վերլուծված `SqlType`։

### Դիագնոստիկա

- `Error`. Կատեգորիա, հաղորդագրություն, տող, սյունակ և բայտային տեղաշարժ. `sqlstate`-ը վերադարձնում է `42601`, `54001` կամ `22025`. `to_pg_diag`-ը ներառում է ստուգվող տեքստի դիրքը։
- Եթե ամրակցման խորությունը գերազանցում է `ParseOpt::max_depth`-ը (լուրջ 192. զրոյական արժեքը վերականգնում է լուրջ արժեքը), վերադարձվում է `stack depth limit exceeded`։

## Ռեգրեսիայի դարպաս

Համադրողական փորձաքննությունները բեռնում են բոլոր Tier-1 բազմությունները `tool/pg_manifest.json`-ից և առանձին վերլուծում են `pg/src/test/regress/sql`-ում գտնվող յուրաքանչյուր պարբերությունը։

Միայն բացասական օրինակները, որոնք նշված են որպես սխալներ `expected`-ում, և fixture ֆրագմենտները, որոնք երբեք չեն ուղարկվում սերվերին,—ինչպիսիք են psql փոփոխականների ընդարձակումները (`:name`) և `\p`/`\r` հարցման զուգափոխի հրամանները,—անտեսվում են, իսկ բոլոր մնացած Tier-1 պարբերությունները պետք է վերլուծվեն զրո ձախտվածությամբ։
