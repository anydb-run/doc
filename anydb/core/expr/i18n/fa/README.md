# anydb_expr

هستهٔ محاسباتیِ صرفِ اسکالرهای anydb.

عبارت‌ها به برشی تخت از نوع `ExprIr` کامپایل می‌شوند؛ همان IR هم ارزیابی تک‌سطریِ بدون تخصیص و هم ارزیی ریزدسته‌ایِ ستونیِ مبتنی بر `fearless_simd` را هدایت می‌کند. توابع داخلی، اسکالرهای پرکاربرد PostgreSQL 19، اعداد صحیحِ افزوده و JSONB را پوشش می‌دهند.

بدون وابستگی به تجزیه‌گر، فهرست‌بندی یا موتور ذخیره‌سازی، می‌تواند خارج از اتصال به پایگاه داده و به‌صورت آفلاین اجرا شود.

## استفاده

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// عبارت ثابت: 2 + 3، مستقیماً در بخش فقط‌خواندنی جای می‌گیرد.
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

// ارزیابی تک‌سطری: مقادیر ستون‌ها از طریق زمینهٔ ارزیابی فراهم می‌شوند.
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

// ارزیابی ستونی: همان IR، ریزدسته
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
batch.push_row(&[Datum::Int4(3)])?;
batch.push_row(&[Datum::Int4(9)])?;
batch.push_row(&[Datum::Null])?;

let filter = ExprIr::from_node_li(FILTER_NODE_LI);
eval_batch(&filter, ExprId(2), &mut batch, &[])?;
assert_eq!(batch.selected().collect::<Vec<_>>(), vec![1]);
# Ok::<(), anydb_expr::Error>(())
```

نمونهٔ کامل را در `examples/expr.rs` ببینید.

## ویژگی‌ها

به‌طور پیش‌فرض هیچ ویژگی لهجه‌ای فعال نمی‌شود و تنها هسته‌های اسکالر مستقل از لهجه و معانی PostgreSQL کامپایل می‌شوند.

- `pg`: معانی PostgreSQL و تشخیص قابلیت پس‌فرست.
- `mariadb`: حساب‌گری MariaDB، `ENUM`/`SET`، `YEAR`، تبدیل برداری به متن، JSON و ماژول `MATCH AGAINST`.
- `oracle`: توابع اختصاصی Oracle شامل `NVL`، `DECODE`، `TO_CHAR`، تاریخ و شاخه‌های عبارت منظم.

هر crate سطح بالا تنها لهجه‌ای را فعال می‌کند که عملاً آن را ارزیابی می‌کند؛ بنابراین Valkey و ساخت کنترل، عبارات لهجه‌ای SQL را کامپایل نمی‌کنند.

## رابط

- `ExprIr`، `ExprId`، `ExprNode`: درخت تخت عبارت که گره‌ها و آرگومان‌ها در دو برش جداگانه نگهداری می‌شوند و از ثابت‌های `'static const` و جمع‌شده در زمان کامپایل پشتیبانی می‌کنند.
- `EvalCtx`، `eval_row`: ارزیابی تک‌سطری با اجرای تکراری در فریم پشتهٔ ثابت؛ عملیات حسابی و مقایسه تخصیصی انجام نمی‌دهند.
- `eval_batch`، `eval_batch_project`: ارزیابی خُردبسته‌ای ستونی؛ فیلتر و بازتاب حسابی `int4` از SIMD استفاده می‌کنند، `SelVec` را به‌روزرسانی می‌کنند و نتایج با ارزیابی تک‌سطری یکسان است.
- `can_cast`، `type_class`: ماتریس تبدیل در زمان کامپایل که تبدیل ضمنی، تخصیصی و صریح را تمایز می‌دهد.
- `FuncId`، `FUNC_BY_NAME`: فهرست توابع داخلی با هش کامل `phf`.
- `is_tikv_pushable`، `TiKvPushdownPolicy`، `PushdownGuard`: تشخیص معانی پس‌فرست TiKV با حافظه‌سازی بر اساس زیرعبارات مشترک `ExprIr`، با پیچیدگی `O(V + E)`.
- `SchemaHint`، `ColumnHint`: نوع ایستای ستون‌ها و آرگومان‌ها، دقت `numeric` و قواعد مرتب‌سازی متن.

## توابع داخلی

- رشته: `lower`، `upper`، `casefold`، `length`، `substr`، `strpos`، `replace`، `split_part`، `like`، `ilike`، `format`؛ جستجوی زیررشته بر پایهٔ `memchr::memmem` است.
- عبارت منظم: تنها عملگرهای منظم کاربری و توابع `regexp_*` از `regex` و `fancy-regex` استفاده می‌کنند.
- زمان و UUID: `now`، `date_trunc`، `extract`، `age`، `timezone` و همچنین `uuidv4`، `uuidv7`.
- JSONB: توابع متناظر با `->`، `->>`، `#>`، `#>>`، `@>`، `?` بر پایهٔ `sonic-rs`.
- ریاضی و هش: `abs`، `ceil`، `floor`، `round`، `sqrt`، `power`، `crc32` و غیره.
- بردار: `vec_l1_distance`، `vec_l2_distance`، `vec_cosine_distance`، `vec_negative_inner_product`، `vec_l2_norm`، `vec_dims`؛ هسته‌های ریز با `VectorFloat32` TiKV یکسان است.
- بررسی سرریز و تقسیم بر صفر برای صحیح‌های گستردهٔ `i8` تا `u128` به `anydb_int` واگذار شده است.

## پس‌فرست TiKV

- `ExactPushable`: عملگرهایی با معانی کاملاً معادل: منطق سه‌ارزی، `IS NULL`، مقایسهٔ صحیح و باینری با طول ثابت، `vec_l2_norm` و `vec_dims`.
- `GuardPushable`: پس‌فرست تنها پس از اثبات شرایط در لایهٔ اجرا مجاز است. عملگرهای ممیز شناور مستلزم آن‌اند که عملوندها و نتیجه متناهی باشند؛ تقسیم صحیح مستلزم آن‌اند که مخرج ناصفر باشد و خارج‌قسمت سرریز نکند؛ فاصلهٔ برداری مستلزم آن‌اند که جمع `f32` سرریز نکند؛ فاصلهٔ کسینوسی نیز مستلزم آن‌اند که بردار ناصفر باشد؛ `numeric` مستلزم آن‌اند که دقت بیش از 38 نباشد.
- `LocalOnly`: عملگرهایی که با TiKV یکسان نیستند: تبدیل ممیز شناور به صحیح، `numeric` نامحدود یا بیش از 38 رقم، منظم `~`/`~*`، قواعد مرتب‌سازی غیر C، `JSONB` و `INET`؛ همچنین مقادیر ثابت `Int128`/`Uint128`/`Uuid` و آرگومان‌های جایگزین‌نشده که کامپایلر TiPB نمی‌تواند برایشان کد تولید کند.

## معانی

- منطق سه‌ارزی: `AND` و `OR` کوتاه‌مدارند؛ `NOT`، `IS [NOT] DISTINCT FROM`، `CASE`، `COALESCE`، `NULLIF` با PostgreSQL یکسان است.
- سرریز `22003` و تقسیم بر صفر `22012` برمی‌گرداند.
- فیلتر دسته‌ای تنها سطرهایی را نگه می‌دارد که نتیجه‌شان `TRUE` باشد؛ بردار انتخاب موجود به‌صورت بیتی با آن‌ها اشتراک می‌گیرد.
