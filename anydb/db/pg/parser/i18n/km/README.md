# anydb_parser

PostgreSQL 19 មុខងារខាងមុខ SQL៖ កម្មវិធីវិភាគពាក្យ DFA ការស្កេនតែម្តង, `AstArena` មិនមានជាន់ និងកម្មវិធីវិភាគប្រែប្តួលចុះជាន់។

បង្រួបបង្រួម ការស្វែងរក, DML, DDL, គុណសម្បទា, ជំនួញ, សេចក្តីបញ្ជាវិភាគ, ការពង្រីកអ្នកប្រើប្រាស់ច្រើន និងបញ្ជាចម្លងស្រប, ព្រមទាំងផ្តល់ ប្រភេទចំនួនគតិពង្រីក `i8`..`u128`, ប៉ារ៉ាម៉ែត្រ `$n` និង `:name`។

អត្តសញ្ញាណ និងតម្លៃអក្ខររូប យកត្រង់ពីក្បួនដើម, ពាក្យគ្រឹះត្រូវបានបែងចែកតាមតារាង `phf` នៅពេលបង្កើតកម្មវិធី៖ ណូតសេចក្តីបញ្ជា, កន្សោម និងឈុត ដាក់ក្នុងធនាគារណូតជាបន្តប្តង់, ប្រើ `StmtId`, `ExprAstId` និង `NodeList` ដើម្បីរកអាសយដ្ឋាន, ណូតតែមួយមិនបង្កើត `Box` ឬ `Vec` ជាន់។

## ការប្រើប្រាស់

វិភាគសេចក្តីស្វែងរក និងពិនិត្យ CTE ជាមួយប្រតិបត្តិករសំណុំ៖

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // វិភាគ CTE ប្រែប្តួល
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

វិភាគ DML និងពិនិត្យការដោះស្រាយជម្លោះជាមួយ `RETURNING`៖

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES ច្រើនជួរ, ON CONFLICT និង RETURNING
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

ប្រើ `parse_expression` ពេលវិភាគកន្សោមតែប៉ុណ្ណោះ៖

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // ប្រភេទពង្រីក និងប៉ារ៉ាម៉ែត្រមានឈ្មោះ
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## របៀបបង្រួបបង្រួមសេចក្តីបញ្ជា

សេចក្តីស្វែងរក និងការដំណើរការទិន្នន័យ៖

- `SELECT`៖ `WITH [RECURSIVE]`, ប្រតិបត្តិករសំណុំ, កំណត់ក្រុម, វីនដូ, `ORDER BY`/`LIMIT`/`FETCH`, សោជួរ, អនុគមន៍ `FROM`, `WITH ORDINALITY` និង `ROWS FROM`។
- ប្រតិបត្តិករវ៉ិចទ័រ `<->`, `<=>`, `<#>`, `<+>` ត្រូវបានវិភាគតាមអាទិភាពប្រតិបត្តិករទូទៅ, អាចប្រើក្នុងជួរគោលដៅ, `WHERE` និង `ORDER BY`។
- `INSERT`៖ `VALUES` ច្រើនជួរ, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`។
- PG 19 ការពិនិត្យវាក្យសម្ព័ន្ធនៃ `DO SELECT`៖ ខ្វះ `RETURNING`, ខ្វះគោលដៅកម្រិត ឬជម្លោះឈ្មោះសិក្សានៃ `RETURNING WITH` ទាំងអស់ត្រឡប់ `42601` នៅពេលវិភាគ៖ ពេលកែសម្រាប់តែម្ខាង ឈ្មោះសិក្សាជាក់ស្តែងដូចគ្នានឹង `old`/`new` លំនាំដើមនៅម្ខាងទៀត ក៏បង្ហាញកំហុសដូចគ្នា។
- `UPDATE`៖ ការផ្តល់តម្លៃ `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`។
- `DELETE`៖ `USING`, `WHERE CURRENT OF`, `RETURNING`។
- `MERGE`៖ `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, ការភ្ជាប់ប្រភព, `RETURNING`។
- `COPY`៖ `FROM`/`TO`, `STDIN`/`STDOUT`/ផ្លូវ/`PROGRAM`, ប្រភពសេចក្តីស្វែងរក និងរាងពិធីជ្រើសរើសទាំងអស់។

DDL និងគុណសម្បទា៖

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, ព្រមទាំងប៉ារ៉ាម៉ែត្រសេសិនដូចជា `tenant` នៃ `SET`/`SHOW`/`RESET`។
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`។
- កម្រិតជួរ, កម្រិតតារាង, គន្លឹះមេ និងគន្លឹះខាងក្រៅ, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` នៃ `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, ជួរអត្តសញ្ញាណ។
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` នៃ `INDEX`, រង្វាស់បំបែក និងវិធីសាស្ត្រចូល, រួមមាន `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` ប្រភេទប្រតិបត្តិករសម្រាប់ `hnsw`/`ivfflat`។
- `CREATE/ALTER/DROP PUBLICATION`៖ `FOR ALL TABLES`, `FOR TABLE`（បញ្ជីជួរ និង `WHERE`）, `FOR TABLES IN SCHEMA`។
- `CREATE/ALTER/DROP SUBSCRIPTION`៖ ខ្សែសញ្ញាចូល, បញ្ជីសេចក្តីប្រកាស, `REFRESH`, `ENABLE`/`DISABLE` និងជម្រើស។
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`។
- ភាពសុវត្ថិភាពកម្រិតជួរ៖ `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`។
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`។

ការគ្រប់គ្រង និងការវិភាគ៖

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`។
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`។
- ជម្រើស `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` និង `FORMAT` នៃ `EXPLAIN`, ព្រមទាំង `DO $$ ... $$`។
- សេចក្តីបញ្ជាឧបករណ៍រចនាសម្ព័ន្ធ៖ `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`។

អំណាច PostgreSQL ដែលមិនត្រូវបានបង្កើតម៉ូដែលមួយមួយ (ដូចជា `REINDEX`) ត្រូវបានរក្សាពាក្យគន្លឹះ និងវិសាលជា `Stmt::Generic` បន្ទាប់ពីការផ្ទៀងផ្ទាត់ការគូបញ្ចូលគ្នានៃក្បែរឆ្លុះឆ្លង; អំណាចខុសដែលចាប់ផ្តើមដោយពាក្យមិនស្គាល់ ឬលេខ បង្ហាញកំហុសភ្លាម។

ពិធីសម្របសម្រួលអ័ក្ស doppel walsender ត្រូវបានវិភាគដោយចំណុចចូលដាច់ដោយឡែក មិនឆ្លងកាត់ឧបករណ៍ពាក្យ SQL ទេ ដោយគ្របដណ្តប់លើ `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` និង `START_REPLICATION`។

## អ៊ីនផេស

### ចំណុចចូល

- `parse`: វិភាគអំណាចច្រើនដែលបំបែកដោយ `;` ត្រឡប់ `Parsed` (`AstArena` និងជួរ `StmtId` កម្រិតលើ)។
- `parse_with`: វិភាគអំណាចច្រើនតាម `ParseOpt` អាចកាត់បន្ថយកម្រិតជម្រៅកែង។
- `parse_expression`: វិភាគសញ្ញាប្រមាណវិធីតែមួយ ត្រឡប់ arena និង `ExprAstId`។
- `parse_expression_with`: វិភាគសញ្ញាប្រមាណវិធីតែមួយតាម `ParseOpt`។
- `parse_replication_cmd`: វិភាគពាក្យ doppel walsender មួយ ត្រឡប់ `ReplicationCmd`។
- `Lexer`: បង្កើត `Token` មួយរៀងមួយ។
- `lookup`: រកតារាងពាក្យគន្លឹះកាលកម្មបង្កើត។

### អាងស្លឹក

- `AstArena`: អាងស្លឹកតែមួយ និងអាងភ្ជាប់ស្លឹកកូន; `push`, `push_expr`, `push_stmt`, `push_list`។
- `StmtId`, `ExprAstId`, `NodeId`: ដៃចាប់សៀគ្វី `u32`; `Span` កត់ត្រាតំបន់ byte។
- `NodeList`: តំបន់ស្លឹកកូនបន្តបន្ទាប់គ្នា `list_slice`, `list_iter` មិនត្រូវការផ្តល់។
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` និង `Generic`។

### សញ្ញាប្រមាណវិធី

- `Expr`: ការយោងកោន អតិផរណា កត្តា ដំណើរការមួយ/ពីរ រៀងស៊េរីព័ត៌ម `IS` `BETWEEN` `IN` `LIKE` `SIMILAR TO` `OVERLAPS` ការបង្វា ក្បែរ ការជ្រើសរើសវាល ការហៅមុខងារ `CASE` ម៉ាស៊ីវ ការបង្កើតរដ្ឋ អំណាចកូន `EXISTS` `COLLATE` `AT TIME ZONE` `DEFAULT`។
- `TypeName`: ឈ្មោះកំណត់ ការកែប្រែប្រភេទ វិមាត់ម៉ាស៊ីវ និង `SqlType` ដែលបានវិភាគ។

### វេច្ចខន្ខ

- `Error`: ប្រភេទ អត្ថបទ ជួរ ជួរ និង offset byte; `sqlstate` ត្រឡប់ `42601`, `54001` ឬ `22025` `to_pg_diag` ដាក់បន្ថែមទីតាំងលើបណ្តាញ។
- ជម្រៅសម្ព័ន្ធផ្តារ លើស `ParseOpt::max_depth` (លំនាំដើម 192 តម្លៃសូន្យស្តារតាមលំនាំដើម) ត្រឡប់ `stack depth limit exceeded`។

## របារវិវត្ត

តេស្តរួបរួម អានជួរ Tier-1 ទាំងអស់ពី `tool/pg_manifest.json` វិភាគអំណាចក្នុង `pg/src/test/regress/sql` មួយមួយ។

រំលងតែករណីអវិជ្ជមានដែល `expected` សម្គាល់ថាកំហុស ព្រមទាំង ការពន្លាតអថេរ psql (`:name`) និង តំណាង `\p`/`\r` ក្តឺវមួយស្វែងរក ដែលមិនផ្ញើទៅសេវា; អំណាច Tier-1 ទាំងអស់ផ្តល់កំហុសវិភាគសូន្យ។
