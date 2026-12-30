# anydb_expr

anydb کا خالص کمپیوٹیشنل اسکیلر ایکسپریشن کرنل۔

اظہارات کو `ExprIr` کے فلیٹ سلق میں کمپائل کیا جاتا ہے؛ یہی درمیانی نمائندگی صفر تخصیسی ایک قطاری تعین اور `fearless_simd` پر مبنی کالم وار مائیکرو بیچ تعین دونوں کو چلاتی ہے۔ اندرونی افعال عام PostgreSQL 19 اسکیلر، وسیع انٹیجرز اور JSONB کو احاطہ کرتے ہیں۔

یہ پارسر، ڈائریکٹری یا اسٹوریج انجن پر انحصار نہیں کرتا، اور ڈیٹا بیس کنکشن کے بغیر آف لائن چل سکتا ہے۔

## استعمال

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// مستقل اظہار: 2 + 3، براہِ راست رڈ اُونلی سیکشن میں محفوظ۔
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

// مستقل فولڈنگ کمپائل وقت پر مکمل ہو جاتی ہے۔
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

// کالم وار تعین: وہی درمیانی نمائندگی مائیکرو بیچوں پر فلٹر لاگو کرتی ہے اور سیلکشن ویکٹر کو اپڈیٹ کرتی ہے۔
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

پہلے سے کوئی SQL ڈائیالیکٹ خصوصیات فعال نہیں ہوتیں؛ صرف ڈائیالیکٹ سے آزاد اسکیلر کورنل اور PostgreSQL سیمنٹکس کمپائل ہوتے ہیں۔

- `pg`: PostgreSQL سیمنٹکس اور پش ڈاؤن فیصلہ۔
- `mariadb`: MariaDB اعداد و حساب، `ENUM`/`SET`، `YEAR`، ویکٹر متن تبدیلی، JSON اور `MATCH AGAINST` ماڈیول۔
- `oracle`: Oracle کے مخصوص افعال، جن میں `NVL`، `DECODE`، `TO_CHAR`، تاریخ اور ریگولر ایکسپریشن برانچ شامل ہیں۔

ہر اپ سٹریم crate صرف اس ڈائیالیکٹ کو فعال کرتا ہے جس کے اظہارات عملی طور پر تعین کیے جاتے ہیں؛ اس لیے Valkey اور کنٹرول پلین بلڈز میں SQL ڈائیالیکٹ اظہارات کمپائل نہیں ہوتے۔

## انٹرفیسز

- `ExprIr`، `ExprId`، `ExprNode`：ایک فلیٹ ایکسپریشن ٹری، جس کے نودز اور پیرامیٹرز دو آزاد سلائسز میں محفوظ ہوتے ہیں، اور جو `'static const` کانسٹنٹس اور کمپائل ٹائم فولڈنگ کی حمایت کرتا ہے۔
- `EvalCtx`، `eval_row`：مقررہ اسٹیک فریم پر تکراری طور پر ہونے والا سطرِ واحد کوائل؛ حسابی اور تقابلی آپریشنز میموری کی گنجائش نہیں کرتے۔
- `eval_batch`، `eval_batch_project`：کالمی مائیکرو-بیچ کوائل؛ فلٹرنگ اور `int4` حسابی پروجیکشن SIMD استعمال کرتی ہے، `SelVec` کو اپڈیٹ کرتی ہے، اور سطرِ واحد کوائل کے مطابقت رکھنے والے نتائج پیدا کرتی ہے۔
- `can_cast`، `type_class`：کمپائل ٹائم کنورژن میٹرکس، جو ضمنی کنورژن، اسیائنمنٹ کنورژن اور صریح کنورژن میں فرق کرتا ہے۔
- `FuncId`، `FUNC_BY_NAME`：`phf` پرفیکٹ ہیش پر مبنی بلٹ اِن فنکشن رجسٹری۔
- `is_tikv_pushable`، `TiKvPushdownPolicy`، `PushdownGuard`：TiKV پش ڈاؤن سیمینٹکس کا فیصلہ کار، جو `ExprIr` میں مشترکہ ذیلی ایکسپریشنز کو میمورائز کرتا ہے، پیچیدگی `O(V + E)` ہے۔
- `SchemaHint`، `ColumnHint`：کالمز اور پیرامیٹرز کی اسٹیک ٹائپ، `numeric` پریسیژن اور متن کی سارٹنگ ترتیب۔

## بلٹ-اِن فنکشنز

- اسٹرنگز: `lower`، `upper`، `casefold`، `length`، `substr`، `strpos`، `replace`، `split_part`، `like`، `ilike`، `format`؛ سبسٹرنگ سرچ `memchr::memmem` کی مدد سے ہوتی ہے۔
- ریگولر ایکسپریشنز: صرف صارف کی جانب سے تعریف کردہ regex آپریٹرز اور `regexp_*` فنکشنز `regex` اور `fancy-regex` استعمال کرتے ہیں۔
- وقت اور UUID: `now`، `date_trunc`، `extract`، `age`، `timezone`، نیز `uuidv4` اور `uuidv7`۔
- JSONB: `->`، `->>`، `#>`، `#>>`، `@>` اور `?` سے مطابقت رکھنے والے فنکشنز، جو `sonic-rs` کی مدد سے چلتے ہیں۔
- ریاضی اور ہیش: `abs`، `ceil`، `floor`، `round`، `sqrt`، `power`، `crc32` وغیرہ۔
- ویکٹرز: `vec_l1_distance`، `vec_l2_distance`، `vec_cosine_distance`، `vec_negative_inner_product`، `vec_l2_norm`، `vec_dims`؛ مائیکرو کرنل TiKV کے `VectorFloat32` کے مطابقت رکھتا ہے۔
- توسیع شدہ صحیح اعداد (`i8` سے `u128` تک) کے اوورفلو اور صفر سے تقسیم کی جانچ `anydb_int` پر سپرد ہے۔

## TiKV پش ڈاؤن

- `ExactPushable`: TiKV کے ساتھ معنوی طور پر مکمل طور پر ہم معنی آپریٹر، جس میں تریقی منطق، `IS NULL`، صحیح اعداد اور مستقل طول والے بائنری اعداد کا موازنہ، `vec_l2_norm` اور `vec_dims` شامل ہیں۔
- `GuardPushable`: صرف اس صورت میں نیچے دھکیلے جا سکتے ہیں جب تنفيذی تہہ میں مطلوبہ شرائط پوری ہونے کا ثبوت مل جائے۔ فلٹنگ آپریٹرز کے لیے ضروری ہے کہ آپرینڈز اور نتیجہ سبھی محدود اعداد ہوں؛ صحیح تقسیم کے لیے ضروری ہے کہ مقسوم علیہ صفر نہ ہو اور خارج قسمت اوورفلو نہ ہو؛ ویکٹر فاصلے کے آپریٹرز کے لیے ضروری ہے کہ `f32` کا تجمعی عمل اوورفلو نہ ہو؛ کوسائن فاصلے کے لیے مزید ضروری ہے کہ ویکٹر غیر صفر ہو؛ `numeric` کے لیے ضروری ہے کہ درستگی 38 ارقام سے تجاوز نہ کرے۔
- `LocalOnly`: وہ آپریٹر جو TiKV کے ساتھ معنوی مطابقت برقرار نہیں رکھ سکتے، مثلاً فلٹنگ اعداد کو صحیح اعداد میں تبدیل کرنا، بے حد یا 38 ارقام سے زیادہ درستگی والے `numeric` اعداد، ریگولر ایکسپریشنز `~`/`~*`، غیر C ترتیبی قواعد، `JSONB` اور `INET`، نیز TiPB کمپائلر کے لیے تیار نہ کیے جا سکنے والے `Int128`/`Uint128`/`Uuid` لیٹرز اور غیر متبادل پیرامیٹر۔

## معنویات

- تریقی منطق: `AND` اور `OR` شارٹ-سرکٹ اویلیویشن کی حمایت کرتے ہیں؛ `NOT`، `IS [NOT] DISTINCT FROM`، `CASE`، `COALESCE` اور `NULLIF` PostgreSQL کے معانی کی پیروی کرتے ہیں۔
- اوورفلو کی صورت میں `22003` واپس کیا جاتا ہے؛ صفر سے تقسیم کی صورت میں `22012` واپس کیا جاتا ہے۔
- بچھ ہوئے فلٹرنگ میں صرف وہ سطریں برقرار رکھی جاتی ہیں جن کا نتیجہ `TRUE` ہو؛ موجودہ انتخابی ویکٹر پر بٹ وائز AND عمل کیا جائے گا۔
