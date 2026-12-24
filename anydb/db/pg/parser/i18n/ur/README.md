# anydb_parser

PostgreSQL 19 SQL فرنٹ اینڈ: سنگل پاس DFA لیکس، فلیٹ `AstArena` اور ریکرسیو ڈیسینٹ پارسر۔

کوریج کیری، DML، DDL، اجازتیں، ٹرانزیکشنز، ڈائیگنوسٹک اسٹیٹمنٹس، ملٹی آرگن ایکسٹینشنز اور لاجیکل ریپلیکیشن کمانڈز؛ `i8` سے `u128` تک کے توسیعی صحیح اعداد کی اقسام اور `$n` / `:name` پیرامیٹرز کی حمایت۔

شناخت کنندگان اور لیٹرز براہِ راست سورس کوڈ سے مستعار؛ کلیدی الفاظ کو کمپائل ٹائم `phf` ٹیبل کے ذریعے درجہ بند کیا جاتا ہے۔ اسٹیٹمنٹ، ایکسپریشن اور کلوز نوڈز ایک مسلسل نوڈ پول میں رہتے ہیں، جنہیں `StmtId`، `ExprAstId` اور `NodeList` کے ذریعے ایڈریس کیا جاتا ہے؛ کسی بھی نوڈ کو `Box` یا نیسٹڈ `Vec` الاٹ نہیں کیا جاتا۔

## استعمال

کیری کو پارس کریں اور CTE اور سیٹ آپریشنز کی جانچ کریں:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // ایک ری کر ایو CTE پارس کریں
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

DML کو پارس کریں اور تصادم کے انتظام اور `RETURNING` کی جانچ کریں:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // کثیر سطری VALUES، ON CONFLICT اور RETURNING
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

صرف ایکسپریشن پارس کرتے وقت `parse_expression` استعمال کریں:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // توسیعی اقسام اور نامزد پیرامیٹرز
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## اسٹیٹمنٹ کوریج

کواریریجز اور ڈیٹا مینیپیولیشن:

- `SELECT`: `WITH [RECURSIVE]`، سیٹ آپریشنز، گروپ سیٹس، ونڈوز، `ORDER BY`/`LIMIT`/`FETCH`، رَو لاکنگ، `FROM` فنکشنز، `WITH ORDINALITY` اور `ROWS FROM`۔
- ویکٹر آپریٹرز `<->`، `<=>`، `<#>`، `<+>` کو عمومی آپریٹر پریسیڈنس کے مطابق پارس کیا جاتا ہے؛ یہ ٹارگٹ کالمز، `WHERE` اور `ORDER BY` میں ظاہر ہو سکتے ہیں۔
- `INSERT`: کثیر قطاری `VALUES`، `INSERT ... SELECT`، `DEFAULT VALUES`، `OVERRIDING`، `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`، `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`، `RETURNING [WITH (OLD AS ..., NEW AS ...)]`۔
- PG 19 `DO SELECT` سینٹیکل گیٹنگ: `RETURNING` کی کمی، عدالت کے اہداف کی کمی، یا `RETURNING WITH` مستعار نام میں تصادم — ان تمام صورتوں میں پارسنگ کے مرحلے پر `42601` واپس آتی ہے؛ جب صرف ایک جانب دوبارہ لکھی جائے، تو دوسری جانب کے طے شدہ `old`/`new` سے ٹکرنے والا واضح مستعار نام بھی خطا پیدا کرتا ہے۔
- `UPDATE`: `SET` assignment، `FROM`، `WHERE CURRENT OF`، `RETURNING`۔
- `DELETE`: `USING`، `WHERE CURRENT OF`، `RETURNING`۔
- `MERGE`: `WHEN MATCHED`، `WHEN NOT MATCHED [BY SOURCE]`، join ذریعہ، `RETURNING`۔
- `COPY`: `FROM`/`TO`، `STDIN`/`STDOUT`/راستہ/`PROGRAM`، کویری ڈیٹا ماخذ، اور تمام اختیارات کی شکلیں۔

DDL اور اختیارات:

- `CREATE/ALTER/DROP ORG`، `USE ORG`، اور `SET`/`SHOW`/`RESET` کے ذریعے مقرر شدہ سیشن پیرامیٹرز (مثلاً `org`)۔
- `CREATE/ALTER/DROP DATABASE`، `SCHEMA`، `TABLE`، `INDEX`، `VIEW`، `MATERIALIZED VIEW`، `SEQUENCE`، `TYPE`، `DOMAIN`، `ROLE`، `USER`۔
- کالمی پابندیاں، جدولی پابندیاں، پرائم/فورین کلیدیں، `CHECK`، `DEFAULT`، `STORED`/`VIRTUAL` کے ساتھ `GENERATED ... AS (...)`، `UNIQUE NULLS [NOT] DISTINCT`، اور شناخت کالم۔
- `UNIQUE`، `CONCURRENTLY`، `INCLUDE` کے ساتھ `INDEX`، جزوی انڈیکس، اور رسائی طریقے (جن میں `hnsw`/`ivfflat` کے `vector_l2_ops`، `vector_cosine_ops` اور `vector_ip_ops` آپریٹر کلاسز شامل ہیں)۔
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`، `FOR TABLE` (کالم فہرست اور `WHERE`)، `FOR TABLES IN SCHEMA`۔
- `CREATE/ALTER/DROP SUBSCRIPTION`: کنکشن اسٹرنگ، اشاعت فہرست، `REFRESH`، `ENABLE`/`DISABLE`، اور اختیارات۔
- `GRANT`/`REVOKE`، `TRUNCATE`، `COMMENT ON`، `LISTEN`/`NOTIFY`۔
- Row-level security: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`، `CREATE/ALTER/DROP POLICY`۔
- `CREATE/DROP TRIGGER`، `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`۔

کنٹرول اور تشخیص:

- `BEGIN`/`START TRANSACTION`، `COMMIT`، `ROLLBACK`، `SAVEPOINT`، `RELEASE`، `ROLLBACK TO`۔
- `PREPARE`/`EXECUTE`/`DEALLOCATE`، `SET`/`SHOW`/`RESET`۔
- `ANALYZE`، `BUFFERS`، `VERBOSE`، `COSTS`، `SETTINGS`، `WAL`، `TIMING`، `SUMMARY`، `MEMORY`، `SERIALIZE [TEXT|BINARY]`، `TIKV` اور `FORMAT` اختیارات کے ساتھ `EXPLAIN`، نیز `DO $$ ... $$`۔
- عملی اسٹیٹمنٹس: `VACUUM`، `ANALYZE`/`ANALYSE`، `CALL`، `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`، `UNLISTEN`، `DISCARD`۔

جو PostgreSQL اسٹیٹمنٹس الگ ماڈل نہیں کیے گئے (مثلاً `REINDEX`)، قوسوں کی مطابقت کی جانچ کے بعد، اپنے کلیدی لفظ اور دائرۂ کار کے ساتھ `Stmt::Generic` کے طور برقرار رہتے ہیں؛ نامعلوم لفظ یا عدد سے شروع ہونے والے نامعتبر اسٹیٹمنٹس کو خطا کے طور مسترد کیا جاتا ہے۔

walsender ٹیکسٹ ریپلیکیشن پروٹوکول ایک مخصوص انٹری پوائنٹ کے ذریعے پارس ہوتا ہے، جو SQL لیکسیکل اینالائزر کو نظرانداز کرتا ہے اور `IDENTIFY_SYSTEM`، `TIMELINE_HISTORY`، `CREATE_REPLICATION_SLOT`، `DROP_REPLICATION_SLOT` اور `START_REPLICATION` کو احاطہ کرتا ہے۔

## انٹرفیسز

### انٹری پوائنٹس

- `parse`: `;` سے الگ متعدد اسٹیٹمنٹس کو پارس کرتا ہے، ایک `Parsed` واپس کرتا ہے (جس میں ایک `AstArena` اور ٹاپ لیول `StmtId` فہرست شامل ہے)۔
- `parse_with`: `ParseOpt` کے مطابق متعدد اسٹیٹمنٹس کو پارس کرتا ہے؛ ریکارسیو گہرائی کی حد کم کی جا سکتی ہے۔
- `parse_expression`: ایک واحد ایکسپریشن کو پارس کرتا ہے، arena کے ساتھ ایک `ExprAstId` واپس کرتا ہے۔
- `parse_expression_with`: `ParseOpt` کے مطابق ایک واحد ایکسپریشن کو پارس کرتا ہے۔
- `parse_replication_cmd`: walsender ریپلیکیشن کمانڈز کو پارس کرتا ہے، ایک `ReplicationCmd` واپس کرتا ہے۔
- `Lexer`: ایک ایک کر کے `Token` آؤٹ پٹ کرتا ہے۔
- `lookup`: کمپائل ٹائم کی ورڈ ٹیبل سے پوچھتا ہے۔

### نونڈ پولز

- `AstArena`: واحد نوڈ پول اور ذیلی نوڈ لنک پول؛ `push`، `push_expr`، `push_stmt`، `push_list` طریقے فراہم کرتا ہے۔
- `StmtId`، `ExprAstId`، `NodeId`: `u32` انڈیکس ہینڈلز؛ `Span` بائٹ رینج ریکارڈ کرتا ہے۔
- `NodeList`: مسلسل ذیلی نوڈ رینج؛ `list_slice` اور `list_iter` کو میموری الائیمنٹ کی ضرورت نہیں۔
- `Stmt` : `Select`، `Insert`، `Update`، `Delete`، `Merge`، `Copy`، `Create`، `Alter`، `Drop`، `Grant`، `Truncate`، `Comment`، `Transaction`، `Prepare`، `Execute`، `Deallocate`، `Set`، `Show`، `Reset`، `Explain`، `Do`، `UseOrg`، `Vacuum`، `Analyze`، `Call`، `RefreshMaterializedView`، `Unlisten`، `Discard`، `Listen`، `Notify` اور `Generic`۔

### اظہارات

- `Expr` : کالم ریفرنس، لٹیرل، پیرامیٹر، یونیری/بائنری آپریٹرز، `IS` فیملی پریڈیکیٹس، `BETWEEN`، `IN`، `LIKE`، `SIMILAR TO`، `OVERLAPS`، ٹائپ کانورژن، انڈیکس، فیلڈ سلیکشن، فنکشن کال، `CASE`، اری، رو کنسٹریکٹر، سب کوری، `EXISTS`، `COLLATE`، `AT TIME ZONE` اور `DEFAULT`۔
- `TypeName` : مکمل نام، ٹائپ موڈیفائر، اری ڈائیمینشنز اور پارس شدہ `SqlType`۔

### تشخیص

- `Error` : کٹیگوری، میسج، لائن نمبر، کالم نمبر اور بائٹ آفسیٹ؛ `sqlstate` `42601`، `54001` یا `22025` واپس کرتا ہے؛ `to_pg_diag` میں پوزیشن کی معلومات شامل ہیں۔
- اگر نیسٹنگ ڈیپتھ `ParseOpt::max_depth` (ڈیفالٹ ویلیو 192؛ صفر ڈیفالٹ کو بحال کرتا ہے) سے تجاوز کرے، تو `stack depth limit exceeded` واپس کیا جاتا ہے۔

## ریگریشن گیٹنگ

انٹیگریشن ٹیسٹس `tool/pg_manifest.json` سے تمام فرسٹ لیول ٹیسٹ سوٹس لوڈ کرتے ہیں، اور `pg/src/test/regress/sql` میں ہر بیان کو الگ سے پارس کرتے ہیں۔

صرف وہ نیگیٹو ایکزیمپلز چھوڑے جاتے ہیں جو `expected` میں غلطی کے طور پر نشان زد ہیں، اور وہ فیچر ٹکڑے جو کبھی سرور تک نہیں بھیجے جاتے (جیسے psql ویریئبل ایکسپینشن (`:name`) اور `\p`/`\r` کویری بافر کمانڈز)؛ باقی تمام فرسٹ لیول بیانات پارس ہو کر گزرنے لازمی ہیں، صفر ناکامیاں۔
