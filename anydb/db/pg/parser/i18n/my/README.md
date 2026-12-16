# anydb_parser

PostgreSQL 19 SQL frontend: single-pass DFA lexer, flat `AstArena`, နှင့် recursive descent parser။

Queries, DML, DDL, privileges, transactions, diagnostic statements, multi-org extensions, နှင့် logical replication commands များကို ပြည့်စုံစွာ ဖုံးလွှမ်းထားပြီး `i8`..`u128` အထိ extended integer types နှင့် `$n` / `:name` parameters များလည်း ပါဝင်သည်။

Identifiers နှင့် literals တို့ကို source မှ တိုက်ရိုက် borrow လုပ်ရှိသည်; keywords များကို compile-time `phf` table ဖြင့် မျိုးခွဲထားသည်။ Statement, expression, နှင့် clause nodes များကို `StmtId`, `ExprAstId`, နှင့် `NodeList` ဖြင့် လက်ခံထားသော contiguous node pool ထဲတွင် ထားရှိပြီး node တစ်ခုတစ်ခုသည် `Box` သို့မဟုတ် nested `Vec` ကို allocate မလုပ်ပါ။

## Usage

Query တစ်ခုကို parse လုပ်ပြီး CTEs နှင့် set operations များကို စစ်ဆေးကြည့်ပါ:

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

DML ကို parse လုပ်ပြီး conflict handling နှင့် `RETURNING` ကို စစ်ဆေးကြည့်ပါ:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Multi-row VALUES, ON CONFLICT, နှင့် RETURNING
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

expressions တစ်ခုတည်းကို parse လုပ်ချိန်တွင် `parse_expression` ကို သုံးပါ:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // extended types နှင့် named parameters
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

- `SELECT`: `WITH [RECURSIVE]`, set operations, grouping sets, windows, `ORDER BY`/`LIMIT`/`FETCH`, row locking, `FROM` functions, `WITH ORDINALITY`, နှင့် `ROWS FROM`.
- Vector operators `<->`, `<=>`, `<#>`, `<+>` တို့ကို generic operator precedence ဖြင့် parse လုပ်ပြီး target columns, `WHERE`, နှင့် `ORDER BY` တို့ထဲတွင် ပေါ်လာနိုင်သည်။
- `INSERT`: အများသံ `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`။
- PG 19 `DO SELECT` syntax ကွန်ထေား: `RETURNING` မရှိခြင်း၊ arbitration target မရှိခြင်း၊ သို့မဟုတ် `RETURNING WITH` alias အတိုက်အပွတ်တို့သည် parse လုပ်ချိန်တွင် `42601` ကို ပြန်ရရှိသည်; တစ်ဘက်သာ ပြန်ရေးသားထားသည့်အခါ၊ ဘက်ပြိုင်ဘက်ရှိ default `old`/`new` နှင့် ပေါင်းမိသော explicit alias မှလည်း အမှား ပေါ်လာစေသည်။
- `UPDATE`: `SET` သတ်မှတ်ချက်, `FROM`, `WHERE CURRENT OF`, `RETURNING`။
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`။
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, join source, `RETURNING`။
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/path/`PROGRAM`, query အဆင်း, option ပုံစံအားလုံး။

DDL နှင့် အခွင့်အာဃာ:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, နှင့် `org` စသည့် session parameter များကို `SET`/`SHOW`/`RESET` မှတစ်ဆင့်။
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`။
- Column ကွန်ထေားများ, table ကွန်ထေားများ, primary/foreign keys, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` ဖြင့် `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, identity column များ။
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` ဖြင့် `INDEX`, partial index များ, access method များ, `hnsw`/`ivfflat` အတွက် `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` operator class များ ပါဝင်။
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (column စာရင်းနှင့် `WHERE`), `FOR TABLES IN SCHEMA`။
- `CREATE/ALTER/DROP SUBSCRIPTION`: connection string, publication စာရင်း, `REFRESH`, `ENABLE`/`DISABLE`, option များ။
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`။
- Row-level security: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`။
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`။

စီမံခန့်ခွဲမှုနှင့် စစ်ဆေးမှု:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`။
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`။
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, `FORMAT` option များဖြင့် `EXPLAIN`, ထို့အပြင် `DO $$ ... $$`။
- Utility statement များ: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`။

တစ်ခုချင်းစီ model မထားသော PostgreSQL statements များ (ဥပမာ `REINDEX`) သည် bracket-matching validation ကို ဖြတ်သန်းပြီးနောက် `Stmt::Generic` အဖြစ် keyword နှင့် scope ကို ထိန်းသိမ်းပါသည်; မသိရသော စကားလုံး သို့မဟုတ် ဂဏန်းဖြင့် စတင်သော statements များကို အမှားအဖြစ် ပယ်ဖျက်ပါသည်။

walsender text replication protocol သည် SQL lexer ကို မသုံးဘဲ dedicated entry point မှတစ်ဆင့် parse ပြုလုပ်ပြီး `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `START_REPLICATION` ကို ကြာဆယ်ပါသည်။

## မျက်နှာသွယ်များ

### ဝင်ကွင်းများ

- `parse`: `;` ဖြင့်ကွာပြားသော statements များကို parse ပြုလုပ်ပြီး `Parsed` (`AstArena` နှင့် top-level `StmtId` စာရင်း) ကို ပြန်ပေးသည်။
- `parse_with`: `ParseOpt` အတိုင်း statements များကို parse ပြုလုပ်သည်; recursion depth limit ကို လျှော့ချနိုင်သည်။
- `parse_expression`: expression တစ်ခုကို parse ပြုလုပ်ပြီး arena နှင့် `ExprAstId` ကို ပြန်ပေးသည်။
- `parse_expression_with`: `ParseOpt` အတိုင်း expression တစ်ခုကို parse ပြုလုပ်သည်။
- `parse_replication_cmd`: walsender replication command ကို parse ပြုလုပ်ပြီး `ReplicationCmd` ကို ပြန်ပေးသည်။
- `Lexer`: `Token` များကို တစ်ခုချင်းစီ ထုတ်လွှတ်သည်။
- `lookup`: compile-time keyword table ကို မေးမြန်းစစ်ဆေးသည်။

### Node pool များ

- `AstArena`: node pool တစ်ခုတည်းနှင့် sub-node link pool; `push`, `push_expr`, `push_stmt`, `push_list`။
- `StmtId`, `ExprAstId`, `NodeId`: `u32` index handle များ; `Span` သည် byte range ကို မှတ်တမ်းတင်သည်။
- `NodeList`: ဆက်တိုက်နေသော sub-node range; `list_slice` နှင့် `list_iter` သည် allocation မလိုအပ်ပါ။
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, နှင့် `Generic`။

### Expressions

- `Expr`: ကော်လံသုံးစွဲမှုများ, literals, parameters, unary/binary operations, `IS`-family predicates, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, casts, subscripts, field selection, function calls, `CASE`, arrays, row constructors, subqueries, `EXISTS`, `COLLATE`, `AT TIME ZONE`, နှင့် `DEFAULT`။
- `TypeName`: qualified names, type modifiers, array dimensions, နှင့် parse ပြုလုပ်ထားသော `SqlType`။

### အမှားချိတ်ဆက်မှုများ

- `Error`: category, message, line, column, နှင့် byte offset; `sqlstate` သည် `42601`, `54001`, သို့မဟုတ် `22025` ကို ပြန်ပေးသည်; `to_pg_diag` သည် online position ကို အပါအဝင် ထည့်သွင်းသည်။
- Nesting depth သည် `ParseOpt::max_depth` ကို (default 192; သုညတန်ဖိုးက default ပြန်ရောက်စေသည်) ကျော်လွန်ပါက `stack depth limit exceeded` ကို ပြန်ပေးသည်။

## ပြန်လည်စစ်ဆေးမှုတံငါ

အင်တီဂရေးရှင်း စမ်းသပ်မှုများသည် `tool/pg_manifest.json` မှ Tier-1 ဆိုက်စ်တိုင်းကို ဖော်ယူပြီး `pg/src/test/regress/sql` တွင်ရှိသော statement တိုင်းကို တစ်ခုချင်းစီ parse လုပ်ပါသည်။

`expected` တွင် error အဖြစ် သတ်မှတ်ထားသော negative example တွေနှင့် server သို့ မပေးပို့သော fixture အပိုင်းအစများ (ဥပမာ psql variable expansion (`:name`) များ၊ `\p`/`\r` query-buffer command များ) တို့သာ skip လုပ်မည်ဖြစ်ပြီး၊ ကျန်ရှိသော Tier-1 statement တိုင်းသည် failure သုညဖြင့် parse ဖြစ်ရမည်။
