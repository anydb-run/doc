# anydb_plpgsql

کامپایلر، مفسر و موتور زیرتراکنش استثناهای PL/pgSQL در PostgreSQL 19.

این بخش `CREATE FUNCTION`، `CREATE PROCEDURE` و بلوک‌های گمنام `DO` را به نمایهٔ میانی فهرست‌شده (IR) تبدیل می‌کند؛ این IR روی واکنشگر `hio` متعلق به خود اجرا می‌شود؛ جایگاه‌های متغیر در زمان کامپایل شماره‌گذاری می‌شوند و در زمان اجرا، مستقیماً با شاخص از طریق `Vec<OwnedDatum>` خوانده می‌شوند، بدون نیاز به جست‌وجوی نام.

## نحوهٔ استفاده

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

  // برای هر هسته یک کش؛ در صورت برخورد، IR کامپایل‌شدهٔ موجود مستقیماً بازنشانی می‌شود.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// مجری واقعی، prepare/execute را به تراکنش و فهرست TiKV متصل می‌کند.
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

## ویژگی‌ها

- پارامترها و مقادیر بازگشتی: `IN`، `OUT`، `INOUT`، `VARIADIC`، `DEFAULT`، اسکالر، `RETURNS TABLE`، `RETURNS SETOF`، `RETURN NEXT`، `RETURN QUERY`.
- جریان کنترل: `DECLARE ... BEGIN ... END`، `IF/ELSIF/ELSE`، `CASE`، `LOOP`، `WHILE`، `FOR i IN ...`، `FOR rec IN SELECT ...`، `EXIT`/`CONTINUE`، `RAISE`، `EXECUTE ... USING` پویا.
- مدیریت استثنا: هنگام ورود به بلوکی با `EXCEPTION`، یک نقطهٔ ذخیرهٔ ضمنی ثبت می‌شود؛ پس از برخورد، تنها عملیات نوشتاری و قفل‌های بدبینانهٔ جدید انجام‌شده درون آن بلوک پس‌گردانی می‌شوند، متغیرهای محلی حفظ می‌شوند، تراکنش همچنان قابل‌استفاده باقی می‌ماند (به وضعیت `25P02` وارد نمی‌شود) و `GET STACKED DIAGNOSTICS` نیز پر می‌شود.
- کنترل تراکنش: تنها `CALL procedure()` غیراتمیک در سطح بالاترین، `COMMIT`/`ROLLBACK` را مجاز می‌داند؛ تراکنش‌های صریح، توابع معمولی، تریگرها و بلوک‌های `EXCEPTION` همگی `2D000` بازمی‌گردانند. نمایه‌گر `FOR rec IN SELECT` که از `COMMIT` عبور می‌کند، در ابتدای حلقه مادی‌سازی می‌شود.
- تحلیل درون‌خطی `LANGUAGE sql`: `InlineEligibility` تغییرپذیری، ارزیابی مجدد، هم‌ترازی `STRICT`، `SECURITY DEFINER`، تنظیمات سطح تابع و حلقهٔ فراخوانی بازگشتی را بررسی می‌کند.

## سمانتیک

- `DECLARE ... CONSTANT` باید دارای مقدار اولیه باشد؛ تخصیص به ثابت در زمان کامپایل رد می‌شود؛ نوشتن `NULL` در متغیر `NOT NULL` خطای `22004` را فعال می‌کند.
- `GET CURRENT DIAGNOSTICS` تنها `ROW_COUNT` را می‌پذیرد؛ `GET STACKED DIAGNOSTICS` فیلدهای استثنا را می‌پذیرد و در صورت عدم وجود پردازندهٔ فعال، `0Z002` را پرتاب می‌کند.
- `AND` / `OR` مطابق منطق سه‌ارزشی SQL، ارزیابی کوتاه‌شده انجام می‌دهند؛ بنابراین `false AND expr` بر `expr` ارزیابی نمی‌شود.
- هنگام ورود به بلوک، جایگاه‌های متغیرهای اعلام‌شده در آن بازنشانی می‌شوند؛ در بلوک‌های `DECLARE` درون حلقه، متغیرها در ابتدای هر تکرار خالی هستند.
- برچسب `END` باید با برچسب بلوک یا حلقهٔ متناظر مطابقت داشته باشد؛ بلوک‌های تو در تو باید با نقطه‌ویرگول پایان یابند.
- توابع `RETURNS SETOF record` دارای پارامتر `OUT` با `RETURN NEXT;` سطر بازمی‌گردانند؛ توابع اسکالر دارای پارامتر `OUT` هنگام رسیدن اجرا به انتها، سطر خروجی بازمی‌گردانند.

## طراحی

`PlSqlHost` یک trait بدون هزینه و `!Send` است؛ فراخواننده آن را درون یک هسته از طریق تخصیص ایستا منتقل می‌کند. مفسر تنها متن SQL و پارامترها را به میزبان می‌فرستد؛ فراخوانی توابع و تبدیل نوع درون عبارات نیز از طریق میزبان انجام می‌شود، بنابراین این لایه به فهرست یا ورودی/خروجی نوع وابسته نیست.

`LoweredRoutine` نقطهٔ ورودی منجمد پس از کاهش خروجی کامپایل به `anydb_sql_vm` است: نام روتین و بلوک ورودی ماشین مجازی مشترک را ذخیره می‌کند و `run` آن را با معانی عبارات PostgreSQL روی هستهٔ فراخواننده اجرا می‌کند. نمایهٔ کامپایل می‌تواند همچنان تکامل یابد، درحالی‌که فراخواننده تنها به این امضای واحد وابسته است.

عمق نقطهٔ ذخیرهٔ `EXCEPTION` از طریق `PlSqlHost::savepoint_depth` در دسترس است؛ هنگامی که عمق بزرگ‌تر از صفر باشد، `TableStore` عملیات خوش‌بینانهٔ `kv_flush` را به‌تعویق می‌اندازد تا کلیدهای ذخیره‌شده نتوانند به‌صورت محلی پاک شوند.

کش تابع بر اساس OID یا هش متن منبع نمایه‌گذاری می‌شود و لیست LRU با استفاده از لیست پیوندی تهاجمی نگهداری می‌شود؛ جست‌وجو، ارتقا و حذف همگی `O(1)` هستند.
