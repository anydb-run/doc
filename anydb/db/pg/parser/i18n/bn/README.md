# anydb_parser

PostgreSQL 19 SQL ফ্রন্টএন্ড: একক-পাস DFA লেক্সার, ফ্ল্যাট `AstArena`, এবং রেকার্সিভ ডিসেন্ট পার্সার।

কোয়েরি, DML, DDL, অনুমতি, লেনদেন, ডায়াগনস্টিক স্টেটমেন্ট, মাল্টি-অর্গ এক্সটেনশন এবং লজিক্যাল রিপ্লিকেশন কমান্ডসহ, `i8`..`u128` পরিসরের প্রসারিত পূর্ণসংখ্যা ধরন ও `$n` / `:name` প্যারামিটার সমর্থিত।

আইডেন্টিফায়ার ও লিটারাল সরাসরি সোর্স থেকে borrow করা হয়; কীওয়ার্ড কম্পাইল-টাইমের `phf` টেবিলের মাধ্যমে শ্রেণিবদ্ধ। স্টেটমেন্ট, এক্সপ্রেশন ও কলোজ নোড একটি সমবাহূ নোড পুলে অবস্থিত, যাকে `StmtId`, `ExprAstId` এবং `NodeList` দ্বারা ঠিকানা দেওয়া হয়; কোনো স্বতন্ত্র নোড `Box` বা নেস্টেড `Vec` alloকেট করে না।

## ব্যবহার

কোয়েরি পার্স করে CTE ও সেট অপারেশন পরীক্ষা করুন:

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

DML পার্স করে conflict handling ও `RETURNING` পরীক্ষা করুন:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // মাল্টি-রো VALUES, ON CONFLICT এবং RETURNING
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

শুধুমাত্র এক্সপ্রেশন পার্স করার জন্য `parse_expression` ব্যবহার করুন:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // প্রসারিত ধরন ও নামক প্যারামিটার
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

- `SELECT`: `WITH [RECURSIVE]`, সেট অপারেশন, গ্রুপিং সেট, উইন্ডো, `ORDER BY`/`LIMIT`/`FETCH`, রো লকিং, `FROM` ফাংশন, `WITH ORDINALITY`
- ভেক্টর অপারেটর `<->`, `<=>`, `<#>`, `<+>` সাধারণ অপারেটর অগ্রাধিকারে বিশ্লেষণ করা হয় এবং এগুলো টার্গেট কলাম, `WHERE`, এবং `ORDER BY`-তে দেখা যেতে পারে।
- `INSERT`: বহু-সারি `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`।
- PG 19 `DO SELECT` সিনট্যাক্স গেটিং: `RETURNING` অনুপস্থিত, অ্যারবিট্রেশন টার্গেট অনুপস্থিত, বা `RETURNING WITH` অ্যালিয়াস সংঘাত — এগুলোই পার্সের সময় `42601` রিটার্ন করে; শুধুমাত্র একটি পক্ষ পুনর্লিখন করা থাকলে, অন্য পক্ষের ডিফল্ট `old`/`new`-এর সাথে সংঘাতে পড়া একটি এক্সপ্লিসিট অ্যালিয়াসও ত্রুটি তৈরি করে।
- `UPDATE`: `SET` অ্যাসাইনমেন্ট, `FROM`, `WHERE CURRENT OF`, `RETURNING`।
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`।
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, জয়েন সোর্স, `RETURNING`।
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/পথ/`PROGRAM`, কোয়েরি সোর্স এবং সমস্ত অপশন ফর্ম।

DDL এবং অনুমতি:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, এবং `SET`/`SHOW`/`RESET`-এর মাধ্যমে `org`-এর মতো সেশন প্যারামিটার।
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`।
- কলাম কনস্ট্রেইন্ট, টেবিল কনস্ট্রেইন্ট, প্রাইমারি/ফরেন কী, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` সহ `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, এবং আইডেন্টিটি কলাম।
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` সহ `INDEX`, পার্শিয়াল ইনডেক্স এবং এক্সেস মেথড, যার মধ্যে রয়েছে `hnsw`/`ivfflat`-এর জন্য `vector_l2_ops`, `vector_cosine_ops`, এবং `vector_ip_ops` অপারেটর ক্লাস।
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (কলাম তালিকা ও `WHERE`), `FOR TABLES IN SCHEMA`।
- `CREATE/ALTER/DROP SUBSCRIPTION`: কানেকশন স্ট্রিং, পাবলিকেশন তালিকা, `REFRESH`, `ENABLE`/`DISABLE`, এবং অপশন।
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`।
- রো-লেভেল সিকিউরিটি: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`।
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`।

কন্ট্রোল এবং ডায়াগনস্টিক্স:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`।
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`।
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, এবং `FORMAT` অপশন সহ `EXPLAIN`, এবং `DO $$ ... $$`।
- ইউটিলিটি স্টেটমেন্ট: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`।

PostgreSQL-এর যেসব স্টেটমেন্ট আলাদাভাবে মডেল করা হয়নি (যেমন, `REINDEX`), সেগুলি ব্র্যাকেট-ম্যাচিং প্রমাণীকরণ পেরিয়ে গেলেও তাদের কীওয়ার্ড এবং স্কোপ `Stmt::Generic` হিসেবে বজায় থাকে; অজানা শব্দ বা সংখ্যার দিয়ে শুরু হওয়া অবৈধ স্টেটমেন্টগুলো ভুল হিসেবে প্রত্যাখ্যাত হয়।

walsender টেক্সট রিপ্লিকেশন প্রোটোকলটি SQL লেক্সারকে বাইপাস করা একটি নির্দিষ্ট এন্ট্রি পয়েন্টের মাধ্যমে বিশ্লেষণ করা হয়, যা `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, এবং `START_REPLICATION`-কে কভার করে।

## ইন্টারফেস

### এন্ট্রি পয়েন্ট

- `parse`: একাধিক `;`-বিচ্ছিন্ন স্টেটমেন্ট বিশ্লেষণ করে একটি `Parsed` (একটি `AstArena` এবং টপ-লেভেল `StmtId`-এর তালিকা) ফেরত দেয়।
- `parse_with`: `ParseOpt`-এর অনুসরণ করে একাধিক স্টেটমেন্ট বিশ্লেষণ করে; রিকার্সন ডেপথের সীমা কমানো সম্ভব।
- `parse_expression`: একটি একক এক্সপ্রেশন বিশ্লেষণ করে আরেনা এবং একটি `ExprAstId` ফেরত দেয়।
- `parse_expression_with`: `ParseOpt`-এর অনুসরণ করে একটি একক এক্সপ্রেশন বিশ্লেষণ করে।
- `parse_replication_cmd`: একটি walsender রিপ্লিকেশন কমান্ড বিশ্লেষণ করে একটি `ReplicationCmd` ফেরত দেয়।
- `Lexer`: এক এক করে `Token` নির্গত করে।
- `lookup`: কম্পাইল-টাইম কীওয়ার্ড টেবিলে কোয়েরি করে।

### নোড পুল

- `AstArena`: একটি সার্বভৌম নোড পুল এবং সাব-নোড লিংক পুল; `push`, `push_expr`, `push_stmt`, `push_list`।
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ইনডেক্স হ্যান্ডেল; `Span` একটি বাইট রেঞ্জ রেকর্ড করে।
- `NodeList`: একটি অব্যবহিত সাব-নোড রেঞ্জ; `list_slice` এবং `list_iter`-এর জন্য কোনো অ্যালোকেশন প্রয়োজন হয় না।
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, এবং `Generic`।

### এক্সপ্রেশন

- `Expr`: কলাম রেফারেন্স, লিটারাল, প্যারামিটার, আন্যারি/বাইনারি অপারেশন, `IS`-পরিবার প্রেডিকেট, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, কাস্ট, সাবস্ক্রিপ্ট, ফিল্ড সিলেকশন, ফাংশন কল, `CASE`, অ্যারে, রো কনস্ট্রাক্টর, সাবকোয়েরি, `EXISTS`, `COLLATE`, `AT TIME ZONE`, এবং `DEFAULT`।
- `TypeName`: কোয়ালিফায়েড নাম, টাইপ মডিফায়ার, অ্যারে ডাইমেনশন, এবং বিশ্লেষণ করা `SqlType`।

### ডায়াগনস্টিক্স

- `Error`: ক্যাটাগরি, মেসেজ, লাইন, কলাম, এবং বাইট অফসেট; `sqlstate` ফেরত দেয় `42601`, `54001`, অথবা `22025`; `to_pg_diag` অনলাইন অবস্থান অন্তর্ভুক্ত করে।
- যদি নেস্টিং ডেপথ `ParseOpt::max_depth` (ডিফল্ট 192; শূন্য মান ডিফল্ট ফিরিয়ে আনে) অতিক্রম করে, তবে `stack depth limit exceeded` ফেরত দেওয়া হয়।

## রিগ্রেশন গেট

ইন্টিগ্রেশন টেস্ট `tool/pg_manifest.json` থেকে সকল টাইয়ার-১ স্যুট লোড করে এবং `pg/src/test/regress/sql`-এর প্রতিটি স্টেটমেন্ট আলাদাভাবে পার্স করে।

শুধুমাত্র `expected`-এ এরর হিসেবে চিহ্নিত নেতিভ উদাহরণ এবং সার্ভারে কখনো পাঠানো হয় না এমন ফিক্সচার ফ্র্যাগমেন্ট—যেমন psql ভেরিয়েবল এক্সপানশন (`:name`) এবং `\p`/`\r` কুয়েরি-বুফার কমান্ড—এগুলো বাদ দেওয়া হয়; বাকি সকল টাইয়ার-১ স্টেটমেন্ট অবশ্যই ত্রুটিমুক্তভাবে পার্স হতে হবে।
