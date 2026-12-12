# anydb_parser

PostgreSQL 19 SQL ফ্রন্টএন্ড: একক-স্ক্যান DFA টোকেনাইজার, ফ্ল্যাট `AstArena` এবং রিকার্সিভ-ডিজেন্ট পার্সার।

কোয়েরি, DML, DDL, অনুমতি, ট্রানজেকশন, ডায়াগনস্টিক স্টেটমেন্ট, মাল্টি-টেন্যান্ট এক্সটেনশন এবং লজিক্যাল রেপ্লিকেশন কমান্ড কভার করে; পাশাপাশি `i8`..`u128` এক্সটেন্ডেড ইন্টিজার টাইপ, `$n` এবং `:name` প্যারামিটার প্রদান করে।

আইডেন্টিফায়ার ও লিটারেল সরাসরি সোর্স কোড থেকে ধার করা হয়, কীওয়ার্ডগুলো কম্পাইল-সময়ের `phf` টেবিলের মাধ্যমে শ্রেণিবদ্ধ করা হয়; স্টেটমেন্ট, এক্সপ্রেশন ও ক্লজ নোডগুলো একটি টানা নোড পুলে সংরক্ষিত থাকে এবং `StmtId`, `ExprAstId` ও `NodeList` দিয়ে অ্যাড্রেস করা হয় — কোনো নোডই `Box` বা নেস্টেড `Vec` তৈরি করে না।

## ব্যবহার

কোয়েরি পার্স করে CTE ও সেট অপারেশন পরীক্ষা করা:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // রিকার্সিভ CTE পার্স করা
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

DML পার্স করে সংঘাত পরিচালনা ও `RETURNING` পরীক্ষা করা:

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

শুধু এক্সপ্রেশন পার্স করার সময় `parse_expression` ব্যবহার করা:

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

কোয়েরি ও ডেটা অপারেশন:

- `SELECT`: `WITH [RECURSIVE]`, সেট অপারেশন, গ্রুপিং সেট, উইন্ডো, `ORDER BY`/`LIMIT`/`FETCH`, রো-লক, `FROM` ফাংশন, `WITH ORDINALITY` এবং `ROWS FROM`।
- ভেক্টর অপারেটর `<->`, `<=>`, `<#>` এবং `<+>` সাধারণ অপারেটরের অগ্র
- `INSERT`: বহু-সারি `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`।
- PG 19-এ `DO SELECT` সিনট্যাক্স গেটকিপিং: `RETURNING` অনুপস্থিত, আরবিট্রেশন টার্গেট অনুপস্থিত, অথবা `RETURNING WITH`-এর উপদান্যম সংঘাত—সব ক্ষেত্রেই প্যার্সিং পর্যায়ের মধ্যে `42601` ফেরত দেওয়া হয়; শুধুমাত্র একটি পক্ষ সংশোধন করলে স্পষ্ট উপদান্যমটি অন্য পক্ষের ডিফল্ট `old`/`new`-এর সঙ্গে নামে এক হলেও ত্রুটি দেখায়।
- `UPDATE`: `SET` অ্যাসাইনমেন্ট, `FROM`, `WHERE CURRENT OF`, `RETURNING`।
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`।
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, জয়েন সোর্স, `RETURNING`।
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/পথ/`PROGRAM`, কোয়েরি সোর্স এবং সকল অপশনের রূপ।

DDL ও অনুমতি:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, এবং `SET`/`SHOW`/`RESET`-এর `tenant`-সহ সেশন প্যারামিটার।
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`।
- কলাম ভ্রান্তি, টেবিল ভ্রান্তি, প্রাইমারি ও ফরেন কী, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)`-এর `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, আইডেন্টিটি কলাম।
- `INDEX`-এর `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, আংশিক ইনডেক্স ও অ্যাক্সেস মেথড, যার মধ্যে `hnsw`/`ivfflat`-এর `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` অপারেটর ক্লাস।
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (কলাম তালিকা ও `WHERE`), `FOR TABLES IN SCHEMA`।
- `CREATE/ALTER/DROP SUBSCRIPTION`: সংযোগ স্ট্রিং, পাবলিকেশন তালিকা, `REFRESH`, `ENABLE`/`DISABLE` ও অপশন।
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`।
- সারি-স্তরের নিরাপত্তা: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`।
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`।

নিয়ন্ত্রণ ও ডায়াগনস্টিক:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`।
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`।
- `EXPLAIN`-এর `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` ও `FORMAT` অপশন, এবং `DO $$ ... $$`।
- কাঠামোগত টুল স্টেটমেন্ট: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`।

যেসব PostgreSQL স্টেটমেন্ট একে একে মডেল করা হয়নি (যেমন `REINDEX`), বন্ধনী-জোড়া যাচাই পাস হলে সেগুলো `Stmt::Generic` হিসেবে কীওয়ার্ড ও স্প্যান ধরে রাখে; অজানা শব্দ বা সংখ্যা দিয়ে শুরু হওয়া অবৈধ স্টেটমেন্ট সরাসরি ত্রুটি দেয়।

walsender রিপ্লিকেশন টেক্সট প্রোটোকল স্বতন্ত্র এন্ট্রি দিয়ে পার্স করা হয়, SQL লেক্সারের মধ্য দিয়ে যায় না; `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` ও `START_REPLICATION`-কে কভার করে।

## ইন্টারফেস

### এন্ট্রি পয়েন্ট

- `parse`: `;` দিয়ে আলাদা করা একাধিক স্টেটমেন্ট পার্স করে `Parsed` (অর্থাৎ `AstArena` এবং টপ-লেভেল `StmtId` তালিকা) রিটার্ন করে।
- `parse_with`: `ParseOpt` অনুযায়ী একাধিক স্টেটমেন্ট পার্স করে; রিকার্সিভ গভীরতার সর্বোচ্চ সীমা কমিয়ে আনা যায়।
- `parse_expression`: একটি একক এক্সপ্রেশন পার্স করে arena ও `ExprAstId` রিটার্ন করে।
- `parse_expression_with`: `ParseOpt` অনুযায়ী একটি একক এক্সপ্রেশন পার্স করে।
- `parse_replication_cmd`: একটি walsender রিপ্লিকেশন কমান্ড পার্স করে `ReplicationCmd` রিটার্ন করে।
- `Lexer`: ধারাবাহিকভাবে `Token` উৎপন্ন করে।
- `lookup`: কম্পাইল-টাইম কীওয়ার্ড টেবিলে অনুসন্ধান করে।

### নোড পুল

- `AstArena`: একটি নোড পুল ও চাইল্ড-নোড লিংক পুল; `push`, `push_expr`, `push_stmt`, `push_list`।
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ইনডেক্স হ্যান্ডেল; `Span` বাইট ইন্টারভাল নথিভুক্ত করে।
- `NodeList`: টানা চাইল্ড-নোড ইন্টারভাল; `list_slice`, `list_iter`-এর জন্য কোনো অ্যালোকেশন লাগে না।
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` ও `Generic`।

### এক্সপ্রেশন

- `Expr`: কলাম রেফারেন্স, লিটারাল, প্যারামিটার, ইউনারি/বাইনারি অপারেশন, `IS` পরিবারের প্রেডিকেট, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, কাস্ট, সাবস্ক্রিপ্ট, ফিল্ড সিলেকশন, ফাংশন কল, `CASE`, অ্যারে, রো কনস্ট্রাক্টর, সাবকুয়েরি, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`।
- `TypeName`: কোয়ালিফায়েড নাম, টাইপ মডিফায়ার, অ্যারের মাত্রা এবং পার্স করা `SqlType`।

### ডায়াগনস্টিক

- `Error`: ক্যাটাগরি, মেসেজ, লাইন, কলাম ও বাইট অফসেট; `sqlstate` `42601`, `54001` বা `22025` রিটার্ন করে, `to_pg_diag` অন-ওয়্যার পজিশন সংযুক্ত করে।
- নেস্টিং ডেপথ `ParseOpt::max_depth` (ডিফল্ট 192, শূন্য মান ডিফল্টে ফিরে আসে) অতিক্রম করলে `stack depth limit exceeded` রিটার্ন হয়।

## রিগ্রেশন গেট

ইন্টিগ্রেশন টেস্ট `tool/pg_manifest.json`-এর সমস্ত Tier-1 স্যুট পড়ে `pg/src/test/regress/sql`-এর স্টেটমেন্টগুলো একে একে পার্স করে।

শুধুমাত্র `expected`-এ ত্রুটি হিসেবে চিহ্নিত নেগেটিভ কেস এবং psql ভ্যারিয়েবল এক্সপানশন (`:name`) ও `\p`/`\r` কুয়েরি বাফারের মতো সার্ভারে পাঠানো হয় না এমন ফিক্সচার স্নিপেট বাদ দেওয়া হয়; বাকি সমস্ত Tier-1 স্টেটমেন্ট শূন্য পার্সিং ব্যর্থতায় পাস করে।
