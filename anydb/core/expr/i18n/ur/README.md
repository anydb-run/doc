# anydb_expr

anydb کا خالص کمپیوٹیشنل اسکیلر ایکسپریشن کرنل۔

ایکسپریشنز کو `ExprIr` کے ایک فلیٹ سلائس میں کمپائل کیا جاتا ہے؛ یہی IR صفر-الوکیشن سنگل-رو ایویلیویشن اور `fearless_simd` پر مبنی کالمی مائیکرو-بیچ ایویلیویشن، دونوں کو چلاتا ہے۔ اندرونی فنکشنز میں PostgreSQL 19 کے عام اسکیلرز، توسیع یافتہ صحیح اعداد اور JSONB شامل ہیں۔

اس کا پارسر، کیٹلاگ یا اسٹوریج انجن سے کوئی انحصار نہیں، اور یہ ڈیٹا بیس کنکشن کے بغیر آف لائن چل سکتا ہے۔

## استعمال

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// مستقل ایکسپریشن: 2 + 3، جو براہِ راست ریڈ-اونلی سگمنٹ میں موجود ہے۔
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

// سنگل-رو ایویلیویشن: کالم کی قدریں ایویلیویشن کنٹیکسٹ فراہم کرتا ہے۔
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

// کالمی ایویلیویشن: یہی IR ایک مائیکرو-بیچ کو فلٹر کرتا ہے اور سلیکشن ویکٹر کو اپ ڈیٹ کرتا ہے۔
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

مکمل مثال کے لیے `examples/expr.rs` دیکھیں۔

## فیچرز

بطور ڈیفالٹ، کوئی بھی ڈائیلیکٹ فیچر فعال نہیں ہوتا؛ صرف ڈائیلیکٹ سے آزاد اسکیلر کرنل اور PostgreSQL سیمینٹکس کمپائل کیے جاتے ہیں۔

- `pg`: PostgreSQL سیمینٹکس اور پُش ڈاؤن کا تعین۔
- `mariadb`: MariaDB کا حسابی عمل، `ENUM`/`SET`، `YEAR`، ویکٹر متن کی تبدیلی، JSON، اور `MATCH AGAINST` ماڈیول۔
- `oracle`: Oracle مخصوص فنکشنز، جن میں `NVL`، `DECODE`، `TO_CHAR`، تاریخ اور ریگولر ایکسپریشن برانچز شامل ہیں۔

ہر اپ اسٹریم کریٹ صرف انہی ڈائی لیکٹس کو فعال کرتا ہے جنہیں وہ حقیقتاً جانچتا ہے؛ لہٰذا Valkey اور کنٹرول-پلین تعمیرات SQL ڈائی لیکٹ اظہار کو کمپائل نہیں کرتیں۔

## انٹرفیسز

- `ExprIr`, `ExprId`, `ExprNode`: ایک فلیٹ ایکسپریشن ٹری جس میں نوڈز اور آرگومنٹس دو الگ سلائسز میں محفوظ ہوتے ہیں، اور جو `'static const` مستقلات اور کمپائل-ٹائم فولڈنگ کی حمایت کرتا ہے۔
- `EvalCtx`, `eval_row`: ایک فکسڈ اسٹیک فریم پر تکراری طور پر انجام دیا جانے والا سنگل-رو ایویلیویشن؛ حسابی اور تقابلی آپریشنز کوئی الوکیشن نہیں کرتے۔
- `eval_batch`, `eval_batch_project`: کالمی مائیکرو-بیچ ایویلیویشن؛ فلٹرنگ اور `int4` حسابی پروجیکشنز SIMD استعمال کرتے ہیں، `SelVec` کو اپ ڈیٹ کرتے ہیں، اور سنگل-رو ایویلیویشن کے مطابقت رکھنے والے نتائج فراہم کرتے ہیں۔
- `can_cast`, `type_class`: ایک کمپائل-ٹائم کاسٹ میٹرکس جو ضمنی، تفویضی اور صریح کاسٹس میں امتیاز کرتا ہے۔
- `FuncId`, `FUNC_BY_NAME`: `phf` پر فند ہیشنگ استعمال کرنے والا ایک بلٹ-اِن فنکشن رجسٹری۔
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV پش ڈاؤن سیمینٹکس کا تعین، جسے `ExprIr` میں عام ذیلی اظہار پر میموائز کیا جاتا ہے اور جس کی پیچیدگی `O(V + E)` ہے۔
- `SchemaHint`, `ColumnHint`: کالمز اور پیرامیٹرز کے لیے اسٹاتک ٹائپ، `numeric` پریسیژن، اور ٹیکسٹ کولیشن۔

## بلٹ-اِن فنکشنز

- سٹرنگز: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; سب سٹرنگ تلاش `memchr::memmem` پر مبنی ہے۔
- ریگولر ایکسپریشنز: صرف صارف کی جانب سے متعین ریگ ایکسپریشن آپریٹرز اور `regexp_*` فنکشنز ہی `regex` اور `fancy-regex` استعمال کرتے ہیں۔
- وقت اور UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, نیز `uuidv4` اور `uuidv7`۔
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, اور `?` سے مطابقت رکھنے والے فنکشنز، جو `sonic-rs` پر مبنی ہیں۔
- ریاضیات اور ہیشنگ: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, اور مزید۔
- ویکٹرز: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; مائیکرو کرنل TiKV کے `VectorFloat32` کے مطابقت رکھتا ہے۔
- وسیع پیمانے پر صحیح اعداد (`i8` سے `u128` تک) کے لیے اوورفلو اور صفر سے تقسیم کی جانچ `anydb_int` کو سونپی جاتی ہے۔

## TiKV پش ڈاؤن

- `ExactPushable`: وہ آپریٹرز جن کی سیمینٹکس TiKV کے مکمل طور پر ہم معنی ہیں، جن میں تین قدری منطق، `IS NULL`، صحیح اور فکسڈ-لینتھ بائنری تقابلات، `vec_l2_norm`، اور `vec_dims` شامل ہیں۔
- `GuardPushable`: صرف اس صورت میں دھکیلنے کے قابل جب ایگزیکیوشن لیئر مطلوبہ شرائط کو ثابت کر دے۔ فلوٹنگ پوائنٹ آپریٹرز کے لیے آپرینڈز اور نتائج کا محدود ہونا ضروری ہے؛ صحیح عددی تقسیم کے لیے غیر صفر مقسوم علیہ اور ایسا خارج قسمت ضروری ہے جو اوورفلو نہ کرے؛ ویکٹر-فاصلہ آپریٹرز کے لیے `f32` اکائی میں اوورفلو نہ ہونا ضروری ہے؛ کوسائن فاصلے کے لیے اضافی طور پر غیر صفر ویکٹرز ضروری ہیں؛ `numeric` کے لیے 38 ہندسوں سے زیادہ کی درستگی کی اجازت نہیں۔
- `LocalOnly`: وہ آپریٹرز جو TiKV کے ساتھ مطابقت برقرار نہیں رکھ سکتے، مثلاً فلوٹ سے صحیح عدد میں تبدیلی، غیر محدود یا 38 ہندسوں سے زیادہ کی `numeric` قدریں، ریگولر ایکسپریشن `~`/`~*`، غیر-C کولیشنز، `JSONB` اور `INET`، نیز `Int128`/`Uint128`/`Uuid` لٹلز اور وہ غیر تبدیل شدہ پیرامیٹرز جنہیں TiPB کمپائلر پیدا نہیں کر سکتا۔

## معنویات

- تین قدری منطق: `AND` اور `OR` شارٹ سرکٹ کرتے ہیں؛ `NOT`، `IS [NOT] DISTINCT FROM`، `CASE`، `COALESCE`، اور `NULLIF` PostgreSQL کی معنویات کی پیروی کرتے ہیں۔
- اوورفلو کی صورت میں `22003` واپس ملتا ہے؛ صفر سے تقسیم کی صورت میں `22012` واپس ملتا ہے۔
- بیچ فلٹرنگ صرف ان قطاروں کو برقرار رکھتی ہے جن کا نتیجہ `TRUE` ہو؛ موجودہ انتخابی ویکٹر کے ساتھ بٹ وائز انٹرسیکشن کی جاتی ہے۔
