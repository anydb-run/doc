# anydb_parser

PostgreSQL 19 SQL முன்புறம்: ஒருமுறை ஸ்கேன் DFA வார்த்தைவாக்கி, தட்டையான `AstArena` மற்றும் மீள்வினை இறங்குபடி விவரணர்.

வினவல்கள், DML, DDL, அனுமதிகள், பரிவர்த்தனைகள், பரிசோதனை உத்திகள், பல வாடிக்கையாளர் விரிவாக்கங்கள் மற்றும் தர்க்கப்பூர்வப் பிரதிப்பெருக்கக் கட்டளைகளை உள்ளடக்கியது; `i8`..`u128` விரிவாக்க முழு எண் வகைகள், `$n` மற்றும் `:name` அளவுருக்களையும் வழங்குகிறது.

அடையாளங்கள் மற்றும் மதிப்புக் குறியீடுகள் மூலக்கோடியிலிருந்து நேரடியாகக் கொடுக்கப்படுகின்றன; முக்கியச் சொற்கள் தொகுப்புநேர `phf` அட்டவணை மூலம் வகைப்படுத்தப்படுகின்றன; உத்திகள், கோவைகள் மற்றும் பிரிவு நோடுகள் தொடர்ச்சியான நோடுத் தொகுப்பில் வைக்கப்பட்டு, `StmtId`, `ExprAstId` மற்றும் `NodeList` மூலம் முகவரிடப்படுகின்றன; தனி நோடு ஒன்றும் `Box` அல்லது உள்வரிசை `Vec`-ஐ உருவாக்குவதில்லை.

## பயன்பாடு

வினவலை விவரணம் செய்து CTE மற்றும் தொகுதி இயல்பாக்கங்களைச் சரிபார்க்கவும்:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // மீள்வினை CTE விவரணம்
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

DML-ஐ விவரணம் செய்து மோதல் கையாளுதல் மற்றும் `RETURNING`-ஐச் சரிபார்க்கவும்:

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

கோவைகளை மட்டும் விவரணம் செய்யும்போது `parse_expression`-ஐப் பயன்படுத்தவும்:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // விரிவாக்க வகைகள் மற்றும் பெயரிடப்பட்ட அளவுருக்கள்
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## உத்திகளின் வரம்பு

வினவல்கள் மற்றும் தரவு இயக்கங்கள்:

- `SELECT`: `WITH [RECURSIVE]`, தொகுதி இயல்பாக்கங்கள், குழுப்படுத்தல் தொகுதிகள், ஜன்னல்கள், `ORDER BY`/`LIMIT`/`FETCH`, வரிப் பூட்டல்கள், `FROM` சார்புகள், `WITH ORDINALITY` மற்றும் `ROWS FROM`.
- வெக்டர் இயலிகள் `<->`, `<=>`, `<#>`, `<+>` பொது இயலி முன்னுரிமை விதிகளின்படி விவரணம் செய்யப்படுகின்றன; இலக்கு நிரல்கள், `WHERE` மற்றும் `ORDER BY` ஆகியவற்றில் பயன்படுத்தலாம்.
- `INSERT`: பல வரி `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` நோவல் தடுப்பு: `RETURNING` இல்லையெனில், தீர்மான இலக்கு இல்லையெனில், அல்லது `RETURNING WITH` மறுபெயர் மோதல் இருந்தால், விவரண நேரத்தில் `42601` திருப்பிவழங்கப்படும்; ஒரு பக்கத்தை மட்டும் மாற்றியமைக்கும்போது, வெளிப்படையான மறுபெயர் மற்றொரு பக்கத்தின் இயல்புநிலை `old`/`new` உடன் மோதினாலும் பிழை ஏற்படும்.
- `UPDATE`: `SET` மதிப்பளிப்பு, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, இணைப்பு மூலம், `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/பாதை/`PROGRAM`, வினவல் மூலம் மற்றும் அனைத்து விருப்ப வடிவங்களும்.

DDL மற்றும் அனுமதிகள்:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, மேலும் `SET`/`SHOW`/`RESET` ஆகியவற்றின் `tenant` போன்ற அமர்வு அளவுருக்கள்.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- நிரல் கட்டுப்பாடுகள், அட்டவணை கட்டுப்பாடுகள், முதன்மை மற்றும் வெளி விசைகள், `CHECK`, `DEFAULT`, `GENERATED ... AS (...)`-இன் `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, அடையாள நிரல்கள்.
- `INDEX`-இன் `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, பகுதி அடுக்குகள் மற்றும் அணுகல் முறைகள்; `hnsw`/`ivfflat`-இன் `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` இயலி வகைகளும் அடங்கும்.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (நிரல் பட்டியல் மற்றும் `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: இணைப்புத் தொடர், வெளியீட்டுப் பட்டியல், `REFRESH`, `ENABLE`/`DISABLE` மற்றும் விருப்பங்கள்.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- வரி-நிலை பாதுகாப்பு: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

கட்டுப்பாடு மற்றும் பரிசோதனை:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN`-இன் `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` மற்றும் `FORMAT` விருப்பங்கள்; மேலும் `DO $$ ... $$`.
- கட்டமைப்பு கருவி உத்திகள்: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

தனித்தனியாக மாடல் செய்யப்படாத PostgreSQL வாக்கியங்கள் (எ.கா. `REINDEX`) விலக்கு இணைப்புச் சரிபார்ப்புத் தோற்ற பின்னர் `Stmt::Generic` மூலம் முக்கியச் சொல்லையும் வரம்பையும் பூண்டு வைக்கப்படும்; அறியப்படாத சொல்லால் அல்லது எண்ணால் தொடங்கும் செல்லாத வாக்கியங்கள் நேரடியாகப் பிழை நோட்டீசைத் தரும்.

walsender நகலெடுப்பு உரைப் புரிந்துணர்வு தனித்துவமான நுழைவாயில் மூலம் பகுப்பாய்வு செய்யப்படும்; இது SQL சொல்லைப்பி பிரிப்பானைக் கடக்காது, `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` மற்றும் `START_REPLICATION` ஆகியவற்றை உள்ளடக்கிள்ளது.

## இடைமுகங்கள்

### நுழைவாயில்கள்

- `parse`: `;` மூலம் பிரிக்கப்பட்ட பல வாக்கியங்களைப் பகுப்பாய்வு செய்து, `Parsed`-ஐ (`AstArena` மற்றும் மேல்நிலை `StmtId` பட்டியல்) திருப்பித் தரும்.
- `parse_with`: `ParseOpt` அடிப்படையில் பல வாக்கியங்களைப் பகுப்பாய்வு செய்து, மீளழைப்பு ஆழத்தின் உச்சவரம்பைக் குறைக்க முடியும்.
- `parse_expression`: ஒரேயொரு வெளிப்பாட்டைப் பகுப்பாய்வு செய்து, arena மற்றும் `ExprAstId`-ஐ திருப்பித் தரும்.
- `parse_expression_with`: `ParseOpt` அடிப்படையில் ஒரேயொரு வெளிப்பாட்டைப் பகுப்பாய்வு செய்யும்.
- `parse_replication_cmd`: ஒரு walsender நகலெடுப்பு உத்தரவைப் பகுப்பாய்வு செய்து, `ReplicationCmd`-ஐ திருப்பித் தரும்.
- `Lexer`: ஒவ்வொரு `Token`-ஐயும் தனித்தனியாக வெளியிடுகிறது.
- `lookup`: தொகுப்புநேர முக்கியச் சொல் அட்டவணையில் தேடல் செய்கிறது.

### நோடு குவியல்கள்

- `AstArena`: ஒரே நோடு குவியலும் துணை நோடு இணைப்புக் குவியலும்; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` குறியீட்டு கைப்பிடிகள்; `Span` பைட்டு வரம்புகளைப் பதிவு செய்யும்.
- `NodeList`: தொடர்ச்சியான துணை நோடு வரம்பு; `list_slice`, `list_iter` ஆகியவற்றுக்கு ஒதுக்கீடு தேவையில்லை.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` மற்றும் `Generic`.

### வெளிப்பாடுகள்

- `Expr`: நெடுவரிசை குறிப்புகள், நிலையான மதிப்புகள், அளவுருக்கள், ஒற்றை/இருமைச் செயல்பாடுகள், `IS` தொடர் பதிவுகள், `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, வலுவான வகை மாற்றம், குறியீடுகள், புலத் தேர்வு, சார்பு அழைப்புகள், `CASE`, அணிகள், வரி கட்டமைப்புகள், துணைத் தேடல்கள், `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: வரையறுக்கப்பட்ட பெயர்கள், வகை அலங்காரங்கள், அணிப் பரிமாணங்கள் மற்றும் பகுப்பாய்வு செய்யப்பட்ட `SqlType`.

### கண்டறிதல்கள்

- `Error`: வகை, செய்தி, வரி, நெடுவரிசை மற்றும் பைட்டு இடப்பெயர்ச்சி; `sqlstate` `42601`, `54001` அல்லது `22025`-ஐத் திருப்பித் தரும்; `to_pg_diag` இணைப்பில் இயங்கும் இடவழி விவரங்களைச் சேர்த்துத் தரும்.
- உட்குழைவு ஆழம் `ParseOpt::max_depth`-ஐ (இயல்புநிலை 192; பூஜ்ஜிய மதிப்பு இயல்புநிலையை மீட்கும்) மீறினால் `stack depth limit exceeded` திருப்பித் தரப்படும்.

## மீள்சோதனை அனுமதிச் சட்டங்கள்

ஒருங்கிணைந்த சோதனைகள் `tool/pg_manifest.json`-இல் உள்ள அனைத்து Tier-1 தொகுதிகளையும் படித்து, `pg/src/test/regress/sql`-இல் உள்ள வாக்கியங்களை ஒவ்வொன்றாகப் பகுப்பாய்வு செய்கின்றன.

`expected`-இல் பிழையாகக் குறிக்கப்பட்ட எதிர்மறை எடுத்துக்காட்டுகள் மட்டுமே புறக்கணிக்கப்படும்; அதேபோல் psql மாறிகளின் விரிவாக்கம் (`:name`), `\p`/`\r` கேள்வி வடிகட்டிகள் போன்ற சேவையகத்திற்கு அனுப்பப்படாத சோதனைத் துணைத் துண்டுகளும் புறக்கணிக்கப்படும்; மீதமுள்ள அனைத்து Tier-1 வாக்கியங்களும் பகுப்பாய்வில் பூஜ்ஜியத் தோல்வியைக் கொண்டிருக்க வேண்டும்.
