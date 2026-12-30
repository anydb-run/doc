# anydb_index

نمایه‌های سطح دوم، مقادیر خوشه‌ای، نمایه‌های برداری و بازپروری آنلاین در anydb.

کدگذاری کلید-مقدار دقیقاً با `IndexScanExecutor` نسخه ۹ TiKV هم‌تراز است: نمایه خوشه‌ای منحصربه‌فرد در `IndexValueForClusteredIndexVersion1` نوشته می‌شود، در نمایه‌های معمولی دستگیره به انتهای کلید الحاق می‌گردد، و هر دو حالت `NULLS DISTINCT` و `NULLS NOT DISTINCT` در PostgreSQL معنای مشخصی دارند. نمایه‌های جزئی و نمایه‌های مبتنی بر عبارت پیش از نوشتن محلی ارزیابی می‌شوند؛ ستون‌های پوشش‌دهنده `INCLUDE` به‌صورت مقادیر محلی ذخیره شده و توسط `KvScan` رمزگشایی می‌گردند، نه اینکه به TiKV فرستاده شوند.

نمایه‌های برداری، جدول مجاورت KV و چیدمان باینری `VectorFloat32` را فراهم می‌کنند و بر اساس `[0x04, scope]` در Mode A پارتیشن‌بندی می‌شوند؛ جست‌وجوی L2، شباهت کسینوسی و حاصل‌ضرب داخلی را پشتیبانی می‌کنند. ساخت نمایه آنلاین از ماشین حالت `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` استفاده می‌کند و تنها حالت `Public` برای بهینه‌ساز قابل مشاهده است.

## استفاده

```rust
use anydb_base::{ColId, IndexId, OwnedDatum, OrgId};
use anydb_index::{Handle, IndexSpec, Row};

fn build() -> Result<(), anydb_index::Error> {
  let spec = IndexSpec::new(
    OrgId::new(1),
    1024,
    None,
    IndexId::new(7),
    vec![ColId::new(1)],
  )
  .with_unique(true);

  let row = Row::new().with_field(ColId::new(1), OwnedDatum::Int8(42));
  let entry = spec
    .entry(&row, &Handle::Int(42))?
    .ok_or(anydb_index::Error::CorruptEntry("row rejected"))?;

  // رمزگشایی ستون‌های کلید، ستون‌های INCLUDE و دستگیره، بدون نیاز به بازگشت به جدول.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## رابط‌ها

### کلید و مقدار

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` با اندازه ثابت هشت بایت؛ `Common` (شامل تمام جداول Mode A) از سرآیند نسخه‌دار `tail_len | 125 | 1 | 127 | u16_be(len)` استفاده می‌کند.
- `IndexSpec::entry`: بر اساس `UNIQUE NULLS [NOT] DISTINCT` تعیین می‌کند که آیا دستگیره و نشانگر مقدار الحاق شوند یا خیر؛ `IndexSpec::key_of` تنها کلید را کدگذاری می‌کند تا در عملیات حذف و نمایه‌های پوشش‌دهنده دوباره استفاده شود.
- `IndexSpec` هنگام اولین استفاده، پیشوند کلید مشترک را کش می‌کند و ورودی‌ها و رمزگشایی‌های بعدی دیگر چیدمان را تکراراً بررسی نمی‌کنند.
- `IndexSpec::decode`: ستون‌های کلید، ستون‌های `INCLUDE` و دستگیره را بازسازی می‌کند.
- `supports_tikv_index_pushdown`: در صورت وجود ستون‌های `INCLUDE`، مقدار `false` برمی‌گرداند.

### نمایه‌های جزئی و نمایه‌های مبتنی بر عبارت

- `ExprPlan`: توسط `compile_expr` از بایت‌های موجود در دایرکتوری کامپایل می‌شود و برای ارزیابی از IR تخت `anydb_expr` استفاده مجدد می‌کند.
- `Maintainer::on_update`: هنگامی که گزاره بین `false/NULL <-> true` تغییر می‌کند، تنها ورودی‌های متناظر را اضافه یا حذف می‌کند.

### نمایه‌های برداری

- `KvHnsw`: محدوده‌های کلیدی مربوط به سطرهای مجاورت، سطرهای برداری، سطرهای سنگ‌قبر و صف ادغام‌شدنی؛ دامنه Mode A به‌طور ذاتی آن‌ها را از یکدیگر جدا می‌کند.
- `KvHnswIndex::put_node`، `enqueue`، `flush_delta`، `mark_tombstone` و `search`: به‌ترتیب برای نوشتن، ادغام، سنگ‌قبرگذاری و جست‌وجو؛ جست‌وجو در گراف تنک با تکمیل همسایگی محدود انجام می‌شود و به اسکن کامل بردارها تنزل نمی‌کند.
- `KvHnswIndex::with_logical_prefix`: پیشوند فیزیکی جدول SQL را با پیشوند منطقی فراخوان‌دهنده جایگزین می‌کند تا موتورهای غیر SQL مانند Valkey Search بتوانند در دامنه‌های مستقل سازمان‌دهی و بازیافت، از یک پیاده‌سازی مشترک استفاده کنند.
- `KvHnswIndex::with_hnsw_params`: مقادیر `M` و `EF_CONSTRUCTION` مورد استفاده هنگام نوشتن نخستین سطر پیکربندی را مشخص می‌کند.
- `UpperLayerCache`: کش فقط‌خواندنی سطرهای مجاورت مبتنی بر `BoundedLru`؛ در صورت برخورد، سطرهای سنگ‌قبر به‌صورت اضافی خوانده نمی‌شوند و ادغام تنها کلیدهای بازنویسی‌شده را نامعتبر می‌کند.

### بازپروری آنلاین

- `IndexState`: `Absent`، `DeleteOnly`، `WriteOnly`، `WriteReorg` و `Public`.
- `Maintainer::on_insert`، `on_delete` و `backfill`: بر اساس وضعیت، تعیین می‌کنند که آیا نگهداری نوشتن و حذف انجام شود یا خیر.
- `write_reorg_batch`: در یک تراکنش TiKV، تعداد محدودی از ورودی‌های تاریخی را می‌نویسد؛ اگر ارسال مرحله اول با بازگشت `one_pc_commit_ts` پایان یابد، دیگر `Commit` ارسال نمی‌شود. در ارسال دو مرحله‌ای، مقدار بزرگ‌تر بین `min_commit_ts` و `tso` انتخاب می‌شود و در صورت شکست ارسال، قفل‌ها تا حد امکان پس‌گردانده می‌شوند. ورودی‌های تنزیل‌شده `NULLS DISTINCT` دیگر `Assertion::NotExist` را ضمیمه نمی‌کنند و بازپروری تکراری به‌اشتباه به‌عنوان تعارض منحصربه‌فرد تشخیص داده نمی‌شود.
