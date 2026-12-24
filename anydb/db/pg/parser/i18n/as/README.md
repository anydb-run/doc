# anydb_parser

PostgreSQL 19 SQL ফ্ৰণ্টএণ্ড: এক-পৰ্যায়ৰ DFA লেক্সাৰ, সমতল `AstArena` আৰু পুনৰাবৃত্ত-অৱৰোহী পাৰ্সাৰ।

কুৱেৰী, DML, DDL, অনুমতি, লেনদেন, ডায়াগন'ষ্টিক কথন, বহু-সংগঠন সম্প্ৰসাৰণ আৰু ল'জিকেল ৰেপ্লিকেচন কমাণ্ড ক'বৰ আওতাত; `i8`-ৰ পৰা `u128` লৈকে সম্প্ৰসাৰিত পূৰ্ণসংখ্যা প্ৰকাৰ আৰু `$n` / `:name` পৰামিতিৰ সমৰ্থন।

পৰিচয়কাৰী আৰু লিটাৰেলসমূহ প্ৰত্যক্ষভাৱে উৎস কোডৰ পৰা ধাৰ লোৱা হয়; কীৱৰ্ডসমূহ ক'ম্পাইল-সময়ৰ `phf` তালিকাৰে শ্ৰেণীবদ্ধ কৰা হয়। কথন, ৰাশি আৰু ক্ল'জ ন'ডসমূহ এটা অবিকল ন'ড পুলত থাকে, `StmtId`, `ExprAstId` আৰু `NodeList`-ৰে ঠিকানা কৰা হয়; এটা একক ন'ডে `Box` বা নেষ্টেড `Vec` বণ্টন নকৰে।

## ব্যৱহাৰ

কুৱেৰী পাৰ্স কৰি CTE আৰু সংগ্ৰহ অপাৰেশ্যন পৰীক্ষা কৰা:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // ৰেকুৰ্ছিভ CTE পৰ্স কৰা হৈছে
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

DML পাৰ্স কৰি সংঘাত হ'ন্দলিণী আৰু `RETURNING` পৰীক্ষা কৰা:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // বহু-শাৰী VALUES, ON CONFLICT আৰু RETURNING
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

ৰেগৱল এক্সপ্ৰেছন পাৰ্ছ কৰাৰ সময়ত `parse_expression` ব্যৱহাৰ কৰা হয়:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // প্ৰসাৰিত টাইপ আৰু নামযুক্ত পৰামিটাৰ
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## বিবৃতিৰ আৱৰণ

কৱাৰী আৰু ডেটা ম্যানিপুলেশ্বন:

- `SELECT`: `WITH [RECURSIVE]`, সংগ্ৰহ সংকেতন, গ্ৰুপিং ছেট, উইণ্ডো, `ORDER BY`/`LIMIT`/`FETCH`, ৰ' লকিং, `FROM` ফাংচন, `WITH ORDINALITY` আৰু `ROWS FROM`।
- ভেক্টৰ অপাৰেটৰ `<->`, `<=>`, `<#>`, `<+>` সাধাৰণ অপাৰেটৰ অগ্ৰাধিকাৰ অনুসৰি পাৰ্ছ কৰা হয়, আৰু ই লক্ষ্য কলাম, `WHERE` আৰু `ORDER BY`-ত উপস্থিত থাকিব পাৰে।
- `INSERT`: একাধিক-ৰ' `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`।
- PG 19 `DO SELECT` ছিন্টাক্স গেটিং: `RETURNING` অনুপস্থিত, আৰ্বিট্ৰেচন লক্ষ্য অনুপস্থিত, অথবা `RETURNING WITH` এলিয়াছ সংঘাত — এই সকলো ক্ষেত্ৰতে পাৰ্ছিং পৰ্যায়ত `42601` ঘূৰাই দিয়া হয়; কেৱল এটা পক্ষ পুনৰলিখন কৰিলে, আন পক্ষৰ ডিফল্ট `old`/`new`-ৰ সৈতে সংঘাত হোৱা স্পষ্ট এলিয়াছো একেদৰে ত্ৰুটি সৃষ্টি কৰে।
- `UPDATE`: `SET` নিৰ্দিষ্টকৰণ, `FROM`, `WHERE CURRENT OF`, `RETURNING`।
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`।
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, জয়েন সৰ্স, `RETURNING`।
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/পাথ/`PROGRAM`, ক

DDL আৰু সুবিধা:

- `CREATE/ALTER/DROP ORG`, `USE ORG` আৰু `SET`/`SHOW`/`RESET` ৰ জৰীয়া ছেচন পৰামিটাৰ (যেনে `org`)।
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`।
- কলম সংকেত, টেবুল সংকেত, প্ৰাইমাৰী কী/ফৰেইন কী, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` ৰ সৈতে `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, আৰু আইডেণ্টিফায়াৰ কলম।
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` ৰ সৈতে `INDEX`, আংশিক ইণ্ডেক্স, আৰু অ্যাক্সেছ মেথড (যিবোৰত `hnsw`/`ivfflat` ৰ `vector_l2_ops`, `vector_cosine_ops` আৰু `vector_ip_ops` অপৰেটৰ ক্লাছ অন্তৰ্ভুক্ত)।
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (কলম তালিকা আৰু `WHERE`), `FOR TABLES IN SCHEMA`।
- `CREATE/ALTER/DROP SUBSCRIPTION`: কনেকচন ষ্ট্ৰিং, পাবলিকেশ্যন তালিকা, `REFRESH`, `ENABLE`/`DISABLE`, আৰু অপচন।
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`।
- ৰ' লেভেল সুৰক্ষা: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`।
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`।

নিয়ন্ত্ৰণ আৰু ডায়াগনষ্টিক:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`।
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`।
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` আৰু `FORMAT` অপচন ৰ সৈতে `EXPLAIN`, আৰু `DO $$ ... $$`।
- প্ৰায়োগিক বিবৃতি: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`।

পৃথকভাৱে মডেল কৰা নথিৰ PostgreSQL বিবৃতি (যেনে `REINDEX`) ব্ৰেকেট মিল পৰীক্ষা পাৰ হোৱাৰ পিছত, সিহঁতৰ কীৱৰ্ড আৰু স্ক'পৰ সহায়ত `Stmt::Generic` হিচাপে ৰখা হয়; অজ্ঞাত শব্দ বা সংখ্যাৰে আৰম্ভ হোৱা অবৈধ বিবৃতিবোৰ ত্ৰুটি হিচাপে প্ৰত্যাখ্যা কৰা হয়।

walsender টেক্সট ৰেপ্লিকেচন প্ৰ'ট'ক'ল এটা বিশেষ এণ্ট্ৰি পইণ্টৰ জৰীয়া পাৰ্চ কৰা হয়, যিয়ে SQL লেক্সিকেল এনালাইজাৰক বাইপাছ কৰে আৰু `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` আৰু `START_REPLICATION` অন্তৰ্ভুক্ত কৰে।

## ইণ্টাৰফেচ

### এণ্ট্ৰি পইণ্ট

- `parse`: `;`-ৰে বিচছিত একাধিক বিবৃতি পাৰ্চ কৰি এটা `Parsed` (এটা `AstArena` আৰু টপ-লেভেল `StmtId` তালিকাৰ সৈতে) ঘূৰাই দিয়ে।
- `parse_with`: `ParseOpt` অনুসৰি একাধিক বিবৃতি পাৰ্চ কৰে; পুনৰায়কৰণ গভীৰতাৰ সীমা কমাব পাৰি।
- `parse_expression`: এটা একক প্ৰকাশ পাৰ্চ কৰি এৰিনা আৰু এটা `ExprAstId` ঘূৰাই দিয়ে।
- `parse_expression_with`: `ParseOpt` অনুসৰি এটা একক প্ৰকাশ পাৰ্চ কৰে।
- `parse_replication_cmd`: walsender ৰেপ্লিকেচন কমাণ্ড পাৰ্চ কৰি এটা `ReplicationCmd` ঘূৰাই দিয়ে।
- `Lexer`: একে-একে কৰি `Token` আউটপুট কৰে।
- `lookup`: compile-time keyword table query কৰে।

### ন'ড পুল

- `AstArena`: এটা একক ন'ড পুল আৰু সাব-ন'ড লিংক পুল; `push`, `push_expr`, `push_stmt`, `push_list` মেথড প্ৰদান কৰে।
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ইণ্ডেক্স হেণ্ডল; `Span`-এ বাইটৰ পৰিসৰ ৰেক'ৰ্ড কৰে।
- `NodeList`: ক্ৰমশঃ সাব-ন'ড পৰিসৰ; `list_slice` আৰু `list_iter` ৰ বাবে মেমৰী অল'কেচন প্ৰয়োজন নহয়।
- `Stmt`:`Select`、`Insert`、`Update`、`Delete`、`Merge`、`Copy`、`Create`、`Alter`、`Drop`、`Grant`、`Truncate`、`Comment`、`Transaction`、`Prepare`、`Execute`、`Deallocate`、`Set`、`Show`、`Reset`、`Explain`、`Do`、`UseOrg`、`Vacuum`、`Analyze`、`Call`、`RefreshMaterializedView`、`Unlisten`、`Discard`、`Listen`、`Notify` আৰু `Generic`।

### Expression-বোৰ

- `Expr`:স্তম্ভৰ তালিকা, অক্ষৰিক মান, পৰামিতি, এক-অংক/দ্বি-অংক প্ৰাচলিক ক্ৰিয়া, `IS` গোটৰ বিচাৰক, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, প্ৰকাৰ ৰূপান্তৰ, তালিকা-সংখ্যা, ক্ষেত্ৰ বাছনি, ফাংচন আহ্বান, `CASE`, তালিকা, সৰণি গঠনকাৰী, উপ-প্ৰশ্ন, `EXISTS`, `COLLATE`, `AT TIME ZONE` আৰু `DEFAULT`।
- `TypeName`:সীমিত নাম, প্ৰকাৰ সজ্জক, তালিকাৰ মাত্ৰা আৰু বিশ্লেষণৰ পিছৰ `SqlType`।

### নিৰীক্ষণ

- `Error`:শ্ৰেণী, বাৰ্তা, সৰণি সংখ্যা, স্তম্ভ সংখ্যা আৰু বাইট অফছেট; `sqlstate`-য়ে `42601`, `54001` অথবা `22025` ঘূৰাই দিয়ে; `to_pg_diag`-ত অৱস্থানৰ তথ্য থাকে।
- যদি অন্তৰ্ভুক্ত গভীৰতাই `ParseOpt::max_depth` (ডিফ'ল্ট মান ১৯২; শূন্য মানই ডিফ'ল্ট পুনৰুদ্ধাৰ কৰে)তকৈ বেছি হয়, তেন্তে `stack depth limit exceeded` ঘূৰাই দিয়ে।

## ৰেগ্ৰেছন গেটিং

একত্ৰিত টেষ্টে `tool/pg_manifest.json` ৰ পৰা সকলো প্ৰথম-স্তৰৰ টেষ্ট স্যুট ল'দায় আৰু `pg/src/test/regress/sql` ৰ প্ৰতিটো বিবৰণ বিশ্লেষণ কৰে।

কেৱল `expected`-ত ত্ৰুটিৰূপে চিনাক্ত কৰা নেতিবাচক দৃষ্টান্ত আৰু কথিতভাৱে ছ'ৰাৰলৈ পঠিয়াই নোৱাৰা ফিক্সচাৰ টুকৰা (যেনে psql চলক প্ৰসাৰণ (`:name`) আৰু `\p`/`\r` প্ৰশ্ন-বাফাৰ কমান্ড) এহেৰাই দিয়া হয়; বাকী সকলো প্ৰথম-স্তৰৰ বিবৰণ বিশ্লেষণৰ জৰী হ'ব লাগিব, শূন্য বিজয়।
