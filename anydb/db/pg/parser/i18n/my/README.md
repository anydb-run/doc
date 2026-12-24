# anydb_parser

PostgreSQL 19 SQL ဖရန့်အင်း-တစ်ကြိမ်တည်း DFA စကားလုံးခွဲစက်၊ ပြားတည့် `AstArena` နှင့် ပြန်ဆင်းပါစာဖတ်စက်။

ရှာဖွေမှုများ၊ DML၊ DDL၊ အခွင့်အရေးများ၊ လုပ်ငန်းစဉ်များ၊ စစ်ဆေးမှုအမိန့်များ၊ အဖွဲ့အစည်းအများစုဆိုင်ရာ တိုးချဲ့မှုများနှင့် လော့ဂျစ် ကူးယူမှုအမိန့်များကို ထောက်ပံ့ပြီး `i8` မှ `u128` အထိ တိုးချဲ့ကိန်းပြည့်အမျိုးအစားများနှင့် `$n` / `:name` ပါရာမီတာများကို ထောက်ပံ့သည်။

ဖော်ပြချက်များနှင့် လီတရယ်များကို မူရင်းကုဒ်မှ တိုက်ရိုက် အသုံးပြုထားပြီး အဓိကစကားလုံးများကို ဖွံ့ဖြိုးချိန် `phf` ဇယားဖြင့် ခွဲခြားထားသည်။ အမိန့်၊ ဖော်ပြချက်နှင့် အပိုင်းအခြားနိုဒ်များကို ဆက်တိုက်နိုဒ်ပူးပေါင်းမှုတစ်ခုတွင် ထားရှိပြီး `StmtId`၊ `ExprAstId` နှင့် `NodeList` တို့ဖြင့် လိပ်စာရှာဖွေသည်။ နိုဒ်တစ်ခုချင်းစီအတွက် `Box` သို့မဟုတ် ပြန်ဆင်း `Vec` များကို မခွဲဝေပေ။

## အသုံးပြုပုံ

ရှာဖွေမှုကို ပါစာဖတ်ပြီး CTE နှင့် အစုလုပ်ဆောင်မှုများကို စစ်ဆေးခြင်း-

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // recursive CTE ကို parse လုပ်ခြင်း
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

DML ကို ပါစာဖတ်ပြီး ပဋိပက္ခဖြေရှင်းမှုနှင့် `RETURNING` ကို စစ်ဆေးခြင်း-

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // မျဉ်းများစွာပါသော VALUES၊ ON CONFLICT နှင့် RETURNING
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

ဖော်ပြချက်များကိုသာ ပါစာဖတ်ရာတွင် `parse_expression` ကို အသုံးပြုခြင်း-

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // တိုးချဲ့အမျိုးအစားများနှင့် အမည်ပေးထားသော ပါရာမီတာများ
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Statement Coverage

Queries နှင့် data manipulation:

- `SELECT`- `WITH [RECURSIVE]`၊ အစုလုပ်ဆောင်မှုများ၊ အုပ်စုခွဲအစုများ၊ ဝင်းဒိုးများ၊ `ORDER BY`/`LIMIT`/`FETCH`၊ မျဉ်းပိတ်ခြင်း၊ `FROM` ဖန်ရှင်များ၊ `WITH ORDINALITY` နှင့် `ROWS FROM`။
- ဗက်တာလုပ်ဆောင်ချက် `<->`၊ `<=>`၊ `<#>`၊ `<+>` တို့ကို ယေဘုယျလုပ်ဆောင်ချက်အလေးချိန်အတိုင်း ပါစာဖတ်ပြီး ရည်မှန်းကော်လံ၊ `WHERE` နှင့် `ORDER BY` တို့တွင် ပေါ်လာနိုင်သည်။
- `INSERT`: အများသံ `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`။
- PG 19 `DO SELECT` ဂရမ်မာပိတ်ပိတ်- `RETURNING` မရှိခြင်း၊ ဆုံးဖြတ်ရည်မှန်းချက်မရှိခြင်း သို့မဟုတ် `RETURNING WITH` အမည်ခွဲပဋိပက္ခတို့ဖြစ်ပါက ပါစာဖတ်အဆင့်တွင် `42601` ကို ပြန်ပေးမည်။ တစ်ဖက်တည်းကိုသာ ပြန်ရေးသားသည့်အခါ အခြားတစ်ဖက်၏ မူလ `old`/`new` နှင့် ပဋိပက္ခဖြစ်သော ထင်ရှားအမည်ခွဲများကလည်း အမှားကို ဖြစ်ပေါ်စေမည်။
- `UPDATE`: `SET` သတ်မှတ်ချက်, `FROM`, `WHERE CURRENT OF`, `RETURNING`။
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`။
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, join source, `RETURNING`။
- `COPY`- `FROM`/`TO`၊ `STDIN`/`STDOUT`/လမ်းကြောင်း/`PROGRAM`၊ ရှာဖွေမှုဒေတာရင်းမြစ်များနှင့် ရွေးချယ်စရာပုံစံအားလုံး။

DDL နှင့် အခွင့်အာဃာ:

- `CREATE/ALTER/DROP ORG`၊ `USE ORG` နှင့် `SET`/`SHOW`/`RESET` မှတစ်ဆင့် သတ်မှတ်ထားသော အစည်းအဝေးပါရာမီတာများ (ဥပမာ `org`)။
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`။
- ကော်လံကန့်သတ်ချက်များ၊ ဇယားကန့်သတ်ချက်များ၊ အဓိကကီး/ပြင်ပကီး၊ `CHECK`၊ `DEFAULT`၊ `STORED`/`VIRTUAL` ပါသော `GENERATED ... AS (...)`၊ `UNIQUE NULLS [NOT] DISTINCT` နှင့် ဖော်ပြကော်လံများ။
- `UNIQUE`၊ `CONCURRENTLY`၊ `INCLUDE` ပါသော `INDEX`၊ အစိတ်အပိုင်းဆိုင်ရာ အညွှန်းများနှင့် အသုံးပြုမှုနည်းလမ်းများ (`hnsw`/`ivfflat` ၏ `vector_l2_ops`၊ `vector_cosine_ops` နှင့် `vector_ip_ops` လုပ်ဆောင်ချက်အတန်းအစားများအပါအဝင်)။
- `CREATE/ALTER/DROP PUBLICATION`- `FOR ALL TABLES`၊ `FOR TABLE` (ကော်လံစာရင်းနှင့် `WHERE`)၊ `FOR TABLES IN SCHEMA`။
- `CREATE/ALTER/DROP SUBSCRIPTION`- ချိတ်ဆက်မှုစာရိုက်၊ ထုတ်လွှင့်မှုစာရင်း၊ `REFRESH`၊ `ENABLE`/`DISABLE` နှင့် ရွေးချယ်စရာများ။
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`။
- Row-level security: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`။
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`။

စီမံခန့်ခွဲမှုနှင့် စစ်ဆေးမှု:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`။
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`။
- `ANALYZE`၊ `BUFFERS`၊ `VERBOSE`၊ `COSTS`၊ `SETTINGS`၊ `WAL`၊ `TIMING`၊ `SUMMARY`၊ `MEMORY`၊ `SERIALIZE [TEXT|BINARY]`၊ `TIKV` နှင့် `FORMAT` ရွေးချယ်စရာများပါသော `EXPLAIN` နှင့် `DO $$ ... $$`။
- အသုံးဝင်အမိန့်များ- `VACUUM`၊ `ANALYZE`/`ANALYSE`၊ `CALL`၊ `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`၊ `UNLISTEN`၊ `DISCARD`။

ကိုယ်တိုင် မော်ဒယ်မပြုထားသော PostgreSQL အမိန့်များ (ဥပမာ `REINDEX`) ကို မျဉ်းကြောင်းကိုက်ညီမှု စစ်ဆေးပြီးနောက် ၎င်းတို့၏ အဓိကစကားလုံးနှင့် အကျုံးဝင်နယ်ပယ်အတိုင်း `Stmt::Generic` အဖြစ် ထိန်းသိမ်းထားသည်။ မသိသောစကားလုံး သို့မဟုတ် ကိန်းဂဏန်းဖြင့် စတင်သည့် မသင့်လျော်သော အမိန့်များကို အမှားအဖြစ် ပယ်ချမည်။

walsender စာသားကူးယူမှုပရိုတိုကောကို SQL စကားလုံးခွဲစက်ကို လျှော့ချသည့် သီးသန့်ဝင်ရာမှတ်မှတစ်ဆင့် ပါစာဖတ်ပြီး `IDENTIFY_SYSTEM`၊ `TIMELINE_HISTORY`၊ `CREATE_REPLICATION_SLOT`၊ `DROP_REPLICATION_SLOT` နှင့် `START_REPLICATION` တို့ကို ပေါင်းသက်ဆိုင်သည်။

## မျက်နှာသွယ်များ

### ဝင်ရာမှတ်များ

- `parse`- `;` ဖြင့် ခွဲထားသော အမိန့်များစွာကို ပါစာဖတ်ပြီး `Parsed` တစ်ခု (`AstArena` နှင့် အထက်ဆုံး `StmtId` စာရင်းတို့ပါဝင်သည်) ကို ပြန်ပေးသည်။
- `parse_with`- `ParseOpt` အတိုင်း အမိန့်များစွာကို ပါစာဖတ်သည်။ ပြန်ဆင်းအနက်အကန့်အသတ်ကို လျှော့ချနိုင်သည်။
- `parse_expression`- ဖော်ပြချက်တစ်ခုကို ပါစာဖတ်ပြီး arena နှင့် `ExprAstId` တစ်ခုကို ပြန်ပေးသည်။
- `parse_expression_with`- `ParseOpt` အတိုင်း ဖော်ပြချက်တစ်ခုကို ပါစာဖတ်သည်။
- `parse_replication_cmd`- walsender ကူးယူမှုအမိန့်ကို ပါစာဖတ်ပြီး `ReplicationCmd` တစ်ခုကို ပြန်ပေးသည်။
- `Lexer`- `Token` များကို တစ်ခုပြီးတစ်ခု ထုတ်ပေးသည်။
- `lookup`: compile-time keyword table ကို မေးမြန်းစစ်ဆေးသည်။

### Node pool များ

- `AstArena`- နိုဒ်ပူးပေါင်းမှုတစ်ခုနှင့် နိုဒ်ခွဲပူးပေါင်းမှုတစ်ခုသာရှိပြီး `push`၊ `push_expr`၊ `push_stmt` နှင့် `push_list` နည်းလမ်းများကို ပံ့ပိုးသည်။
- `StmtId`၊ `ExprAstId`၊ `NodeId`- `u32` အညွှန်းလက်မှတ်များ။ `Span` သည် ဘိုက်အကျယ်အဝန်းကို မှတ်တမ်းတင်သည်။
- `NodeList`- ဆက်တိုက်နိုဒ်ခွဲအကျယ်အဝန်းများ။ `list_slice` နှင့် `list_iter` တို့သည် မှတ်ဉာဏ်ခွဲဝေမှု မလိုအပ်ပေ။
- `Stmt`：`Select`、`Insert`、`Update`、`Delete`、`Merge`、`Copy`、`Create`、`Alter`、`Drop`、`Grant`、`Truncate`、`Comment`、`Transaction`、`Prepare`、`Execute`、`Deallocate`、`Set`、`Show`、`Reset`、`Explain`、`Do`、`UseOrg`、`Vacuum`、`Analyze`、`Call`、`RefreshMaterializedView`、`Unlisten`、`Discard`、`Listen`、`Notify` နှင့် `Generic`။

### Expressions

- `Expr`：ကော်လံညွှန်းကိန်း၊ လီတရယ်၊ ပါရာမီတာ၊ တစ်ထပ်/နှစ်ထပ် လုပ်ဆောင်ချက်၊ `IS` အုပ်စုဝါကျ၊ `BETWEEN`၊ `IN`၊ `LIKE`၊ `SIMILAR TO`၊ `OVERLAPS`၊ အမျိုးအစားပြောင်းလဲခြင်း၊ အညွှန်း၊ ဖီးလ်ရွေးချယ်ခြင်း၊ ဖန်ရှင်ခေါ်ဆိုခြင်း၊ `CASE`၊ အာရေး၊ အတန်းဖွဲ့စည်းပုံ၊ အောက်ခံရှာဖွေမှု၊ `EXISTS`၊ `COLLATE`၊ `AT TIME ZONE` နှင့် `DEFAULT`။
- `TypeName`：သတ်မှတ်အမည်၊ အမျိုးအစားပြင်ဆင်ချက်၊ အာရေးအတိုင်းအတာနှင့် ဖြတ်ထောင်းပြီးနောက်ရရှိသော `SqlType`။

### အမှားချိတ်ဆက်မှုများ

- `Error`：အမျိုးအစား၊ အကြောင်းအရာ၊ မျဉ်းနံပါတ်၊ ကော်လံနံပါတ်နှင့် ဘိုက်ရွေ့ယှက်နေရာ။ `sqlstate` သည် `42601`၊ `54001` သို့မဟုတ် `22025` ကို ပြန်ပေးသည်။ `to_pg_diag` တွင် နေရာအချက်အလက်များ ပါဝင်သည်။
- အလွှာထပ်ဆင့်မှုအနက်သည် `ParseOpt::max_depth` (မူလတန်ဖိုး 192၊ သုညဖြစ်ပါက မူလတန်ဖိုးသို့ ပြန်သွားသည်) ထက် ကျော်လွန်ပါက `stack depth limit exceeded` ကို ပြန်ပေးသည်။

## ပြန်လည်စစ်ဆေးမှု ဂိတ်

ပေါင်းစပ်စမ်းသပ်မှုသည် `tool/pg_manifest.json` မှ ပထမအဆင့် စမ်းသပ်မှုအစုအားလုံးကို တင်သွင်းပြီး `pg/src/test/regress/sql` အတွင်းရှိ စာကြောင်းတစ်ခုစီကို တစ်ခုပြီးတစ်ခု ဖြတ်ထောင်းသည်။

`expected` တွင် အမှားအဖြစ် အမှတ်အသားပြုထားသော အနုတ်လက္ခဏာနမူနာများနှင့် ဆာဗာထံ ဘယ်တော့မှ မပို့သည့် fixture အပိုင်းများ (ဥပမာ psql ပြောင်းလဲဖော်ထုတ်မှု (`:name`) နှင့် `\p`/`\r` ရှာဖွေမှုဘာဖ်အမိန့်များ) ကိုသာ လျစ်လျူရှုသည်။ ကျန်ပထမအဆင့် စာကြောင်းအားလုံးသည် ဖြတ်ထောင်းအောင်မြင်ရမည်ဖြစ်ပြီး ပျက်ကွက်မှုသုညဖြစ်ရမည်။
