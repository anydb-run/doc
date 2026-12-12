# anydb_parser

پیش‌درآمد SQL PostgreSQL 19: واژه‌پرداز DFA با یک اسکن، `AstArena` تخت و تحلیلگر نزولی بازگشتی.

پوشش کوئری‌ها، DML، DDL، مجوزها، تراکنش‌ها، دستورات تشخیصی، افزونه‌های چندمستأجری و دستورات بازتولید منطقی؛ همچنین انواع عددی افزوده‌شده `i8`..`u128` و پارامترهای `$n` و `:name` را فراهم می‌کند.

شناسه‌ها و مقادیر ثابت مستقیماً از کد منبع استفاده می‌شوند و کلیدواژه‌ها با جدول `phf` در زمان کامپایل طبقه‌بندی می‌شوند؛ گره‌های دستور، عبارت و بند در یک مجموعه گره پیوسته ذخیره می‌شوند و با `StmtId`، `ExprAstId` و `NodeList` نشانی‌یابی می‌شوند؛ هیچ گره‌ای `Box` یا `Vec` تو در تو ایجاد نمی‌کند.

## استفاده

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

تحلیل DML و بررسی مدیریت تعارض و `RETURNING`:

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

هنگامی که فقط عبارات تحلیل می‌شوند، از `parse_expression` استفاده کنید:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // انواع افزوده‌شده و پارامترهای نام‌گذاری‌شده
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

- `SELECT`: `WITH [RECURSIVE]`، عملیات مجموعه‌ای، مجموعه‌های گروه‌بندی، پنجره‌ها، `ORDER BY`/`LIMIT`/`FETCH`، قفل سطری، تابع `FROM`، `WITH ORDINALITY` و `ROWS FROM`.
- عملگرهای برداری `<->`، `<=>`، `<#>`، `<+>` بر اساس اولویت عمومی عملگرها تحلیل می‌شوند و در ستون مقصد، `WHERE` و `ORDER BY` قابل استفاده‌اند.
- `INSERT`: `VALUES` چندسطری، `INSERT ... SELECT`، `DEFAULT VALUES`، `OVERRIDING`، `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`، `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`، `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- محدودیت دستوری `DO SELECT` در PG 19: فقدان `RETURNING`، فقدان هدف داوری، یا تعارض نام مستعار در `RETURNING WITH`، همگی در مرحلهٔ تحلیل خطای `42601` را برمی‌گردانند؛ هنگامی‌که فقط یک طرف بازنویسی شود، تداخل نام مستعار صریح با پیش‌فرض `old`/`new` در طرف دیگر نیز خطا می‌دهد.
- `UPDATE`: تخصیص مقدار با `SET`، `FROM`، `WHERE CURRENT OF`، `RETURNING`.
- `DELETE`: `USING`، `WHERE CURRENT OF`، `RETURNING`.
- `MERGE`: `WHEN MATCHED`، `WHEN NOT MATCHED [BY SOURCE]`، اتصال منبع، `RETURNING`.
- `COPY`: `FROM`/`TO`، `STDIN`/`STDOUT`/مسیر/`PROGRAM`، منبع پرس‌وجو و تمامی فرم‌های گزینه‌ای.

DDL و مجوزها:

- `CREATE/ALTER/DROP TENANT`، `USE TENANT`، و پارامترهای نشست مانند `tenant` در `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`، `SCHEMA`، `TABLE`، `INDEX`، `VIEW`، `MATERIALIZED VIEW`، `SEQUENCE`، `TYPE`، `DOMAIN`، `ROLE`، `USER`.
- محدودیت‌های ستونی، محدودیت‌های جدولی، کلید اصلی و خارجی، `CHECK`، `DEFAULT`، `STORED`/`VIRTUAL` در `GENERATED ... AS (...)`، `UNIQUE NULLS [NOT] DISTINCT`، و ستون‌های شناسه‌دار.
- `UNIQUE`، `CONCURRENTLY`، `INCLUDE` در `INDEX`، نمایه‌های جزئی و روش‌های دسترسی، شامل زیررده‌های عملگر `vector_l2_ops`، `vector_cosine_ops`، `vector_ip_ops` در `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`، `FOR TABLE` (فهرست ستون‌ها و `WHERE`)، `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: رشتهٔ اتصال، فهرست انتشارات، `REFRESH`، `ENABLE`/`DISABLE` و گزینه‌ها.
- `GRANT`/`REVOKE`، `TRUNCATE`، `COMMENT ON`، `LISTEN`/`NOTIFY`.
- امنیت سطح سطر: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`، `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`، `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

کنترل و عیب‌یابی:

- `BEGIN`/`START TRANSACTION`، `COMMIT`، `ROLLBACK`، `SAVEPOINT`، `RELEASE`، `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`، `SET`/`SHOW`/`RESET`.
- گزینه‌های `ANALYZE`، `BUFFERS`، `VERBOSE`، `COSTS`، `SETTINGS`، `WAL`، `TIMING`، `SUMMARY`، `MEMORY`، `SERIALIZE [TEXT|BINARY]`، `TIKV` و `FORMAT` در `EXPLAIN`، همچنین `DO $$ ... $$`.
- دستورات ابزار ساختاری: `VACUUM`، `ANALYZE`/`ANALYSE`، `CALL`، `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`، `UNLISTEN`، `DISCARD`.

عبارات PostgreSQL که به‌صورت تک‌تک مدل‌نشده‌اند (مانند `REINDEX`) پس از گذراندن بررسی جفت‌شدگی پرانتزها، کلیدواژه و محدوده خود را به‌صورت `Stmt::Generic` حفظ می‌کنند؛ عبارات نامعتبری که با کلمه ناشناخته یا عدد آغاز می‌شوند، مستقیماً خطا می‌دهند.

پروتکل متنِ بازنمایی walsender از طریق یک ورودی مستقل تحلیل می‌شود و از واژه‌پرداز SQL عبور نمی‌کند؛ `IDENTIFY_SYSTEM`، `TIMELINE_HISTORY`، `CREATE_REPLICATION_SLOT`، `DROP_REPLICATION_SLOT` و `START_REPLICATION` را پوشش می‌دهد.

## رابط‌ها

### ورودی‌ها

- `parse`: چندین عبارت جداشده با `;` را تحلیل می‌کند و `Parsed` (شامل `AstArena` و فهرست `StmtId`های سطح بالای) برمی‌گرداند.
- `parse_with`: چندین عبارت را مطابق `ParseOpt` تحلیل می‌کند؛ می‌توان حداکثر عمق بازگشت‌پذیری را کاهش داد.
- `parse_expression`: یک عبارت را تحلیل می‌کند و arena و `ExprAstId` را برمی‌گرداند.
- `parse_expression_with`: یک عبارت را مطابق `ParseOpt` تحلیل می‌کند.
- `parse_replication_cmd`: یک دستور بازنمایی walsender را تحلیل می‌کند و `ReplicationCmd` برمی‌گرداند.
- `Lexer`: تک‌تک `Token`ها را تولید می‌کند.
- `lookup`: جدول کلیدواژه‌های زمان کامپایل را جست‌وجو می‌کند.

### مخزن گره‌ها

- `AstArena`: یک مخزن گره و یک مخزن پیوند گره‌های فرعی؛ شامل `push`، `push_expr`، `push_stmt` و `push_list`.
- `StmtId`، `ExprAstId` و `NodeId`: اشاره‌گرهای شاخص از نوع `u32`؛ `Span` محدوده بایتی را ثبت می‌کند.
- `NodeList`: محدوده‌ای پیوسته از گره‌های فرعی؛ `list_slice` و `list_iter` نیازی به تخصیص حافظه ندارند.
- `Stmt`: شامل `Select`، `Insert`، `Update`، `Delete`، `Merge`، `Copy`، `Create`، `Alter`، `Drop`، `Grant`، `Truncate`، `Comment`، `Transaction`، `Prepare`، `Execute`، `Deallocate`، `Set`، `Show`، `Reset`، `Explain`، `Do`، `UseTenant`، `Vacuum`، `Analyze`، `Call`، `RefreshMaterializedView`، `Unlisten`، `Discard`، `Listen`، `Notify` و `Generic` است.

### عبارات

- `Expr`: شامل ارجاع به ستون، مقدار ثابت، پارامتر، عملگرهای یگانه/دوتایی، گزاره‌های سری `IS`، `BETWEEN`، `IN`، `LIKE`، `SIMILAR TO`، `OVERLAPS`، تبدیل اجباری، نمایه، انتخاب فیلد، فراخوانی تابع، `CASE`، آرایه، ساختار سطر، زیرپرسش، `EXISTS`، `COLLATE`، `AT TIME ZONE` و `DEFAULT` است.
- `TypeName`: شامل نام با پیشوند، مشخصه‌های نوع، ابعاد آرایه و `SqlType` تحلیل‌شده است.

### تشخیص خطا

- `Error`: شامل دسته‌بندی، پیام، ردیف، ستون و فاصله بایتی است؛ `sqlstate` مقادیر `42601`، `54001` یا `22025` را برمی‌گرداند و `to_pg_diag` موقعیت خطی را نیز ضمیمه می‌کند.
- اگر عمق تو در تو از `ParseOpt::max_depth` (پیش‌فرض 192؛ مقدار صفر به پیش‌فرض بازمی‌گردد) بیشتر شود، خطای `stack depth limit exceeded` بازگردانده می‌شود.

## دروازهٔ آزمون بازگشت

آزمون یکپارچه همهٔ مجموعه‌های Tier-1 موجود در `tool/pg_manifest.json` را می‌خواند و عباراتِ `pg/src/test/regress/sql` را تک‌تک تحلیل می‌کند.

تنها موارد منفیِ دارای برچسب `expected` به‌عنوان خطا و همچنین تکه‌های آزمایشیِ مربوط به گسترش متغیرهای psql (`:name`) و بافرهای پرسش `\p`/`\r` که به سرور ارسال نمی‌شوند، نادیده گرفته می‌شوند؛ در غیر این صورت، هیچ‌یک از عبارات Tier-1 نباید در تحلیل شکست بخورند.
