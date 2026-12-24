# anydb_parser

PostgreSQL 19-ის SQL ფრონტენდი: ერთპასუხიანი DFA ლექსიკური ანალიზატორი, ბრტყელი `AstArena` და რეკურსიული დაშლის პარსერი.

მოდავს მოთხოვნებს, DML, DDL, უფლებებს, ტრანზაქციებს, დიაგნოსტიკურ განცხადებებს, მრავალორგანიზაციულ გაფართოებებს და ლოგიკურ რეპლიკაციის ბრძანებებს; მხარს უჭერს `i8`-დან `u128`-მდე გაფართოებულ მთელი რიცხვების ტიპებს და `$n` / `:name` პარამეტრებს.

იდენტიფიკატორები და ლიტერალები პირდაპირ იჯერება წყაროკოდისგან; საკვანძო სიტყვები კლასიფიცირდება კომპილაციის დროის `phf` ცხრილის მეშვეობით. განცხადებების, გამოსახულებებისა და კლაუზების კვანძები განთავსებულია უწყვეტ კვანძურ პულში და მისამართდება `StmtId`, `ExprAstId` და `NodeList`-ით; ცალკეული კვანძისთვის არ განაწილდება `Box` ან ჩაშენებული `Vec`.

## გამოყენება

მოთხოვნის პარსი და CTE-ებისა და კოლექციური ოპერაციების შემოწმება:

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

DML-ის პარსი და კონფლიქტების დამუშავებისა და `RETURNING`-ის შემოწმება:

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

გამოსახულების მხოლოდ პარსვისას გამოიყენეთ `parse_expression`:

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

- `SELECT`: `WITH [RECURSIVE]`, კოლექციური ოპერაციები, ჯგუფირების სიმრავლეები, ფანჯრები, `ORDER BY`/`LIMIT`/`FETCH`, სტრიქონების ბლოკირება, `FROM` ფუნქციები, `WITH ORDINALITY` და `ROWS FROM`.
- ვექტორული ოპერატორები `<->`, `<=>`, `<#>`, `<+>` პარსვდება საერთო ოპერატორების პრიორიტეტის მიხედვით და შეიძლება გამოყენებულ იქნეს მიზნის სვეტებში, `WHERE`-ში და `ORDER BY`-ში.
- `INSERT`: მრავალსტრიქონიანი `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19-ის `DO SELECT` სინტაქსის გასაღები: `RETURNING`-ის არარსებობა, არბიტრაჟის მიზნის არარსებობა ან `RETURNING WITH`-ის ალიასის კონფლიქტი პარსვის ეტაპზე დააბრუნებს `42601`-ს; როდესაც მხოლოდ ერთი მხარე ხელახლა წერდება, აშკარა ალიასი, რომელიც კონფლიქტშია მეორე მხარის დეფოლტურ `old`/`new`-თან, ასევე გამოიწვევს შეცდომას.
- `UPDATE`: `SET` მნიშვნველობის მინიჭება, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, კავშირის წყარო, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/გზა/`PROGRAM`, მონაცემთა წყაროს მოთხოვნა და ყველა პარამეტრის ფორმა.

DDL და უფლებები:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, აგრეთვე სესიის პარამეტრები, რომლებიც ინიშნება `SET`/`SHOW`/`RESET`-ით (მაგალითად, `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- სვეტის შეზღუდვები, ცხრილის შეზღუდვები, პირველადი/გარე გასაღებები, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` `STORED`/`VIRTUAL`-ით, `UNIQUE NULLS [NOT] DISTINCT` და იდენტიფიკაციის სვეტები.
- `INDEX` `UNIQUE`, `CONCURRENTLY`, `INCLUDE`-ით, ნაწილობრივი ინდექსები და წვდომის მეთოდები (მათ შორის `hnsw`/`ivfflat`-ის `vector_l2_ops`, `vector_cosine_ops` და `vector_ip_ops` ოპერატორების კლასები).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (სვეტების სია და `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: კავშირის სტრიქონი, გამოცემების სია, `REFRESH`, `ENABLE`/`DISABLE` და პარამეტრები.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- სტრიქონის დონის უსაფრთხოება: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

მართვისა და დიაგნოსტიკის დავალებები:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` და `FORMAT` პარამეტრებით, აგრეთვე `DO $$ ... $$`.
- პრაქტიკული განცხადებები: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-ის განცხადებები, რომლებიც ცალკე არ არის მოდელირებული (მაგალითად, `REINDEX`), მას შემდეგ რაც მახვილების შესაბამისობა შემოწმდება, თავიანთი საკვანძო სიტყვითა და სკოპით ინარჩუნებენ როგორც `Stmt::Generic`; უცნობი სიტყვით ან რიცხვით დაწყებული არამართებული განცხადებები შეცდომად უარყოფილ იქნება.

walsender-ის ტექსტური რეპლიკაციის პროტოკოლი პარსვდება სპეციალური შესასვლელით, რომელიც გვერდს აუვლის SQL-ის ლექსიკურ ანალიზატორს და მოიცავს `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` და `START_REPLICATION`-ს.

## ინტერფეისები

### შესასვლელები

- `parse`: პარსავს რამდენიმე, `;`-ით გამყოფ განცხადებას და აბრუნებს `Parsed`-ს (რომელიც შეიცავს `AstArena`-სა და ზედა დონის `StmtId`-ების სიას).
- `parse_with`: პარსავს რამდენიმე განცხადებას `ParseOpt`-ის მიხედვით; შეიძლება შეამციროს რეკურსიის სიღრმის ზღვარი.
- `parse_expression`: პარსავს ერთ გამოსახულებას და აბრუნებს arena-სა და `ExprAstId`-ს.
- `parse_expression_with`: პარსავს ერთ გამოსახულებას `ParseOpt`-ის მიხედვით.
- `parse_replication_cmd`: პარსავს walsender-ის რეპლიკაციის ბრძანებას და აბრუნებს `ReplicationCmd`-ს.
- `Lexer`: თითო-თითო აწარმოებს `Token`-ებს.
- `lookup`: კომპილაციის დროის საკვანძო სიტყვების ცხრილში ეძებს.

### კვანძების პულები

- `AstArena`: ერთიანი კვანძური პული და ქვეკვანძების ბმის პული; უზრუნველყოფს `push`, `push_expr`, `push_stmt`, `push_list` მეთოდებს.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ინდექსის მანიშნებლები; `Span` აფიქსირებს ბაიტების დიაპაზონს.
- `NodeList`: უწყვეტი ქვეკვანძების დიაპაზონი; `list_slice` და `list_iter` მეხსიერების განაწილებას არ საჭიროებს.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` და `Generic`.

### გამოსახულებები

- `Expr`: სვეტის მითითება, ლიტერალი, პარამეტრი, ერთადგილიანი/ორადგილიანი ოპერაცია, `IS` ოჯახის პრედიკატები, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, ტიპის გარდაქმნა, ინდექსი, ველის შერჩევა, ფუნქციის გამოძახება, `CASE`, მასივი, სტრიქონის კონსტრუქტორი, ქვეკითხვარება, `EXISTS`, `COLLATE`, `AT TIME ZONE` და `DEFAULT`.
- `TypeName`: კვალიფიცირებული სახელწოდება, ტიპის მოდიფიკატორი, მასივის განზომილება და გაანალიზებული `SqlType`.

### დიაგნოსტიკა

- `Error`: კატეგორია, შეტყობინება, სტრიქონის ნომერი, სვეტის ნომერი და ბაიტების ოფსეტი; `sqlstate` აბრუნებს `42601`, `54001` ან `22025`; `to_pg_diag` შეიცავს მდებარეობის ინფორმაციას.
- თუ ჩაშენების სიღრმე აღემატება `ParseOpt::max_depth`-ს (დროშითი მნიშვნელობა 192; ნული აღადგენს დროშით მნიშვნელობას), დაბრუნდება `stack depth limit exceeded`.

## რეგრესიული ღეობა

ინტეგრაციული ტესტები `tool/pg_manifest.json`-დან ატვირთავენ ყველა პირველი დონის ტესტურ სუიტს და თითოეულად აანალიზებენ `pg/src/test/regress/sql`-ში მოცემულ ყველა განცხადებას.

იგდება მხოლოდ უარყოფითი მაგალიდები, რომლებიც `expected`-ში შეცდომად არის მონიშნული, ასევე ფიქსტურის ის მონაკვეთები, რომლებიც არასოდეს სერვერზე გაიგზავნება (მაგ. psql-ის ცვლადების გაშლა (`:name`) და `\p`/`\r` საკითხვოს ბუფერის ბრძანებები); დანარჩენი ყველა პირველი დონის განცხადება უნდა წარმატებით გაიაროს ანალიზი, ნული შეცდომით.
