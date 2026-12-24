# anydb_expr

هستهٔ محاسبات خالصِ عبارت‌های اسکالر anydb.

عبارت‌ها به برشی تخت از `ExprIr` کامپایل می‌شوند؛ همین نمایهٔ میانی هم ارزیابی تک‌خطی بدون تخصیص و هم ارزیابی ریزمجموعه‌ای ستونی مبتنی بر `fearless_simd` را هدایت می‌کند. توابع داخلی اسکالرهای رایج PostgreSQL 19، اعداد صحیح گسترده و JSONB را پوشش می‌دهند.

وابسته به تجزیه‌گر، فهرست‌نگار یا موتور ذخیره‌سازی نیست و می‌تواند بدون اتصال به پایگاه‌داده به‌صورت آفلاین اجرا شود.

## نحوهٔ استفاده

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// عبارت ثابت: 2 + 3، مستقیماً در بخش فقط‌خواندنی ساکن است.
const SUM_NODE_LI: &[ExprNode] = &[
  ExprNode::Int4(2),
  ExprNode::Int4(3),
  ExprNode::Binary {
    op: BinaryOp::Add,
    left: ExprId(0),
    right: ExprId(1),
  },
];
const SUM: ExprIr<'static> = ExprIr::from_node_li(SUM_NODE_LI);

// تاشدن مقادیر ثابت در زمان کامپایل انجام می‌شود.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// ارزیابی تک‌ردیفی: مقادیر ستون توسط زمینهٔ ارزیابی تأمین می‌شوند.
const ROW_NODE_LI: &[ExprNode] = &[
  ExprNode::Column(0),
  ExprNode::Int4(3),
  ExprNode::Binary {
    op: BinaryOp::Add,
    left: ExprId(0),
    right: ExprId(1),
  },
];
let row = [Datum::Int4(7)];
let ctx = EvalCtx::new(&row, &[]);
let row_expr = ExprIr::from_node_li(ROW_NODE_LI);
assert_eq!(eval_row(&row_expr, ExprId(2), &ctx)?, Datum::Int4(10));

// ارزیابی ستونی: همین نمایهٔ میانی ریزمجموعه‌ها را فیلتر کرده و بردار انتخاب را به‌روزرسانی می‌کند.
const FILTER_NODE_LI: &[ExprNode] = &[
  ExprNode::Column(0),
  ExprNode::Int4(5),
  ExprNode::Binary {
    op: BinaryOp::Gt,
    left: ExprId(0),
    right: ExprId(1),
  },
];
let mut batch = BatchChunk::new(&[SqlType::Int4])?;
batch.push_row(&[Datum::Int4
batch.push_row(&[Datum::Int4(9)])?;
batch.push_row(&[Datum::Null])?;

let filter = ExprIr::from_node_li(FILTER_NODE_LI);
eval_batch(&filter, ExprId(2), &mut batch, &[])?;
assert_eq!(batch.selected().collect::<Vec<_>>(), vec![1]);
# Ok::<(), anydb_expr::Error>(())
```

برای نمونهٔ کامل، به `examples/expr.rs` مراجعه کنید.

## ویژگی‌ها

به‌طور پیش‌فرض هیچ ویژگی گویشی فعال نیست؛ تنها هسته‌های اسکالر مستقل از گویش و معانی PostgreSQL کامپایل می‌شوند.

- `pg`: معانی PostgreSQL و تشخیص قابلیت پایین‌افکنی.
- `mariadb`: عملیات ریاضی MariaDB، `ENUM`/`SET`، `YEAR`، تبدیل متن به بردار، JSON و ماژول `MATCH AGAINST`.
- `oracle`: توابع اختصاصی Oracle شامل `NVL`، `DECODE`، `TO_CHAR`، توابع تاریخ و شاخه‌های عبارت منظم.

هر کریت بالادستی تنها گویشی را فعال می‌کند که واقعاً ارزیابی می‌کند؛ بنابراین ساخت‌های Valkey و لایهٔ کنترل، عبارات گویشی SQL را کامپایل نمی‌کنند.

## رابط‌ها

- `ExprIr`، `ExprId`، `ExprNode`: یک درخت عبارت تخت که گره‌ها و پارامترها در دو برش مستقل ذخیره می‌شوند و از مقادیر ثابت `'static const` و تاشدن در زمان کامپایل پشتیبانی می‌کنند.
- `EvalCtx`، `eval_row`: ارزیابی تک‌خطی با اجرای تکرارشونده روی فریم پشتهٔ ثابت؛ عملیات حسابی و مقایسه‌ای حافظه‌ای تخصیص نمی‌دهند.
- `eval_batch`، `eval_batch_project`: ارزیابی ریزمجموعه‌ای ستونی؛ فیلتر و پروژه‌گذاری حسابی `int4` از SIMD بهره می‌برند، `SelVec` را به‌روزرسانی می‌کنند و نتایجی سازگار با ارزیابی تک‌خطی تولید می‌کنند.
- `can_cast`، `type_class`: یک ماتریس تبدیل در زمان کامپایل برای تمایز میان تبدیل ضمنی، تبدیل تخصیص و تبدیل صریح.
- `FuncId`، `FUNC_BY_NAME`: فهرست ثبت توابع داخلی با هش کامل `phf`.
- `is_tikv_pushable`، `TiKvPushdownPolicy`، `PushdownGuard`: تشخیص‌دهنده‌های معانی پایین‌افکنی TiKV که برای زیرعبارت‌های مشترک در `ExprIr` نتیجه را حافظه‌ای ذخیره می‌کنند؛ پیچیدگی `O(V + E)`.
- `SchemaHint`، `ColumnHint`: نوع ایستای ستون‌ها و پارامترها، دقت `numeric` و قواعد مرتب‌سازی متن.

## توابع داخلی

- رشته: `lower`، `upper`، `casefold`، `length`، `substr`، `strpos`، `replace`، `split_part`، `like`، `ilike`، `format`؛ جستجوی زیررشته با `memchr::memmem` پشتیبانی می‌شود.
- عبارت منظم: تنها عملگرهای regex تعریف‌شده توسط کاربر و توابع `regexp_*` از `regex` و `fancy-regex` استفاده می‌کنند.
- زمان و UUID: `now`، `date_trunc`، `extract`، `age`، `timezone`، همچنین `uuidv4` و `uuidv7`.
- JSONB: توابع متناظر با `->`، `->>`، `#>`، `#>>`، `@>` و `?` که با `sonic-rs` پشتیبانی می‌شوند.
- ریاضیات و هش: `abs`، `ceil`، `floor`، `round`، `sqrt`، `power`، `crc32` و غیره.
- بردارها: `vec_l1_distance`، `vec_l2_distance`، `vec_cosine_distance`، `vec_negative_inner_product`، `vec_l2_norm`، `vec_dims`؛ ریزهسته با `VectorFloat32` مربوط به TiKV همخوان است.
- بررسی سرریز و تقسیم بر صفر برای اعداد صحیح گسترده (`i8` تا `u128`) به `anydb_int` واگذار شده است.

## هل‌دادن TiKV

- `ExactPushable`: عملگرهایی که معانی آن‌ها دقیقاً با TiKV هم‌ارز است؛ از جمله منطق سه‌ارزشی، `IS NULL`، مقایسهٔ اعداد صحیح و دودویی با طول ثابت، `vec_l2_norm` و `vec_dims`.
- `GuardPushable`: تنها پس از اثبات توسط لایهٔ اجرا که شرایط لازم برقرار است، قابل پایین‌افکنی است. عملگرهای اعشار شناور می‌طلبد عملوند و نتیجه هر دو مقدار متناهی باشند؛ تقسیم اعداد صحیح می‌طلبد مقسوم‌علیه صفر نباشد و خارج‌قسمت سرریز نکند؛ عملگرهای فاصلهٔ برداری می‌طلبد جمع‌شدن `f32` سرریز نکند؛ فاصلهٔ کسینوسی همچنین می‌طلبد بردار صفر نباشد؛ `numeric` نیز می‌طلبد دقت از ۳۸ رقم بیشتر نباشد.
- `LocalOnly`: عملگرهایی که نمی‌توان معانی آن‌ها را با TiKV هم‌خوان نگه داشت؛ مانند تبدیل اعشار شناور به صحیح، مقادیر `numeric` بدون محدودیت یا بیش از ۳۸ رقم، عملگرهای عبارت منظم `~`/`~*`، قواعد مرتب‌سازی غیر C، `JSONB` و `INET`، همچنین مقادیر ثابت `Int128`/`Uint128`/`Uuid` و پارامترهای جایگزین‌نشده‌ای که کامپایلر TiPB نمی‌تواند تولید کند.

## معناشناسی

- منطق سه‌ارزشی: `AND` و `OR` از ارزیابی کوتاه‌مقداری پشتیبانی می‌کنند؛ `NOT`، `IS [NOT] DISTINCT FROM`، `CASE`، `COALESCE` و `NULLIF` از معانی PostgreSQL پیروی می‌کنند.
- سرریز `22003` برمی‌گرداند؛ تقسیم بر صفر `22012` برمی‌گرداند.
- فیلتر گروهی تنها سطرهایی را نگه می‌دارد که نتیجه‌شان `TRUE` باشد؛ بردار انتخاب موجود با آن به‌صورت بیتی AND می‌شود.
