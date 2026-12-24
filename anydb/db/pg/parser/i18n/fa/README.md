# anydb_parser

بخش پیشین SQL برای PostgreSQL 19: واژه‌پرداز DFA یک‌گذر، `AstArena` تخت و تحلیل‌گر نزولی بازگشتی.

پوشش کوئری‌ها، DML، DDL، مجوزها، تراکنش‌ها، دستورات تشخیصی، افزونه‌های چندسازمانی و دستورات بازنسخه‌سازی منطقی؛ پشتیبانی از انواع عدد صحیح گسترده از `i8` تا `u128` و پارامترهای `$n` / `:name`.

شناسه‌ها و مقادیر ثابت مستقیماً از کد منبع وام گرفته می‌شوند؛ کلیدواژه‌ها از طریق جدول `phf` زمان کامپایل طبقه‌بندی می‌شوند. گره‌های دستور، عبارت و بند در یک استخر گره پیوسته قرار دارند و از طریق `StmtId`، `ExprAstId` و `NodeList` آدرس‌دهی می‌شوند؛ هیچ گره‌ای جداگانه `Box` یا `Vec` تو در تو تخصیص نمی‌دهد.

## کاربرد

تحلیل کوئری و بررسی CTE و عملیات مجموعه‌ای:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // تحلیل CTE بازگشتی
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

تحلیل DML و بررسی نحوه مدیریت تعارض و `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES چندسطری، ON CONFLICT و RETURNING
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

هنگام تحلیل صرفاً یک عبارت، از `parse_expression` استفاده کنید:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // انواع گسترده و پارامترهای نام‌گذاری‌شده
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## پوشش دستورات

کوئری‌ها و عملیات داده:

- `SELECT`: `WITH [RECURSIVE]`، عملیات مجموعه‌ای، مجموعه‌های گروه‌بندی، پنجره‌ها، `ORDER BY`/`LIMIT`/`FETCH`، قفل‌گذاری سطر، تابع `FROM`، `WITH ORDINALITY` و `ROWS FROM`.
- عملگرهای برداری `<->`، `<=>`، `<#>` و `<+>` بر اساس اولویت عمومی عملگرها تحلیل می‌شوند و می‌توانند در ستون‌های هدف، `WHERE` و `ORDER BY` ظاهر شوند.
- `INSERT`: `VALUES` چندسطری، `INSERT ... SELECT`، `DEFAULT VALUES`، `OVERRIDING`، `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`، `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`، `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- درگاه‌سازی دستوری `DO SELECT` در PG 19: فقدان `RETURNING`، فقدان هدف داوری، یا تعارض نام مستعار در `RETURNING WITH`، همگی در مرحله تحلیل `42601` را برمی‌گردانند؛ هنگام بازنویسی تنها یک طرف، نام مستعار صریحی که با مقادیر پیش‌فرض `old`/`new` طرف دیگر تعارض داشته باشد نیز خطا را برمی‌انگیزد.
- `UPDATE`: تخصیص مقدار با `SET`، `FROM`، `WHERE CURRENT OF`، `RETURNING`.
- `DELETE`: `USING`، `WHERE CURRENT OF`، `RETURNING`.
- `MERGE`: `WHEN MATCHED`، `WHEN NOT MATCHED [BY SOURCE]`، اتصال منبع، `RETURNING`.
- `COPY`: `FROM`/`TO`، `STDIN`/`STDOUT`/مسیر/`PROGRAM`، منبع داده کوئری و تمامی قالب‌های گزینه.

DDL و مجوزها:

- `CREATE/ALTER/DROP ORG`، `USE ORG` و پارامترهای جلسه‌ای که از طریق `SET`/`SHOW`/`RESET` تنظیم می‌شوند (مانند `org`).
- `CREATE/ALTER/DROP DATABASE`، `SCHEMA`، `TABLE`، `INDEX`، `VIEW`، `MATERIALIZED VIEW`، `SEQUENCE`، `TYPE`، `DOMAIN`، `ROLE`، `USER`.
- محدودیت‌های ستون، محدودیت‌های جدول، کلید اصلی/خارجی، `CHECK`، `DEFAULT`، `GENERATED ... AS (...)` همراه با `STORED`/`VIRTUAL`، `UNIQUE NULLS [NOT] DISTINCT` و ستون‌های شناسه.
- `INDEX` همراه با `UNIQUE`، `CONCURRENTLY` و `INCLUDE`، شاخص‌های جزئی و روش‌های دسترسی (شامل کلاس‌های عملگر `vector_l2_ops`، `vector_cosine_ops` و `vector_ip_ops` برای `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`، `FOR TABLE` (فهرست ستون‌ها و `WHERE`)، `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`：رشته اتصال، فهرست انتشارات، `REFRESH`، `ENABLE`/`DISABLE` و گزینه‌ها.
- `GRANT`/`REVOKE`، `TRUNCATE`، `COMMENT ON`، `LISTEN`/`NOTIFY`.
- امنیت سطح سطر: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`، `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`، `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

کنترل و عیب‌یابی:

- `BEGIN`/`START TRANSACTION`، `COMMIT`، `ROLLBACK`، `SAVEPOINT`، `RELEASE`، `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`، `SET`/`SHOW`/`RESET`.
- `EXPLAIN` با گزینه‌های `ANALYZE`، `BUFFERS`، `VERBOSE`، `COSTS`، `SETTINGS`، `WAL`، `TIMING`، `SUMMARY`، `MEMORY`، `SERIALIZE [TEXT|BINARY]`، `TIKV` و `FORMAT`، همچنین `DO $$ ... $$`.
- دستورات کاربردی：`VACUUM`، `ANALYZE`/`ANALYSE`، `CALL`، `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`، `UNLISTEN` و `DISCARD`.

دستورات PostgreSQL که به‌طور جداگانه مدل‌سازی نشده‌اند (مانند `REINDEX`)، پس از عبور از اعتبارسنجی تطابق پرانتز، با کلیدواژه و محدوده‌شان به‌عنوان `Stmt::Generic` نگهداری می‌شوند؛ دستورات نادرستی که با یک کلمه یا عدد ناشناخته آغاز می‌شوند، به‌عنوان خطا رد خواهند شد.

پروتکل کپی متنی walsender از طریق یک نقطه ورودی اختصاصی تجزیه می‌شود؛ این نقطه ورودی تحلیلگر واژگانی SQL را دور می‌زند و `IDENTIFY_SYSTEM`، `TIMELINE_HISTORY`، `CREATE_REPLICATION_SLOT`، `DROP_REPLICATION_SLOT` و `START_REPLICATION` را در بر می‌گیرد.

## رابط‌ها

### نقطه ورودی

- `parse`：چندین دستور را که با `;` از هم جدا شده‌اند تجزیه می‌کند و یک `Parsed` (شامل یک `AstArena` و فهرست `StmtId` در سطح بالا) برمی‌گرداند.
- `parse_with`：چندین دستور را بر اساس `ParseOpt` تجزیه می‌کند؛ می‌تواند محدودیت عمق بازگشتی را کاهش دهد.
- `parse_expression`：یک عبارت را تجزیه می‌کند و یک arena و یک `ExprAstId` برمی‌گرداند.
- `parse_expression_with`：یک عبارت را بر اساس `ParseOpt` تجزیه می‌کند.
- `parse_replication_cmd`：دستورهای کپی walsender را تجزیه می‌کند و یک `ReplicationCmd` برمی‌گرداند.
- `Lexer`：`Token`ها را یکی‌یکی تولید می‌کند.
- `lookup`: جدول کلیدواژه‌های زمان کامپایل را جست‌وجو می‌کند.

### مخزن گره‌ها

- `AstArena`：مخزن گره‌ای واحد و مخزن پیوندهای زیرگره‌ها؛ روش‌های `push`، `push_expr`، `push_stmt` و `push_list` را فراهم می‌کند.
- `StmtId`، `ExprAstId` و `NodeId`：مقبض‌های شاخص `u32`؛ `Span` محدوده بایت‌ها را ثبت می‌کند.
- `NodeList`：محدوده پیوسته از زیرگره‌ها؛ `list_slice` و `list_iter` نیازی به تخصیص حافظه ندارند.
- `Stmt`: `Select`، `Insert`، `Update`، `Delete`، `Merge`، `Copy`، `Create`، `Alter`، `Drop`، `Grant`، `Truncate`، `Comment`، `Transaction`، `Prepare`، `Execute`، `Deallocate`، `Set`، `Show`، `Reset`، `Explain`، `Do`، `UseOrg`، `Vacuum`، `Analyze`، `Call`، `RefreshMaterializedView`، `Unlisten`، `Discard`، `Listen`، `Notify` و `Generic`.

### عبارات

- `Expr`: ارجاع به ستون، مقدار ثابت، پارامتر، عمل‌های یگانه/دوتایی، محموله‌های خانوادهٔ `IS`، `BETWEEN`، `IN`، `LIKE`، `SIMILAR TO`، `OVERLAPS`، تبدیل نوع، نمایه‌گذاری، انتخاب فیلد، فراخوانی تابع، `CASE`، آرایه، سازندهٔ ردیف، زیرپرسش، `EXISTS`، `COLLATE`، `AT TIME ZONE` و `DEFAULT`.
- `TypeName`: نام با پیشوند، اصلاح‌کنندهٔ نوع، ابعاد آرایه و `SqlType` پس از تحلیل.

### تشخیص خطا

- `Error`: دسته، پیام، شمارهٔ سطر، شمارهٔ ستون و جابه‌جایی بایت؛ `sqlstate` مقدار `42601`، `54001` یا `22025` را برمی‌گرداند؛ `to_pg_diag` اطلاعات موقعیت را دربر می‌گیرد.
- اگر عمق تو در تویی از `ParseOpt::max_depth` (مقدار پیش‌فرض 192؛ مقدار صفر، مقدار پیش‌فرض را بازیابی می‌کند) فراتر برود، `stack depth limit exceeded` برمی‌گردد.

## دروازهٔ بازگشتی

آزمون‌های یکپارچه، تمامی مجموعه‌آزمون‌های سطح اول را از `tool/pg_manifest.json` بارگذاری می‌کنند و تک‌تک عبارات موجود در `pg/src/test/regress/sql` را تحلیل می‌کنند.

تنها نمونه‌های منفی که در `expected` به‌عنوان خطا علامت‌گذاری شده‌اند و تکه‌های fixture که هرگز به سرور ارسال نمی‌شوند (مانند گسترش متغیرهای psql (`:name`) و دستورات بافر پرسش `\p`/`\r`) را رد می‌کند؛ سایر عبارات سطح اول باید همگی بدون خطا تحلیل شوند (صفر شکست).
