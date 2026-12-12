# anydb_plpgsql

کامپایلر، مفسر و موتور زیرمعامله‌ایِ خطا در PL/pgSQLِ PostgreSQL 19.

این بخش `CREATE FUNCTION`، `CREATE PROCEDURE` و بلوک‌های گمنام `DO` را به IRِ دارای شاخص تبدیل می‌کند و روی ریاکتور `hio` متعلق به آن اجرا می‌شود؛ اسلات‌های متغیر در زمان کامپایل شماره‌گذاری می‌شوند و در زمان اجرا مستقیماً با شاخص `Vec<OwnedDatum>` خوانده می‌شوند، بدون جست‌وجوی نامی.

## استفاده

```rust
use std::rc::Rc;

use anydb_base::OwnedDatum;
use anydb_plpgsql::{
  CallCfg, FnCache, PlSqlHost, Result, RetKind, SqlOutcome, compile_create, invoke, key_for_oid,
};

fn main() -> Result<()> {
  let src = r#"
    CREATE FUNCTION add(a int, b int) RETURNS int LANGUAGE plpgsql AS $$
    BEGIN
      RETURN a + b;
    END;
    $$;
  "#;
  let func = compile_create(src)?;
  assert_eq!(func.ret, RetKind::Scalar);

  // برای هر هسته یک کش وجود دارد؛ پس از ترمیم، IRِ کامپایل‌شده مستقیماً بازنشانی می‌شود.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// مجری واقعی، prepare/execute را به معامله و فهرست TiKV متصل می‌کند.
struct MyHost;

impl PlSqlHost for MyHost {
  type Plan = u32;

  fn prepare(&mut self, _sql: &str) -> Result<u32> { Ok(0) }
  fn execute(&mut self, _plan: u32, _param_li: &[OwnedDatum]) -> Result<SqlOutcome> {
    Ok(SqlOutcome::tagged("OK"))
  }
  fn eval_expr(&mut self, _sql: &str, _param_li: &[OwnedDatum]) -> Result<OwnedDatum> {
    Ok(OwnedDatum::Null)
  }
  fn push_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn release_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn rollback_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn savepoint_depth(&self) -> u32 { 0 }
  fn commit(&mut self) -> Result<()> { Ok(()) }
  fn rollback_txn(&mut self) -> Result<()> { Ok(()) }
}
```

## قابلیت‌ها

- پارامترها و مقادیر برگشتی: `IN`، `OUT`، `INOUT`، `VARIADIC`، `DEFAULT`، اسکالر، `RETURNS TABLE`، `RETURNS SETOF`، `RETURN NEXT`، `RETURN QUERY`.
- جریان کنترل: `DECLARE ... BEGIN ... END`، `IF/ELSIF/ELSE`، `CASE`، `LOOP`، `WHILE`، `FOR i IN ...`، `FOR rec IN SELECT ...`، `EXIT`/`CONTINUE`، `RAISE` و `EXECUTE ... USING` پویا.
- خطاها: هنگام ورود به بلوک دارای `EXCEPTION`، یک نقطهٔ ذخیرهٔ ضمنی روی پشته قرار می‌گیرد؛ پس از گرفتن خطا، فقط نوشتارها و قفل‌های بدبینانهٔ جدیدِ همین بلوک پس‌گردانده می‌شوند، متغیرهای محلی حفظ می‌شوند و معامله دوباره قابل استفاده است (وارد حالت `25P02` نمی‌شود) و `GET STACKED DIAGNOSTICS` نیز پر می‌شود.
- کنترل معامله: فقط `CALL procedure()` غیراتمیک در سطح بالا اجازهٔ `COMMIT`/`ROLLBACK` دارد؛ در معاملهٔ صریح، تابع معمولی، تریگر و بلوک `EXCEPTION`، برگشت با کد `2D000` انجام می‌شود. نمایندهٔ `FOR rec IN SELECT` که از `COMMIT` عبور می‌کند، هنگام ورود به حلقه بالفعل‌سازی شده است.
- تحلیل درون‌خطی `LANGUAGE sql`: `InlineEligibility` تغییرپذیری، ارزیابی تکراری، تطبیق `STRICT`، `SECURITY DEFINER`، تنظیمات سطح تابع و حلقهٔ فراخوانی‌های بازگشتی را بررسی می‌کند.

## معناشناسی

- `DECLARE ... CONSTANT` باید مقدار اولیه داشته باشد؛ تخصیص مقدار به ثابت در زمان کامپایل رد می‌شود و نوشتن `NULL` در متغیر `NOT NULL` خطا `22004` ایجاد می‌کند.
- `GET CURRENT DIAGNOSTICS` فقط `ROW_COUNT` را می‌پذیرد؛ `GET STACKED DIAGNOSTICS` فیلدهای خطا را می‌پذیرد و در نبود پردازندهٔ فعال، خطا `0Z002` ایجاد می‌کند.
- `AND` / `OR` بر اساس منطق سه‌ارزشی SQL کوتاه‌ارزیابی می‌شوند؛ بنابراین `false AND expr`، `expr` را ارزیابی نمی‌کند.
- هنگام ورود به بلوک، اسلات‌های اعلام‌شده در آن بازنشانی می‌شوند و بلوک‌های `DECLARE` داخل حلقه در هر تکرار، با متغیرهای خالی آغاز می‌شوند.
- برچسب `END` باید با برچسب بلوک یا حلقه مطابقت داشته باشد و بلوک‌های تو در تو باید با نقطه‌ویرگول پایان یابند.
- تابع `RETURNS SETOF record` دارای پارامتر `OUT`، با `RETURN NEXT;` سطر برمی‌گرداند؛ تابع اسکالر دارای پارامتر `OUT` نیز هنگام رسیدن به انتهای اجرا، سطر خروجی را برمی‌گرداند.

## طراحی

`PlSqlHost` یک trait بدون هزینهٔ اضافی و `!Send` است و فراخواننده آن را درون یک هسته با پخش ایستا ارسال می‌کند. مفسر فقط متن SQL و پارامترها را به میزبان می‌سپارد؛ فراخوانی تابع و تبدیل نوع در عبارات نیز از میزبان عبور می‌کنند، بنابراین در اینجا به فهرست یا ورودی/خروجی نوع وابسته نیست.

`LoweredRoutine` ورودی یخ‌زدهٔ محصول کامپایل برای سادگی در `anydb_sql_vm` است: نام روتین و بلوک ورودیِ ماشین مجازیِ مشترک را نگه می‌دارد و `run` آن را با معناشناسی عبارات PostgreSQL روی هستهٔ فراخوانی اجرا می‌کند. نمای کامپایل می‌تواند همچنان تکامل یابد و فراخواننده فقط به این امضا وابسته است.

عمق نقطهٔ ذخیرهٔ `EXCEPTION` از طریق `PlSqlHost::savepoint_depth` در دسترس قرار می‌گیرد؛ `TableStore` وقتی عمق بیشتر از صفر باشد، `kv_flush` خوش‌بینانه را به تعویق می‌اندازد تا کلیدهای نوشته‌شده روی دیسک به‌صورت محلی قابل حذف نباشند.

کش تابع با شاخص OID یا هش متن منبع مدیریت می‌شود و با استفاده از لیست پیوندی تهاجمی، LRU را نگه می‌دارد؛ جست‌وجو، ارتقا و حذف همگی `O(1)` هستند.
