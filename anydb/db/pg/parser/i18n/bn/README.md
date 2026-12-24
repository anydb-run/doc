# anydb_parser

PostgreSQL 19 SQL ফ্রন্টএন্ড: এক-পাস DFA লেক্সার, সমতল `AstArena` এবং রিকার্সিভ-ডিজেন্ট পার্সার।

কোয়েরি, DML, DDL, অনুমতি, ট্রানজেকশন, ডায়াগনস্টিক স্টেটমেন্ট, মাল্টি-অর্গানাইজেশন এক্সটেনশন এবং লজিক্যাল রেপ্লিকেশন কমান্ড কভার করে; `i8` থেকে `u128` পর্যন্ত এক্সটেন্ডেড ইন্টিজার টাইপ এবং `$n` / `:name` প্যারামিটার সমর্থন করে।

আইডেন্টিফায়ার এবং লিটারেল সরাসরি সোর্স কোড থেকে বোরো করা হয়; কীওয়ার্ডগুলো কম্পাইল-টাইম `phf` টেবিলের মাধ্যমে শ্রেণিবদ্ধ করা হয়। স্টেটমেন্ট, এক্সপ্রেশন এবং ক্লজ নোডগুলো একটি সংযুক্ত নোড পুলে অবস্থান করে এবং `StmtId`, `ExprAstId` ও `NodeList` দিয়ে অ্যাড্রেস করা হয়; কোনো একক নোডের জন্য `Box` বা নেস্টেড `Vec` বরাদ্দ করা হয় না।

## ব্যবহার

কোয়েরি পার্স করে CTE ও সেট অপারেশন পরীক্ষা করা:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // রেকার্সিভ CTE পার্স করুন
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

DML পার্স করে কনফ্লিক্ট হ্যান্ডলিং ও `RETURNING` পরীক্ষা করা:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // একাধিক-সারির VALUES, ON CONFLICT এবং RETURNING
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

শুধু এক্সপ্রেশন পার্স করার সময় `parse_expression` ব্যবহার করুন:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // এক্সটেন্ডেড টাইপ এবং নামযুক্ত প্যারামিটার
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## স্টেটমেন্ট কভারেজ

কোয়েরি ও ডাটা ম্যানিপুলেশন:

- `SELECT`: `WITH [RECURSIVE]`, সেট অপারেশন, গ্রুপিং সেট, উইন্ডো, `ORDER BY`/`LIMIT`/`FETCH`, রো-লকিং, `FROM` ফাংশন, `WITH ORDINALITY` এবং `ROWS FROM`।
- ভেক্টর অপারেটর `<->`, `<=>`, `<#>`, `<+>` সাধারণ অপারেটরের অগ্রাধিকার অনুযায়ী পার্স করা হয় এবং টার্গেট কলাম, `WHERE` ও `ORDER BY`-তে ব্যবহার করা যায়।
- `INSERT`: বহু-সারি `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`।
- PG 19-এর `DO SELECT` সিনট্যাক্স গেটিং: `RETURNING` অনুপস্থিত, আর্বিট্রেশন টার্গেট অনুপস্থিত, অথবা `RETURNING WITH`-এর আলিয়াস কনফ্লিক্ট হলে পার্সিং পর্যায়ে `42601` ফেরত দেওয়া হয়; শুধু এক পক্ষ পুনর্লিখন করা হলে অন্য পক্ষের ডিফল্ট `old`/`new`-এর সঙ্গে কনফ্লিক্টকারী স্পষ্ট আলিয়াসও ত্রুটি ট্রিগার করে।
- `UPDATE`: `SET` অ্যাসাইনমেন্ট, `FROM`, `WHERE CURRENT OF`, `RETURNING`।
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`।
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, জয়েন সোর্স, `RETURNING`।
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/পাথ/`PROGRAM`, কোয়েরি ডেটা সোর্স এবং সব অপশন রূপ।

DDL এবং অনুমতি:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, এবং `SET`/`SHOW`/`RESET`-এর মাধ্যমে সেট করা সেশন প্যারামিটার (যেমন `org`)।
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`।
- কলাম কনস্ট্রেইন্ট, টেবিল কনস্ট্রেইন্ট, প্রাইমারি/ফরেন কী, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL`-সহ `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT` এবং আইডেন্টিটি কলাম।
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE`-সহ `INDEX`, আংশিক ইনডেক্স এবং অ্যাক্সেস মেথড (যার মধ্যে `hnsw`/`ivfflat`-এর `vector_l2_ops`, `vector_cosine_ops` ও `vector_ip_ops` অপারেটর ক্লাস অন্তর্ভুক্ত)।
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (কলাম তালিকা ও `WHERE`), `FOR TABLES IN SCHEMA`।
- `CREATE/ALTER/DROP SUBSCRIPTION`: কানেকশন স্ট্রিং, পাবলিকেশন তালিকা, `REFRESH`, `ENABLE`/`DISABLE` এবং অপশন।
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`।
- রো-লেভেল সিকিউরিটি: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`।
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`।

কন্ট্রোল এবং ডায়াগনস্টিক্স:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`।
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`।
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` এবং `FORMAT` অপশনসহ `EXPLAIN`, এবং `DO $$ ... $$`।
- উপযোগী স্টেটমেন্ট: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`।

পৃথকভাবে মডেল করা হয়নি এমন PostgreSQL স্টেটমেন্ট (যেমন `REINDEX`) বন্ধনী-মিল পরীক্ষা পাস করার পর তাদের কীওয়ার্ড ও স্কোপ ধরে রেখে `Stmt::Generic` হিসেবে রাখা হয়; অজানা শব্দ বা সংখ্যা দিয়ে শুরু হওয়া অবৈধ স্টেটমেন্ট ত্রুটি হিসেবে প্রত্যাখ্যান করা হয়।

walsender টেক্সট রেপ্লিকেশন প্রোটোকল একটি নিবেদিত এন্ট্রি পয়েন্টের মাধ্যমে পার্স করা হয়; এই এন্ট্রি পয়েন্ট SQL লেক্সিক্যাল অ্যানালাইজারকে এড়িয়ে যায় এবং `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ও `START_REPLICATION` অন্তর্ভুক্ত করে।

## ইন্টারফেস

### এন্ট্রি পয়েন্ট

- `parse`: `;` দিয়ে পৃথক করা একাধিক স্টেটমেন্ট পার্স করে একটি `Parsed` ফেরত দেয় (যার মধ্যে একটি `AstArena` ও টপ-লেভেলের `StmtId` তালিকা থাকে)।
- `parse_with`: `ParseOpt` অনুযায়ী একাধিক স্টেটমেন্ট পার্স করে; রিকারশন গভীরতার সীমা কমানো যায়।
- `parse_expression`: একটি একক এক্সপ্রেশন পার্স করে এবং arena ও একটি `ExprAstId` ফেরত দেয়।
- `parse_expression_with`: `ParseOpt` অনুযায়ী একটি একক এক্সপ্রেশন পার্স করে।
- `parse_replication_cmd`: walsender রেপ্লিকেশন কমান্ড পার্স করে একটি `ReplicationCmd` ফেরত দেয়।
- `Lexer`: একে একে `Token` আউটপুট করে।
- `lookup`: কম্পাইল-টাইম কীওয়ার্ড টেবিলে কোয়েরি করে।

### নোড পুল

- `AstArena`: একটি একক নোড পুল ও সাবনোড লিংক পুল; `push`, `push_expr`, `push_stmt`, `push_list` মেথড প্রদান করে।
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ইনডেক্স হ্যান্ডল; `Span` বাইট রেঞ্জ রেকর্ড করে।
- `NodeList`: সংযুক্ত সাবনোড রেঞ্জ; `list_slice` ও `list_iter`-এর জন্য মেমোরি অ্যালোকেশনের প্রয়োজন হয় না।
- `Stmt`：`Select`、`Insert`、`Update`、`Delete`、`Merge`、`Copy`、`Create`、`Alter`、`Drop`、`Grant`、`Truncate`、`Comment`、`Transaction`、`Prepare`、`Execute`、`Deallocate`、`Set`、`Show`、`Reset`、`Explain`、`Do`、`UseOrg`、`Vacuum`、`Analyze`、`Call`、`RefreshMaterializedView`、`Unlisten`、`Discard`、`Listen`、`Notify` এবং `Generic`।

### এক্সপ্রেশন

- `Expr`：কলাম রেফারেন্স, লিটারেল, প্যারামিটার, ইউনারি/বাইনারি অপারেশন, `IS` পরিবারের প্রেডিকেট, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, টাইপ কনভার্সন, ইনডেক্স, ফিল্ড সিলেকশন, ফাংশন কল, `CASE`, অ্যারে, রো কনস্ট্রাক্টর, সাবকুয়েরি, `EXISTS`, `COLLATE`, `AT TIME ZONE` এবং `DEFAULT`।
- `TypeName`：কোয়ালিফায়েড নাম, টাইপ মডিফায়ার, অ্যারের ডাইমেনশন এবং পার্স করা `SqlType`।

### ডায়াগনস্টিক্স

- `Error`：ক্যাটেগরি, বার্তা, লাইন নম্বর, কলাম নম্বর এবং বাইট অফসেট; `sqlstate` `42601`, `54001` অথবা `22025` ফেরত দেয়; `to_pg_diag`-এ অবস্থান-সংক্রান্ত তথ্য রয়েছে।
- নেস্টিং গভীরতা `ParseOpt::max_depth`-এর (ডিফল্ট মান 192; শূন্য মান হলে ডিফল্ট মান পুনরুদ্ধার হয়) বেশি হলে `stack depth limit exceeded` ফেরত দেওয়া হয়।

## রিগ্রেশন গেট

ইন্টিগ্রেশন টেস্ট `tool/pg_manifest.json` থেকে সব প্রথম-স্তরের টেস্ট স্যুট লোড করে এবং `pg/src/test/regress/sql`-এর প্রতিটি স্টেটমেন্ট একে একে পার্স করে।

শুধুমাত্র `expected`-এ ত্রুটি হিসেবে চিহ্নিত নেতিবাচক উদাহরণ এবং যেসব ফিক্সচার ফ্র্যাগমেন্ট কখনোই সার্ভারে পাঠানো হয় না (যেমন psql ভেরিয়েবল এক্সপ্যানশন (`:name`) এবং `\p`/`\r` কুয়েরি বাফার কমান্ড) সেগুলো বাদ দেওয়া হয়; বাকি সব প্রথম-স্তরের স্টেটমেন্ট অবশ্যই পার্সিংয়ে পাস করতে হবে, একটিও ব্যর্থ হতে পারবে না।
