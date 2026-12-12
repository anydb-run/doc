# anydb_parser

PostgreSQL 19 SQL-ის ფრონტენდი: ერთჯერადი სკანირების DFA ლექსიკური ანალიზატორი, ბრტყელი `AstArena` და რეკურსიული დაშლის პარსერი.

მოსაფერვია მოთხოვნები, DML, DDL, უფლებები, ტრანზაქციები, დიაგნოსტიკური განცხადებები, მრავალტენანტიანი გაფართოებები და ლოგიკური რეპლიკაციის ბრძანებები; უზრუნველყოფილია `i8`..`u128` გაფართოებული მთელი რიცხვითი ტიპები, `$n` და `:name` პარამეტრები.

იდენტიფიკატორები და ლიტერალები პირდაპირ იტაცება წყაროკოდისგან; საკვანძო სიტყვები კომპილაციის დროს `phf` ცხრილით კლასიფიცირდება; განცხადებების, გამოსახულებებისა და დასაბუთების კვანძები ინახება უწყვეტ კვანძურ ბაზაში და მათზე წვდომა ხდება `StmtId`, `ExprAstId` და `NodeList`-ის მეშვეობით; ცალკეული კვანძი არ ქმნის `Box`-ს ან ჩაშენებულ `Vec`-ს.

## გამოყენება

მოთხოვნის პარსვა და CTE-ებისა და სიმრავლის ოპერაციების შემოწმება:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // რეკურსიული CTE-ის პარსვა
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

DML-ის პარსვა და კონფლიქტების დამუშავებისა და `RETURNING`-ის შემოწმება:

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

მხოლოდ გამოსახულებების პარსვისას გამოიყენეთ `parse_expression`:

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

## განცხადებების დაფარვა

მოთხოვნები და მონაცემთა ოპერაციები:

- `SELECT`: `WITH [RECURSIVE]`, სიმრავლის ოპერაციები, ჯგუფირების სიმრავლეები, ფანჯრები, `ORDER BY`/`LIMIT`/`FETCH`, სტრიქონის ბლოკირება, `FROM` ფუნქციები, `WITH ORDINALITY` და `ROWS FROM`.
- ვექტორული ოპერატორები `<->`, `<=>`, `<#>` და `<+>` პარსულია საერთო ოპერატორების პრიორიტეტის მიხედვით; შეიძლება გამოყენებულ იქნეს მიზნის სვეტებში, `WHERE`-ში და `ORDER BY`-ში.
- `INSERT`: მრავალსტრიქონიანი `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19-ის `DO SELECT` სინტაქსის შემოწმება: `RETURNING`-ის არარსებობა, არბიტრაჟის მიზნის არარსებობა ან `RETURNING WITH`-ის ალიასების კონფლიქტი პარსვის ეტაპზე აბრუნებს `42601`-ს; მხოლოდ ერთი მხარის გადაკეთებისას, აშკარა ალიასისა და მეორე მხარის ნაგულისხმევი `old`/`new`-ის დასახელებათა თანხვედრაც იწვევს შეცდომას.
- `UPDATE`: `SET` დანიშვნები, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, წყაროს დაკავშირება, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/პატი/`PROGRAM`, მოთხოვნის წყარო და ყველა ვარიანტის პარამეტრი.

DDL და უფლებები:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, აგრეთვე `SET`/`SHOW`/`RESET`-ის `tenant` და სხვა სესიის პარამეტრები.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- სვეტის შეზღუდვები, ცხრილის შეზღუდვები, პირველულობრივი და უცხოური გასაღებები, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)`-ის `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` და იდენტიფიკატორული სვეტები.
- `INDEX`-ის `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, ნაწილობრივი ინდექსები და წვდომის მეთოდები, მათ შორის `hnsw`/`ivfflat`-ის `vector_l2_ops`, `vector_cosine_ops` და `vector_ip_ops` ოპერატორების კლასები.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (სვეტების სია და `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: დაკავშირების სტრიქონი, გამოცემების სია, `REFRESH`, `ENABLE`/`DISABLE` და პარამეტრები.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- სტრიქონის დონის უსაფრთხოება: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

კონტროლი და დიაგნოსტიკა:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN`-ის `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` და `FORMAT` პარამეტრები, აგრეთვე `DO $$ ... $$`.
- სტრუქტურირებული საინსტრუმენტო განცხადებები: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-ის ისტორიები, რომლებიც ცალ-ცალკე არ არის მოდელირებული (მაგალითად, `REINDEX`), კუთხურმაშველების წყვილების შემოწმების წარმატებით გავლის შემდეგ `Stmt::Generic` სახით ინარჩუნებს საკვანძო სიტყვასა და დიაპაზონს; უცნობი სიტყვებით ან ციფრებით დაწყებული არამართებული ისტორიები პირდაპირ აჩენს შეცდომას.

walsender-ის რეპლიკაციის ტექსტური პროტოკოლი ცალკე შესასვლელში იკითხება, არ გადის SQL-ის ლექსიკურ ანალიზატორს და აცვალს `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` და `START_REPLICATION`-ს.

## ინტერფეისები

### შესასვლელები

- `parse`: ანალიზს `;`-ით გამყოფ მრავალ ისტორიას, აბრუნებს `Parsed`-ს (`AstArena` და ზედა დონის `StmtId` სია).
- `parse_with`: `ParseOpt`-ის მიხედვით ანალიზს მრავალ ისტორიას, შესაძლებელია რეკურსიის სიღრმის ზედა ზღვრის შემცირება.
- `parse_expression`: ანალიზს ერთ ექსპრესიას, აბრუნებს არენას და `ExprAstId`-ს.
- `parse_expression_with`: `ParseOpt`-ის მიხედვით ანალიზს ერთ ექსპრესიას.
- `parse_replication_cmd`: ანალიზს walsender-ის ერთ რეპლიკაციის ბრძანებას, აბრუნებს `ReplicationCmd`-ს.
- `Lexer`: თითო-თითო `Token`-ს აწარმოებს.
- `lookup`: ეძებს კომპილაციის დროის საკვანძო სიტყვების ცხრილში.

### კვანძების რეზერვი

- `AstArena`: ერთი კვანძების რეზერვი და ქვეკვანძების ბმების რეზერვი; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ინდექსის ხელმძღვანელები; `Span` რეგისტრირებს ბაიტების დიაპაზონს.
- `NodeList`: უწყვეტი ქვეკვანძების დიაპაზონი, `list_slice` და `list_iter` დამატებით ალოკაციას არ საჭიროებს.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` და `Generic`.

### ექსპრესიები

- `Expr`: სვეტის მითითება, ლიტერალი, პარამეტრი, ერთარის/ორარის ოპერაციები, `IS` სერიის პრედიკატები, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, ძლიერი გარდაქმნა, ინდექსი, ველის შერჩევა, ფუნქციის გამოძახება, `CASE`, მასივი, სტრიქონის კონსტრუქცია, ქვემოთ მოცემული მოთხოვნა, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: კვალიფიცირებული სახელი, ტიპის მოდიფიკატორი, მასივის განზომილება და დაანალიზებული `SqlType`.

### დიაგნოსტიკა

- `Error`: კატეგორია, შეტყობინება, სტრიქონი, სვეტი და ბაიტების ოფსეტი; `sqlstate` აბრუნებს `42601`, `54001` ან `22025`, `to_pg_diag` თან ახლავს ონლაინ მდებარეობას.
- ჩაღრმავების სიღრმის `ParseOpt::max_depth`-ზე (დეფოლტურად 192, ნულოვანი მნიშვნელობა დეფოლტს აღადგენს) გადასვლა აბრუნებს `stack depth limit exceeded`-ს.

## რეგრესიის ზღვრები

ინტეგრაციული ტესტი კითხულობს `tool/pg_manifest.json`-ში ჩამოთვლილ ყველა Tier-1 პაკეტს და ცალ-ცალკე ანალიზს `pg/src/test/regress/sql`-ის ისტორიებს.

მხოლოდ გამოტოვებულია `expected`-ში შეცდომად მითვლილი უარყოფითი მაგალიდები, ისევე როგორც psql-ის ცვლადის გაშლა (`:name`) და `\p`/`\r` საკითხვების ბუფერი მსგავსი ფიქსატორული მონაკვეთები, რომლებიც არ იგზავნება სერვერზე; დანარჩენი ყველა Tier-1 ისტორია ანალიზის დროს ნულოვან შეცდომაში ვარგავს.
