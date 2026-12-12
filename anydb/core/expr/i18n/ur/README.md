# anydb_expr

anydb کا خالص حسابی اسکیلر ایکسپریشن کرنل۔

ایکسپریشنز کو ہموار سلائس `ExprIr` میں کمپائل کیا جاتا ہے؛ ایک ہی IR بیک وقت زیرو-الوکیشن سنگل-لائن ایویلیویشن اور `fearless_simd` پر مبنی کالمی مائیکرو-بیچ ایویلیویشن کو چلاتا ہے۔ اندرونی فنکشنز PostgreSQL 19 کے عام اسکیلر فنکشنز، توسیعی صحیح اعداد اور JSONB کو کور کرتے ہیں۔

یہ پارسر، ڈائریکٹری یا اسٹوریج انجن پر منحصر نہیں، اس لیے ڈیٹا بیس کنکشن کے بغیر آف لائن چل سکتا ہے۔

## استعمال

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// مستقل ایکسپریشن: 2 + 3، براہِ راست صرف پڑھنے کے قابل حصے میں رہتا ہے۔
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

// مستقل فولڈنگ کمپائل ٹائم پر مکمل ہو جاتی ہے۔
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// سنگل-لائن ایویلیویشن: کالم کی قدریں ایویلیویشن کونٹیکسٹ فراہم کرتی ہیں۔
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

// کالمی ایویلیویشن: ایک ہی IR مائیکرو-بیچ کو فلٹر کرتا ہے اور سلیکشن ویکٹر کو اپ ڈیٹ کرتا ہے۔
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

مکمل مثال `examples/expr.rs` میں موجود ہے۔

## خصوصیات

بطور ڈیفالٹ کوئی بھی ڈائی لیکٹ خصوصیت فعال نہیں ہوتی؛ صرف ڈائی لیکٹ سے آزاد اسکیلر کرنل اور PostgreSQL سیمینٹکس کمپائل کیے جاتے ہیں۔

- `pg`: PostgreSQL سیمینٹکس اور پُش ڈاؤن فیصلہ سازی۔
- `mariadb`: MariaDB کا حسابی عمل، `ENUM`/`SET`، `YEAR`، ویکٹر متن کی تبدیلی، JSON اور `MATCH AGAINST` ماڈیول۔
- `oracle`: Oracle مخصوص فنکشنز، جن میں `NVL`، `DECODE`، `TO_CHAR`، تاریخ اور ریگولر ایکسپریشن برانچز شامل ہیں۔

ہر بالائی لیول crate صرف اسی ڈائی لیکٹ کو فعال کرتا ہے جس کی اسے واقعی ایویلیویشن کی ضرورت ہو؛ اسی لیے Valkey اور کنٹرول پلین بلڈز SQL ڈائی لیکٹ ایکسپریشنز کمپائل نہیں کرتے۔

## انٹرفیس

- `ExprIr`، `ExprId`، `ExprNode`: ہموار ایکسپریشن ٹری؛ نوڈز اور پیرامیٹر دو الگ سلائسز میں محفوظ ہوتے ہیں، اور `'static const` مستقلات اور کمپائل ٹائم فولڈنگ کی حمایت کرتے ہیں۔
- `EvalCtx`، `eval_row`: سنگل-لائن ایویلیویشن؛ مقررہ اسٹیک فریم کے ذریعے تکراری طور پر اجرا ہوتا ہے، اور حسابی و تقابلی عملوں میں کوئی الوکیشن نہیں ہوتی۔
- `eval_batch`، `eval_batch_project`: کالمی مائیکرو-بیچ ایویلیویشن؛ فلٹرنگ اور `int4` حسابی پرویکشن SIMD استعمال کرتے ہیں، `SelVec` کو اپ ڈیٹ کرتے ہیں، اور نتائج سنگل-لائن ایویلیویشن کے مطابق ہوتے ہیں۔
- `can_cast`، `type_class`: کمپائل ٹائم کنورژن میٹرکس، جو ضمنی، اسائنمنٹ اور صریح کنورژنز میں فرق کرتا ہے۔
- `FuncId`، `FUNC_BY_NAME`: `phf` پرفیکٹ ہیش پر مبنی اندرونی فنکشن رجسٹری۔
- `is_tikv_pushable`، `TiKvPushdownPolicy`، `PushdownGuard`: TiKV پُش ڈاؤن سیمینٹکس کی فیصلہ سازی؛ `ExprIr` کے مشترکہ ذیلی ایکسپریشنز کو میمورائز کرتی ہے، اور پیچیدگی `O(V + E)` ہے۔
- `SchemaHint`، `ColumnHint`: کالمز اور پیرامیٹرز کے اسٹاتک ٹائپس، `numeric` کی پسیسین اور متن کی سارٹنگ ترتیبات۔

## اندرونی فنکشنز

- سٹرنگز: `lower`، `upper`، `casefold`، `length`، `substr`، `strpos`، `replace`، `split_part`، `like`، `ilike`، `format`؛ سب اسٹرنگ تلاش `memchr::memmem` پر مبنی ہے۔
- ریگولر ایکسپریشنز: صرف صارف کے ریگولر آپریٹرز اور `regexp_*` فنکشنز `regex` اور `fancy-regex` استعمال کرتے ہیں۔
- وقت اور UUID: `now`، `date_trunc`، `extract`، `age`، `timezone`، نیز `uuidv4` اور `uuidv7`۔
- JSONB: `->`، `->>`، `#>`، `#>>`، `@>` اور `?` سے مطابقت رکھنے والے فنکشنز، جو `sonic-rs` پر مبنی ہیں۔
- ریاضی اور ہیش: `abs`، `ceil`، `floor`، `round`، `sqrt`، `power`، `crc32` وغیرہ۔
- ویکٹرز: `vec_l1_distance`، `vec_l2_distance`، `vec_cosine_distance`، `vec_negative_inner_product`، `vec_l2_norm`، `vec_dims`؛ مائیکرو کرنل TiKV کے `VectorFloat32` کے مطابق ہے۔
- توسیعی صحیح اعداد `i8` سے `u128` تک اوورفلو اور صفر سے تقسیم کی جانچ `anydb_int` کو سپرد کی جاتی ہے۔

## TiKV پُش ڈاؤن

- `ExactPushable`: تری قدری منطق، `IS NULL`، صحیح اعداد اور مقررہ طول والے بائنری تقابلات، `vec_l2_norm` اور `vec_dims` جیسے آپریٹرز جن کی سیمینٹکس مکمل طور پر مساوی ہے۔
- `GuardPushable`: پُش ڈاؤن کرنے سے پہلے ایگزیکشن لیول پر شرائط کا ثبوت درکار ہوتا ہے۔ فلٹ آپریٹرز کے لیے آپریٹنڈز اور نتائج محدود ہونے چاہییں؛ صحیح تقسیم کے لیے ڈیوائیڈر غیر صفر اور کوٹینٹ اوورفلو سے پاک ہونا چاہیے؛ ویکٹر فاصلوں کے لیے `f32` جمع اوورفلو نہیں ہونا چاہیے؛ کوسائن فاصلے کے لیے غیر صفر ویکٹرز بھی ضروری ہیں؛ `numeric` کی پسیسین 38 سے تجاوز نہیں کر سکتی۔
- `LocalOnly`: فلٹ کو صحیح اعداد میں تبدیل کرنا، بے حد یا 38 بٹس سے زیادہ `numeric`، ریگولر `~`/`~*`، غیر C سارٹنگ ترتیبات، `JSONB` اور `INET` جیسے آپریٹرز جن کی TiKV کے ساتھ مطابقت قائم نہیں کی جا سکتی، نیز TiPB کمپائلر کے لیے قابلِ نفاذ نہ ہونے والے `Int128`/`Uint128`/`Uuid` لیٹرز اور غیر متبادل پیرامیٹر۔

## سیمینٹکس

- تری قدری منطق: `AND` اور `OR` شارٹ-سرکٹ کرتے ہیں؛ `NOT`، `IS [NOT] DISTINCT FROM`، `CASE`، `COALESCE`، `NULLIF` اور PostgreSQL کے مطابق ہیں۔
- اوورفلو پر `22003` اور صفر سے تقسیم پر `22012` واپس کیا جاتا ہے۔
- بیچ فلٹرنگ صرف ان سطحوں کو رکھتی ہے جن کا نتیجہ `TRUE` ہو؛ موجودہ سلیکشن ویکٹرز کا بٹ وائز انٹرسیکشن لیا جاتا ہے۔
