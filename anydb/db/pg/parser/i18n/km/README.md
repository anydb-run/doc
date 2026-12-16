# anydb_parser

ផ្នែកមុខ SQL របស់ PostgreSQL 19៖ មេខូដ DFA មួយដំណាក់កាល, `AstArena` រាបស្មើ និងមេខូដចុះរាងតាមរូបរាង។

គ្របដណ្ដប់លើការសួរ, DML, DDL, សិទ្ធិអាទិភាព, ប្រតិបត្តិការ, បញ្ជាជំនួយការ, ការពង្រីកសម្រាប់អង្គភាពច្រើន និងបញ្ជាចម្លងតាមតក្កវិជ្ជា ព្រមទាំងប្រភេទចំនួនគត់ពង្រីកពី `i8`..`u128` និងប៉ារ៉ាម៉ែត្រ `$n` / `:name`។

អត្តសញ្ញាណ និងតម្លៃថេរត្រូវបានខ្ចីយកដោយផ�

## ការប្រើប្រាស់

បកស្រាយសំណួរ និងពិនិត្យ CTE និងប្រតិកម្មសេត៖

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // បកស្រាយ CTE រេក្រីស៊ីវ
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

បកស្រាយ DML និងពិនិត្យការដោះស្រាយភាពប្រកម្ម និង `RETURNING`៖

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // តម្លៃជួររាប់ច្រើន, ON CONFLICT, និង RETURNING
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

ប្រើ `parse_expression` ពេលបកស្រាយរូបមន្តតែប៉ុណ្ណោះ៖

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // ប្រភេទទិន្នន័យពង្រីក និងប៉ារ៉ាម៉ែត្រដែលមានឈ្មោះ
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## ការគ្របគមសេចក្តីថ្លែង

សំណួរ និងការប្រែប្រួលទិន្នន័យ៖

- `SELECT`: `WITH [RECURSIVE]`, ប្រតិបត្តិការសំណុំ, សំណុំបែងប្រាស់, ប្រហោង, `ORDER BY`/`LIMIT`/`FETCH`, ការដាក់ច្រវោះជួរ, មុខងារ `FROM`, `WITH ORDINALITY`, និង `ROWS FROM`។
- ប្រតិបត្តិការវ៉ិចទ័រ `<->`, `<=>`, `<#>`, `<+>` ត្រូវបានបកស្រាយដោយអាទិភាពប្រតិបត្តិការទូទៅ និងអាចបង្ហាញនៅក្នុងជួរគោលដៅ, `WHERE`, និង `ORDER BY`។
- `INSERT`: `VALUES` ជាច្រើនជួរ, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` ការត្រួតពិនិត្យរចនាសម្ព័ន្ធដីតង់: ការខ្វះ `RETURNING`, ការខ្វះគោលដៅដោះស្រាយ ឬជម្លោះ alias នៃ `RETURNING WITH` ទាំងអស់នឹងផ្ទល់ត្រឡប់ `42601` នៅពេលវិភាគ; នៅពេលមានតែម្ខាងតែដែលត្រូវបានសរសេរឡើងវិញ alias ដែលបានបញ្ជាក់ជាក់លាក់ដែលជម្លោះជាមួយ `old`/`new` លំនាំដើមនៅម្ខាងទៀតក៏បង្កកំហុសដែរ។
- `UPDATE`: `SET` ការកំណត់, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, ប្រភពភ្ជាប់, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/ផ្លូវ/`PROGRAM`, ប្រភពសំណួរ និងទម្រង់ជម្រើសទាំងអស់.

DDL និងសិទ្ធិ:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, និងប៉ារ៉ាម៉ែតររប្រតិបត្តិកម្ម ដូចជា `org` តាមរយៈ `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- ដែនកំណត់ជួរឈរ, ដែនកំណត់តារាង, គ្រាប់សម្ប័ន្ធពិសេស/ខាងក្រៅ, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` ដោយ `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, និងជួរឈរកម្មកម្ម.
- `INDEX` ដោយ `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, ស៊ុមអង្ករផ្នែក, និងវិធីសាស្ត្រចូលដល់ រួមមានប្រភេទអ៊ុបធូរ៉ាទ័រ `vector_l2_ops`, `vector_cosine_ops`, និង `vector_ip_ops` សម្រាប់ `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (បញ្ជីជួរឈរ និង `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: ខ្សែអក្សរភ្ជាប់, បញ្ជីប្រកាស, `REFRESH`, `ENABLE`/`DISABLE`, និងជម្រើស.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- សុវត្ថិភាពកម្រិតជួរ: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

ការគ្រប់គ្រង និងការវិភាគ:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` ដោយ `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, និងជម្រើស `FORMAT` ព្រមទាំង `DO $$ ... $$`.
- ប្រធានាពន្យកម្ម: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

មាត្រា PostgreSQL ដែលមិនត្រូវបានគំរូជាករណីឯកជន (ឧ., `REINDEX`) រក្សាពាក្យគន្លឹះ និងប្រជាការរបស់វាជារួម `Stmt::Generic` បន្ទាប់ពីឆ្លងករណីត្រួតពិនិត្យការគូសក្រឡា; មាត្រាមិនត្រឹមត្រូវ ដែលចាប់ផ្តើមដោយពាក្យមិនស្គាល់ ឬលេខ ត្រូវបានបដិសេធជាករណីកំហុស។

ព្រឹត្តិបត្រកម្មវិធីចម្លងទិន្នន័យ walsender ត្រូវបានវិភាគតាមរយៈចំណុចចូលជាក់លាក់មួយ ដែលជៀសវាង SQL lexer ដោយគ្របដណ្តប់លើ `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, និង `START_REPLICATION`។

## ចលាស

### ចំណុចចូល

- `parse`: វិភាគមាត្រាច្រើនដែលបែងចែកដោយ `;` ហើយត្រឡប់មកវិញ `Parsed` (`AstArena` ព្រមទាំងបញ្ជី `StmtId` កម្រិតខាងលើ)។
- `parse_with`: វិភាគមាត្រាច្រើនតាមលក្ខណៈ `ParseOpt`; កម្រិតជម្រះកម្រិតអាចបន្ថយបាន។
- `parse_expression`: វិភាគសេចក្តីអរ្មណ៍មួយ និងត្រឡប់មកវិញ arena និង `ExprAstId`។
- `parse_expression_with`: វិភាគសេចក្តីអរ្មណ៍មួយតាមលក្ខណៈ `ParseOpt`។
- `parse_replication_cmd`: វិភាគពាក្យកាត់បន្ថយ walsender replication ហើយត្រឡប់មកវិញ `ReplicationCmd`។
- `Lexer`: បញ្ចេញ `Token` មួយដងម្តង។
- `lookup`: ស្វែងរកតារាងពាក្យគន្លឹះពេល compile។

### អាហារ node

- `AstArena`: អាហារ node មួយ និងអាហារ link sub-node; `push`, `push_expr`, `push_stmt`, `push_list`។
- `StmtId`, `ExprAstId`, `NodeId`: index handles ប្រភេទ `u32`; `Span` ចងក្លាយ byte range មួយ។
- `NodeList`: ជួរ sub-node ជាប់គ្នា; `list_slice` និង `list_iter` មិនត្រូវការការបំពេញ។
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, និង `Generic`។

### សេចក្តីអរ្មណ៍

- `Expr`: ការឆ្លើយតប column, literals, parameters, unary/binary operations, `IS`-family predicates, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, casts, subscripts, field selection, function calls, `CASE`, arrays, row constructors, subqueries, `EXISTS`, `COLLATE`, `AT TIME ZONE`, និង `DEFAULT`។
- `TypeName`: ឈ្មោះដែលបានគ្រប់គ្រង, type modifiers, array dimensions, និង `SqlType` ដែលបានវិភាគ។

### អង្គពិសោធន៍

- `Error`: Category, message, line, column, និង byte offset; `sqlstate` ត្រឡប់មកវិញ `42601`, `54001`, ឬ `22025`; `to_pg_diag` រួមបញ្ចូលទីតាំង online។
- ប្រសិនបើកម្រិតជម្រះលើស `ParseOpt::max_depth` (គោលការណ៍ 192; តម្លៃសូន្យត្រឡប់មកគោលការណ៍វិញ), `stack depth limit exceeded` ត្រូវបានត្រឡប់មកវិញ។

## វប្បធម៌កម្រិតកម្លំ

ការសាកល្បងអន្តរកម្មផ្ទុកបណ្តុំ Tier-1 ទាំងអស់ពី `tool/pg_manifest.json` ហើយវិភាគសេចក្តីរៀងរាល់ក្នុង `pg/src/test/regress/sql` ដោយដាច់ដាដ។

គ្រាន់តែឧទាហរណ៍អវិជ្ជមានដែលសម្គាល់ជាបរិស័ក្តនៅក្នុង `expected` និងក្រមុំ fixture ដែលមិនដែលផ្ញើទៅ server—ដូចជាការពង្រីកអថ្ករ psql (`:name`) និងការបញ្ជា query-buffer របស់ `\p`/`\r`—ដែលត្រូវបានរំលត់ ចំណែកសេចក្តី Tier-1 ដែលនៅសល់ទាំងអស់ត្រូវតែវិភាគដោយគ្មានបរិស័ក្ត។
