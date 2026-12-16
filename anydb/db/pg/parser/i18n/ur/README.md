# anydb_parser

PostgreSQL 19 SQL فرنٹ اینڈ: سنگل پاس DFA لییکسر، فلیٹ `AstArena`، اور ری کر ایو ڈیسینٹ پارسر۔

کوریج: کواریریجز، DML، DDL، پرائیویلجز، ٹرانزیکشنز، ڈایاگنوسٹک اسٹیٹمنٹس، ملٹی آرگ ایکسٹینشنز، اور لوگکل ریپلیکیشن کمانڈز، ساتھ میں `i8` سے `u128` تک ایکسٹینڈڈ انٹیجر ٹائپس اور `$n` / `:name` پیرامیٹرز۔

آئیڈینٹیفائر اور لیٹیرلز براہِ راست سورس سے برہو کیے جاتے ہیں؛ کیز ورڈز کمپائل ٹائم `phf` ٹیبل کے ذریعے درجہ بناتے ہیں۔ اسٹیٹمنٹ، ایکسپریشن، اور کلاس نوڈز ایک کونٹینی گس نود پول میں مقیم ہیں جو `StmtId`، `ExprAstId`، اور `NodeList` کے ذریعے پتوں سے نشاندہی کیے جاتے ہیں؛ کوئی بھی انفرادی نود `Box` یا ناسٹڈ `Vec` الگیٹ نہیں کرتا۔

## استعمال

ایک کواریری پارس کریں اور CTEs اور سیٹ آپریشنز کا جائزہ لیں:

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

DML پارس کریں اور کنفلیکٹ ہینڈلنگ اور `RETURNING` کا جائزہ لیں:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // ملٹی رو VALUES، ON CONFLICT، اور RETURNING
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

صرف ایکسپریشنز پارس کرنے پر `parse_expression` استعمال کریں:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // ایکسٹینڈڈ ٹائپس اور نام شدہ پیرامیٹرز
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

- `SELECT`: `WITH [RECURSIVE]`، سیٹ آپریشنز، گروپنگ سیٹس، ونڈوز، `ORDER BY`/`LIMIT`/`FETCH`، رو لاکنگ، `FROM` فنکشنز، `WITH ORDINALITY`، اور `ROWS FROM`۔
- ویکٹر آپریٹرز `<->`، `<=>`، `<#>`، `<+>` جنرک آپریٹر پری سیڈنس کے ساتھ پارس کیے جاتے ہیں اور ٹارگٹ کالمز، `WHERE`، اور `ORDER BY` میں پیش آ سکتے ہیں۔
- `INSERT`: کثیر قطاری `VALUES`، `INSERT ... SELECT`، `DEFAULT VALUES`، `OVERRIDING`، `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`، `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`، `RETURNING [WITH (OLD AS ..., NEW AS ...)]`۔
- PG 19 `DO SELECT` syntax gating: `RETURNING` کا نہ ہونا، arbitration target کا نہ ہونا، یا `RETURNING WITH` alias میں تصادم—all parse کے وقت `42601` واپس دیتے ہیں؛ جب صرف ایک طرف rewrite کیا جائے، تو دوسرے طرف پر default `old`/`new` سے ٹکراتا explicit alias بھی error اُٹھاتا ہے۔
- `UPDATE`: `SET` assignment، `FROM`، `WHERE CURRENT OF`، `RETURNING`۔
- `DELETE`: `USING`، `WHERE CURRENT OF`، `RETURNING`۔
- `MERGE`: `WHEN MATCHED`، `WHEN NOT MATCHED [BY SOURCE]`، join ذریعہ، `RETURNING`۔
- `COPY`: `FROM`/`TO`، `STDIN`/`STDOUT`/path/`PROGRAM`، query ذریعہ، اور تمام option شکلیں۔

DDL اور اختیارات:

- `CREATE/ALTER/DROP ORG`، `USE ORG`، اور `SET`/`SHOW`/`RESET` کے ذریعے `org` جیسے session parameters۔
- `CREATE/ALTER/DROP DATABASE`، `SCHEMA`، `TABLE`، `INDEX`، `VIEW`، `MATERIALIZED VIEW`، `SEQUENCE`، `TYPE`، `DOMAIN`، `ROLE`، `USER`۔
- Column محدودیاں، table محدودیاں، primary/foreign keys، `CHECK`، `DEFAULT`، `GENERATED ... AS (...)` with `STORED`/`VIRTUAL`، `UNIQUE NULLS [NOT] DISTINCT`، اور identity columns۔
- `INDEX` with `UNIQUE`، `CONCURRENTLY`، `INCLUDE`، partial indexes، اور access methods، جن میں `vector_l2_ops`، `vector_cosine_ops`، اور `vector_ip_ops` operator classes for `hnsw`/`ivfflat` شامل ہیں۔
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`، `FOR TABLE` (column list اور `WHERE`)، `FOR TABLES IN SCHEMA`۔
- `CREATE/ALTER/DROP SUBSCRIPTION`: connection string، publication list، `REFRESH`، `ENABLE`/`DISABLE`، اور options۔
- `GRANT`/`REVOKE`، `TRUNCATE`، `COMMENT ON`، `LISTEN`/`NOTIFY`۔
- Row-level security: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`، `CREATE/ALTER/DROP POLICY`۔
- `CREATE/DROP TRIGGER`، `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`۔

کنٹرول اور تشخیص:

- `BEGIN`/`START TRANSACTION`، `COMMIT`، `ROLLBACK`، `SAVEPOINT`، `RELEASE`، `ROLLBACK TO`۔
- `PREPARE`/`EXECUTE`/`DEALLOCATE`، `SET`/`SHOW`/`RESET`۔
- `EXPLAIN` with `ANALYZE`، `BUFFERS`، `VERBOSE`، `COSTS`، `SETTINGS`، `WAL`، `TIMING`، `SUMMARY`، `MEMORY`، `SERIALIZE [TEXT|BINARY]`، `TIKV`، اور `FORMAT` options، علاوہ `DO $$ ... $$`۔
- Utility statements: `VACUUM`، `ANALYZE`/`ANALYSE`، `CALL`، `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`، `UNLISTEN`، `DISCARD`۔

انفرادی طور پر ماڈل کیے گئے نہ ہونے والے PostgreSQL بیانات (جیسے `REINDEX`) بریکٹ-میچنگ کی توثیق گزرنے کے بعد اپنے کی ورڈز اور اسکوپ کو `Stmt::Generic` کے طور پر برقرار رکھتے ہیں؛ غیر درست بیانات جو کسی نامعلوم لفظ یا نمبر سے شروع ہوں، غلطیوں کے طور پر مسترد کیے جاتے ہیں۔

walsender متن کی نقلِ نسخے کا پروٹوکول ایک مخصوص انٹری پوائنٹ کے ذریعے تجزیے سے گزرتا ہے جو SQL لیکسر کو دور کرتا ہے، اور اس میں `IDENTIFY_SYSTEM`، `TIMELINE_HISTORY`، `CREATE_REPLICATION_SLOT`، `DROP_REPLICATION_SLOT`، اور `START_REPLICATION` شامل ہیں۔

## انٹرفیسز

### انٹری پوائنٹس

- `parse`: متعدد `;` سے الگ بیانات کو تجزیہ کرتا ہے اور `Parsed` (ایک `AstArena` اور اوپری سطح کے `StmtId` کی فہرست) واپس کرتا ہے۔
- `parse_with`: متعدد بیانات کو `ParseOpt` کے مطابق تجزیہ کرتا ہے؛ ریکارشن ڈیپتھ حد کو کم کیا جا سکتا ہے۔
- `parse_expression`: ایک منفرد اظہار کو تجزیہ کرتا ہے اور ارینا اور ایک `ExprAstId` واپس کرتا ہے۔
- `parse_expression_with`: ایک منفرد اظہار کو `ParseOpt` کے مطابق تجزیہ کرتا ہے۔
- `parse_replication_cmd`: walsender نقلِ نسخے کا کمانڈ تجزیہ کرتا ہے اور `ReplicationCmd` واپس کرتا ہے۔
- `Lexer`: `Token` ایک ایک کر کے خارج کرتا ہے۔
- `lookup`: کمپائل ٹائم کی ورڈ ٹیبل سے پوچھتا ہے۔

### نونڈ پولز

- `AstArena`: ایک واحد نونڈ پول اور ذیلی-نونڈ لنک پول؛ `push`، `push_expr`، `push_stmt`، `push_list`۔
- `StmtId`، `ExprAstId`، `NodeId`: `u32` انڈیکس ہینڈلز؛ `Span` بائیٹ رینج ریکارڈ کرتا ہے۔
- `NodeList`: مسلسل ذیلی-نونڈ رینج؛ `list_slice` اور `list_iter` کی کوئی alokeیشن درکار نہیں۔
- `Stmt`: `Select`، `Insert`، `Update`، `Delete`، `Merge`، `Copy`، `Create`، `Alter`، `Drop`، `Grant`، `Truncate`، `Comment`، `Transaction`، `Prepare`، `Execute`، `Deallocate`، `Set`، `Show`، `Reset`، `Explain`، `Do`، `UseOrg`، `Vacuum`، `Analyze`، `Call`، `RefreshMaterializedView`، `Unlisten`، `Discard`، `Listen`، `Notify`، اور `Generic`۔

### اظہارات

- `Expr`: کالمان ریفرنسز، لٹیرلز، پیرامیٹرز، یونیری/بائنری آپریشنز، `IS` خاندان کے پیشِ شرطیں، `BETWEEN`، `IN`، `LIKE`، `SIMILAR TO`، `OVERLAPS`، کیسٹس، سبسکرپٹس، فیلڈ سیلکشن، فنکشن کالز، `CASE`، آرےز، رو کانسٹریکٹرز، سب کیری، `EXISTS`، `COLLATE`، `AT TIME ZONE`، اور `DEFAULT`۔
- `TypeName`: کوالیفائیڈ نام، ٹائپ موڈیفائر، آرے دیمنشنز، اور تجزیہ شدہ `SqlType`۔

### تشخیص

- `Error`: زمرہ، پیغام، لائن، کالم، اور بائیٹ آف سیٹ؛ `sqlstate` `42601`، `54001`، یا `22025` واپس کرتا ہے؛ `to_pg_diag` آن لائن پوزیشن شامل کرتا ہے۔
- اگر نیسٹنگ ڈیپتھ `ParseOpt::max_depth` (ڈیفالٹ 192؛ صفر کی قیمت ڈیفالٹ بحال کرتی ہے) سے تجاوز کر جائے، تو `stack depth limit exceeded` واپس کیا جاتا ہے۔

## رجیشن گیت

انضمامی ٹیسٹس `tool/pg_manifest.json` سے تمام ٹیر-1 سوئٹس لوڈ کرتے ہیں اور `pg/src/test/regress/sql` میں موجود ہر بیانیہ کو الگ الگ پارس کرتے ہیں۔

صرف وہ منفی مثالیں جنہیں `expected` میں غلطیوں کے طور پر نشان زد کیا گیا ہو، اور وہ فکشر فرگمنٹس جو کبھی سرور پر نہیں بھیجے جاتے—جیسے psql متغیر توسیعیات (`:name`) اور `\p`/`\r` کوری-بفر کمانڈز—کو چھوڑ دیا جاتا ہے؛ تمام باقی ٹیر-1 بیانیات کو صفر ناکامیوں کے ساتھ پارس ہونا لازمی ہے۔
