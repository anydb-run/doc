# anydb_parser

PostgreSQL 19 SQL ફ્રન્ટએન્ડ: એક-પાસ DFA ટોકનાઇઝર, ફ્લેટ `AstArena` તથા રિકર્સિવ-ડિસેન્ટ પાર્સર.

ક્વેરી, DML, DDL, પરવાનગીઓ, ટ્રાન્ઝેક્શન, ડાયગ્નોસ્ટિક સ્ટેટમેન્ટ, મલ્ટિ-ઓર્ગ એક્સ્ટેન્શન તથા લોજિકલ રેપ્લિકેશન કમાન્ડને આવરી લે છે; `i8` થી `u128` સુધીના વિસ્તૃત પૂર્ણાંક પ્રકારો તથા `$n` / `:name` પેરામીટરને ટેકો આપે છે.

આંકરો અને લિટરલ્સ સીધાં સોર્સ કોડમાંથી ઉધાર લેવામાં આવે છે; કીવર્ડ્સનું વર્ગીકરણ કમ્પાઇલ-ટાઇમ `phf` ટેબલ દ્વારા થાય છે. સ્ટેટમેન્ટ, એક્સપ્રેશન અને ક્લોઝ નોડ્સ એક સળંગ નોડ પૂલમાં રહે છે અને `StmtId`, `ExprAstId` તથા `NodeList` દ્વારા એડ્રેસ કરવામાં આવે છે; કોઈ એકલા નોડને `Box` અથવા નેસ્ટેડ `Vec` ફાળવવામાં આવતી નથી.

## ઉપયોગ

ક્વેરી પાર્સ કરો અને CTE તથા સેટ ઓપરેશન તપાસો:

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
  // અનેક-રો વાળા VALUES, ON CONFLICT અને RETURNING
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

માત્ર એક્સપ્રેશન પાર્સ કરતી વખતે `parse_expression` નો ઉપયોગ કરો:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // વિસ્તૃત પ્રકારો અને નામવાળા પેરામીટર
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

- `SELECT`: `WITH [RECURSIVE]`, સેટ ઓપરેશન, ગ્રુપિંગ સેટ, વિન્ડો, `ORDER BY`/`LIMIT`/`FETCH`, રો લૉકિંગ, `FROM` ફંક્શન, `WITH ORDINALITY` તથા `ROWS FROM`.
- વેક્ટર ઓપરેટર `<->`, `<=>`, `<#>`, `<+>` સામાન્ય ઓપરેટર પ્રાથમિકતા પ્રમાણે પાર્સ થાય છે અને ટાર્ગેટ કૉલમ્ન, `WHERE` તથા `ORDER BY` માં દેખાઈ શકે છે.
- `INSERT`: મલ્ટિ-રો `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, અને `RETURNING [WITH (OLD AS ..., NEW AS ...)]`।
- PG 19 `DO SELECT` સિન્ટેક્સ ગેટિંગ: `RETURNING` ની ગેરહાજરી, આર્બિટ્રેશન ટાર્ગેટની ગેરહાજરી, અથવા `RETURNING WITH` એલિયાસ કન્ફ્લિક્ટ હોય તો પાર્સિંગ તબક્કે `42601` પાછું આપવામાં આવે છે; જ્યારે માત્ર એક બાજુ ફરી લખવામાં આવે ત્યારે બીજી બાજુના ડિફૉલ્ટ `old`/`new` સાથે કન્ફ્લિક્ટ કરતો સ્પષ્ટ એલિયાસ પણ એરર ટ્રિગર કરે છે.
- `UPDATE`: `SET` એસાઇનમેન્ટ્સ, `FROM`, `WHERE CURRENT OF` અને `RETURNING`।
- `DELETE`: `USING`, `WHERE CURRENT OF` અને `RETURNING`।
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, જોડાણ સોર્સ અને `RETURNING`।
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/પાથ/`PROGRAM`, ક્વેરી ડેટા સ્રોત, તથા તમામ ઑપ્શન સ્વરૂપો.

DDL અને અધિકારો:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, તથા `SET`/`SHOW`/`RESET` દ્વારા સેટ કરાયેલા સેશન પેરામીટર (જેમ કે `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`।
- કૉલમ કન્સ્ટ્રેન્ટ, ટેબલ કન્સ્ટ્રેન્ટ, પ્રાઇમરી/ફોરેન કી, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` સાથેના `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, તથા આઇડેન્ટિટી કૉલમ્ન.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` સાથેનું `INDEX`, પાર્શિયલ ઇન્ડેક્સ, તથા એક્સેસ મેથડ (જેમાં `hnsw`/`ivfflat` માટેના `vector_l2_ops`, `vector_cosine_ops` અને `vector_ip_ops` ઓપરેટર ક્લાસ સામેલ છે).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (કૉલમ યાદી તથા `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: કનેક્શન સ્ટ્રિંગ, પબ્લિકેશન યાદી, `REFRESH`, `ENABLE`/`DISABLE`, તથા ઑપ્શન.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`।
- રો-લેવલ સિક્યુરિટી: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`।
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`।

નિયંત્રણ અને ડાયગ્નોસ્ટિક્સ:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`।
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`।
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` તથા `FORMAT` ઑપ્શન સાથેનું `EXPLAIN`, તથા `DO $$ ... $$`.
- ઉપયોગી સ્ટેટમેન્ટ: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

અલગથી મોડેલ કરાયેલા નથી એવા PostgreSQL સ્ટેટમેન્ટ (જેમ કે `REINDEX`) બ્રેકેટ મેચિંગ ચકાસણી પસાર કર્યા પછી તેના કીવર્ડ અને સ્કોપ સાથે `Stmt::Generic` તરીકે જાળવી રાખવામાં આવે છે; અજાણ્યા શબ્દ અથવા અંકથી શરૂ થતી અમાન્ય સ્ટેટમેન્ટ એરર તરીકે નકારી કાઢવામાં આવે છે.

walsender ટેક્સ્ટ રેપ્લિકેશન પ્રોટોકોલ સમર્પિત એન્ટ્રી પોઇન્ટ દ્વારા પાર્સ થાય છે; આ એન્ટ્રી પોઇન્ટ SQL લેક્સિકલ એનાલાઇઝરને બાઇપાસ કરે છે અને `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` તથા `START_REPLICATION`ને આવરી લે છે.

## ઇન્ટરફેસ

### એન્ટ્રી પોઇન્ટ

- `parse`: `;` થી અલગ કરાયેલા અનેક સ્ટેટમેન્ટ પાર્સ કરે છે, એક `Parsed` (જેમાં એક `AstArena` તથા ટોપ-લેવલ `StmtId` યાદી હોય છે) પાછું આપે છે.
- `parse_with`: `ParseOpt` પ્રમાણે અનેક સ્ટેટમેન્ટ પાર્સ કરે છે; રિકર્શન ડીપ્થ મર્યાદા ઘટાડી શકાય.
- `parse_expression`: એક એક્સપ્રેશન પાર્સ કરે છે, એરેના અને એક `ExprAstId` પાછું આપે છે.
- `parse_expression_with`: `ParseOpt` પ્રમાણે એક એક્સપ્રેશન પાર્સ કરે છે.
- `parse_replication_cmd`: walsender રેપ્લિકેશન કમાન્ડ પાર્સ કરે છે, એક `ReplicationCmd` પાછું આપે છે.
- `Lexer`: એક પછી એક `Token` આઉટપુટ કરે છે.
- `lookup`: કમ્પાઇલ-ટાઇમ કીવર્ડ ટેબલમાં ક્વેરી કરે છે.

### નોડ પૂલ

- `AstArena`: એક જ નોડ પૂલ અને સબ-નોડ લિંક પૂલ; `push`, `push_expr`, `push_stmt`, `push_list` મેથડ્સ પૂરાં પાડે છે.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` ઇન્ડેક્સ હેન્ડલ; `Span` બાઇટ રેન્જ રેકોર્ડ કરે છે.
- `NodeList`: સળંગ સબ-નોડ રેન્જ; `list_slice` અને `list_iter` મેમરી એલોકેશન વગર કાર્ય કરે છે.
- `Stmt`：`Select`、`Insert`、`Update`、`Delete`、`Merge`、`Copy`、`Create`、`Alter`、`Drop`、`Grant`、`Truncate`、`Comment`、`Transaction`、`Prepare`、`Execute`、`Deallocate`、`Set`、`Show`、`Reset`、`Explain`、`Do`、`UseOrg`、`Vacuum`、`Analyze`、`Call`、`RefreshMaterializedView`、`Unlisten`、`Discard`、`Listen`、`Notify` અને `Generic`।

### એક્સપ્રેશન

- `Expr`：કૉલમ રેફરન્સ、લિટરલ、પેરામીટર、યુનરી/બાઇનરી ઓપરેશન、`IS` ફેમિલી પ્રેડિકેટ、`BETWEEN`、`IN`、`LIKE`、`SIMILAR TO`、`OVERLAPS`、ટાઇપ કન્વર્ઝન、ઇન્ડેક્સ、ફીલ્ડ સિલેક્શન、ફંક્શન કૉલ、`CASE`、એરે、રો કન્સ્ટ્રક્ટર、સબક્વેરી、`EXISTS`、`COLLATE`、`AT TIME ZONE` અને `DEFAULT`।
- `TypeName`：ક્વોલિફાઇડ નામ、ટાઇપ મોડિફાયર、એરે ડાયમેંશન અને પાર્સ થયેલો `SqlType`।

### ડાયગ્નોસ્ટિક્સ

- `Error`：શ્રેણી、સંદેશ、લાઇન નંબર、કૉલમ નંબર અને બાઇટ ઑફસેટ; `sqlstate` `42601`、`54001` અથવા `22025` પરત કરે છે; `to_pg_diag` માં સ્થાનની માહિતી સામેલ છે।
- જો નેસ્ટિંગ ડીપ્થ `ParseOpt::max_depth` (ડિફૉલ્ટ મૂલ્ય 192; શૂન્ય મૂલ્ય ડિફૉલ્ટ મૂલ્ય પુનઃસ્થાપિત કરે છે) કરતાં વધુ હોય, તો `stack depth limit exceeded` પરત કરવામાં આવે છે।

## રિગ્રેશન ગેટ

ઇન્ટિગ્રેશન ટેસ્ટ `tool/pg_manifest.json` માંથી તમામ પ્રથમ-સ્તર ટેસ્ટ સૂટ્સ લોડ કરે છે અને `pg/src/test/regress/sql` માંના દરેક સ્ટેટમેન્ટને વિક્રમે પાર્સ કરે છે।

ફક્ત `expected` માં ત્રુટિ તરીકે ચિહ્નિત નેગેટિવ ઉદાહરણો અને ક્યારેય સર્વર સુધી ન જાય તેવા ફિક્શર ફ્રેગમેન્ટ્સ (જેમ કે psql વેરિયેબલ એક્સપાન્શન (`:name`) અને `\p`/`\r` ક્વેરી બફર કમાન્ડ્સ) છોડી નાખવામાં આવે છે; બાકીના તમામ પ્રથમ-સ્તર સ્ટેટમેન્ટ્સ પાર્સિંગમાં પાસ થવું જરૂરી છે, શૂન્ય ફેલિયર।
