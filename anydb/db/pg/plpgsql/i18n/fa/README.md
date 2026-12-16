# anydb_plpgsql

تدوین‌گر، تفسیرگر و موتور زیرمعامله استثنایی PL/pgSQL در نسخه ۱۹ PostgreSQL.

این ماژول بلوک‌های `CREATE FUNCTION`، `CREATE PROCEDURE` و بلوک‌های بدون‌نام `DO` را به IR با نمای‌دهی تبدیل می‌کند که روی ری‌اکتور `hio` متعلق اجرا می‌شود؛ اسلات‌های متغیر در زمان تدوین شماره‌گذاری می‌شوند و در زمان اجرا به‌صورت مستقیم از طریق نمای‌دهی با `Vec<OwnedDatum>` خوانده می‌شوند، بدون جستجوی نام.

## کاربرد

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

  // یک کش به ازای هر هسته؛ در صورت اصابت، IR تدوین‌شده به‌طور مستقیم بازاستفاده می‌شود.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// اجرای‌دهنده واقعی، prepare/execute را به معاملات TiKV و کاتالوگ متصل می‌کند.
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

- پارامترها و بازگشت: `IN`، `OUT`، `INOUT`، `VARIADIC`، `DEFAULT`، مقادیر اسکالر، `RETURNS TABLE`، `RETURNS SETOF`، `RETURN NEXT`، `RETURN QUERY`.
- جریان کنترل: `DECLARE ... BEGIN ... END`، `IF/ELSIF/ELSE`، `CASE`، `LOOP`، `WHILE`، `FOR i IN ...`، `FOR rec IN SELECT ...`، `EXIT`/`CONTINUE`، `RAISE`، `EXECUTE ... USING` پویا.
- استثنائات: ورود به بلوکی دارای `EXCEPTION` یک نقطه‌ذخیره ضمنی ایجاد می‌کند؛ پس از گرفتن استثنای، تنها نوشتن‌ها و قفل‌های pesimistic جدیدی که در آن بلوک انجام شده‌اند لغو می‌شوند، متغیرهای محلی حفظ می‌شوند، معامله همچنان قابل استفاده است (بدون ورود به حالت `25P02`) و `GET STACKED DIAGNOSTICS` پر می‌شود.
- کنترل تراکنش: تنها `CALL procedure()` در سطح بالا و غیراتومانی `COMMIT`/`ROLLBACK` را مجاز می‌سازد؛ تراکنش‌های صریح، توابع عادی، تریگرها و بلوک‌های `EXCEPTION` مقدار `2D000` را برمی‌گردانند. کرسور `FOR rec IN SELECT` که بر یک `COMMIT` گسترده باشد، هنگام آغاز حلقه مادی می‌شود.
- تحلیل درون‌خطی `LANGUAGE sql`: `InlineEligibility` ناپایستگی، ارزیابی تکراری، هم‌راستایی `STRICT`، `SECURITY DEFINER`، `SET` در سطح تابع و چرخه‌های فراخوانی بازگشتی را بررسی می‌کند.

## سمانتیک

- `DECLARE ... CONSTANT` باید مقدار اولیه داشته باشد؛ انتساب به ثابت در زمان کامپایل رد می‌شود؛ نوشتن `NULL` در متغیر `NOT NULL` مقدار `22004` را پرتاب می‌کند.
- `GET CURRENT DIAGNOSTICS` تنها `ROW_COUNT` را می‌پذیرد؛ `GET STACKED DIAGNOSTICS` فیلدهای استثنا را می‌پذیرد و در صورت نبودن دستگیره‌ای فعال، `0Z002` را پرتاب می‌کند.
- `AND` / `OR` بر اساس منطق سه‌مقداری SQL کوتاه‌مجموعه می‌شوند، بنابراین `false AND expr` عبارت `expr` را ارزیابی نمی‌کند.
- ورود به یک بلوک، اسلات‌هایی را که اعلام کرده بازتنظیم می‌کند؛ بلوک `DECLARE` درون حلقه، در هر تکرار با متغیرهای خالی آغاز می‌شود.
- برچسب `END` باید با برچسب بلوک یا حلقهٔ متناظر آن مطاببت کند؛ بلوک‌های تودرتو باید با نقطه‌ویرگول پایان یابند.
- تابع `RETURNS SETOF record` با پارامترهای `OUT`، ردیف‌ها را از طریق `RETURN NEXT;` برمی‌گرداند؛ تابع اسکالری با پارامترهای `OUT`، ردیف خروجی را هنگام رسیدن اجرا به انتهای تابع برمی‌گرداند.

## طراحی

`PlSqlHost` یک ویژگی بدون هزینهٔ اضافی `!Send` است؛ فراخوان‌ها آن را از طریق پراکندگی ایستا درون یک هسته منتقل می‌کنند. تفسیرگر تنها متن SQL و پارامترها را به میزبان می‌سپارد و فراخوانی توابع و تبدیل نوع در عبارات نیز از طریق میزبان انجام می‌شود، بنابراین این لایه به کاتالوگ‌ها یا ورودی/خروجی نوع وابسته نیست.

`LoweredRoutine` نقطهٔ ورودی منجمد پس از پایین‌سازی خروجی کامپایل‌شده به `anydb_sql_vm` است: نام روتین و بلوک ورودی ماشین مجازی مشترک را ذخیره می‌کند و `run` در هستهٔ فراخوان با سمانتیک عبارات PostgreSQL اجرا می‌شود. نمایش نمایهٔ کامپایل می‌تواند همواره تکامل یابد، در حالی که فراخوان‌ها تنها به این امضای واحد وابسته‌اند.

عمق savepoint برای `EXCEPTION` از طریق `PlSqlHost::savepoint_depth` در دسترس است؛ هنگامی که عمق بزرگ‌تر از صفر باشد، `TableStore` عمل `kv_flush` خوش‌بینانه را به تعویق می‌اندازد تا از غیرممکن‌شدن برداشت محلی کلیدهای از پیش پایدارشده جلوگیری کند.

کش تابع بر اساس OID یا هَش متن مبدأ فهرست‌بندی می‌شود و یک فهرست LRU را با استفاده از فهرست پیوندی تهاجمی حفظ می‌کند؛ جستجو، ارتقا و اخراج همگی `O(1)` هستند.
