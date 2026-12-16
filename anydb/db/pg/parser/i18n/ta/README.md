# anydb_parser

PostgreSQL 19 SQL முன்புறம்: ஒற்றை-பயண DFA லெக்ஸர், தட்டையான `AstArena`, மற்றும் மீளச்செல்லும் இறங்குதல் பார்சர்.

கேள்விகள், DML, DDL, சுயாதீனங்கள், பரிவர்த்தனைகள், கண்காணிப்பு கூற்றுகள், பல-மைப்புகள் நீட்டிப்புகள், மற்றும் தர்க்க ரீதியான நகலெடுத்தல் கட்டளைகளை உள்ளடக்குகிறது; `i8` முதல் `u128` வரையிலான நீட்டிக்கப்பட்ட முழு எண் வகைகள் மற்றும் `$n` / `:name` அளவுருக்களுடன்.

அடையாளங்களும் நிலையான மதிப்புகளும் மூலத்திலிருந்தே நேரடியாகக் கடனாகப் பெறப்படுகின்றன; சொற்கள் கோடிப்பெய்தல் நேரத்தில் உருவாக்கப்பட்ட `phf` அட்டவணை மூலம் வகைப்படுத்தப்படுகின்றன. கூற்று, கோப்பு, மற்றும் வாக்கியக் கிளை நோட்கள் `StmtId`, `ExprAstId`, மற்றும் `NodeList` மூலம் முகவரிடப்படும் தொடர்ச்சியான நோட் தொகுப்பில் அமைந்துள்ளன; எந்தத் தனி நோடமும் `Box` அல்லது கூட்டு `Vec` ஐ ஒதுக்குவதில்லை.

## பயன்பாடு

ஒரு கேள்வியைப் பார்ஸ் செய்து CTEகள் மற்றும் தொகுதி செயல்பாடுகளை ஆராயுங்கள்:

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

DML ஐ பரிசீலித்து மோதல் கையாலை மற்றும் `RETURNING` ஐ ஆராயவும்:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // பல வரிசை VALUES, ON CONFLICT, மற்றும் RETURNING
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

வெளிப்படைகளை மட்டும் பரிசீலிக்கும்போது `parse_expression` ஐ பயன்படுத்தவும்:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // நீட்டிப்பு வகைகள் மற்றும் பெயரிட்ட மாறிகள்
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

- `SELECT`: `WITH [RECURSIVE]`, தொகுப்பு செயல்முறைகள், குழுப்படுத்தல் தொகுப்புகள், பிரிவுகள், `ORDER BY`/`LIMIT`/`FETCH`, வரிசை பூட்டல், `FROM` செயலிகள், `WITH ORDINALITY`, மற்றும் `ROWS FROM`.
- வெக்டர் செயல்முறைகள் `<->`, `<=>`, `<#>`, `<+>` பொதுவான செயல்முறை முன்மையைப் பயன்படுத்தி பரிசீலிக்கப்படுகின்றன; நோக்கு நெனவிகளில், `WHERE`, மற்றும் `ORDER BY` இல் தோன்றலாம்.
- `INSERT`: பல வரிசை `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 `DO SELECT` வாக்கிய அமைப்பு கட்டுப்பாடு: `RETURNING` இல்லாமை, தீர்மான நோக்கம் இல்லாமை, அல்லது `RETURNING WITH` மற்றொரு பெயர் மோதல் — இவை அனைத்தும் பகுப்பாய்வு நேரத்தில் `42601` எனத் திருப்பும்; ஒரு பக்கம் மட்டுமே மீண்டும் எழுதப்பட்டால், மறு பக்கத்தின் திட்டவாய்வு `old`/`new` உடன் மோதுகிற வெளிப்படை மற்றொரு பெயரும் ஒரு பிழையை உருவாக்கும்.
- `UPDATE`: `SET` ஒதுக்கல், `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, சேர்க்கை ஆதாரம், `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/வழி/`PROGRAM`, விசாரணை ஆதாரம், மற்றும் அனைத்து விருப்ப வடிவங்களும்.

DDL மற்றும் உரிமைகள்:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, மற்றும் `org` போன்ற அமர்வு பண்புகள் `SET`/`SHOW`/`RESET` வழியாக.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- நெடுவரிசைப் பிணைப்புகள், அட்டவளைப் பிணைப்புகள், முதன்மை/அயல் விளிம்புகள், `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` உடன் `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, மற்றும் அடையாள நெடுவரிசைகள்.
- `UNIQUE`, `CONCURRENTLY`, `INCLUDE` உடனான `INDEX`, பகுதி விரவங்கள், மற்றும் அணுகும் முறைகள் — `hnsw`/`ivfflat` ஐச் சார்ந்த `vector_l2_ops`, `vector_cosine_ops`, மற்றும் `vector_ip_ops` செயலி வகுப்புகள் உள்ளடக்கியது.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (நெடுவரிசைப் பட்டியலும் `WHERE` உடனும்), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: இணைப்பு சரம், வெளியீட்டுப் பட்டியல், `REFRESH`, `ENABLE`/`DISABLE`, மற்றும் விருப்பங்கள்.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- வரிசை-தரப் பாதுகாப்பு: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

கட்டுப்பாடு மற்றும் பரிசோதனை:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN`-உடன் `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, மற்றும் `FORMAT` விருப்பங்கள், மேலும் `DO $$ ... $$`.
- பயன்பாட்டுக் கட்டளைகள்: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

PostgreSQL-இல் தனிமையாக மாதிரிப்படுத்தப்படாத குறிப்புகள் (எ.கா., `REINDEX`) பார்க்கெட் இணைப்பு சரிபார்ப்பைக் கடந்த பிறகு தங்கள் குறிச்சொற்களையும் சூழல் எல்லைகளையும் `Stmt::Generic` ஆக வைத்திருக்கின்றன; அறியப்படாத சொல்லோ எண்ணோ தொடங்கும் தவறான குறிப்புகள் பிழைகளாகத் தள்ளுபடி செய்யப்படுகின்றன.

walsender உரை நகல் நெறிமுறை SQL lexer-ஐ கடந்து செல்லும் தனிப்பயன் நுழைவுப் புள்ளி மூலம் புரிவிக்கப்படுகிறது; இது `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, மற்றும் `START_REPLICATION` ஆகியவற்றை உள்ளடக்கியுள்ளது.

## இடைமுகங்கள்

### நுழைவுப் புள்ளிகள்

- `parse`: பல `;`-வெகுறப்பட்ட குறிப்புகளைப் புரிவித்து ஒரு `Parsed`-ஐ (ஒரு `AstArena` மற்றும் மேலாண் `StmtId`களின் பட்டியல்) திருப்பித் தருகிறது.
- `parse_with`: `ParseOpt` அடிப்படையில் பல குறிப்புகளைப் புரிவிக்கிறது; மீள்செயல் ஆழக் குறைமதிப்பைக் குறைக்கலாம்.
- `parse_expression`: ஒரு தனி கோட்பாட்டைப் புரிவித்து arena-வையும் ஒரு `ExprAstId`-வையும் திருப்பித் தருகிறது.
- `parse_expression_with`: `ParseOpt` அடிப்படையில் ஒரு தனி கோட்பாட்டைப் புரிவிக்கிறது.
- `parse_replication_cmd`: ஒரு walsender நகல் ஆணையைப் புரிவித்து ஒரு `ReplicationCmd`-ஐ திருப்பித் தருகிறது.
- `Lexer`: ஒவ்வொரு முறையும் ஒரு `Token`-ஐ வெளியிடுகிறது.
- `lookup`: மொழிபெயர்ப்பு நேர குறிச்சொல் அட்டவணையிலிருந்து விவரங்களைப் பெறுகிறது.

### முனைக் கூடுகள்

- `AstArena`: ஒரு முனைக் கூடு மற்றும் துணை-முனை இணைப்புக் கூடு; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: `u32` அடையாளெண் கட்டுப்பாடுகள்; `Span` ஒரு எண்ம வரம்பைப் பதிவு செய்கிறது.
- `NodeList`: தொடர்ச்சியான துணை-முனை வரம்பு; `list_slice` மற்றும் `list_iter` தொகையீடு தேவையில்லை.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify`, மற்றும் `Generic`.

### கோட்பாடுகள்

- `Expr`: நெடுநிரல் குறிப்புகள், உண்மையிலீடுகள், அளவுருக்கள், தனி/இரு-கருவியல் காரியங்கள், `IS`-குடும்பக் கருத்துச்சொற்கள், `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, மாற்றங்கள், துணைச்சொற்கள், புலத் தேர்வு, சார்பு அழைப்புகள், `CASE`, அடுக்குகள், வரி உருவாக்கிகள், துணைக் கேள்விகள், `EXISTS`, `COLLATE`, `AT TIME ZONE`, மற்றும் `DEFAULT`.
- `TypeName`: தகுதிப்படுத்தப்பட்ட பெயர்கள், வகை திருத்திகள், அடுக்கு அளவுகள், மற்றும் புரிவிக்கப்பட்ட `SqlType`.

### பிழை நோயறிவு

- `Error`: வகை, செய்தி, வரி, நெடுநிரல், மற்றும் எண்ம இடப்பெயர்; `sqlstate` `42601`, `54001`, அல்லது `22025`-ஐ திருப்பித் தரும்; `to_pg_diag` ஆன்லைன் நிலையை உள்ளடக்கியுள்ளது.
- குறுக்கு ஆழம் `ParseOpt::max_depth`-ஐ (இயல்நிலை 192; பூஜ்ஜிய மதிப்பு இயல்நிலையை மீட்டெடுக்கும்) தாண்டினால், `stack depth limit exceeded` திருப்பித் தரப்படும்.

## பின்னடைவுத் தடுப்பீடு

ஒருங்குலக்கல் சோதனைகள் `tool/pg_manifest.json`-இலிருந்து அனைத்து Tier-1 தொகுப்புகளையும் பதிவேற்றி, `pg/src/test/regress/sql`-ல் உள்ள ஒவ்வொரு கூட்டலையும் தனித்தனியாக பகுப்பாய்வு செய்கின்றன.

`expected`-இல் பிழைகளாக குறிக்கப்பட்ட எதிர்மறை எடுத்துக்காட்டுகள் மற்றும் சேவையகத்திற்கு எப்போதும் அனுப்பப்படாத fixture துண்டுகள்—உதாரணமாக psql மாறிலி விரிவாக்கங்கள் (`:name`) மற்றும் `\p`/`\r` வினவல்-புல்லகூடல் ஆணையங்கள்—மட்டுமே தவிர்க்கப்படும்; எஞ்சியுள்ள அனைத்து Tier-1 கூட்டல்களும் பிழைகள் இல்லாமல் பகுப்பாய்வு செய்யப்பட வேண்டும்.
