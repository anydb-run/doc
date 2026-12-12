# anydb_parser

PostgreSQL 19 SQL ഫ്രണ്ട് എൻഡ്: ഒറ്റ-സ്കാൻ DFA ലെക്സിക്കർ, ഫ്ലാറ്റ് `AstArena`, റിക്വേഴ്സീവ് ഡിസെൻറ് പാഴ്സർ.

ക്വറികൾ, DML, DDL, പെർമിഷനുകൾ, ട്രാൻസാക്ഷനുകൾ, ഡയഗ്നോസ്റ്റിക് സ്റ്റേറ്റമെന്റുകൾ, മൾട്ടി-ടെനന്റ് എക്സ്റ്റൻഷനുകളും ലോജിക്കൽ റിപ്ലിക്കേഷൻ കമാൻഡുകളും ഉൾപ്പെടെ; `i8`..`u128` എക്സ്റ്റൻഡെഡ് ഇന്റീജർ ടൈപ്പുകളും `$n`, `:name` പാരാമീറ്ററുകളും നൽകുന്നു.

ഐഡന്റിഫയറുകളും ലിറ്ററലുകളും സോഴ്സ് കോഡിൽ നിന്ന് നേരിട്ട് ബോർരോ ചെയ്യുന്നു; കീവേഡുകൾ കമ്പൈൽ-ടൈം `phf` ടേബിളിലൂടെ ക്ലാസിഫൈ ചെയ്യുന്നു. സ്റ്റേറ്റമെന്റ്, എക്സ്പ്രഷൻ, ക്ലോസ് നോഡുകൾ കോൺടീന്യൂവസ് നോഡ് പൂളിൽ സൂക്ഷിക്കുകയും `StmtId`, `ExprAstId`, `NodeList` ഉപയോഗിച്ച് ആഡ്രസ് ചെയ്യുകയും ചെയ്യുന്നു; ഓരോ നോഡും `Box` അല്ലെങ്കിൽ നെസ്റ്റഡ് `Vec` സൃഷ്ടിക്കുന്നില്ല.

## ഉപയോഗം

ക്വറി പാഴ്സ് ചെയ്ത് CTE-കളും സെറ്റ് ഓപ്പറേഷനുകളും പരിശോധിക്കുക:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // റിക്വേഴ്സീവ് CTE പാഴ്സ് ചെയ്യുക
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

DML പാഴ്സ് ചെയ്ത് കോൺഫ്ലിക്ട് ഹാൻഡ്ലിങ്ങും `RETURNING`-ഉം പരിശോധിക്കുക:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // മൾട്ടി-ലൈൻ VALUES, ON CONFLICT, RETURNING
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

എക്സ്പ്രഷനുകൾ മാത്രം പാഴ്സ് ചെയ്യുമ്പോൾ `parse_expression` ഉപയോഗിക്കുക:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // എക്സ്റ്റൻഡെഡ് ടൈപ്പുകളും നെയ്ംഡ് പാരാമീറ്ററുകളും
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## സ്റ്റേറ്റമെന്റ് കവറേജ്

ക്വറികളും ഡാറ്റ മാനിപ്പുലേഷനും:

- `SELECT`: `WITH [RECURSIVE]`, സെറ്റ് ഓപ്പറേഷനുകൾ, ഗ്രൂപ്പ് സെറ്റുകൾ, വിൻഡോകൾ, `ORDER BY`/`LIMIT`/`FETCH`, റോ ലോക്കുകൾ, `FROM` ഫംഗ്ഷനുകൾ, `WITH ORDINALITY`, `ROWS FROM`.
- വെക്റ്റർ ഓപ്പറേറ്ററുകളായ `<->`, `<=>`, `<#>`, `<+>` സാധാരണ ഓപ്പറേറ്റർ പ്രയോറിറ്റി പ്രകാരം പാഴ്സ് ചെയ്യുന്നു; ഇവ ടാർഗറ്റ് കോളങ്ങളിലും `WHERE`-യിലും `ORDER BY`-യിലും ഉപയോഗിക്കാം.
- `INSERT`: മൾട്ടി-ലൈൻ `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` സിന്റാക്സ് ഗേറ്റ്: `RETURNING` അല്ലെങ്കിൽ അർബിട്രേഷൻ ടാർഗറ്റ് അല്ലെങ്കിൽ `RETURNING WITH` അലിയാസ് കോൺഫ്ലിക്റ്റ് എന്നിവ പാഴ്സിംഗ് ഘട്ടത്തിൽ `42601` തിരികെ നൽകുന്നു; ഒരു വശം മാത്രം റൈറ്റ് ചെയ്യുമ്പോൾ, എക്സ്പ്ലിസിറ്റ് അലിയാസ് മറ്റേ വശത്തെ ഡെഫോൾട്ട് `old`/`new`-ന് സമാനമായ പേരുണ്ടെങ്കിലും പിശക് നൽകും.
- `UPDATE`: `SET` അസൈൻമെന്റുകൾ, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, ജോയിൻ സോഴ്സ്, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/പാത/`PROGRAM`, ക്വറി സോഴ്സ്, എല്ലാ ഓപ്ഷൻ ഫോർമുകൾ.

DDL-ഉം പെർമിഷനുകളും:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, കൂടാതെ `SET`/`SHOW`/`RESET`-ന്റെ `tenant` പോലുള്ള സെഷൻ പാരാമീറ്ററുകൾ.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- കോളം കോൺസ്ട്രെയിന്റുകൾ, ടേബിൾ കോൺസ്ട്രെയിന്റുകൾ, പ്രൈമറി/ഫോറൻ കീകൾ, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)`-ന്റെ `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, ഐഡന്റിറ്റി കോളങ്ങൾ.
- `INDEX`-ന്റെ `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, പാർഷ്യൽ ഇൻഡെക്സുകളും ആക്സസ് മെഥഡുകളും; `hnsw`/`ivfflat`-ന്റെ `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` ഓപ്പറേറ്റർ ക്ലാസുകൾ ഉൾപ്പെടെ.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (കോളം ലിസ്റ്റും `WHERE`-ഉം), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: കണക്ഷൻ സ്ട്രിങ്ങുകൾ, പബ്ലിക്കേഷൻ ലിസ്റ്റുകൾ, `REFRESH`, `ENABLE`/`DISABLE`, ഓപ്ഷനുകൾ.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- റോ-ലെവൽ സെക്യൂരിറ്റി: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

കൺട്രോളും ഡയഗ്നോസിസും:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN`-ന്റെ `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, `FORMAT` ഓപ്ഷനുകൾ, കൂടാതെ `DO $$ ... $$`.
- സ്ട്രക്ചേർഡ് യൂട്ടിലിറ്റി സ്റ്റേറ്റമെന്റുകൾ: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

ഒരൊറ്റിച്ച് മോഡൽ ചെയ്യാത്ത PostgreSQL സ്റ്റേറ്റ്മെന്റുകൾ (`REINDEX` പോലുള്ളവ) ബ്രാക്കറ്റ് പെയർ മാച്ചിങ് പരിശോധന പാസായാൽ `Stmt::Generic`-ൽ കീവേഡും പരിധിയും സംരക്ഷിക്കും; അജ്ഞാത പദങ്ങളോ അക്കങ്ങളോ കൊണ്ട് തുടങ്ങുന്ന അസാധുവായ സ്റ്റേറ്റ്മെന്റുകൾ നേരിട്ട് പിശക് സൂചിപ്പിക്കുന്നു.

walsender റെപ്ലിക്കേഷൻ ടെക്സ്റ്റ് പ്രോട്ടോക്കോൾ സ്വതന്ത്ര എൻട്രി പോയിന്റിലൂടെയാണ് പാർസ് ചെയ്യുന്നത്, SQL ലെക്സറിലൂടെ കടന്നുപോകുന്നില്ല; `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `START_REPLICATION` എന്നിവ ഉൾപ്പെടുന്നു.

## ഇന്റർഫേസ്

### എൻട്രി പോയിന്റുകൾ

- `parse`: `;` ഉപയോഗിച്ച് വേർതിരിച്ച ഒന്നിലധികം സ്റ്റേറ്റ്മെന്റുകൾ പാർസ് ചെയ്ത് `Parsed` (`AstArena` കൂടാതെ ടോപ്പ്-ലെവൽ `StmtId` ലിസ്റ്റ്) തിരികെ നൽകുന്നു.
- `parse_with`: `ParseOpt` അനുസരിച്ച് ഒന്നിലധികം സ്റ്റേറ്റ്മെന്റുകൾ പാർസ് ചെയ്യുന്നു; റിക്കർഷൻ ഡെപ്ത് പരമാവധി കുറയ്ക്കാം.
- `parse_expression`: ഒരൊറ്റ എക്സ്പ്രഷൻ പാർസ് ചെയ്ത് arena കൂടാതെ `ExprAstId` തിരികെ നൽകുന്നു.
- `parse_expression_with`: `ParseOpt` അനുസരിച്ച് ഒരൊറ്റ എക്സ്പ്രഷൻ പാർസ് ചെയ്യുന്നു.
- `parse_replication_cmd`: ഒരു walsender റെപ്ലിക്കേഷൻ കമാൻഡ് പാർസ് ചെയ്ത് `ReplicationCmd` തിരികെ നൽകുന്നു.
- `Lexer`: `Token` ഓരോന്നും വീതം ഉൽപ്പാദിപ്പിക്കുന്നു.
- `lookup`: കമ്പൈൽ-ടൈം കീവേർഡ് ടേബിളിൽ തിരയുന്നു.

### നോഡ് പൂൾ

- `AstArena`: ഒരൊറ്റ നോഡ് പൂളും സബ്-നോഡ് ലിങ്ക് പൂളും; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ഇൻഡെക്സ് ഹാൻഡിലുകൾ; `Span` ബൈറ്റ് ഇടവേവ് രേഖപ്പെടുത്തുന്നു.
- `NodeList`: തുടർച്ചയായ സബ്-നോഡ് ഇടവേവ്; `list_slice`, `list_iter` എന്നിവയ്ക്ക് മെമ്മറി അലോക്കേഷൻ ആവശ്യമില്ല.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` കൂടാതെ `Generic`.

### എക്സ്പ്രഷനുകൾ

- `Expr`: കോളം റഫറൻസുകൾ, ലിറ്ററലുകൾ, പാരാമീറ്ററുകൾ, യൂണറി/ബൈനറി ഓപ്പറേഷനുകൾ, `IS` പരമ്പര പ്രെഡിക്കേറ്റുകൾ, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, ഫോർസെഡ് കാസ്റ്റുകൾ, സബ്‌സ്ക്രിപ്റ്റ്, ഫീൽഡ് സെലക്ഷൻ, ഫംഗ്ഷൻ കോളുകൾ, `CASE`, അറേകൾ, റോ കോൺസ്ട്രക്ഷൻ, സബ്‌ക്വറികൾ, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: ക്വാലിഫൈഡ് നാമം, ടൈപ്പ് മോഡിഫയറുകൾ, അറേ ഡൈമെൻഷൻ കൂടാതെ പാർസ് ചെയ്ത `SqlType`.

### ഡയഗ്നോസ്റ്റിക്സ്

- `Error`: കാറ്റഗറി, സന്ദേശം, റോ, കോളം, ബൈറ്റ് ഓഫ്‌സെറ്റ്; `sqlstate` `42601`, `54001`, `22025` എന്നിവയിൽ ഒന്ന് തിരികെ നൽകുന്നു; `to_pg_diag` സോഴ്സ് ലോക്കേഷൻ ഉൾപ്പെടുത്തി നൽകുന്നു.
- നെസ്റ്റിംഗ് ഡെപ്ത് `ParseOpt::max_depth` (ഡീഫോൾട്ട് 192; ശൂന്യമാണെങ്കിൽ ഡീഫോൾട്ട് പുനഃസ്ഥാപിക്കും) കവിഞ്ഞാൽ `stack depth limit exceeded` തിരികെ നൽകുന്നു.

## റിഗ്രഷൻ ഗേറ്റ്

ഇന്റഗ്രേഷൻ ടെസ്റ്റ് `tool/pg_manifest.json`-ലെ എല്ലാ Tier-1 സ്യൂട്ടുകളും വായിച്ച് `pg/src/test/regress/sql`-ലെ സ്റ്റേറ്റ്മെന്റുകൾ ഓരോന്നായി പാർസ് ചെയ്യുന്നു.

`expected` എന്ന് തെറ്റായി അടയാളപ്പെടുത്തിയ നെഗറ്റീവ് കേസുകളും, സർവറിലേക്ക് അയയ്ക്കാത്ത psql വേരിയബിൾ എക്സ്പാൻഷൻ (`:name`), `\p`/`\r` ക്വറി ബഫർ പോലുള്ള ഫിക്സ്ചർ ഫ്രാഗ്മെന്റുകളും മാത്രം ഒഴിവാക്കുന്നു; ബാക്കി എല്ലാ Tier-1 സ്റ്റേറ്റ്മെന്റുകളും പാർസ് ചെയ്യുമ്പോൾ ഏകപിശകും ഇല്ല.
