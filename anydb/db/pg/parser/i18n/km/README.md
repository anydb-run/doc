# anydb_parser

ផ្នែកខាងមុខ SQL PostgreSQL 19៖ ឧបករណ៍បំបែកពាក្យ DFA មួយដង, `AstArena` រាបស្មើ ព្រមទាំងកម្មវិធីវិភាគបែបចុះរីករាយ។

គ្របដណ្ដប់លើការសួរ, DML, DDL, សិទ្ធិ, ប្រតិបត្តិការ, បញ្ជាស៊ើបអង្កេត, ការពង្រីកពហុអង្គភាព ព្រមទាំងបញ្ជាការចម្លងតាមតក្កវិជ្ជា; គាំទ្រប្រភេទចំនួនពង្រីកពី `i8` ដល់ `u128` ព្រមទាំងប៉ារ៉ាម៉ែត្រ `$n` / `:name`។

អត្តសញ្ញាណ និងតម្លៃថេរត្រូវបានខ្ចីពីកូដប្រភពផ្ទាល់; ពាក្យស្នូលត្រូវបានចាត់ថ្នាក់តាមរយៈតារាង `phf` នៅពេលកុំព្យូទ័រ។ ថ្នាំងបញ្ជា, កន្សោម និងប្រយោគរងត្រូវបានរក្សាទុកក្នុងស្រទាប់ថ្នាំងជាប់គ្នា ហើយអាចរកទីតាំងតាម `StmtId`, `ExprAstId` និង `NodeList`; ថ្នាំងនីមួយៗមិនត្រូវបានកំណត់ទំហំ `Box` ឬ `Vec` បញ្ចូលគ្នាឡើយ។

## របៀបប្រើ

វិភាគការសួរ និងពិនិត្យ CTE ព្រមទាំងប្រតិបត្តិការសំណុំ៖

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

វិភាគ DML និងពិនិត្យការដោះស្រាយជម្លោះព្រមទាំង `RETURNING`៖

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES ជាច្រើនជួរ, ON CONFLICT និង RETURNING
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

ប្រើ `parse_expression` សម្រាប់វិភាគតែកន្សោម៖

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

## ការគ្របគមសេចក្តីថ្លែង

សំណួរ និងការប្រែប្រួលទិន្នន័យ៖

- `SELECT`៖ `WITH [RECURSIVE]`, ប្រតិបត្តិការសំណុំ, ការចាត់ចែងតាមក្រុម, វីនដូ, `ORDER BY`/`LIMIT`/`FETCH`, ការចាប់ផ្ដាច់ជួរ, អនុគមន៍ `FROM`, `WITH ORDINALITY` និង `ROWS FROM`។
- អុបឺរ៉ាទ័រវ៉ិចទ័រ `<->`, `<=>`, `<#>`, `<+>` ត្រូវបានវិភាគតាមអាទិភាពអុបឺរ៉ាទ័រទូទៅ ហើយអាចបង្ហាញក្នុងជួរគោលដៅ, `WHERE` និង `ORDER BY`។
- `INSERT`: `VALUES` ជាច្រើនជួរ, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- ការគ្របដណ្ដប់ស៊ីនតាក្ស PG 19 `DO SELECT`៖ ការខ្វះ `RETURNING`, ការខ្វះគោលដៅ, ឬជម្លោះឈ្មោះរងរបស់ `RETURNING WITH` សុទ្ធតែបង្ហាញកំហុស `42601` នៅដំណាក់កាលវិភាគ; នៅពេលសរសេរត្រឡាយម្ខាងតែមួយ ឈ្មោះរងដែលបង្ហាញយ៉ាងច្បាស់ និងប៉ះទង្គិចជាមួយ `old`/`new` លំនាំដើមរបស់ម្ខាងទៀតក៏បង្កកំហុសដូចគ្នា។
- `UPDATE`: `SET` ការកំណត់, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, ប្រភពភ្ជាប់, `RETURNING`.
- `COPY`៖ `FROM`/`TO`, `STDIN`/`STDOUT`/ផ្លូវ/`PROGRAM`, ប្រភពទិន្នន័យតាមការសួរ ព្រមទាំងទម្រង់ជម្រើសទាំងអស់។

DDL និងសិទ្ធិ:

- `CREATE/ALTER/DROP ORG`, `USE ORG` ព្រមទាំងប៉ារ៉ាម៉ែត្រសិប្បនិវេសន៍ដែលកំណត់តាម `SET`/`SHOW`/`RESET` (ដូចជា `org`)។
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- លក្ខខណ្ឌកំណត់ជួរ, លក្ខខណ្ឌកំណត់តារាង, គន្លឹះមេ/គន្លឹះបរទេស, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` ដែលមាន `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` និងជួរសម្គាល់។
- `INDEX` ដែលមាន `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, អាំងតិចផ្នែក ព្រមទាំងវិធីសាស្ត្រចូលប្រើ (រួមទាំងប្រភេទអុបឺរ៉ាទ័រ `vector_l2_ops`, `vector_cosine_ops` និង `vector_ip_ops` សម្រាប់ `hnsw`/`ivfflat`)។
- `CREATE/ALTER/DROP PUBLICATION`៖ `FOR ALL TABLES`, `FOR TABLE` (បញ្ជីជួរ និង `WHERE`), `FOR TABLES IN SCHEMA`។
- `CREATE/ALTER/DROP SUBSCRIPTION`៖ ខ្សែស្ពាយតភ្ជាប់, បញ្ជីបោះព្រួត, `REFRESH`, `ENABLE`/`DISABLE` ព្រមទាំងជម្រើសផ្សេងទៀត។
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- សុវត្ថិភាពកម្រិតជួរ: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

ការគ្រប់គ្រង និងការវិភាគ:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` ដែលមានជម្រើស `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` និង `FORMAT` ព្រមទាំង `DO $$ ... $$`។
- បញ្ជាប្រើប្រាស់៖ `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`។

បញ្ជា PostgreSQL ដែលមិនត្រូវបានបង្កើតជាគំរូវិសេស (ដូចជា `REINDEX`) នឹងត្រូវរក្សាទុកជា `Stmt::Generic` តាមពាក្យស្នូល និងដែនរបស់វា បន្ទាប់ពីផ្ទៀងផ្ទាត់តាមរយៈការត្រួតពិនិត្យឧបមា; បញ្ជាមិនត្រឹមត្រូវដែលចាប់ផ្ដើមដោយពាក្យ ឬលេខមិនស្គាល់ នឹងត្រូវបដិសេធជាកំហុស។

ពិធីការចម្លងអក្សរ walsender ត្រូវបានវិភាគតាមរយៈចំណុចចូលពិសេស ដែលគេចផុតពីឧបករណ៍វិភាគពាក្យ SQL ហើយគ្របដណ្ដប់លើ `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` និង `START_REPLICATION`។

## ចលាស

### ចំណុចចូល

- `parse`៖ វិភាគបញ្ជាជាច្រើនដែលបំបែកដោយ `;` ហើយបង្ហាញ `Parsed` (ដែលមាន `AstArena` និងបញ្ជី `StmtId` នៅកម្រិតកំពូល)។
- `parse_with`៖ វិភាគបញ្ជាជាច្រើនតាម `ParseOpt`; អាចកាត់បន្ថយដែនកំណត់ជម្រៅនៃការចុះរីករាយ។
- `parse_expression`៖ វិភាគកន្សោមតែមួយ ហើយបង្ហាញ arena និង `ExprAstId`។
- `parse_expression_with`៖ វិភាគកន្សោមតែមួយតាម `ParseOpt`។
- `parse_replication_cmd`៖ វិភាគបញ្ជាចម្លង walsender ហើយបង្ហាញ `ReplicationCmd`។
- `Lexer`៖ បញ្ចេញ `Token` មួយៗ។
- `lookup`: ស្វែងរកតារាងពាក្យគន្លឹះពេល compile។

### អាហារ node

- `AstArena`៖ ស្រទាប់ថ្នាំងតែមួយ និងស្រទាប់តភ្ជាប់ថ្នាំងរង; ផ្ដល់វិធីសាស្ត្រ `push`, `push_expr`, `push_stmt`, `push_list`។
- `StmtId`, `ExprAstId`, `NodeId`៖ ដៃគ្រប់គ្រងជា `u32`; `Span` កត់ត្រាដែនអក្សរ។
- `NodeList`៖ ដែនថ្នាំងរងជាប់គ្នា; `list_slice` និង `list_iter` មិនត្រូវការកំណត់ទំហំអង្គចងចាំឡើយ។
- `Stmt`៖`Select`、`Insert`、`Update`、`Delete`、`Merge`、`Copy`、`Create`、`Alter`、`Drop`、`Grant`、`Truncate`、`Comment`、`Transaction`、`Prepare`、`Execute`、`Deallocate`、`Set`、`Show`、`Reset`、`Explain`、`Do`、`UseOrg`、`Vacuum`、`Analyze`、`Call`、`RefreshMaterializedView`、`Unlisten`、`Discard`、`Listen`、`Notify` និង `Generic`។

### សេចក្តីអរ្មណ៍

- `Expr`៖ការយោងជួរ、តម្លៃថេរ、ប៉ារ៉ាម៉ែត្រ、ប្រមាណវិធីមួយ/ពីរ、ពាក្យសរសេរក្រុម `IS`、`BETWEEN`、`IN`、`LIKE`、`SIMILAR TO`、`OVERLAPS`、ការបម្លែងប្រភេទ、ជួរឈរ、ការជ្រើសរើសវាល、ការហៅអនុគមន៍、`CASE`、អារេ、ឧបករណ៍បង្កើតខ្សែ、ការស្វែងរករង、`EXISTS`、`COLLATE`、`AT TIME ZONE` និង `DEFAULT`។
- `TypeName`៖ឈ្មោះមានការកំណត់、កំណែប្រែប្រភេទ、វិមាត្រអារេ និង `SqlType` ដែលបានវិភាគរួច។

### អង្គពិសោធន៍

- `Error`៖ប្រភេទ、សារ、លេខខ្សែ、លេខជួរ និងចម្ងាយអូក្តេត; `sqlstate` ប្រគល់ `42601`、`54001` ឬ `22025`; `to_pg_diag` រួមមានព័ត៌មានទីតាំង។
- ប្រសិនបើជម្រៅនៃការដាក់ចូលគ្នាហួស `ParseOpt::max_depth`（តម្លៃលំនាំដើម 192; តម្លៃសូន្យស្ដារតម្លៃលំនាំដើមឡើងវិញ） នោះវានឹងប្រគល់ `stack depth limit exceeded`។

## ការគ្រប់គ្រងការត្រឡប់មកវិញ

ការធ្វើតេស្តរួមបញ្ចូលផ្ទុកសំណុំតេស្តកម្រិតទីមួយទាំងអស់ពី `tool/pg_manifest.json` ហើយវិភាគសេចក្តីថ្លែងនីមួយៗនៅក្នុង `pg/src/test/regress/sql`។

គ្រាន់តែលុបចោលឧទាហរណ៍អវិជ្ជមានដែលត្រូវបានសម្គាល់ថាជាកំហុសនៅក្នុង `expected` ព្រមទាំងផ្នែក fixture ដែលមិនដែលត្រូវបានផ្ញើទៅកាន់ម៉ាស៊ីនមេ（ដូចជាការពង្រីកអថេរ psql（`:name`） និងបញ្ជាប៊ុហ្វឺរសួរ `\p`/`\r`）; សេចក្តីថ្លែងកម្រិតទីមួយផ្សេងទៀតទាំងអស់ត្រូវតែឆ្លងកាត់ការវិភាគដោយគ្មានកំហុស។
