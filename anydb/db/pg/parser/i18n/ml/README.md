# anydb_parser

PostgreSQL 19 SQL ഫ്രണ്ട്എൻഡ്: സിംഗിൾ-പാസ് DFA ലെക്സർ, ഫ്ലാറ്റ് `AstArena`, റികഴ്സീവ് ഡിസെന്റ് പാർസർ എന്നിവ.

ക്വറികൾ, DML, DDL, അവകാശങ്ങൾ, ട്രാൻസാക്ഷനുകൾ, ഡയഗ്നോസ്റ്റിക് സ്റ്റേറ്റ്‌മെന്റുകൾ, മൾട്ടി-ഓർഗ് വിപുലീകരണങ്ങൾ, ലോജിക്കൽ റെപ്ലിക്കേഷൻ കമാൻഡുകൾ എന്നിവ ഉൾക്കൊള്ളുന്നു; `i8`..`u128` വരെയുള്ള വിപുലീകരിച്ച പൂർണ്ണസംഖ്യാ ടൈപ്പുകളും `$n` / `:name` പാരാമീറ്ററുകളും ഉൾപ്പെടുന്നു.

ഐഡന്റിഫയറുകളും ലിറ്ററലുകളും സ്രോതസ്സിൽനിന്ന് നേരിട്ട് ബോറോ ചെയ്യുന്നു; കീവേഡുകൾ കമ്പൈൽ-ടൈമിലെ `phf` ടേബിൾ ഉപയോഗിച്ചാണ് വർഗീകരിക്കുന്നത്. സ്റ്റേറ്റ്‌മെന്റ്, എക്സ്പ്രഷൻ, ക്ലോസ് നോഡുകൾ `StmtId`, `ExprAstId`, `NodeList` എന്നിവ ഉപയോഗിച്ച് അഡ്രസ് ചെയ്യപ്പെടുന്ന ഒരു തുടർച്ചയായ നോഡ് പൂളിലാണ് സ്ഥിതിചെയ്യുന്നത്; ഓരോ നോഡും ഒരു `Box` അല്ലെങ്കിൽ നെസ്റ്റ് ചെയ്ത `Vec` അലോക്കേറ്റ് ചെയ്യുന്നില്ല.

## ഉപയോഗം

ഒരു ക്വറി പാർസ് ചെയ്ത് CTEകളും സെറ്റ് ഓപ്പറേഷനുകളും പരിശോധിക്കുക:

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

DML പാർസ് ചെയ്ത് കൺഫ്ലിക്റ്റ് ഹാൻഡ്ലിങ്ങും `RETURNING`-ഉം പരിശോധിക്കുക:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // മൾട്ടി-റോ വാല്യൂസ്, ON CONFLICT, RETURNING എന്നിവ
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

എക്സ്പ്രഷനുകൾ മാത്രം പാർസ് ചെയ്യുമ്പോൾ `parse_expression` ഉപയോഗിക്കുക:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // വിപുലീകരിച്ച ടൈപ്പുകളും പേരുള്ള പാരാമീറ്ററുകളും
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

- `SELECT`: `WITH [RECURSIVE]`, സെറ്റ് ഓപ്പറേഷനുകൾ, ഗ്രൂപ്പിങ് സെറ്റുകൾ, വിൻഡോകൾ, `ORDER BY`/`LIMIT`/`FETCH`, റോ ലോക്കിങ്, `FROM` ഫങ്ഷനുകൾ, `WITH ORDINALITY`, `ROWS FROM` എന്നിവ.
- വെക്റ്റർ ഓപ്പറേറ്ററുകളായ `<->`, `<=>`, `<#>`, `<+>` ജനറിക് ഓപ്പറേറ്റർ പ്രയോറിറ്റി ഉപയോഗിച്ചാണ് പാർസ് ചെയ്യുന്നത്; ഇവ ടാർഗറ്റ് കോളങ്ങളിലും `WHERE`-യിലും `ORDER BY`-യിലും ഉണ്ടായേക്കാം.
- `INSERT`: ബഹുവരി `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` സന്ധി നിയന്ത്രണം: `RETURNING` അഭാവം, അർബിട്രേഷൻ ലക്ഷ്യം അഭാവം, അല്ലെങ്കിൽ `RETURNING WITH` അലിയാസ് കൂട്ടിയിടക്കൽ — ഇവയൊക്കെ പാഴ്സ് സമയത്ത് `42601` തിരിച്ചുനൽകുന്നു; ഒരു വശം മാത്രം പുനഃരചന ചെയ്യുമ്പോൾ, മറുവശത്തെ മൗൽക്കാലിക `old`/`new`-യുമായി കൂട്ടിയിടിക്കുന്ന ഒരു പ്രത്യേക അലിയാസ് പിഴവും ഉയർത്തുന്നു.
- `UPDATE`: `SET` വിലനിശ്ചയം, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, ജോയിൻ സോഴ്സ്, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/പാത്ത്/`PROGRAM`, ക്വറി സോഴ്സ്, കൂടാതെ എല്ലാ ഓപ്ഷൻ രൂപങ്ങളും.

DDL എന്നും അവകാശങ്ങളും:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, കൂടാതെ `SET`/`SHOW`/`RESET` വഴി `org` പോലുള്ള സെഷൻ പാരാമീറ്ററുകൾ.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- തൂലിക ബാധ്യതകൾ, ടേബിൾ ബാധ്യതകൾ, പ്രൈമറി/ബാഹ്യ കീകൾ, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL`-യോടുകൂടിയ `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, കൂടാതെ ഐഡന്റിറ്റി തൂലികകൾ.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE`-യോടുകൂടിയ `INDEX`, ഭാഗിക ഇൻഡക്സുകൾ, കൂടാതെ ആക്സസ് രീതികൾ — `hnsw`/`ivfflat`-നുള്ള `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` ഓപ്പറേറ്റർ ക്ലാസുകൾ ഉൾപ്പെടെ.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (തൂലിക പട്ടികയും `WHERE`-ഉം), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: കണക്ഷൻ സ്ട്രിംഗ്, പ്രബ്ലിക്കേഷൻ പട്ടിക, `REFRESH`, `ENABLE`/`DISABLE`, കൂടാതെ ഓപ്ഷനുകൾ.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- റോ-തല സുരക്ഷ: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

നിയന്ത്രണവും ഡയഗ്നോസ്റ്റിക്സും:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, കൂടാതെ `FORMAT` ഓപ്ഷനുകൾ ഉൾപ്പെടെയുള്ള `EXPLAIN`, കൂടാതെ `DO $$ ... $$`.
- പരിപ്രായ ഉത്തരവാക്കുകൾ: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-ലെ കസ്റ്ററ്റുമെന്റുകളിൽ വിദിച്ചെടുത്തുള്ളതായി മോഡൽ ചെയ്യാത്തവ (ഉദാ: `REINDEX`) ബ്രാക്കറ്റ്-മാച്ച് വിളിഡേഷൻ പാസ് ആയ ശേഷം അവയുടെ കീവേർഡുകളും സ്കോപ്പും `Stmt::Generic` ആയി നിലനിർത്തപ്പെടുന്നു; അറിയാത്ത വാക്കോ സംഖ്യയോ ആരംഭിക്കുന്ന അസാധു കസ്റ്ററ്റുമെന്റുകൾ പിശക്കായി തിരസ്ക്കിക്കപ്പെടുന്നു.

walsender ടെക്സ്റ്റ് റിപ്ലിക്കേഷൻ പ്രോട്ടോകോൾ SQL ലെക്സറർ്റെ ചുറ്റിപിടിച്ചുള്ള ഒരു പ്രത്യേക എൻട്രി പോയിന്റിലൂടെ പാർസ് ചെയ്യപ്പെടുന്നു; `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `START_REPLICATION` എന്നിവ ഇതിൽ ഉൾപ്പെടുന്നു.

## ഇന്റർഫേസുകൾ

### എൻട്രി പോയിന്റുകൾ

- `parse`: നിരവധി `;`-ഓർത്തു വേർതിരിച്ച കസ്റ്ററ്റുമെന്റുകൾ പാർസ് ചെയ്ത് ഒരു `Parsed` (ഒരു `AstArena`-യും ടോപ്പ്-ലെവൽ `StmtId` ലിസ്റ്റിനും സമാനം) നൽകുന്നു.
- `parse_with`: `ParseOpt` പ്രകാരം നിരവധി കസ്റ്ററ്റുമെന്റുകൾ പാർസ് ചെയ്യുന്നു; റെക്യൂഷൻ ഡെപ്പത്ത് ലിമിറ്റ് കുറയ്ക്കാൻ സാധിക്കും.
- `parse_expression`: ഒരു സിംഗിൾ എക്സ്പ്രഷൻ പാർസ് ചെയ്ത് അരീനയും `ExprAstId`-യും നൽകുന്നു.
- `parse_expression_with`: `ParseOpt` പ്രകാരം ഒരു സിംഗിൾ എക്സ്പ്രഷൻ പാർസ് ചെയ്യുന്നു.
- `parse_replication_cmd`: ഒരു walsender റിപ്ലിക്കേഷൻ കമാൻഡ് പാർസ് ചെയ്ത് `ReplicationCmd` നൽകുന്നു.
- `Lexer`: `Token`-കൾ ഒരെണ്ണം വെച്ച് പുറപ്പെടുവിക്കുന്നു.
- `lookup`: കംപൈൽ-ടൈം കീവേർഡ് ടേബിൾ പരിശോധിക്കുന്നു.

### നോഡ് പൂളുകൾ

- `AstArena`: ഒരു സിംഗിൾ നോഡ് പൂളും സബ്-നോഡ് ലിങ്ക് പൂളും; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ഇൻഡെക്സ് ഹാൻഡിളുകൾ; `Span` ഒരു ബൈറ്റ് റേഞ്ച് റെക്കോർഡ് ചെയ്യുന്നു.
- `NodeList`: ഒരു കോണ്ടിഗ്യൂസ് സബ്-നോഡ് റേഞ്ച്; `list_slice`-ഉം `list_iter`-ഉം ഏലോക്കേഷൻ ആവശ്യമില്ല.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, `Generic`.

### എക്സ്പ്രഷനുകൾ

- `Expr`: കോളം റഫറൻസുകൾ, ലിറ്ററലുകൾ, പാരാമീറ്ററുകൾ, യൂണറി/ബൈനറി ഓപ്പറേഷനുകൾ, `IS`-ഫാമിലി പ്രെഡിക്കറ്റുകൾ, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, കാസ്റ്റുകൾ, സബ്‌സ്ക്രിപ്റ്റുകൾ, ഫീൽഡ് സെലക്ഷൻ, ഫംഗ്ഷൻ കോളുകൾ, `CASE`, അറേകൾ, റോ കൺസ്ട്രക്ടറുകൾ, സബ്‌ക്വറികൾ, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: ക്വാലിഫൈഡ് നാമങ്ങൾ, ടൈപ്പ് മോഡിഫയറുകൾ, അറേ ഡൈമെൻഷനുകൾ, പാർസ് ചെയ്ത `SqlType`.

### ഡയഗ്നോസ്റ്റിക്സ്

- `Error`: കാറ്റഗറി, മെസേജ്, ലൈൻ, കോളം, ബൈറ്റ് ഓഫ്സെറ്റ്; `sqlstate` നൽകുന്നത് `42601`, `54001`, അല്ലെങ്കിൽ `22025`; `to_pg_diag` ഓൺലൈൻ പൊസിഷൻ ഉൾപ്പെടുത്തുന്നു.
- നെസ്റ്റിംഗ് ഡെപ്പത്ത് `ParseOpt::max_depth` (ഡിഫോൾട്ട് 192; പൂജ്യം മൂല്യം ഡിഫോൾട്ട് പുനർനിർണയിക്കുന്നു) അതിലേക്കാണെങ്കിൽ `stack depth limit exceeded` നൽകപ്പെടുന്നു.

## റിഗ്രഷൻ ഗേറ്റ്

ഇന്റഗ്രേഷൻ ടെസ്റ്റുകൾ `tool/pg_manifest.json`-ൽ നിന്ന് എല്ലാ Tier-1 സ്യൂറ്റുകളും ലോഡ് ചെയ്യുകയും, `pg/src/test/regress/sql`-ലെ ഓരോ സ്റ്റേറ്റ്മെന്റും വേർപിരിച്ച് പേർസ് ചെയ്യുകയും ചെയ്യുന്നു.

`expected`-ൽ എററുകളായി ഘോഷിക്കപ്പെട്ട നെഗറ്റീവ് ഉദാഹരണങ്ങളും, ഒരിക്കലും സെർവറിലേക്ക് അയയ്ക്കപ്പെടാത്ത ഫിക്സ്ചർ ഫ്രാഗ്മെന്റുകളും—psql വേരിയബിൾ എക്സ്പൻഷനുകൾ (`:name`), `\p`/`\r` ക്വേറി-ബാഫർ കമാൻഡുകൾ തുടങ്ങിയവ—മാത്രം ഒഴിവാക്കുന്നു; ശേഷിക്കുന്ന എല്ലാ Tier-1 സ്റ്റേറ്റ്മെന്റുകളും പരാജയം ഇല്ലാതെ പേർസ് ചെയ്യപ്പെടണം.
