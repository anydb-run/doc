# anydb_parser

PostgreSQL 19 SQL فرنٹ اینڈ: ایک بار اسکین کرنے والا DFA لیکسیئر، فلیٹ `AstArena` اور ریکرسیو ڈیسینٹ پارسر۔

کوئریز، DML، DDL، اجازتیں، ٹرانزیکشنز، تشخیصی اسٹیٹمنٹس، ملٹی ٹیننٹ ایکسٹینشنز اور لاجیکل ریپلیکیشن کمانڈز کی کوریج، نیز `i8`..`u128` توسیعی صحیح اعداد کی اقسام، `$n` اور `:name` پیرامیٹرز فراہم کرتا ہے۔

شناخت کنندگان اور لیٹرز براہِ راست سورس کوڈ سے لیے جاتے ہیں، جبکہ کلیدی الفاظ کو کمپائل ٹائم `phf` جدول کے ذریعے درجہ بند کیا جاتا ہے؛ اسٹیٹمنٹس، ایکسپریشنز اور کلوزز کے نوڈز مسلسل نوڈ پول میں محفوظ کیے جاتے ہیں اور `StmtId`، `ExprAstId` اور `NodeList` کے ذریعے ان کا پتہ لگایا جاتا ہے، جبکہ کسی بھی نوڈ کے لیے `Box` یا نیسٹڈ `Vec` تخلیق نہیں ہوتا۔

## استعمال

کوئری کو پارس کریں اور CTE اور سیٹ آپریشنز کی جانچ کریں:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // ریکرسیو CTE کو پارس کریں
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

صرف ایکسپریشنز پارس کرتے وقت `parse_expression` استعمال کریں:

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

## اسٹیٹمنٹس کی کوریج

کوئریز اور ڈیٹا آپریشنز:

- `SELECT`: `WITH [RECURSIVE]`، سیٹ آپریشنز، گروپ سیٹس، ونڈوز، `ORDER BY`/`LIMIT`/`FETCH`، رولاک، `FROM` فنکشنز، `WITH ORDINALITY` اور `ROWS FROM`۔
- ویکٹر آپریٹرز `<->`، `<=>`، `<#>` اور `<+>` کو عمومی آپریٹر پرائیوریٹی کے مطابق پارس کیا جاتا ہے اور انہیں ٹارگٹ کالمز، `WHERE` اور `ORDER BY` میں استعمال کیا جا سکتا ہے۔
- `INSERT`: کثیر سطری `VALUES`، `INSERT ... SELECT`، `DEFAULT VALUES`، `OVERRIDING`، `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`، `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`، `RETURNING [WITH (OLD AS ..., NEW AS ...)]`۔
- PG 19 کے `DO SELECT` سنٹیکس کی جانچ: `RETURNING` کی عدم موجودگی، فیصلہ کن ٹارگٹ کی عدم موجودگی یا `RETURNING WITH` کے الیاس سے تصادم ہونے پر پارسنگ مرحلے میں `42601` واپس کیا جاتا ہے؛ صرف ایک جانب کو تبدیل کرنے کی صورت میں بھی، صریح الیاس اور دوسری جانب کے ڈیفالٹ `old`/`new` کے درمیان نامی تصادم پر اسی طرح ایرر آتا ہے۔
- `UPDATE`: `SET` اسیائنمنٹس، `FROM`، `WHERE CURRENT OF`، `RETURNING`۔
- `DELETE`: `USING`، `WHERE CURRENT OF`، `RETURNING`۔
- `MERGE`: `WHEN MATCHED`، `WHEN NOT MATCHED [BY SOURCE]`، جوائن سورس، `RETURNING`۔
- `COPY`: `FROM`/`TO`، `STDIN`/`STDOUT`/پاتھ/`PROGRAM`، کوئری سورس اور تمام آپشنز کی شکلیں۔

DDL اور اجازتیں:

- `CREATE/ALTER/DROP TENANT`، `USE TENANT`، نیز `SET`/`SHOW`/`RESET` کے تحت `tenant` جیسے سیشن پیرامیٹرز۔
- `CREATE/ALTER/DROP DATABASE`، `SCHEMA`، `TABLE`، `INDEX`، `VIEW`، `MATERIALIZED VIEW`، `SEQUENCE`، `TYPE`، `DOMAIN`، `ROLE`، `USER`۔
- کالم کنسٹرینٹس، ٹیبل کنسٹرینٹس، پرائمری اور فارن کییز، `CHECK`، `DEFAULT`، `GENERATED ... AS (...)` کے `STORED`/`VIRTUAL`، `UNIQUE NULLS [NOT] DISTINCT` اور آئیڈینٹٹی کالمز۔
- `INDEX` کے `UNIQUE`، `CONCURRENTLY`، `INCLUDE`، جزوی انڈیکسز اور ایکسیس میٹھڈز، جن میں `hnsw`/`ivfflat` کے `vector_l2_ops`، `vector_cosine_ops` اور `vector_ip_ops` آپریٹر کلاسز شامل ہیں۔
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`، `FOR TABLE` (کالمز کی فہرست اور `WHERE`)، `FOR TABLES IN SCHEMA`۔
- `CREATE/ALTER/DROP SUBSCRIPTION`: کنیکشن اسٹرنگز، پبلیکیشنز کی فہرست، `REFRESH`، `ENABLE`/`DISABLE` اور آپشنز۔
- `GRANT`/`REVOKE`، `TRUNCATE`، `COMMENT ON`، `LISTEN`/`NOTIFY`۔
- رول لیول سیکیورٹی: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`، `CREATE/ALTER/DROP POLICY`۔
- `CREATE/DROP TRIGGER`، `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`۔

کنٹرول اور تشخیص:

- `BEGIN`/`START TRANSACTION`، `COMMIT`، `ROLLBACK`، `SAVEPOINT`، `RELEASE`، `ROLLBACK TO`۔
- `PREPARE`/`EXECUTE`/`DEALLOCATE`، `SET`/`SHOW`/`RESET`۔
- `EXPLAIN` کے `ANALYZE`، `BUFFERS`، `VERBOSE`، `COSTS`، `SETTINGS`، `WAL`، `TIMING`، `SUMMARY`، `MEMORY`، `SERIALIZE [TEXT|BINARY]`، `TIKV` اور `FORMAT` آپشنز، نیز `DO $$ ... $$`۔
- ساختیاتی ٹول اسٹیٹمنٹس: `VACUUM`، `ANALYZE`/`ANALYSE`، `CALL`، `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`، `UNLISTEN`، `DISCARD`۔

جنہیں الگ الگ ماڈل نہیں بنایا گیا PostgreSQL اسٹیٹمنٹس (جیسے `REINDEX`)، قوسوں کی جوڑی کی جانچ پاس ہونے کے بعد `Stmt::Generic` کے طور پر کلیدی الفاظ اور رینج محفوظ رکھتے ہیں؛ نامعلوم الفاظ یا اعداد سے شروع ہونے والے غیر قانونی اسٹیٹمنٹس براہِ راست خطا دیتے ہیں۔

walsender کے نقلی ٹیکسٹ پروٹوکول کو ایک الگ انٹری پوائنٹ سے تحلیل کیا جاتا ہے، SQL لیکسیئر سے نہیں گزرتا، اور `IDENTIFY_SYSTEM`، `TIMELINE_HISTORY`، `CREATE_REPLICATION_SLOT`، `DROP_REPLICATION_SLOT` اور `START_REPLICATION` کو کور کرتا ہے۔

## انٹرفیس

### انٹری پوائنٹ

- `parse`：`;` سے جدا متعدد اسٹیٹمنٹس تحلیل کرتا ہے، `Parsed` (`AstArena` اور ٹاپ لیول `StmtId` کی فہرست) واپس کرتا ہے۔
- `parse_with`：`ParseOpt` کے مطابق متعدد اسٹیٹمنٹس تحلیل کرتا ہے، ریکورشن کی زیادہ سے زیادہ گہرائی کم کی جا سکتی ہے۔
- `parse_expression`：ایک اظہار تحلیل کرتا ہے، arena اور `ExprAstId` واپس کرتا ہے۔
- `parse_expression_with`：`ParseOpt` کے مطابق ایک اظہار تحلیل کرتا ہے۔
- `parse_replication_cmd`：ایک walsender نقلی کمانڈ تحلیل کرتا ہے، `ReplicationCmd` واپس کرتا ہے۔
- `Lexer`：ایک ایک کر کے `Token` پیدا کرتا ہے۔
- `lookup`：کمپائل ٹائم کلیدی الفاظ کی جدول میں تلاش کرتا ہے۔

### نوڈ پول

- `AstArena`：ایک واحد نوڈ پول اور بچے نوڈ لنک پول؛ `push`، `push_expr`، `push_stmt`، `push_list`۔
- `StmtId`، `ExprAstId`، `NodeId`：`u32` انڈیکس ہینڈلز؛ `Span` بائٹ رینج ریکارڈ کرتا ہے۔
- `NodeList`：مسلسل بچے نوڈ رینج، `list_slice` اور `list_iter` کو کوئی تخصیص درکار نہیں۔
- `Stmt`：`Select`، `Insert`، `Update`، `Delete`، `Merge`، `Copy`، `Create`، `Alter`، `Drop`، `Grant`، `Truncate`، `Comment`، `Transaction`، `Prepare`، `Execute`، `Deallocate`، `Set`، `Show`، `Reset`، `Explain`، `Do`، `UseTenant`، `Vacuum`، `Analyze`، `Call`، `RefreshMaterializedView`، `Unlisten`، `Discard`، `Listen`، `Notify` اور `Generic`۔

### اظہارات

- `Expr`：کالم حوالہ، لیٹرل، پیرامیٹر، یونری/بائینری آپریشنز، `IS` سیریز کے پریڈیکیٹس، `BETWEEN`، `IN`، `LIKE`، `SIMILAR TO`، `OVERLAPS`، کاسٹ، انڈیکس، فیلڈ انتخاب، فنکشن کال، `CASE`، ایرے، رو کنسٹرکشن، سب کویری، `EXISTS`، `COLLATE`، `AT TIME ZONE`، `DEFAULT`۔
- `TypeName`：قید شدہ نام، ٹائپ ماڈیفائر، ایرے ڈائمنشنز اور تحلیل شدہ `SqlType`۔

### تشخیص

- `Error`：کیٹیگری، پیغام، قطار، کالم اور بائٹ آف سیٹ؛ `sqlstate` `42601`، `54001` یا `22025` واپس کرتا ہے، `to_pg_diag` آن لائن پوزیشن بھی شامل کرتا ہے۔
- نیسٹنگ گہرائی `ParseOpt::max_depth` (ڈیفالٹ 192، صفر پر ڈیفالٹ بحال) سے تجاوز کرے تو `stack depth limit exceeded` واپس کرتا ہے۔

## ریگریشن گیس

انٹیگریشن ٹیسٹ `tool/pg_manifest.json` میں تمام Tier-1 سویٹس پڑھتا ہے، `pg/src/test/regress/sql` کے اسٹیٹمنٹس کو ایک ایک کر کے تحلیل کرتا ہے۔

صرف `expected` میں خطا کے طور پر نشان زد منفی مثالیں، اور psql ویری ایبل ایکسپینژن (`:name`)، `\p`/`\r` کویری بفر جیسے سرور پر نہیں بھیجے جانے والے فریچر ٹکڑے چھوڑے جاتے ہیں؛ باقی تمام Tier-1 اسٹیٹمنٹس میں صفر تحلیل ناکامیاں۔
