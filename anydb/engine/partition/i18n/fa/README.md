# anydb_partition

لایه‌ی تعریف‌محور تجزیه‌بندی در anydb.

`RANGE`، `LIST`، `HASH` و زیرتجزیه‌بندی‌های چندلایه یک فهرست تجزیه‌بندی مشترک را به‌اشتراک می‌گذارند. هر تجزیه یک `phys_table_id` مستقل دارد و `DROP PARTITION` تنها یک بازه‌ی فیزیکی را تخریب می‌کند؛ زمان اجرا مستقل از تعداد ردیف‌های تاریخی است.

برش تجزیه‌بندی به `TypePartitionTableScan` که هنوز در TiKV پیاده‌سازی نشده، وابسته نیست: برنامه‌ریز ابتدا بر اساس گزاره‌ها برش می‌دهد، سپس تجزیه‌های هدف را به `Append` با هم‌زمانی محدود می‌گشاید. مسیریابی بازه‌ای جستجوی دودویی روی مرزهای پیوسته است، مسیریابی فهرستی یک جستجوی متوانه‌ی نرمال‌شده است و مسیریابی هِشی یک جستجوی مدولاست.

وقتی جدول فیزیکی مبدأ و مقصد برای `UPDATE` بین‌تجزیه‌ای متفاوت باشند، ارسال یک‌مرحله‌ای ممنوع است و همه از یک تراکنش Percolator یکپارچه عبور می‌کنند. برای بروزرسانی نماهای مادی و نگهداری تفرقی CDC به `anydb_ddl` مراجعه کنید.

## استفاده

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // هنگام برخورد با یک تجزیه فقط یک بار اسکن ارسال می‌شود؛ هنگام برخورد با ده‌ها هزار تجزیه، پنجره همچنان در چارچوب بودجه باقی می‌ماند.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## رابط

### فهرست تجزیه‌بندی

- `SchemeCfg`، `PartitionScheme::new`: کلید تجزیه‌بندی، سیاست و هویت جدول ریشه را تعریف می‌کند؛ هنگام ساخت، عرض مرزها، نوع و همپوشانی را اعتبارسنجی می‌کند.
- `PartitionMeta`: نام تجزیه، شماره‌ی منطقی جدول، شماره‌ی فیزیکی جدول، `TierPolicy` اختیاریِ جایگزین‌شونده و وضعیت چرخه‌ی زندگی.
- `PartitionDirectory::route`: با استفاده از کلید تجزیه‌بندی هر لایه به تجزیه‌ی برگ می‌رساند؛ برای استفاده در `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: بر اساس `PartPred` برش می‌دهد و فهرست برگ‌ها را به ترتیب بازه برمی‌گرداند؛ تجزیه‌های `Detached` به‌طور خودکار حذف می‌شوند.
- `PartitionDirectory::attach`، `create_default`: پیش از افزودن تجزیه‌ی جدید، ردیف‌های موجود در تجزیه‌ی `DEFAULT` را اسکن می‌کند؛ اگر با مرز جدید یا تجزیه‌ی صریح برخورد کند، رد می‌کند.
- `PartitionDirectory::set_tier_policy`: سیاست سطحی جدول را به‌صورت تجزیه‌به‌تجزیه جایگزین می‌کند؛ تجزیه‌های `Hash` از طبقه‌بندی خودکار بر اساس بازه منع می‌کنند.
- `begin_detach`، `poll_detach`، `drop_partition`: جدا کردن دومرحله‌ای؛ ابتدا نوشتن‌های جدید را رد کرده و منتظر خالی شدن تراکنش‌های قدیمی در هر جدول فیزیکیِ برگ زیر آن تجزیه و درخت زیرمجموعه است، سپس این جداول فیزیکی را تخریب می‌کند؛ پس از شکست، فراخوانی مجدد ممکن است.
- `PartitionDirectory::publication_identity`: وقتی `publish_via_partition_root` راست باشد، شماره‌ی منطقی جدول از جدول ریشه گرفته می‌شود؛ شماره‌ی فیزیکی جدول همیشه به تجزیه‌ی برگ اشاره دارد.

### پخش و توقف زودهنگامِ مرتب

- `FanoutBudget`: پنجره‌ی تطبیق‌پذیر `kv/flow` را پیچیده است؛ `max_in_flight` سقف هم‌زمانی هر پنجره را تعیین می‌کند.
- `AppendPlan::execute`: اسکن را پنجره‌به‌پنجره ارسال می‌کند؛ میزبان درون پنجره به‌صورت موازی اجرا می‌کند، تعداد پنجره‌ها با تعداد تجزیه‌ها به‌صورت خطی رشد می‌کند، در حالی‌که تعداد اسکن‌های هم‌زمان، محدود باقی می‌ماند.
- `AppendPlan::execute_stream`: هر بار یک صفحه کامل شد، آن را به فراخواننده تحویل می‌دهد؛ ردیف‌های تجزیه‌های قبلی نگهداری نمی‌شود؛ وقتی بازیابی `ControlFlow::Break` برگرداند، فورا متوقف می‌شود، تجزیه‌های بعدی اسکن نمی‌شوند و در ابتدای هر پنجره، بودجه‌ی گزاره بررسی می‌شود.
- `OrderedAppendPlan`: وقتی `ORDER BY` با کلید کامل تجزیه‌بندی بازه‌ای آغاز شود و گزاره‌ی فیلترِ باقی‌مانده‌ای وجود نداشته باشد، به ترتیب تجزیه‌ها اسکن و زودتر پایان می‌یابد؛ تجزیه‌ی پیش‌فرض، سیاست غیربازهای یا مرتب‌سازیِ غیرهم‌خط، خودکار به `Append` معمولی بازمی‌گردد. صفحه‌های کوتاهِ تخلیه‌نشدیده نقض تعهد میزبان تلقی می‌شود.

### جابه‌جایی ردیف بین‌تجزیه‌ای

- `MovePlan`: مسیر مبدأ/مقصد، کلید تجزیه‌بندی دودره‌ای، ردیف قدیمی و جدید به‌همراه اقلام شاخص آن‌ها، قید یکتای قابل بازبینی.
- `move_row`: قفل‌کردن ردیف قدیمی و اعتبارسنجی این‌که مقدار آن با ردیف قدیمیِ طرح یکسان است، حذف ردیف و شاخصِ قدیمی، اعتبارسنجی مرز مقصد و قید یکتا، درج ردیف و شاخصِ جدید، اجرای `BEFORE UPDATE`، `BEFORE/AFTER DELETE`، `BEFORE/AFTER INSERT` و `RETURNING` به ترتیب PostgreSQL؛ رویداد `BEFORE UPDATE` هم‌زمان مقادیر OLD و NEW را همراه دارد. وقتی مقدار قفل‌شده ناسازگار باشد، `40001` برگردانده می‌شود تا از جابه‌جایی ردیفی که به‌صورت موازی تغییر کرده است، جلوگیری شود.
- وقتی جدول فیزیکی مبدأ و مقصد متفاوت باشد، `MoveTxnReq::forbid_one_pc` همیشه راست است؛ بک‌اند هنگام گزارش ارسال یک‌مرحله‌ای، خطا برمی‌گرداند.
- `MoveHost`: نقش میزبانِ `!Send` برای قفل‌کردن درون تراکنش، خواندن/نوشتن ردیف و شاخص، استکشاف یکتایی و تریگرها.
