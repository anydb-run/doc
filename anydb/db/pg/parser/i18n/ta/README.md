# anydb_parser

PostgreSQL 19 SQL முன்புறம்: ஒற்றைச் சுற்று DFA டோக்கனைசர், தட்டையான `AstArena` மற்றும் இறங்குமுறை பகுப்பாய்வி.

கேரிகள், DML, DDL, அனுமதிகள், பரிவர்த்தனைகள், கண்காணிப்பு வாக்கியங்கள், பல-அமைப்பு விரிவாக்கங்கள் மற்றும் தர்க்க நகல் கட்டளைகள்; `i8` முதல் `u128` வரையிலான விரிவாக்கப்பட்ட முழு எண் வகைகளும் `$n` / `:name` அளவுருக்களும் ஆதரிக்கப்படுகின்றன.

அடையாளவாக்கிகள் மற்றும் நிலைமதிப்புகள் மூலக் குறியீட்டிலிருந்து நேரடியாகக் கடனேடுவன; முக்கியச் சொற்கள் தொகுப்பு நேர `phf` அட்டவணை மூலம் வகைப்படுத்தப்படுகின்றன. வாக்கியங்கள், கோவைகள் மற்றும் துணைவாக்கியக் கணுக்கள் ஒரு தொடர்ச்சியான கணுத் தொகுப்பில் நிலைபெறுகின்றன; `StmtId`, `ExprAstId` மற்றும் `NodeList` மூலம் முகவரிடப்படுகின்றன; தனிப்பட்ட கணுக்களுக்கு `Box` அல்லது உட்பொதிந்த `Vec` ஒதுக்கப்படாது.

## பயன்பாடு

கேரியைப் பகுப்பாய்வு செய்து CTE மற்றும் தொகுதிச் செயல்பாடுகளைச் சரிபார்க்கவும்:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // மீளச்செல்லும் CTE-ஐப் பார்ஸ் செய்யுங்கள்
  let parsed = parse(
    WITH RECURSIVE t(n) AS \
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

DML-ஐப் பகுப்பாய்வு செய்து மோதல் கையாளுதல் மற்றும் `RETURNING`-ஐச் சரிபார்க்கவும்:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // பல வரி VALUES, ON CONFLICT மற்றும் RETURNING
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

கோவைகளை மட்டும் பகுப்பாய்வு செய்யும்போது `parse_expression`-ஐப் பயன்படுத்தவும்:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // விரிவாக்கப்பட்ட வகைகள் மற்றும் பெயரிடப்பட்ட அளவுருக்கள்
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## கட்டளையம் ஆவரணம்

வினவல்கள் மற்றும் தரவு மாற்றம்:

- `SELECT`: `WITH [RECURSIVE]`, தொகுதிச் செயல்பாடுகள், குழுப்படுத்தல் தொகுதிகள், ஜன்னல்கள், `ORDER BY`/`LIMIT`/`FETCH`, வரிப் பூட்டல், `FROM` சார்புகள், `WITH ORDINALITY` மற்றும் `ROWS FROM`.
- திசையன் செயலிகளான `<->`, `<=>`, `<#>`, `<+>` ஆகியவை பொதுச் செயலி முன்னுரிமைப்படி பகுப்பாய்வு செய்யப்படுகின்றன; இவை இலக்கு நிரல்களில், `WHERE` மற்றும் `ORDER BY`-இல் இடம்பெறலாம்.
- `INSERT`: பல வரிசை `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` வாக்கியவினைக் கட்டுப்பாடு: `RETURNING` இல்லாதது, தீர்வு இலக்கு இல்லாதது அல்லது `RETURNING WITH` மறுபெயர் மோதல் ஆகியவை பகுப்பாய்வு கட்டத்தில் `42601`-ஐத் திருப்பி வழங்கும்; ஒரு பக்கத்தை மட்டும் மறுஎழுதும்போது, மற்ற பக்கத்தின் இயல்புநிலை `old`/`new` உடன் மோதும் வெளிப்படையான மறுபெயர்களும் பிழையைத் தூண்டும்.
- `UPDATE`: `SET` ஒதுக்கல், `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, சேர்க்கை ஆதாரம், `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/பாதை/`PROGRAM`, கேரித் தரவு மூலம், மற்றும் அனைத்து விருப்பப் பாட்டு வடிவங்களும்.

DDL மற்றும் உரிமைகள்:

- `CREATE/ALTER/DROP ORG`, `USE ORG` மற்றும் `SET`/`SHOW`/`RESET` மூலம் அமைக்கப்படும் அமர்வு அளவுருக்கள் (எ.கா. `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- நிரல் கட்டுப்பாடுகள், அட்டவணை கட்டுப்பாடுகள், முதன்மை/வெளிச்சாவி, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` கொண்ட `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT` மற்றும் அடையாள நிரல்கள்.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` கொண்ட `INDEX`, பகுதி அடுக்குகள் மற்றும் அணுகல் முறைகள் (`hnsw`/`ivfflat`-க்கான `vector_l2_ops`, `vector_cosine_ops` மற்றும் `vector_ip_ops` செயலி வகைகள் உட்பட).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (நிரல் பட்டியல் மற்றும் `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: இணைப்புத் தொடர்கள், வெளியீட்டுப் பட்டியல்கள், `REFRESH`, `ENABLE`/`DISABLE` மற்றும் விருப்பப் பாடுகள்.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- வரிசை-தரப் பாதுகாப்பு: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

கட்டுப்பாடு மற்றும் பரிசோதனை:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` மற்றும் `FORMAT` விருப்பப் பாடுகளுடன் கூடிய `EXPLAIN`, மேலும் `DO $$ ... $$`.
- பயனுறு வாக்கியங்கள்: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

தனியாக மாதிரியாக்கப்படாத PostgreSQL வாக்கியங்கள் (எ.கா. `REINDEX`) வட்டுக்குறிப் பொருந்தல் சரிபார்ப்பைக் கடந்த பிறகு, அவற்றின் முக்கியச் சொல்லையும் செயல்பாட்டு வரம்பையும் பாதுகாத்து `Stmt::Generic` ஆக வைக்கப்படுகின்றன; அறியப்படாத சொல் அல்லது எண்ணால் தொடங்கும் செல்லாத வாக்கியங்கள் பிழையாக நிராகரிக்கப்படும்.

walsender உரை நகல் நெறிமுறை, SQL டோக்கனைசரைத் தவிர்க்கும் தனிப்பட்ட நுழைவுப்புள்ளியின் மூலம் பகுப்பாய்வு செய்யப்படுகிறது; இது `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` மற்றும் `START_REPLICATION`-ஐ உள்ளடக்குகிறது.

## இடைமுகங்கள்

### நுழைவுப்புள்ளிகள்

- `parse`: `;` மூலம் பிரிக்கப்பட்ட பல வாக்கியங்களைப் பகுப்பாய்வு செய்து, `AstArena` மற்றும் மேல்நிலை `StmtId` பட்டியலைக் கொண்ட `Parsed`-ஐத் திருப்பித் தரும்.
- `parse_with`: `ParseOpt`-ஐப் பின்பற்றி பல வாக்கியங்களைப் பகுப்பாய்வு செய்கிறது; இறங்குமுறை ஆழ வரம்பைக் குறைக்கலாம்.
- `parse_expression`: ஒரு கோவையைப் பகுப்பாய்வு செய்து, arena மற்றும் ஒரு `ExprAstId`-ஐத் திருப்பித் தரும்.
- `parse_expression_with`: `ParseOpt`-ஐப் பின்பற்றி ஒரு கோவையைப் பகுப்பாய்வு செய்கிறது.
- `parse_replication_cmd`: walsender நகல் கட்டளையைப் பகுப்பாய்வு செய்து, ஒரு `ReplicationCmd`-ஐத் திருப்பித் தரும்.
- `Lexer`: ஒவ்வொரு `Token`-ஐத் தனித்தனியாக வெளியிடுகிறது.
- `lookup`: மொழிபெயர்ப்பு நேர குறிச்சொல் அட்டவணையிலிருந்து விவரங்களைப் பெறுகிறது.

### முனைக் கூடுகள்

- `AstArena`: ஒரே கணுத் தொகுப்பு மற்றும் துணைகணு இணைப்புத் தொகுப்பு; `push`, `push_expr`, `push_stmt`, `push_list` முறைகளை வழங்குகிறது.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` குறியீட்டுக் கைப்பிடிகள்; `Span` பைட்டு வரம்புகளைப் பதிவு செய்கிறது.
- `NodeList`: தொடர்ச்சியான துணைகணு வரம்பு; `list_slice` மற்றும் `list_iter` ஆகியவை நினைவக ஒதுக்கீட்டின்றிச் செயல்படுகின்றன.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` மற்றும் `Generic`.

### கோட்பாடுகள்

- `Expr`: நிரல் குறிப்புகள், நிலையம்சங்கள், அளவுருக்கள், ஒற்றை/இருமுக செயல்பாடுகள், `IS` விதிகள், `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, வகை மாற்றம், குறியீடு, புலத் தேர்வு, சார்பு அழைப்பு, `CASE`, அணி, வரி கட்டமைப்பாளர், துணைக் கேள்வி, `EXISTS`, `COLLATE`, `AT TIME ZONE` மற்றும் `DEFAULT`.
- `TypeName`: வரையறுக்கப்பட்ட பெயர்கள், வகை அலங்காரங்கள், அணி பரிமாணங்கள் மற்றும் பகுப்பாய்வு செய்யப்பட்ட `SqlType`.

### பிழை நோயறிவு

- `Error`: வகை, செய்தி, வரி எண், நிரல் எண் மற்றும் பைட் இடப்பெயர்ச்சி; `sqlstate` மதிப்புகளாக `42601`, `54001` அல்லது `22025` திருப்பித் தரும்; `to_pg_diag` இடம் தொடர்பான தகவல்களைக் கொண்டுள்ளது.
- உட்குழைப்பு ஆழம் `ParseOpt::max_depth` (இயல்புநிலை மதிப்பு 192; பூஜ்ஜிய மதிப்பு இயல்புநிலைக்குத் திரும்பும்) என்பதைத் தாண்டினால், `stack depth limit exceeded` திருப்பித் தரப்படும்.

## மீள்சோதனை கட்டுப்பாடு

ஒருங்கிணைப்புச் சோதனை `tool/pg_manifest.json` இலிருந்து அனைத்து முதல்நிலைச் சோதனைத் தொகுப்புகளையும் ஏற்று, `pg/src/test/regress/sql` இல் உள்ள ஒவ்வொரு கூற்றையும் தனித்தனிగాப் பகுப்பாய்வு செய்கிறது.

`expected` இல் பிழை எனக் குறிக்கப்பட்ட எதிர்மறை எடுத்துக்காட்டுகளையும், சர்வரருக்கு ஒருபோதும் அனுப்பப்படாத ஃபிக்ச்சர் துண்டுகளையும் (எ.கா., psql மாறி விரிவாக்கம் (`:name`) மற்றும் `\p`/`\r` கேள்வி பஃபர் கட்டளைகள்) மட்டுமே தவிர்க்கவும்; மீதமுள்ள அனைத்து முதல்நிலைக் கூற்றுகளும் பகுப்பாய்வில் வெற்றி பெற வேண்டும்; ஒரு பிழையும் இல்லை.
