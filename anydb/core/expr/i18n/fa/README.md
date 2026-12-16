# anydb_expr

هستهٔ محاسبات خالصِ عبارت‌های اسکالر anydb.

عبارات به یک برش مسطح از `ExprIr` کامپایل می‌شوند؛ همان IR هم ارزیابی تک‌ردیفی بدون تخصیص و هم ارزیی میکروبِچ ستونی مبتنی بر `fearless_simd` را هدایت می‌کند. توابع داخلی، اسکالرهای رایج PostgreSQL 19، اعداد صحیح گسترده و JSONB را پوشش می‌دهند.

هیچ وابستگی‌ای به پارسر، کاتالوگ یا موتور ذخیره‌سازی ندارد و می‌تواند بدون اتصال به پایگاه‌داده، آفلاین اجرا شود.

## استفاده

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// عبارت ثابت: 2 + 3، مستقیماً در بخش فقط-خواندنی قرار دارد.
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

// ساده‌سازی ثابت در زمان کامپایل انجام می‌شود.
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

// ارزیابی ستونی: همان IR یک میکروبِچ را فیلتر کرده و بردار انتخاب را به‌روزرسانی می‌کند.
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

برای یک مثال کامل، به `examples/expr.rs` مراجعه کنید.

## ویژگی‌ها

به‌طور پیش‌فرض، هیچ ویژگی گویشی فعال نیست؛ تنها هسته اسکالر مستقل از گویش و معانی PostgreSQL کامپایل می‌شوند.

- `pg`: معانی PostgreSQL و تعیین انتقال به پایین.
- `mariadb`: محاسبات حسابی MariaDB، `ENUM`/`SET`، `YEAR`، تبدیل متن برداری، JSON و ماژول `MATCH AGAINST`.
- `oracle`: توابع مخصوص Oracle، از جمله `NVL`، `DECODE`، `TO_CHAR`، شاخه‌های تاریخ و عبارات منظم.

هر کرات بالادستی تنها آن گویش‌هایی را فعال می‌کند که واقعاً ارزیابی می‌کند؛ بنابراین، ساخت‌های Valkey و کنترل‌پلین عبارات گویش SQL را کامپایل نمی‌کنند.

## رابط‌ها

- `ExprIr`, `ExprId`, `ExprNode`: یک درخت عبارت تخت که در آن گره‌ها و آرگومان‌ها در دو برش جداگانه ذخیره می‌شوند و از مقادیر ثابت `'static const` و جمع‌وجور در زمان کامپایل پشتیبانی می‌کنند.
- `EvalCtx`, `eval_row`: ارزیابی تک‌سطری که به‌صورت تکرارشونده روی یک فریم پشته ثابت اجرا می‌شود؛ عملیات حسابی و مقایسه‌ها هیچ تخصیصی انجام نمی‌دهند.
- `eval_batch`, `eval_batch_project`: ارزیابی ریزدسته‌ای ستونی؛ فیلتر کردن و پروژه‌های حسابی `int4` از SIMD استفاده می‌کنند، `SelVec` را به‌روزرسانی می‌کنند و نتایجی سازگار با ارزیابی تک‌سطری تولید می‌کنند.
- `can_cast`, `type_class`: یک ماتریس تبدیل در زمان کامپایل که تبدیل‌های ضمنی، انتسابی و صریح را از یکدیگر متمایز می‌کند.
- `FuncId`, `FUNC_BY_NAME`: یک پایگاه ثبت توابع داخلی که از هش کامل `phf` استفاده می‌کند.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: تعیین معانی هل‌دادن TiKV که روی زیرعبارات مشترک در `ExprIr` با پیچیدگی `O(V + E)` به‌صورت حافظه‌یابی می‌شود.
- `SchemaHint`, `ColumnHint`: نوع ایستا، دقت `numeric` و مرتب‌سازی متنی برای ستون‌ها و پارامترها.

## توابع داخلی

- رشته‌ها: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`؛ جست‌وجوی زیررشته از `memchr::memmem` پشتیبانی می‌کند.
- عبارات منظم: تنها عملگرهای منظم تعریف‌شده توسط کاربر و توابع `regexp_*` از `regex` و `fancy-regex` استفاده می‌کنند.
- زمان و UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` و همچنین `uuidv4` و `uuidv7`.
- JSONB: توابع متناظر با `->`, `->>`, `#>`, `#>>`, `@>` و `?` که از `sonic-rs` پشتیبانی می‌کنند.
- ریاضیات و هش‌سازی: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` و غیره.
- بردارها: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`؛ ریزهسته با `VectorFloat32` مربوط به TiKV سازگار است.
- بررسی‌های سرریز و تقسیم‌بر-صفر برای اعداد صحیح گسترده‌شده (`i8` تا `u128`) به `anydb_int` واگذار شده‌اند.

## هل‌دادن TiKV

- `ExactPushable`: عملگرهایی که معانی آن‌ها کاملاً معادل TiKV است، از جمله منطق سه‌ارزشی، `IS NULL`، مقایسه‌های عدد صحیح و باینری با طول ثابت، `vec_l2_norm` و `vec_dims`.
- `GuardPushable`: تنها پس از آن‌که لایه اجرا شرایط موردنیاز را اثبات کند، قابل فشار است. عملگرهای ممیز شناور ایجاب می‌کنند عملوندها و نتایج متناهی باشند؛ تقسیم اعداد صحیح مقسوم‌علیه ناصفر و خارج‌قسمتی را می‌طلبد که سرریز نشود؛ عملگرهای فاصله برداری نیازمندند که انباشت `f32` سرریز نشود؛ فاصله کسینوسی به‌علاوه بردارهای ناصفر را می‌طلبد؛ `numeric` دقتی بیش از ۳۸ رقم را نمی‌پذیرد.
- `LocalOnly`: عملگرهایی که نمی‌توان آن‌ها را با TiKV سازگار نگه داشت، مانند تبدیل ممیز شناور به عدد صحیح، مقادیر `numeric` نامحدود یا دارای بیش از ۳۸ رقم، عبارت‌های منظم `~`/`~*`، مرتب‌سازی‌های غیر-C، `JSONB` و `INET`، همچنین مقادیر ثابت `Int128`/`Uint128`/`Uuid` و پارامترهای جایگزین‌نشده‌ای که کامپایلر TiPB قادر به تولید آن‌ها نیست.

## معناشناسی

- منطق سه‌ارزشی: `AND` و `OR` کوتاه‌مدار هستند؛ `NOT`، `IS [NOT] DISTINCT FROM`، `CASE`، `COALESCE` و `NULLIF` از معناشناسی PostgreSQL پیروی می‌کنند.
- سرریز، `22003` برمی‌گرداند؛ تقسیم بر صفر، `22012` برمی‌گرداند.
- پالایش دسته‌ای تنها سطرهایی را نگه می‌دارد که نتیجه آن‌ها `TRUE` باشد؛ بردار انتخاب موجود به‌صورت بیتی با آن اشتراک داده می‌شود.
