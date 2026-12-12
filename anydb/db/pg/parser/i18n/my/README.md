# anydb_parser

PostgreSQL 19 SQL ဖရန့်အင်း-တစ်ကြိမ်သာ စစ်ဆေးသော DFA စကားလုံးခွဲစက်၊ ပြားတည်းသော `AstArena` နှင့် recursive descent ဖတ်ရှုသည့်စနစ်။

Query၊ DML၊ DDL၊ အခွင့်အရေး၊ transaction၊ diagnostic statement၊ multi-tenant တိုးချဲ့မှုနှင့် logical replication command များကို ထောက်ပံ့ပြီး `i8`..`u128` တိုးချဲ့ integer type၊ `$n` နှင့် `:name` parameter များကိုလည်း ပေးထားသည်။

Identifier နှင့် literal များကို source code မှ တိုက်ရိုက်အသုံးပြုပြီး keyword များကို compile-time `phf` table ဖြင့် အမျိုးအစားခွဲထားသည်။ Statement၊ expression နှင့် clause node များကို ဆက်တိုက် node pool တွင် သိမ်းဆည်းကာ `StmtId`၊ `ExprAstId` နှင့် `NodeList` ဖြင့် လိပ်စာရှာဖွေသည်။ Node တစ်ခုချင်းစီတွင် `Box` သို့မဟုတ် nested `Vec` မဖန်တီးပါ။

## အသုံးပြုပုံ

Query ကို ဖတ်ရှုပြီး CTE နှင့် set operation များကို စစ်ဆေးခြင်း-

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Recursive CTE ကို ဖတ်ရှုခြင်း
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

DML ကို ဖတ်ရှုပြီး conflict handling နှင့် `RETURNING` ကို စစ်ဆေးခြင်း-

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // မျဉ်းများစွာသော VALUES၊ ON CONFLICT နှင့် RETURNING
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

Expression ကိုသာ ဖတ်ရှုရန် `parse_expression` ကို အသုံးပြုခြင်း-

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Tိုးချဲ့ type များနှင့် နာမည်ပါ parameter များ
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Statement အကျုံးဝင်မှု

Query နှင့် data manipulation များ-

- `SELECT`-`WITH [RECURSIVE]`၊ set operation၊ grouping set၊ window၊ `ORDER BY`/`LIMIT`/`FETCH`၊ row lock၊ `FROM` function၊ `WITH ORDINALITY` နှင့် `ROWS FROM`။
- Vector operator `<->`၊ `<=>`၊ `<#>`၊ `<+>` တို့ကို ယေဘုယျ operator precedence အတိုင်း ဖတ်ရှုပြီး target column၊ `WHERE` နှင့် `ORDER BY` တို့တွင် အသုံးပြုနိုင်သည်။
- `INSERT`-မျဉ်းများစွာ `VALUES`၊ `INSERT ... SELECT`၊ `DEFAULT VALUES`၊ `OVERRIDING`၊ `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`၊ `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`၊ `RETURNING [WITH (OLD AS ..., NEW AS ...)]`။
- PG 19 `DO SELECT` syntax gate-`RETURNING` မပါခြင်း၊ arbitration target မပါခြင်း သို့မဟုတ် `RETURNING WITH` alias conflict တို့အားလုံးကို ဖတ်ရှုချိန်တွင် `42601` ဖြင့် ပြန်ပေးသည်။ တစ်ဖက်တည်းကိုသာ ပြန်ရေးသည့်အခါ explicit alias နှင့် အခြားဖက်၏ default `old`/`new` တို့ နာမည်တူပါကလည်း error ဖြစ်သည်။
- `UPDATE`-`SET` assignment၊ `FROM`၊ `WHERE CURRENT OF`၊ `RETURNING`။
- `DELETE`-`USING`၊ `WHERE CURRENT OF`၊ `RETURNING`။
- `MERGE`-`WHEN MATCHED`၊ `WHEN NOT MATCHED [BY SOURCE]`၊ source join၊ `RETURNING`။
- `COPY`-`FROM`/`TO`၊ `STDIN`/`STDOUT`/path/`PROGRAM`၊ query source နှင့် option ပုံစံအားလုံး။

DDL နှင့် အခွင့်အရေး-

- `CREATE/ALTER/DROP TENANT`၊ `USE TENANT`၊ ထို့ပြင် `SET`/`SHOW`/`RESET` တို့၏ `tenant` အပါအဝင် session parameter များ။
- `CREATE/ALTER/DROP DATABASE`၊ `SCHEMA`၊ `TABLE`၊ `INDEX`၊ `VIEW`၊ `MATERIALIZED VIEW`၊ `SEQUENCE`၊ `TYPE`၊ `DOMAIN`၊ `ROLE`၊ `USER`။
- ကော်လံကန့်သတ်ချက်၊ ဇယားကန့်သတ်ချက်၊ primary key/foreign key၊ `CHECK`၊ `DEFAULT`၊ `GENERATED ... AS (...)` ၏ `STORED`/`VIRTUAL`၊ `UNIQUE NULLS [NOT] DISTINCT`၊ identity ကော်လံဂ
- `INDEX` ၏ `UNIQUE`၊ `CONCURRENTLY`၊ `INCLUDE`၊ partial index များနှင့် access method များ၊ `hnsw`/`ivfflat` ပါဝင်သော `vector_l2_ops`၊ `vector_cosine_ops`၊ `vector_ip_ops` operator class များဂ
- `CREATE/ALTER/DROP PUBLICATION`：`FOR ALL TABLES`၊ `FOR TABLE`（ကော်လံစာရင်းနှင့် `WHERE`）၊ `FOR TABLES IN SCHEMA`ဂ
- `CREATE/ALTER/DROP SUBSCRIPTION`：connection string၊ publication စာရင်း၊ `REFRESH`၊ `ENABLE`/`DISABLE` နှင့် option များဂ
- `GRANT`/`REVOKE`၊ `TRUNCATE`၊ `COMMENT ON`၊ `LISTEN`/`NOTIFY`ဂ
- row-level security：`ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`၊ `CREATE/ALTER/DROP POLICY`ဂ
- `CREATE/DROP TRIGGER`၊ `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`ဂ

ထိန်းချုပ်မှုနှင့် diagnostic：

- `BEGIN`/`START TRANSACTION`၊ `COMMIT`၊ `ROLLBACK`၊ `SAVEPOINT`၊ `RELEASE`၊ `ROLLBACK TO`ဂ
- `PREPARE`/`EXECUTE`/`DEALLOCATE`၊ `SET`/`SHOW`/`RESET`ဂ
- `EXPLAIN` ၏ `ANALYZE`၊ `BUFFERS`၊ `VERBOSE`၊ `COSTS`၊ `SETTINGS`၊ `WAL`၊ `TIMING`၊ `SUMMARY`၊ `MEMORY`၊ `SERIALIZE [TEXT|BINARY]`၊ `TIKV` နှင့် `FORMAT` option များ၊ ထို့ပြင် `DO $$ ... $$`ဂ
- utility statement များ：`VACUUM`၊ `ANALYZE`/`ANALYSE`၊ `CALL`၊ `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`၊ `UNLISTEN`၊ `DISCARD`ဂ

တစ်ခုချင်းစီ မော်ဒယ်မဖန်တီးထားသော PostgreSQL statement များ (ဥပမာ `REINDEX`) သည် ကွင်းသဏ္ဍာနာ တွဲဖက်မှု စစ်ဆေးမှုဖြတ်သန်းပြီးနောက် `Stmt::Generic` မှတစ်ဆင့် keyword နှင့် range ကို ထိန်းသိမ်းထားသည်; မသိရစကားလုံး သို့မဟုတ် ကိန်းဂဏန်းဖြင့် စတင်သော မှားယွင်း statement များကို တိုက်ရိုက် error ပြသသည်။

walsender replication text protocol ကို သီးသန့် entry point မှ ဖတ်ရှုပြီး SQL lexer ကို မဖြတ်သန်းဘဲ `IDENTIFY_SYSTEM`၊ `TIMELINE_HISTORY`၊ `CREATE_REPLICATION_SLOT`၊ `DROP_REPLICATION_SLOT` နှင့် `START_REPLICATION` တို့ကို ဖုံးအုပ်သည်။

## Interface များ

### Entry Point များ

- `parse`：`;` ဖြင့် ခွဲထားသော statement အများစုကို ဖတ်ရှုပြီး `Parsed` (`AstArena` နှင့် top-level `StmtId` စာရင်း) ကို ပြန်အပ်သည်။
- `parse_with`：`ParseOpt` အတိုင်း statement အများစုကို ဖတ်ရှုပြီး recursion depth အလံးကို လျှော့ချနိုင်သည်။
- `parse_expression`：တစ်ခုတည်းသော expression ကို ဖတ်ရှုပြီး arena နှင့် `ExprAstId` ကို ပြန်အပ်သည်။
- `parse_expression_with`：`ParseOpt` အတိုင်း တစ်ခုတည်းသော expression ကို ဖတ်ရှုသည်။
- `parse_replication_cmd`：walsender replication command တစ်ခုကို ဖတ်ရှုပြီး `ReplicationCmd` ကို ပြန်အပ်သည်။
- `Lexer`：`Token` များကို တစ်ခုချင်း ထုတ်ပေးသည်။
- `lookup`：compile-time keyword table ကို ရှာဖွေသည်။

### Node Pool

- `AstArena`：တစ်ခုတည်းသော node pool နှင့် child node link pool; `push`၊ `push_expr`၊ `push_stmt`၊ `push_list`။
- `StmtId`၊ `ExprAstId`၊ `NodeId`：`u32` index handle များ; `Span` သည် byte range ကို မှတ်တမ်းတင်သည်။
- `NodeList`：ဆက်တိုက် child node range၊ `list_slice`၊ `list_iter` တို့သည် allocation မလိုအပ်။
- `Stmt`：`Select`၊ `Insert`၊ `Update`၊ `Delete`၊ `Merge`၊ `Copy`၊ `Create`၊ `Alter`၊ `Drop`၊ `Grant`၊ `Truncate`၊ `Comment`၊ `Transaction`၊ `Prepare`၊ `Execute`၊ `Deallocate`၊ `Set`၊ `Show`၊ `Reset`၊ `Explain`၊ `Do`၊ `UseTenant`၊ `Vacuum`၊ `Analyze`၊ `Call`၊ `RefreshMaterializedView`၊ `Unlisten`၊ `Discard`၊ `Listen`၊ `Notify` နှင့် `Generic`။

### Expressions

- `Expr`：column reference၊ literal၊ parameter၊ unary/binary operation၊ `IS` predicate များ၊ `BETWEEN`၊ `IN`၊ `LIKE`၊ `SIMILAR TO`၊ `OVERLAPS`၊ cast၊ subscript၊ field selection၊ function call၊ `CASE`၊ array၊ row construction၊ subquery၊ `EXISTS`၊ `COLLATE`၊ `AT TIME ZONE`၊ `DEFAULT`။
- `TypeName`：qualified name၊ type modifier၊ array dimension များနှင့် ဖတ်ရှုပြီးနောက်ရရှိသော `SqlType`။

### Diagnostics

- `Error`：category၊ message၊ line၊ column နှင့် byte offset; `sqlstate` သည် `42601`၊ `54001` သို့မဟုတ် `22025` ကို ပြန်အပ်ပြီး `to_pg_diag` တွင် online position ကို ထည့်သွင်းထားသည်။
- nested depth သည် `ParseOpt::max_depth` (default 192၊ zero ဖြစ်ပါက default သို့ ပြန်သွား) ကို ကျော်လွန်ပါက `stack depth limit exceeded` ကို ပြန်အပ်သည်။

## Regression Gate

Integration test များသည် `tool/pg_manifest.json` ထဲရှိ Tier-1 suite အားလုံးကို ဖတ်ယူပြီး `pg/src/test/regress/sql` ရှိ statement များကို တစ်ခုချင်းစီ ဖတ်ရှုသည်။

`expected` တွင် error ဟု မှတ်သားထားသော negative case များနှင့် psql variable expansion (`:name`)၊ `\p`/`\r` query buffer စသည့် server သို့ မပို့သော fixture အပိုင်းများကိုသာ လျစ်လျူရှုသည်; ကျန် Tier-1 statement အားလုံးတွင် parse failure လုံးဝမရှိ။
