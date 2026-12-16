# anydb_parser

PostgreSQL 19 SQL ফৰণ্টএণ্ড: এক-পাছ DFA লেক্সাৰ, ফ্লেট `AstArena`, আৰু ৰেকুৰ্ছিভ ডেছেন্ট পাৰ্সাৰ।

কৱাৰী, DML, DDL, প্ৰাইভিলেজ, ট্ৰেন্সএকশ্বন, ৰোগনোতিক বিবৃতি, মাল্টি-অৰগ এক্সটেঞ্জন, আৰু ল'জিকেল ৰিপ্লিকেশ্বন কমান্ড – সংকলিত ইণ্টাঝাৰ টাইপ `i8`..`u128` আৰু `$n` / `:name` প্যৰামিটাৰসহ – সকলো ধৰণৰ আৱৰণ কৰা হয়।

আইডেণ্টিফায়াৰ আৰু লিটাৰেল স'ৰ্চৰ পৰা পোনপটীয়াকৈ ল'বৰা কৰা হয়; কীৱৰ্ডসমূহ কম্পাইল-টাইম `phf` টেবুলৰ জৰিয়তে শ্ৰেণিবিভক্ত কৰা হয়। বিবৃতি, প্ৰ'যেষ্ণ, আৰু ক্লেউজ ন'ডসমূহ এটা কন্টিগুয়াছ ন'ড প'ুলত ৰাখা হয়, যি `StmtId`, `ExprAstId`, আৰু `NodeList` দ্বাৰা ঠিকনা কৰা হয়; কোনো একক ন'ডে `Box` বা নেষ্টেড `Vec` al'ক'নে নাই।

## ব্যৱহাৰ

একটা কৱাৰী পৰ্স কৰক আৰু CTE আৰু সেট অপাৰেশ্বন পৰীক্ষা কৰক:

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

DML পৰ্স কৰক আৰু কনফ্লিক্ট হ্যান্ডলিং আৰু `RETURNING` পৰীক্ষা কৰক:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // মাল্টি-ৰ'ৱ VALUES, ON CONFLICT, আৰু RETURNING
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

কেৱল প্ৰ'যেষ্ণ পৰ্স কৰোঁতে `parse_expression` ব্যৱহাৰ কৰক:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // প্ৰসাৰিত টাইপ আৰু নামীকৃত প্যৰামিটাৰ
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

- `SELECT`: `WITH [RECURSIVE]`, সেট অপাৰেশ্বন, ৰ্গুপিং সেট, উইণ্ড'ৱ, `ORDER BY`/`LIMIT`/`FETCH`, ৰ'ৱ লকিং, `FROM` ফাংকশ্বন, `WITH ORDINALITY`, আৰু `ROWS FROM`।
- ভেক্টৰ অপাৰেটৰ `<->`, `<=>`, `<#>`, `<+>` জেনাৰিক অপাৰেটৰ প্ৰি'ডেন্সৰে পৰ্স কৰা হয় আৰু টাৰ্গেট ক'লাম, `WHERE`, আৰু `ORDER BY` ত উপস্থিত হ'ব পাৰে।
- `INSERT`: একাধিক-ৰ' `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`।
- PG 19-ত `DO SELECT` ছিন্টেক্স নিয়ন্ত্ৰণ: `RETURNING` অনুপস্থিত, নিৰ্বাচন লক্ষ্য অনুপস্থিত, অথবা `RETURNING WITH` আলিয়াছ সংঘাত—পাৰ্স কৰাৰ সময়ত ইয়াকৈ সকলোৱেই `42601` ঘূৰাই দিয়ে; যেতিয়া কেৱল এটা পক্ষ পুনৰ লিখা হয়, তেতিয়া আন পক্ষৰ ডিফ'ল্ট `old`/`new`-ৰ সৈতে সংঘাত হোৱা স্পষ্ট আলিয়াছেও ত্ৰুটি দেখুৱায়।
- `UPDATE`: `SET` নিৰ্দিষ্টকৰণ, `FROM`, `WHERE CURRENT OF`, `RETURNING`।
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`।
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, জয়েন সৰ্স, `RETURNING`।
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/পাথ/`PROGRAM`, কুৱেৰী সৰ্স, আৰু সকলো অপচন ৰূপ।

DDL আৰু সুবিধা:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, আৰু `SET`/`SHOW`/`RESET`-ৰ জৰিয়তে `org`-ৰ দৰে ছেছন পেৰামিটাৰ।
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`।
- কলাম বাধ্যতা, টেবুল বাধ্যতা, প্ৰাইমাৰী/ফ'ৰেইন কী, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL`-ৰ সৈতে `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, আৰু আইডেণ্টিটি কলাম।
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE`-ৰ সৈতে `INDEX`, আংশিক ইণ্ডেক্স, আৰু এক্সেছ মেথড; ইয়াৰ ভিতৰত `hnsw`/`ivfflat`-ৰ বাবে `vector_l2_ops`, `vector_cosine_ops`, আৰু `vector_ip_ops` অপাৰেটৰ ক্লাছ।
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (কলাম তালিকা আৰু `WHERE`), `FOR TABLES IN SCHEMA`।
- `CREATE/ALTER/DROP SUBSCRIPTION`: কানেকচন ষ্ট্ৰিং, পাব্লিকেচন তালিকা, `REFRESH`, `ENABLE`/`DISABLE`, আৰু অপচনসমূহ।
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`।
- ৰ' লেভেল সুৰক্ষা: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`।
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`।

নিয়ন্ত্ৰণ আৰু ডায়াগনষ্টিক:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`।
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`।
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, আৰু `FORMAT` অপচনসহ `EXPLAIN`, লগতে `DO $$ ... $$`।
- উপযোগিতা স্টেটমেণ্ট: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`।

PostgreSQL statement-বোৰ যিবোৰ পৃথকেৰে model কৰা নহয় (যেনে, `REINDEX`) bracket-matching validation পাৰি গৈ `Stmt::Generic` হিচাপে সিহঁতৰ keyword আৰু scope ৰাখি থাখে; অজ্ঞাত শব্দ বা সংখ্যাৰে আৰম্ভ হোৱা invalid statement-বোৰ error হিচাপে reject কৰা হয়।

walsender text replication protocol-টো dedicated entry point ৰে parse কৰা হয়, যিটো SQL lexer-ক bypass কৰি `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, আৰু `START_REPLICATION` ক cover কৰে।

## ইণ্টাৰফেচ

### প্ৰৱেশ বিন্দু

- `parse`: বহুটা `;`-সংযুক্ত statement parse কৰি এটা `Parsed` (এটা `AstArena` আৰু top-level `StmtId`-ৰ list) return কৰে।
- `parse_with`: `ParseOpt` অনুসৰি বহুটা statement parse কৰে; recursion depth limit কমাই দিব পাৰি।
- `parse_expression`: এটা expression parse কৰি arena আৰু এটা `ExprAstId` return কৰে।
- `parse_expression_with`: `ParseOpt` অনুসৰি এটা expression parse কৰে।
- `parse_replication_cmd`: walsender replication command parse কৰি এটা `ReplicationCmd` return কৰে।
- `Lexer`: `Token`-বোৰ এটা এটা কৰি emit কৰে।
- `lookup`: compile-time keyword table query কৰে।

### ন'ড পুল

- `AstArena`: এটা node pool আৰু sub-node link pool; `push`, `push_expr`, `push_stmt`, `push_list`।
- `StmtId`, `ExprAstId`, `NodeId`: `u32` index handle; `Span`-এ এটা byte range record কৰে।
- `NodeList`: contiguous sub-node range; `list_slice` আৰু `list_iter`-ৰ allocation লাগে নহয়।
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, আৰু `Generic`।

### Expression-বোৰ

- `Expr`: column reference, literal, parameter, unary/binary operation, `IS`-family predicate, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, cast, subscript, field selection, function call, `CASE`, array, row constructor, subquery, `EXISTS`, `COLLATE`, `AT TIME ZONE`, আৰু `DEFAULT`।
- `TypeName`: qualified name, type modifier, array dimension, আৰু parse কৰা `SqlType`।

### নিৰীক্ষণ

- `Error`: category, message, line, column, আৰু byte offset; `sqlstate`-এ `42601`, `54001`, বা `22025` return কৰে; `to_pg_diag`-ত
- যদি নেষ্টিং গভীৰতা `ParseOpt::max_depth` (চলুমান 192; শূন্য মানৰে চলুমান পুনৰুদ্ধাৰ কৰা হয়) টকৈ বেছি হয়, তেন্তে `stack depth limit exceeded` ফৰুৱা কৰা হয়।

## ৰিগ্ৰেশ্যন দ্বাৰ

Integration পৰীক্ষাসমূহে `tool/pg_manifest.json` ৰ পৰা সকলো Tier-1 suite গুলা ল'ড কৰি `pg/src/test/regress/sql` ত থকা প্ৰতিটো statement কে পৃথকে-পৃথকে parse কৰে।

`expected`-ত error হিচাপে চিহ্নিত negative example গুলো আৰু server-লৈ কতিপক্ষে নাপঠোৱা fixture fragment গুলো—যেনে psql variable expansion (`:name`) আৰু `\p`/`\r` query-buffer command গুলো—skip কৰা হয়; বাকী সকলো Tier-1 statement গুলো zero failure ৰে parse হ'ব লাগিব।
