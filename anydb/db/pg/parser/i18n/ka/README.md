# anydb_parser

PostgreSQL 19-ის SQL მხარეს: ერთგზის DFA ლექსერი, შეუფერებული `AstArena` და რეკურივიული ჩამოსვლის პარსერი.

მფარავს ჯიუჯებს, DML-ს, DDL-ს, უფლებებს, ტრანზაქციებს, დიაგნოსტიკურ განცხადებებს, მრავალორგანიზაციულ გაფართოებებს და ლოგიკური რეპლიკაციის ბრძანებებს, გაფართოებული მთელი რიცხვების ტიპებით `i8`..`u128` და `$n` / `:name` პარამეტრებით.

იდენტიფიკატორები და ლიტერალები პირდაპირ წყაროდან არის დაკავებული; საკვანძო სიტყვები კლასიფიცირებულია კომპილაციის დროის `phf` ცხრილით. განცხადების, გამოსახულების და პარასკვის კვანძები მდებარეობენ უწყვეტ კვანძთა პულში, რომელიც მისამართდება `StmtId`, `ExprAstId` და `NodeList`-ით; არცერთი ცალკეული კვანძი არ გამოყოფს `Box`-ს ან სრეული `Vec`-ს.

## გამოყენება

მოფქრი და დაათვალიერე CTE-ები და სიმრავლის ოპერაციები:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // რეკურივიული CTE-ის მოფქრა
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

მოფქრი DML და დაათვალიერე კონფლიქტების მმართველობა და `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // მრავალსტრიქონიანი VALUES, ON CONFLICT და RETURNING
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

გამოიყენე `parse_expression`, როდესაც მხოლოდ გამოსახულებების მოფქრაა საჭირო:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // გაფართოებული ტიპები და დასახელებული პარამეტრები
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## განცხადებების მფარელობა

ჯიუჯები და მონაცემთა მანიპულაცია:

- `SELECT`: `WITH [RECURSIVE]`, სიმრავლის ოპერაციები, ჯგუფირების სიმრავლეთი, ფანჯრები, `ORDER BY`/`LIMIT`/`FETCH`, სტრიქონების დაბლოკვა, `FROM` ფუნქციები, `WITH ORDINALITY` და `ROWS FROM`.
- ვექტორული ოპერატორები `<->`, `<=>`, `<#>`, `<+>` მოიფქრება გენერალური ოპერატორული პრიორიტეტით და შეიძლება შეიცვალოს მიმართვის სვეტებში, `WHERE`-ში და `ORDER BY`-ში.
- `INSERT`: მრავალსტრიქონიანი `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19-ში `DO SELECT` სინტაქსის კონტროლი: `RETURNING`-ის, არბიტრაჟის ობიექტის ან `RETURNING WITH` ფსევდონიშნის კონფლიქტის არქონის შემთხვევაში, სისტემა პარსინგის დროს `42601` შეცდომას აბრუნებს; როცა მხოლოდ ერთი მხარეა გადაწერილი, ექსპლიციტური ფსევდონიშანი, რომელიც მეორე მხარის დეფოლტურ `old`/`new`-თან კოლიზიას წარმოიქმნის, ასევე შეცდომას იწვევს.
- `UPDATE`: `SET` მნიშვნველობის მინიჭება, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, კავშირის წყარო, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/გზა/`PROGRAM`, მოთხოვნის წყარო და ყველა ოპციის ფორმა.

DDL და უფლებები:

- `CREATE/ALTER/DROP ORG`, `USE ORG` და სესიის პარამეტრები, მაგალითად `org`, `SET`/`SHOW`/`RESET`-ის მეშვეობით.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- სვეტის შეზღუდვები, ცხრილის შეზღუდვები, პირველადი/ცუთური კლავიშები, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` `STORED`/`VIRTUAL`-თან, `UNIQUE NULLS [NOT] DISTINCT` და იდენტობის სვეტები.
- `INDEX` `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, ნაწილობითი ინდექსები და წვდომის მეთოდებით, მათ შორის `hnsw`/`ivfflat`-ისთვის `vector_l2_ops`, `vector_cosine_ops` და `vector_ip_ops` ოპერატორების კლასები.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (სვეტების სია და `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: კავშირის სტრიქონი, გამოწერის სია, `REFRESH`, `ENABLE`/`DISABLE` და ოპციები.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- სტრიქონის დონის უსაფრთხოება: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

მართვისა და დიაგნოსტიკის დავალებები:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` და `FORMAT` ოპციებით, ასევე `DO $$ ... $$`.
- იუტილტარული დავალებები: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-ის განცხადებები, რომლებიც ცალკეულად არ არის მოდელირებული (მაგალითად, `REINDEX`), ფრჩხილების შესაბამისობის ვალიდაციის გავლის შემდეგ ინარჩუნებენ საკვანძო სიტყვებსა და მოქმედების არეს `Stmt::Generic`-ის სახით; უცნობი სიტყვით ან რიცხვით დაწყებული არამართებული განცხადებები შეცდომებად უარყოფილდება.

walsender-ის ტექსტური რეპლიკაციის პროტოკოლი პარსდება სპეციალური შესასვლელი წერტილით, რომელიც გვერდს უვლის SQL-ის ლექსერს და მოიცავს `IDENTIFY_SYSTEM`-ს, `TIMELINE_HISTORY`-ს, `CREATE_REPLICATION_SLOT`-ს, `DROP_REPLICATION_SLOT`-სა და `START_REPLICATION`-ს.

## ინტერფეისები

### შესასვლელი წერტილები

- `parse`: პარსავს `;`-ით გამოყოფილ მრავალ განცხადებას და აბრუნებს `Parsed`-ს (`AstArena`-ს პლუს უმაღლესი დონის `StmtId`-ების სიას).
- `parse_with`: პარსავს მრავალ განცხადებას `ParseOpt`-ის მიხედვით; რეკურსიის სიღრმის ლიმიტი შეიძლება შემცირდეს.
- `parse_expression`: პარსავს ერთ გამოსახულებას და აბრუნებს არენასა და `ExprAstId`-ს.
- `parse_expression_with`: პარსავს ერთ გამოსახულებას `ParseOpt`-ის მიხედვით.
- `parse_replication_cmd`: პარსავს walsender-ის რეპლიკაციის ბრძანებას და აბრუნებს `ReplicationCmd`-ს.
- `Lexer`: `Token`-ებს სათითაოდ გამოსცემს.
- `lookup`: კომპილაციის დროის საკვანძო სიტყვების ცხრილში ეძებს.

### კვანძების პულები

- `AstArena`: ერთი კვანძების პული და ქვეკვანძების ბმულების პული; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ინდექსური სახელურები; `Span` ჩაწერს ბაიტების დიაპაზონს.
- `NodeList`: ქვეკვანძების უწყვეტი დიაპაზონი; `list_slice` და `list_iter` არ საჭიროებენ ალოკაციას.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` და `Generic`.

### გამოსახულებები

- `Expr`: სვეტების მითითებები, ლიტერალები, პარამეტრები, უნარული/ბინარული ოპერაციები, `IS`-ოჯახის პრედიკატები, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, კასტირება, ქვედა ინდექსები, ველის არჩევა, ფუნქციის გამოძახებები, `CASE`, მასივები, მწკრივის კონსტრუქტორები, ქვეკითხვები, `EXISTS`, `COLLATE`, `AT TIME ZONE` და `DEFAULT`.
- `TypeName`: კვალიფიციური სახელები, ტიპის მოდიფიკატორები, მასივის განზომილებები და დაპარსული `SqlType`.

### დიაგნოსტიკა

- `Error`: კატეგორია, შეტყობინება, ხაზი, სვეტი და ბაიტური ოფსეტი; `sqlstate` აბრუნებს `42601`, `54001` ან `22025`-ს; `to_pg_diag` მოიცავს ონლაინ პოზიციას.
- თუ ჩადგმის სიღრმე აღემატება `ParseOpt::max_depth`-ს (ნაგულისხმევი 192; ნულოვანი მნიშვნელობა აღადგენს ნაგულისხმევს), ბრუნდება `stack depth limit exceeded`.

## რეგრესიის კარიბჭე

ინტეგრაციული ტესტები იტვირთავენ `tool/pg_manifest.json`-დან ყველა Tier-1 კოლექციას და ცალ-ცალკე ანალიზს უწავენ `pg/src/test/regress/sql`-ში არსებულ თითოეულ განმარტებას.

გამოტოვებულია მხოლოდ უარყოფითი მაგალითები, რომლებიც შეცდომად იქიდან აღინიშნება `expected`-ში, და ფიქსურის ფრაგმენტები, რომლებიც არასოდეს იგზავნება სერვერზე — მაგალითად, psql ცვლადის გაფართოებები (`:name`) და `\p`/`\r` მოთხოვნის ბაფერის კომანდები; ყველა დარჩენილი Tier-1 განმარტება უნდა ანალიზდეს ნულოვანი შეცდომით.
