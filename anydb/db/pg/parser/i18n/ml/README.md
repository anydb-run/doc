# anydb_parser

PostgreSQL 19 SQL ഫ്രണ്ട്‌എൻഡ്: ഒറ്റ പാസ് DFA ലെക്സർ, ഫ്ലാറ്റ് `AstArena`, റിക്കർസീവ് ഡിസന്റ് പാഴ്‌സർ.

ക്വറി, DML, DDL, അനുമതികൾ, ട്രാൻസാക്ഷൻ, ഡയഗ്നോസ്റ്റിക് സ്റ്റേറ്റ്‌മെന്റുകൾ, മൾട്ടി ഓർഗനൈസേഷൻ എക്സ്റ്റൻഷനുകൾ, ലോജിക്കൽ റെപ്ലിക്കേഷൻ കമാൻഡുകൾ എന്നിവ ഉൾക്കൊള്ളുന്നു; `i8` മുതൽ `u128` വരെയുള്ള വിപുലീകൃത പൂർണ്ണസംഖ്യാ തരങ്ങളും `$n` / `:name` പാരാമീറ്ററുകളും പിന്തുണയ്ക്കുന്നു.

ഐഡന്റിഫയറുകളും ലിറ്ററലുകളും സോഴ്‌സ് കോഡിൽ നിന്ന് നേരിട്ട് കടമെടുക്കുന്നു; കീവേഡുകൾ കംപൈൽ ടൈം `phf` പട്ടിക വഴി വർഗ്ഗീകരിക്കുന്നു. സ്റ്റേറ്റ്‌മെന്റ്, എക്സ്പ്രഷൻ, ക്ലോസ് നോഡുകൾ ഒരു തുടർച്ചയായ നോഡ് പൂളിൽ സ്ഥിതിചെയ്യുന്നു; `StmtId`, `ExprAstId`, `NodeList` എന്നിവ വഴി അഡ്രസ്സ് ചെയ്യുന്നു; ഒരൊറ്റ നോഡിനും `Box` അല്ലെങ്കിൽ നെസ്റ്റഡ് `Vec` അലോക്കേറ്റ് ചെയ്യുന്നില്ല.

## ഉപയോഗം

ക്വറി പാഴ്സ് ചെയ്ത് CTE-കളും സെറ്റ് ഓപ്പറേഷനുകളും പരിശോധിക്കുക:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // ഒരു റികഴ്സീവ് CTE പാർസ് ചെയ്യുക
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

DML പാഴ്സ് ചെയ്ത് കോൺഫ്ലിക്റ്റ് കൈകാര്യം ചെയ്യലും `RETURNING`-ഉം പരിശോധിക്കുക:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // ഒന്നിലധികം വരികളുള്ള VALUES, ON CONFLICT, RETURNING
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

എക്സ്പ്രഷൻ മാത്രം പാഴ്സ് ചെയ്യുമ്പോൾ `parse_expression` ഉപയോഗിക്കുക:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // വിപുലീകരണ തരങ്ങളും നാമമുള്ള പാരാമീറ്ററുകളും
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## സ്റ്റേറ്റ്‌മെന്റ് കവറേജ്

ക്വറികളും ഡാറ്റാ മാണിപ്പുലേഷനും:

- `SELECT`：`WITH [RECURSIVE]`、സെറ്റ് പ്രവർത്തനങ്ങൾ、ഗ്രൂപ്പിംഗ് സെറ്റുകൾ、വിൻഡോ、`ORDER BY`/`LIMIT`/`FETCH`、വരി ലോക്കിംഗ്、`FROM` ഫങ്ക്ഷനുകൾ、`WITH ORDINALITY` എന്നിവയും `ROWS FROM`。
- വെക്ടർ ഓപ്പറേറ്ററുകളായ `<->`、`<=>`、`<#>`、`<+>` സാധാരണ ഓപ്പറേറ്റർ മുൻഗണന അനുസരിച്ച് പാഴ്സ് ചെയ്യുന്നു, ടാർഗെറ്റ് കോളങ്ങളിലും `WHERE`-ലും `ORDER BY`-ലും ഇവ പ്രത്യക്ഷപ്പെടാം.
- `INSERT`: ബഹുവരി `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` സിന്റാക്സ് ഗേറ്റിംഗ്: `RETURNING` ഇല്ലാതിരിക്കുക, ആർബിട്രേഷൻ ടാർഗെറ്റ് ഇല്ലാതിരിക്കുക, അല്ലെങ്കിൽ `RETURNING WITH` അലിയാസ് കോൺഫ്ലിക്റ്റ് എന്നിവ പാഴ്സിംഗ് ഘട്ടത്തിൽ `42601` തിരികെ നൽകും; ഒരു വശം മാത്രം റീറൈറ്റ് ചെയ്യുമ്പോൾ, മറുവശത്തെ സ്വതവേയുള്ള `old`/`new`-മായി കോൺഫ്ലിക്റ്റ് ഉണ്ടാക്കുന്ന വ്യക്തമായ അലിയാസും പിശക് സൃഷ്ടിക്കും.
- `UPDATE`: `SET` വിലനിശ്ചയം, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, ജോയിൻ സോഴ്സ്, `RETURNING`.
- `COPY`：`FROM`/`TO`、`STDIN`/`STDOUT`/പാത/`PROGRAM`、ക്വറി ഡാറ്റാ സ്രോതസ്സ്, കൂടാതെ എല്ലാ ഓപ്ഷൻ രൂപങ്ങളും.

DDL എന്നും അവകാശങ്ങളും:

- `CREATE/ALTER/DROP ORG`、`USE ORG`, കൂടാതെ `SET`/`SHOW`/`RESET` വഴി സജ്ജമാക്കുന്ന സെഷൻ പാരാമീറ്ററുകളും (ഉദാ. `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- കോളം നിയന്ത്രണങ്ങൾ, ടേബിൾ നിയന്ത്രണങ്ങൾ, പ്രൈമറി കീ/ഫോറിൻ കീ, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` ഉള്ള `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, കൂടാതെ ഐഡന്റിറ്റി കോളങ്ങളും.
- `UNIQUE`、`CONCURRENTLY`、`INCLUDE` എന്നിവയുള്ള `INDEX`, ഭാഗിക ഇൻഡക്സുകൾ, കൂടാതെ ആക്സസ് മെത്തേഡുകളും (`hnsw`/`ivfflat`-ന്റെ `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` ഓപ്പറേറ്റർ ക്ലാസുകൾ ഉൾപ്പെടെ).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (നിര പട്ടികയും `WHERE`-ഉം), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: കണക്ഷൻ സ്ട്രിംഗ്, പ്രസിദ്ധീകരണ പട്ടിക, `REFRESH`, `ENABLE`/`DISABLE`, കൂടാതെ ഓപ്ഷനുകളും.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- റോ-തല സുരക്ഷ: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

നിയന്ത്രണവും ഡയഗ്നോസ്റ്റിക്സും:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` എന്നിവയും `FORMAT` ഓപ്ഷനും ഉള്ള `EXPLAIN`, കൂടാതെ `DO $$ ... $$`.
- പ്രായോഗിക പ്രസ്താവനകൾ: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

വേറിട്ട് മോഡൽ ചെയ്യാത്ത PostgreSQL പ്രസ്താവനകൾ (ഉദാ. `REINDEX`) ബ്രാക്കറ്റ് പൊരുത്തപ്പെടുത്തൽ പരിശോധനയിലൂടെ കടന്നാൽ, അവയുടെ കീവേഡും സ്കോപ്പും സഹിതം `Stmt::Generic` ആയി നിലനിർത്തുന്നു; അജ്ഞാതമായ വാക്കോ അക്കമോ കൊണ്ട് ആരംഭിക്കുന്ന അസാധുവായ പ്രസ്താവനകൾ പിശകായി നിരസിക്കും.

walsender ടെക്സ്റ്റ് റെപ്ലിക്കേഷൻ പ്രോട്ടോക്കോൾ സമർപ്പിത എൻട്രി പോയിന്റിലൂടെ പാഴ്സ് ചെയ്യുന്നു; ഈ എൻട്രി പോയിന്റ് SQL ലെക്സറെ ഒഴിവാക്കി `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `START_REPLICATION` എന്നിവ ഉൾക്കൊള്ളുന്നു.

## ഇന്റർഫേസുകൾ

### എൻട്രി പോയിന്റുകൾ

- `parse`: `;` കൊണ്ട് വേർതിരിച്ച ഒന്നിലധികം പ്രസ്താവനകൾ പാഴ്സ് ചെയ്ത്, ഒരു `Parsed` (ഒരു `AstArena`യും ടോപ്പ്-ലെവൽ `StmtId` പട്ടികയും ഉൾക്കൊള്ളുന്നത്) തിരിച്ചുനൽകുന്നു.
- `parse_with`: `ParseOpt` അനുസരിച്ച് ഒന്നിലധികം സ്റ്റേറ്റ്മെന്റുകൾ parse ചെയ്യുന്നു; റികർഷൻ ഡെപ്ത്ത് പരിമിതി കുറയ്ക്കാം.
- `parse_expression`: ഒരു എക്സ്പ്രഷൻ parse ചെയ്ത് arena-യും ഒരു `ExprAstId`-യും തിരികെ നൽകുന്നു.
- `parse_expression_with`: `ParseOpt` അനുസരിച്ച് ഒരു എക്സ്പ്രഷൻ parse ചെയ്യുന്നു.
- `parse_replication_cmd`: walsender replication command parse ചെയ്ത് ഒരു `ReplicationCmd` തിരികെ നൽകുന്നു.
- `Token`-കൾ ഓരോന്നായി പുറത്തുവിടുന്നു.
- `lookup`: കംപൈൽ-ടൈം കീവേർഡ് ടേബിൾ പരിശോധിക്കുന്നു.

### നോഡ് പൂളുകൾ

- ഒരൊറ്റ node pool-ഉം child node link pool-ഉം; `push`, `push_expr`, `push_stmt`, `push_list` methods നൽകുന്നു.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` index handles; `Span` byte range രേഖപ്പെടുത്തുന്നു.
- തുടർച്ചയായ child node range; `list_slice`, `list_iter` എന്നിവയ്ക്ക് memory allocation ആവശ്യമില്ല.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` എന്നിവയും `Generic`-ഉം.

### എക്സ്പ്രഷനുകൾ

- `Expr`: കോളം റഫറൻസുകൾ, ലിറ്ററലുകൾ, പരാമീറ്ററുകൾ, യൂണറി/ബൈനറി ഓപ്പറേഷനുകൾ, `IS` കൂട്ടത്തിലെ പ്രെഡിക്കേറ്റുകൾ, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, ടൈപ്പ് കൺവേർഷനുകൾ, ഇൻഡെക്സുകൾ, ഫീൽഡ് സെലക്ഷനുകൾ, ഫങ്ഷൻ കോളുകൾ, `CASE`, ആറേകൾ, റോ കൺസ്ട്രക്ടറുകൾ, സബ്‌ക്വറികൾ, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT` എന്നിവ.
- `TypeName`: ക്വാളിഫൈഡ് നാമങ്ങൾ, ടൈപ്പ് മോഡിഫയറുകൾ, ആറേ ഡൈമെൻഷനുകൾ, കൂടാതെ പാർസ് ചെയ്ത ശേഷമുള്ള `SqlType`.

### ഡയഗ്നോസ്റ്റിക്സ്

- `Error`: കാറ്റഗറി, സന്ദേശം, റോ നമ്പർ, കോളം നമ്പർ, ബൈറ്റ് ഓഫ്‌സെറ്റ്; `sqlstate` `42601`, `54001`, അല്ലെങ്കിൽ `22025` എന്നിവയിൽ ഒന്ന് തിരികെ നൽകും; `to_pg_diag`-ൽ സ്ഥാനവിവരങ്ങൾ ഉൾപ്പെടും.
- നെസ്റ്റിംഗ് ആഴം `ParseOpt::max_depth`-നെ (ഡിഫോൾട്ട് മൂല്യം 192; ശൂന്യമാണെങ്കിൽ ഡിഫോൾട്ട് മൂല്യം പുനഃസ്ഥാപിക്കും) കവിയുന്നുവെങ്കിൽ, `stack depth limit exceeded` എന്ന് തിരികെ നൽകും.

## റിഗ്രെഷൻ ഗേറ്റ്

ഇന്റഗ്രേഷൻ ടെസ്റ്റ് `tool/pg_manifest.json`-ൽ നിന്ന് എല്ലാ ഫസ്റ്റ്-ലെവൽ ടെസ്റ്റ് സ്യൂട്ടുകളും ലോഡ് ചെയ്ത്, `pg/src/test/regress/sql`-ലെ ഓരോ സ്റ്റേറ്റ്മെന്റും ഓരോന്നായി പാർസ് ചെയ്യുന്നു.

`expected`-ൽ പിശകായി അടയാളപ്പെടുത്തിയ നെഗറ്റീവ് ഉദാഹരണങ്ങളും സെർവറിലേക്ക് ഒരിക്കലും അയയ്ക്കപ്പെടാത്ത ഫിക്‌ചർ ഫ്രാഗ്മെന്റുകളും (ഉദാഹരണത്തിന് psql വേരിയബിൾ എക്‌സ്പാൻഷൻ (`:name`), `\p`/`\r` ക്വറി ബഫർ കമാൻഡുകൾ) മാത്രം ഒഴിവാക്കുക; ബാക്കിയുള്ള എല്ലാ ഫസ്റ്റ്-ലെവൽ സ്റ്റേറ്റ്മെന്റുകളും പാർസ് ചെയ്ത് പാസാകണം, ഒരു പരാജയവും പാടില്ല.
