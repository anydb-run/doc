# anydb_parser

PostgreSQL 19 SQL ফ্ৰণ্টএণ্ড: এডাল একেবাৰে স্কেন কৰা DFA শব্দবিশ্লেষক, সমতল `AstArena` আৰু ৰিকাৰ্ছিভ-ডিজেণ্ড পাৰ্সাৰ।

কুৱেৰী, DML, DDL, অনুমতি, লেনদেন, ডায়াগনষ্টিক কথা, মাল্টিটেনেণ্ট এক্সটেণচন আৰু লজিকেল ৰেপ্লিকেচন কমাণ্ড কভাৰ কৰে, আৰু `i8`..`u128` এক্সটেণ্ডেড পূৰ্ণসংখ্যা টাইপ, `$n` তথা `:name` পেৰামিটাৰো প্ৰদান কৰে।

আইডেন্টিফায়াৰ আৰু লিটাৰেলসমূহ পোনপটীয়াকৈ মূল ক'ডৰ পৰা ব'ৰ' কৰা হয়, কীৱৰ্ডসমূহ কম্পাইল-সময়ৰ `phf` টেবুলৰ জৰিয়তে শ্ৰেণীবদ্ধ কৰা হয়; কথা, এক্সপ্ৰেচন আৰু ক্লজ ন'ডসমূহ এটা সন্তত ন'ড পুলত ৰখা হয় আৰু `StmtId`, `ExprAstId` তথা `NodeList`-ৰ জৰিয়তে ঠিকনা নিৰ্ধাৰণ কৰা হয়—একক ন'ডে `Box` বা নেষ্ট কৰা `Vec` সৃষ্টি নকৰে।

## ব্যৱহাৰ

কুৱেৰী পাৰ্স কৰি CTE আৰু ছেট অপাৰেচন পৰীক্ষা কৰা:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // ৰিকাৰ্ছিভ CTE পাৰ্স কৰা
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

DML পাৰ্স কৰি সংঘাত-পৰিচালনা আৰু `RETURNING` পৰীক্ষা কৰা:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // বহু-শাৰীৰ VALUES, ON CONFLICT আৰু RETURNING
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

কেৱল এক্সপ্ৰেচন পাৰ্স কৰাৰ সময়ত `parse_expression` ব্যৱহাৰ কৰা:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // এক্সটেণ্ডেড টাইপ আৰু নামযুক্ত পেৰামিটাৰ
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## কথাৰ কভাৰেজ

কুৱেৰী আৰু ডেটা অপাৰেচন:

- `SELECT`: `WITH [RECURSIVE]`, ছেট অপাৰেচন, গ্ৰুপিং ছেট, ৱিণ্ড', `ORDER BY`/`LIMIT`/`FETCH`, ৰ' লক, `FROM` ফাংচন, `WITH ORDINALITY` আৰু `ROWS FROM`।
- ভেক্টৰ অপাৰেটৰ `<->`, `<=>`, `<#>` আৰু `<+>` সাধাৰণ অপাৰেটৰৰ অগ্ৰাধিকাৰ অনুসৰি পাৰ্স কৰা হয় আৰু লক্ষ্য কলাম, `WHERE` তথা `ORDER BY`-ত ব্যৱহাৰ কৰিব পাৰি।
- `INSERT`: বহু-শাৰীৰ `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`।
- PG 19-ৰ `DO SELECT` ছিন্টেক্সিছ জাৰ্জ: `RETURNING` অনুপস্থিত হ'লে, নিৰ্বাচনৰ লক্ষ্য অনুপস্থিত হ'লে বা `RETURNING WITH`-ৰ বিকল্প নামৰ সংঘাত থাকিলে পাৰ্সিং সময়তে `42601` ঘূৰাই দিয়ে; কেৱল এটা পক্ষ পুনৰ লিখাৰ সময়ত স্পষ্ট বিকল্প নাম আৰু আন পক্ষৰ ডিফল্ট `old`/`new`-ৰ নাম একে হ'লেও ত্ৰুটি দিয়ে।
- `UPDATE`: `SET` মান নিৰ্ধাৰণ, `FROM`, `WHERE CURRENT OF` আৰু `RETURNING`।
- `DELETE`: `USING`, `WHERE CURRENT OF` আৰু `RETURNING`।
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, সংযুক্ত সৰোত আৰু `RETURNING`।
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/পাথ/`PROGRAM`, কুৱেৰী-সৰোত আৰু সকলো অপচন ৰূপ।

DDL আৰু অনুমতি:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, আৰু `SET`/`SHOW`/`RESET`-ৰ `tenant` আদি ছেশ্যন পেৰামিটাৰ।
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`।
- কলাম-সীমাবদ্ধতা, টেবুল-সীমাবদ্ধতা, প্ৰাইমাৰি আৰু ফৰেইন কী, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)`-ৰ `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` আৰু আইডেন্টিটি কলাম।
- `INDEX`-ৰ `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, আংশিক ইণ্ডেক্স আৰু এক্সেছ মেথড; ইয়াৰ ভিতৰত `hnsw`/`ivfflat`-ৰ `vector_l2_ops`, `vector_cosine_ops` আৰু `vector_ip_ops` অপাৰেটৰ শ্ৰেণীও অন্তৰ্ভুক্ত।
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (কলাম তালিকা আৰু `WHERE`), `FOR TABLES IN SCHEMA`।
- `CREATE/ALTER/DROP SUBSCRIPTION`: সংযোগ ষ্ট্ৰিং, পাব্লিকেচন তালিকা, `REFRESH`, `ENABLE`/`DISABLE` আৰু অপচনসমূহ।
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`।
- ৰ'-লেভেল সুৰক্ষা: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`।
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`।

নিয়ন্ত্ৰণ আৰু ডায়াগনষ্টিক:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`।
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`।
- `EXPLAIN`-ৰ `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` আৰু `FORMAT` অপচন; লগতে `DO $$ ... $$`।
- গাঁথনিগত সঁজুলি কথা: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`।

পৃথকে পৃথকে মডেল নকৰা PostgreSQL কথা-বাক্যসমূহ (যেনে `REINDEX`) বন্ধনী-জোঁটৰ যাচ পাৰ হোৱাৰ পিছত `Stmt::Generic`-ৰ জৰিয়তে মূলকীৱৰ্ড আৰু পৰিসৰ সংৰক্ষণ কৰা হয়; অজ্ঞাত শব্দ বা সংখ্যাৰে আৰম্ভ হোৱা অবৈধ কথা-বাক্যত পোনপটীয়াকৈ ত্ৰুটি দেখুওৱা হয়।

walsender-ৰ টেক্সট প্ৰতিলিপি প্ৰট’কল এটা স্বতন্ত্ৰ প্ৰৱেশবিন্দুৰে বিশ্লেষণ কৰা হয়, SQL শব্দ-বিভাজকৰ মাজেৰে নাযায়; `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` আৰু `START_REPLICATION`-ক অধিৰোহণ কৰে।

## ইণ্টাৰফেচ

### প্ৰৱেশবিন্দু

- `parse`: `;`-ৰে বিভক্ত একাধিক কথা-বাক্য বিশ্লেষণ কৰি `Parsed` (`AstArena` আৰু শীৰ্ষ-স্তৰৰ `StmtId` তালিকা) ঘূৰাই দিয়ে।
- `parse_with`: `ParseOpt` অনুসৰি একাধিক কথা-বাক্য বিশ্লেষণ কৰে; পুনৰাবৃত্তিৰ গভীৰতাৰ সৰ্বোচ্চ সীমা কমাই সামঞ্জস্য কৰিব পাৰি।
- `parse_expression`: এটা প্ৰকাশ বিশ্লেষণ কৰি arena আৰু `ExprAstId` ঘূৰাই দিয়ে।
- `parse_expression_with`: `ParseOpt` অনুসৰি এটা প্ৰকাশ বিশ্লেষণ কৰে।
- `parse_replication_cmd`: এটা walsender প্ৰতিলিপি আদেশ বিশ্লেষণ কৰি `ReplicationCmd` ঘূৰাই দিয়ে।
- `Lexer`: এটাৰ পিছত এটাকৈ `Token` উৎপন্ন কৰে।
- `lookup`: কম্পাইল-সময়ৰ মূলকীৱৰ্ড তালিকাত অনুসন্ধান কৰে।

### ন'ড পুল

- `AstArena`: এটা একক ন'ড পুল আৰু উপ-ন'ড লিংক পুল; `push`, `push_expr`, `push_stmt`, `push_list`।
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ইণ্ডেক্স হেণ্ডল; `Span`-এ বাইটৰ পৰিসৰ নথিভুক্ত কৰে।
- `NodeList`: একেৰাহে থকা উপ-ন'ডৰ পৰিসৰ; `list_slice` আৰু `list_iter`-ৰ বাবে বণ্টনৰ প্ৰয়োজন নহয়।
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` আৰু `Generic`।

### প্ৰকাশ

- `Expr`: স্তম্ভ-তথ্যাংক, লিটাৰেল, পেৰামিটাৰ, একক/দ্বৈত অপাৰেচন, `IS` শৃংখলৰ প্ৰেডিকেট, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, জোৰকৰি ৰূপান্তৰ, সূচক, ক্ষেত্ৰ-নিৰ্বাচন, ফাংচন-কল, `CASE`, এৰে, ৰ' কনষ্ট্ৰাকচন, উপ-কুৱেৰী, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`।
- `TypeName`: সীমাবদ্ধ নাম, টাইপ মডিফায়াৰ, এৰেৰ মাত্ৰা আৰু বিশ্লেষণৰ পিছৰ `SqlType`।

### ডায়াগনষ্টিক

- `Error`: শ্ৰেণী, বাৰ্তা, শাৰী, স্তম্ভ আৰু বাইট অফছেট; `sqlstate`-এ `42601`, `54001` বা `22025` ঘূৰাই দিয়ে, `to_pg_diag`-এ অনলাইন অৱস্থান সংলগ্ন কৰে।
- নেষ্টিং গভীৰতা `ParseOpt::max_depth` (ডিফল্ট 192, শূন্য মানে ডিফল্ট পুনৰুদ্ধাৰ) অতিক্ৰম কৰিলে `stack depth limit exceeded` ঘূৰাই দিয়ে।

## ৰিগ্ৰেছন প্ৰৱেশ-নিয়ন্ত্ৰণ

একীভূত পৰীক্ষাই `tool/pg_manifest.json`-ত থকা সকলো Tier-1 সুট পঢ়ি `pg/src/test/regress/sql`-ৰ কথা-বাক্যসমূহ এটা এটাকৈ বিশ্লেষণ কৰে।

কেৱল `expected`-ত ত্ৰুটি হিচাপে চিহ্নিত নেতিবাচক উদাহৰণসমূহ, আৰু psql চলক সম্প্ৰসাৰণ (`:name`), `\p`/`\r` কুৱেৰী বাফাৰ আদি সেৱালৈ প্ৰেৰণ নকৰা ফিক্সচৰ অংশসমূহ বাদ দিয়া হয়; বাকী সকলো Tier-1 কথা-বাক্যৰ বিশ্লেষণত শূন্য বিফলতা।
