# anydb_sysview

دایرکتوری مجازی سیستم PostgreSQL 19: `pg_catalog` و `information_schema` را به‌صورت بلادرنگ ترکیب می‌کند؛ روی دیسک ذخیره نمی‌شود، کپی نمی‌شود و منتظر همگام‌سازی نمی‌ماند.

این مشکل بزرگ‌شدن جداول سیستم در سناریوهای چندسازمانی را حل می‌کند: یک میلیون جدول، یک میلیون ردیف در فهرست فیزیکی ایجاد نمی‌کنند و اشیایی که سمت کلاینت دیده می‌شوند، همواره با فهرست فعلی مطابقت دارند.

## پیمایش

`VirtualSysTableScan` ردیف‌ها را به‌صورت جریان‌وار و بلوکی خروجی می‌دهد. هنگام شمارش، مصرف حافظه ثابت است؛ عبارات شرطی `oid = X`، `attrelid = X` یا `(relnamespace, relname)` به یک جست‌وجوی نقطه‌ای `SYS_META_OID` تحلیل می‌شوند و کل فضای نام پیمایش نمی‌شود.

```rust
use anydb_base::{DatabaseId, RoleId, OrgId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    OrgId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "org_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

`RoleScope` در `SessionAuth` محدودهٔ فیزیکیِ قابل‌مشاهده را تعیین می‌کند: نقش‌های سطح پایگاه‌داده فقط پایگاه‌دادهٔ فعلی را می‌خوانند، مدیران سازمان کل سازمان را می‌خوانند و ابرمديران کلستر بین سازمان‌ها دسترسی دارند. جداسازی بین‌سازمانی به `WHERE` در SQL وابسته نیست.

واژه‌نامهٔ ایستا در زمان کامپایل تولید می‌شود: `pg_type`، `pg_proc`، `pg_operator`، `pg_am`، `pg_cast`، `pg_language`، `pg_collation`، `pg_tablespace` و موارد دیگر؛ پرس‌وجوها هیچ حافظهٔ هیپی تخصیص نمی‌دهند.

## پوشش دایرکتوری

- دایرکتوری‌های اصلی تکامل ستون‌های PG 17/18/19 را شامل می‌شوند: `pg_constraint.contype = 'n'`، `conenforced`، `conperiod`، `pg_database.datlocale`، `pg_class.relallfrozen`، `pg_class.relrowsecurity` که کلید امنیتی ردیفی جدول را نشان می‌دهد، `pg_attribute.attgenerated` و همچنین `tableoid` و `xmin` ضمنی.
- OID توالی‌ها، محدودیت‌ها، مقادیر پیش‌فرض، سیاست‌ها و تریگرها از یک جدول تخصیصِ سطح اسنپ‌شات و به ترتیب ثابت تولید می‌شوند: بذر FNV-1a به‌علاوهٔ جست‌وجوی خطی؛ ابتدا OIDهای ذخیره‌شده حفظ می‌شوند و چندین شیء هرگز شمارهٔ تکراری نمی‌گیرند.
- `pg_roles`، `pg_user`، `pg_authid` و `pg_db_role_setting` از فهرست نقش‌های سازمانی ترکیب می‌شوند: سقف اتصال، مدت اعتبار و پرچم‌های دسترسی از متادیتای نقش گرفته می‌شوند و سقف‌های زمان‌گذر پایگاه‌داده و نقش، به‌ترتیب به ردیف‌های تنظیمات نگاشت می‌شوند؛ اگر متادیتای نقشِ منبع در دسترس نباشد، به نقش خودِ نشست برگشت داده می‌شود.
- `pg_database.datconnlimit` سقف اتصال پایگاه‌داده را نشان می‌دهد؛ مقدار `0` (موروثی/نامحدود) به `-1` نگاشت می‌شود.
- نمای‌های نظارتی داشبورد و درخت اشیاء pgAdmin 4 را پوشش می‌دهند: `pg_stat_activity`، `pg_stat_gssapi`، `pg_stat_ssl`، `pg_stat_database`، `pg_stat_all_tables`، `pg_statio_all_*`، `pg_statio_all_sequences`، `pg_stat_replication`، `pg_stat_subscription`، `pg_stat_subscription_stats` و موارد دیگر. `rolbypassrls` صفت واقعی `BYPASSRLS` نقش را نشان می‌دهد و برای ابرکاربران به «درست» بازنشانی می‌شود.
- مجموعهٔ کامل `information_schema`: `tables`، `columns`، `views`، `schemata`، `table_constraints`، `key_column_usage`، `routines`، `parameters`، `triggers`، `sequences` و موارد دیگر.
- `pg_trigger` از کلیدهای خارجی ردیف‌های تریگر داخلی تولید می‌کند؛ `pg_policy`/`pg_policies` دستورات سیاست، حالت آزاد یا محدود و فهرست نقش‌ها را نمایش می‌دهد و `pg_policies.schemaname` از اسکمای متعلق‌به جدول تحلیل می‌شود؛ `information_schema.triggers` و `information_schema.sequences` از دایرکتوری جدول‌ها و توالی‌ها به‌صورت بلادرنگ ترکیب می‌شوند.

## نمای‌های صورتحساب

`pg_stat_org_usage` (9001) تا `pg_billing_current` (9005) نمایش‌های مجازیِ فقط‌خواندنی هستند که برای هر سازمان صفر فضای ذخیره‌سازی مصرف می‌کنند.

`storage_byte_sec` از `u128` و انتقال تأخیری استفاده می‌کند: پایگاه‌داده‌های بی‌استفاده سطل خالی نمی‌نویسند و هنگام خواندن، اندازهٔ منطقی فعلی در تعداد ثانیه‌های سپری‌شده ضرب می‌شود. `pg_stat_org_usage` تمام پایگاه‌داده‌های قابل‌مشاهدهٔ یک سازمان را در یک ردیف گردآوری می‌کند؛ `storage_gb_month` و `storage_gib_month` در `pg_billing_current` نیز بر پایهٔ ثانیه‌بایت‌های پس از انتقال محاسبه می‌شوند.

## توابع سیستمی

`SysFuncEval` توابع `version()`، `current_database()`، `current_setting()`، `set_config()`، `format_type()`، `pg_get_expr()`، `pg_get_viewdef()`، `pg_get_triggerdef()`، `pg_get_ruledef()`، `pg_get_partkeydef()`، `pg_get_partbounddef()`، `pg_size_pretty()`، توابع دسترسی و توضیحات و موارد دیگر را ارزیابی می‌کند. توضیحات تریگرها، قوانین و بخش‌بندی‌ها از طریق روش‌های اختیاری `MetaSource` و بر اساس OID جست‌وجو می‌شوند؛ جست‌وجوی شاخص‌ها و محدودیت‌ها محدودهٔ قابل‌مشاهدهٔ نشست را پوشش می‌دهد (مدیران سازمان و ابرمديران کلستر می‌توانند بین پایگاه‌داده‌ها جست‌وجو کنند) و در صورت فقدان، خطای «یافت نشد» بازگردانده می‌شود. `pg_get_viewdef` همچنین OID نمایه را می‌پذیرد؛ `pg_database_size` در پایگاه‌دادهٔ قابل‌مشاهدهٔ فعلی جست‌وجو می‌کند و بایت‌های شاخص‌ها را نیز محاسبه می‌کند. تغییرات اعمال‌شده توسط `set_config` در همان نشست قابل‌مشاهده‌اند.
