# anydb_parser

PostgreSQL 19 SQL ફ્રન્ટએન્ડ: એકવારના સ્કેનવાળો DFA ટોકનાઇઝર, સપાટ `AstArena` અને રિકર્સિવ-ડિસેન્ટ પાર્સર।

ક્વેરીઓ, DML, DDL, અધિકારો, ટ્રાન્ઝેક્શન, ડાયગ્નોસ્ટિક સ્ટેટમેન્ટ, મલ્ટિ-ટેનન્ટ એક્સ્ટેન્શન અને લૉજિકલ રેપ્લિકેશન કમાન્ડને આવરી લે છે; તેમજ `i8`..`u128` એક્સ્ટેન્ડેડ ઇન્ટિજર પ્રકારો અને `$n` તથા `:name` પેરામીટર્સ પૂરાં પાડે છે।

આઇડેન્ટિફાયર્સ અને લિટરલ્સ સીધાં સોર્સ કોડમાંથી લેવામાં આવે છે, જ્યારે કીવર્ડ્સને કમ્પાઇલ-ટાઇમ `phf` ટેબલ દ્વારા વર્ગીકૃત કરવામાં આવે છે; સ્ટેટમેન્ટ, એક્સપ્રેશન અને ક્લોઝ નોડ્સ સળંગ નોડ પૂલમાં રાખવામાં આવે છે, `StmtId`, `ExprAstId` અને `NodeList` દ્વારા એડ્રેસ કરવામાં આવે છે—એક પણ નોડ `Box` અથવા નેસ્ટેડ `Vec` ઉત્પન્ન કરતો નથી।

## ઉપયોગ

ક્વેરી પાર્સ કરો અને CTE તથા સેટ ઓપરેશન્સ તપાસો:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // રિકર્સિવ CTE પાર્સ કરો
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

DML પાર્સ કરો અને કન્ફ્લિક્ટ હેન્ડલિંગ તથા `RETURNING` તપાસો:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // મલ્ટિ-રો `VALUES`, `ON CONFLICT` અને `RETURNING`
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

જ્યારે માત્ર એક્સપ્રેશન પાર્સ કરવાનું હોય ત્યારે `parse_expression` નો ઉપયોગ કરો:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // એક્સ્ટેન્ડેડ પ્રકારો અને નામવાળા પેરામીટર્સ
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## સ્ટેટમેન્ટનું આવરણ

ક્વેરી અને ડેટા ઓપરેશન્સ:

- `SELECT`: `WITH [RECURSIVE]`, સેટ ઓપરેશન્સ, ગ્રુપ સેટ્સ, વિન્ડોઝ, `ORDER BY`/`LIMIT`/`FETCH`, રો-લૉકિંગ, `FROM` ફંક્શન્સ, `WITH ORDINALITY` અને `ROWS FROM`।
- વેક્ટર ઓપરેટર્સ `<->`, `<=>`, `<#>` અને `<+>` સામાન્ય ઓપરેટર પ્રાયોરિટી અનુસાર પાર્સ કરવામાં આવે છે; તેઓ ટાર્ગેટ કૉલમ્સ, `WHERE` અને `ORDER BY`માં ઉપયોગમાં લઈ શકાય છે।
- `INSERT`: મલ્ટિ-રો `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, અને `RETURNING [WITH (OLD AS ..., NEW AS ...)]`।
- PG 19 `DO SELECT` સિન્ટેક્સ એન્ટ્રી-ગેટ: `RETURNING`ની ગેરહાજરી, નિર્ણાયક ટાર્ગેટની ગેરહાજરી અથવા `RETURNING WITH` એલિયાસ સાથેનો સંઘર્ષ હોય તો પાર્સિંગ સમયે `42601` પાછો મોકલાય છે; માત્ર એક બાજુ રિરાઇટ કરતી વખતે, સ્પષ્ટ એલિયાસ અને બીજી બાજુના ડિફૉલ્ટ `old`/`new` વચ્ચેનું નામસંઘર્ષ પણ ત્રુટિ ઊભી કરે છે।
- `UPDATE`: `SET` એસાઇનમેન્ટ્સ, `FROM`, `WHERE CURRENT OF` અને `RETURNING`।
- `DELETE`: `USING`, `WHERE CURRENT OF` અને `RETURNING`।
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, જોડાણ સોર્સ અને `RETURNING`।
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/પાથ/`PROGRAM`, ક્વેરી સોર્સ અને તમામ ઑપ્શન ફોર્મ્સ।

DDL અને અધિકારો:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, તથા `SET`/`SHOW`/`RESET`ના `tenant` જેવા સેશન પેરામીટર્સ।
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`।
- કૉલમ કન્સ્ટ્રેન્ટ્સ, ટેબલ કન્સ્ટ્રેન્ટ્સ, પ્રાઇમરી અને ફોરેન કીઝ, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)`ના `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` અને આઇડેન્ટિટી કૉલમ્સ।
- `INDEX`ના `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, પાર્શિયલ ઇન્ડેક્સ અને એક્સેસ મેથડ્સ; તેમાં `hnsw`/`ivfflat`ના `vector_l2_ops`, `vector_cosine_ops` અને `vector_ip_ops` ઓપરેટર ક્લાસો સામેલ છે।
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (કૉલમ યાદી અને `WHERE`), અને `FOR TABLES IN SCHEMA`।
- `CREATE/ALTER/DROP SUBSCRIPTION`: કનેક્શન સ્ટ્રિંગ્સ, પબ્લિકેશન યાદીઓ, `REFRESH`, `ENABLE`/`DISABLE` અને ઑપ્શન્સ।
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`।
- રો-લેવલ સિક્યુરિટી: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`।
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`।

નિયંત્રણ અને ડાયગ્નોસ્ટિક્સ:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`।
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`।
- `EXPLAIN`ના `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` અને `FORMAT` ઑપ્શન્સ, તેમજ `DO $$ ... $$`।
- સ્ટ્રક્ચર્ડ ટૂલ સ્ટેટમેન્ટ્સ: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`।

જે PostgreSQL સ્ટેટમેન્ટ્સનું એક-એકના મોડેલ બનાવવામાં આવ્યું નથી (જેમ કે `REINDEX`), તે કૌંસ-જોડાણ ચકાસણી પસાર થયા પછી `Stmt::Generic` તરીકે કીવર્ડ અને સ્કોપ જાળવી રાખે છે; અજાણ્યા શબ્દ કે અંકથી શરૂ થતા અમાન્ય સ્ટેટમેન્ટ્સ સીધા ત્રુટિ આપે છે.

walsender રેપ્લિકેશન ટેક્સ્ટ પ્રોટોકોલનું વિશ્લેષણ સ્વતંત્ર એન્ટ્રી પોઇન્ટ દ્વારા થાય છે, SQL લેક્સરમાંથી પસાર થતું નથી, અને `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` તથા `START_REPLICATION`ને કવર કરે છે.

## ઇન્ટરફેસ

### એન્ટ્રી

- `parse`: `;` દ્વારા અલગ પડેલા બહુવિધ સ્ટેટમેન્ટ્સનું વિશ્લેષણ કરે છે, `Parsed` (`AstArena` અને ટોચ-સ્તરની `StmtId` યાદી) પરત કરે છે.
- `parse_with`: `ParseOpt` મુજબ બહુવિધ સ્ટેટમેન્ટ્સનું વિશ્લેષણ કરે છે, પુનરાવર્તન ઊંડાઈની મહત્તમ મર્યાદા ઘટાડી શકાય છે.
- `parse_expression`: એક એક્સપ્રેશનનું વિશ્લેષણ કરે છે, arena અને `ExprAstId` પરત કરે છે.
- `parse_expression_with`: `ParseOpt` મુજબ એક એક્સપ્રેશનનું વિશ્લેષણ કરે છે.
- `parse_replication_cmd`: એક walsender રેપ્લિકેશન કમાન્ડનું વિશ્લેષણ કરે છે, `ReplicationCmd` પરત કરે છે.
- `Lexer`: એક-એક `Token` ઉત્પન્ન કરે છે.
- `lookup`: કમ્પાઇલ-ટાઇમ કીવર્ડ ટેબલમાં ક્વેરી કરે છે.

### નોડ પૂલ

- `AstArena`: એકમ નોડ પૂલ અને બાળ-નોડ લિંક પૂલ; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ઇન્ડેક્સ હેન્ડલ; `Span` બાઇટ રેન્જ નોંધે છે.
- `NodeList`: સમક્રમ બાળ-નોડ રેન્જ, `list_slice` અને `list_iter` માટે ફાળવણી જરૂરી નથી.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` તથા `Generic`.

### એક્સપ્રેશન

- `Expr`: કૉલમ રેફરન્સ, લિટરલ, પેરામીટર, એકરક/દ્વિરક સંકેત, `IS` શ્રેણીના વચનો, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, ફોર્સ કાસ્ટ, અવલોકિંદુ, ફિલ્ડ પસંદગી, ફંક્શન કૉલ, `CASE`, એરે, રો કન્સ્ટ્રક્ટર, સબ-ક્વેરી, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: ક્વોલિફાઇડ નામ, ટાઇપ મોડિફાઇર, એરે પરિમાણ અને વિશ્લેષણ કરેલું `SqlType`.

### ડાયગ્નોસ્ટિક્સ

- `Error`: શ્રેણી, સંદેશ, લાઇન, કૉલમ અને બાઇટ ઑફસેટ; `sqlstate` `42601`, `54001` અથવા `22025` પરત કરે છે, `to_pg_diag` ઑનલાઇન સ્થાન સાથે પૂરક કરે છે.
- નેસ્ટિંગ ઊંડાઈ `ParseOpt::max_depth` (ડિફૉલ્ટ 192; શૂન્ય મૂલ્ય ડિફૉલ્ટ પુનઃસ્થાપિત કરે છે) પાર કરે તો `stack depth limit exceeded` પરત કરે છે.

## રિગ્રેશન ગેટ

ઇન્ટિગ્રેશન ટેસ્ટ `tool/pg_manifest.json` માંનાં તમામ Tier-1 સૂટ વાંચે છે અને `pg/src/test/regress/sql` ના સ્ટેટમેન્ટ્સનું એક-એક વિશ્લેષણ કરે છે.

ફક્ત `expected` માં ભૂલ તરીકે ચિહ્નિત નેગેટિવ કેસ, અને psql વેરિયેબલ એક્સપાન્ઝન (`:name`) તથા `\p`/`\r` ક્વેરી બફર જેવા સર્વર સુધી મોકલવામાં ન આવતા ફિક્સ્ચર ફ્રેગમેન્ટ્સ છોડે છે; બાકીનાં તમામ Tier-1 સ્ટેટમેન્ટ્સ માટે શૂન્ય વિશ્લેષણ નિષ્ફળતા.
