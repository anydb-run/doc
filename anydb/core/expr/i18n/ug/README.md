# anydb_expr

anydb نىڭ ساپ ھېسابلاش سكالار ئىپادە يادروسىدۇر.

ئىپادىلەر `ExprIr` نىڭ تەكشى كېسىكىگە كومپىلياتسىيە قىلىنىدۇ؛ ئوخشاش IR نۆل ئالماشتۇرۇش بىر قۇرلۇق باھالاش ۋە `fearless_simd` غا ئاساسلانغان ئۆستەڭلىك مىكرو-توپلام باھالاشنى بىرلا ۋاقىتتا باشقۇرىدۇ. ئىچكى قۇرۇلغان فۇنكسىيەلەر PostgreSQL 19 دىكى ئادەتتىكى سكالارلارنى، كېڭەيتىلگەن پۈتۈن سانلارنى ۋە JSONB نى قاپلايدۇ.

ئۇنىڭ پارسلىغۇچ، كاتالوگ ياكى ساقلاش ماتورىغا بېقىنىدىغان مۇناسىۋىتى يوق، شۇڭا سانلىق مەلۇمات ئالاقىسىسىز توردىن سىرت يۈرگۈزۈلىدۇ.

## ئىشلىتىش

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// تۇراقلىق ئىپادە: 2 + 3، بىۋاسىتە ئوقۇشقا بولىدىغان سېگمېنتتا ساقلىنىدۇ.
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

// تۇراقلىق قىسقارتىش كومپىلياتسىيە ۋاقتىدا پۈتۈنلىنىدۇ.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// بىر قۇرلۇق باھالاش: ئۆستەڭ قىممەتلىرى باھالاش مۇھىتى تەرىپىدىن تەمىنلىنىدۇ.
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

// ئۆستەڭلىك باھالاش: ئوخشاش IR بىر مىكرو-توپلامنى سۈزۈپ، تاللاش ۋېكتورىنى يېڭىلايدۇ.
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

تولۇق مىسال ئۈچۈن `examples/expr.rs` نى كۆرۈڭ.

## ئالاھىدىلىكلەر

كۆڭۈلدىكى ھالەتتە ھېچقانداق دىئالېكت ئالاھىدىلىكى قوزغىتىلمىغان بولۇپ، پەقەت دىئالېكتتىن مۇستەقىل سكالار يادروسى ۋە PostgreSQL مەنىسىلا كومپىلياتسىيە قىلىنىدۇ.

- `pg`: PostgreSQL مەنىسى ۋە ئاستقا يۆتكەشنى بەلگىلەش.
- `mariadb`: MariaDB ھېسابلاشلىرى، `ENUM`/`SET`، `YEAR`، ۋېكتورلۇق تېكىست ئايلاندۇرۇش، JSON ۋە `MATCH AGAINST` مودۇلى.
- `oracle`: Oracle غا خاس فۇنكسىيەلەر، شۇ جۈملىدىن `NVL`، `DECODE`، `TO_CHAR`، ۋاقىت ۋە رېگۇلياتىپ ئىپادە تارماقلىرى.

ھەر بىر يۇقىرى crate پەقەت ھەقىقىي ھېسابلىغۇچى داياتىملىرىنىلا ئاكتىپلايدۇ؛ شۇڭا Valkey ۋە control-plane قۇرۇلما بۇ تۈرلەر SQL داياتىم ئىپادىلىرىنى تەرجىمە قىلمايدۇ.

## ئارايۈزىلەر

- `ExprIr`, `ExprId`, `ExprNode`: تۈگۈن ۋە ئارگۇمېنتلار ئىككى ئايرىم slice دا ساقلىنىدىغان تەك ئىپادە دەرىخىسى؛ `'static const` توختۇرمىلارنى ۋە تەرجىمە ۋاقتىدىن ھەسەل قىلىشنى قوللايدۇ.
- `EvalCtx`, `eval_row`: بىر قاتارلىق باھالاش مۇقىي stack frame ئۈستىدە قايتمۇ قайت ئىجرا قىلىنىدۇ؛ ئارىفمېتىك ۋە سېلىشتۇرۇش ھېسابلار ھېچقانداق allocation قىلمايدۇ.
- `eval_batch`, `eval_batch_project`: سütünچە micro-batch باھالاش؛ سۈزۈش ۋە `int4` ئارىفمېتىك projection لار SIMD نى ئىشلىتىپ، `SelVec` نى يېڭىلايدۇ ۋە بىر قاتارلىق باھالاش بىلەن ئوخشاش نەتىجىلەرنى بېرىدۇ.
- `can_cast`, `type_class`: تەرجىمە ۋاقتىدىن cast ماترىتسىسى؛ implicit، assignment ۋە explicit cast لارنى پەرقلەندۈرىدۇ.
- `FuncId`, `FUNC_BY_NAME`: `phf` perfect hashing نى ئىشلىتىدىغان كىرىلمە funktسىيە قېتىلمىسى.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV pushdown مەنىلەرنى بەلگىلەش؛ `ExprIr` دىكى ئورتاق قىسىم ئىپادىلەر ئۈستىدە memoized بولۇپ، `O(V + E)` مۇرەككەپلىكىدە.
- `SchemaHint`, `ColumnHint`: سütونلار ۋە پىARAMېTR لار ئۈچۈن مۇقىي type، `numeric` ئېنىقلىق ۋە تېكىست collation.

## كىرىلمە funktسىيەلەر

- تېكىست: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`؛ substring ئىزدەش `memchr::memmem` تەرىپىدىن قوللىنىلىدۇ.
- رېگۇلار ئىپادىلەر: پەقەت ئىشلىتىگۈچى ئېنىقلانغان regex operator لار ۋە `regexp_*` funktسىيەلىرى `regex` ۋە `fancy-regex` نى ئىشلىتىدۇ.
- ۋاقىت ۋە UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`، شۇنداقلا `uuidv4` ۋە `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, ۋە `?` غا ماس funktسىيەلەر؛ `sonic-rs` تەرىپىدىن قوللىنىلىدۇ.
- ماتېماتىكا ۋە hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` قاتارلىق.
- ۋېكتورلار: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`؛ micro-kernel TiKV نىڭ `VectorFloat32` بىلەن ماسلاشقان.
- كەڭەيتىلگەن پۈتۈن سانلار ئۈچۈن (`i8` دىن `u128` غىچە) تېھىپ كېتىش ۋە نۇلغا بۆلۈش تەكشۈرۈشلىرى `anydb_int` غا ۋەپالەنلىتىلىدۇ.

## TiKV pushdown

- `ExactPushable`: TiKV بىلەن تولۇق ئوخشاش مەنىگە ئىگە operator لار؛ ئۈچ قىممەتلىك logic، `IS NULL`، پۈتۈن سان ۋە مۇقىي ئۇزۇنلۇقتىكى binary سېلىشتۇرۇشلار، `vec_l2_norm` ۋە `vec_dims` قاتارلىقلارنى ئۆز ئىچىگە ئالىدۇ.
- `GuardPushable`: پەقەت ئىجرا قاتلىمى تەلەپ قىلىنغان شەرتلەرنى ئىسپاتلىغاندىن كېيىنلا ئىتتىرىشكە بولىدۇ. ئۈزۈك نومۇرلۇق ئوپېراتورلار ئوپېراندلار ۋە نەتىجىلەرنىڭ چەكلىك بولۇشىنى تەلەپ قىلىدۇ؛ پۈتۈن سان بۆلۈش نۆل بولمىغان بۆلگۈچ ۋە ئېشىپ كەتمىگەن بۆلۈنمە نەتىجىسىنى تەلەپ قىلىدۇ؛ ۋېكتور ئارىلىقى ئوپېراتورلىرى `f32` يىغىندىسىنىڭ ئېشىپ كەتمەسلىكىنى تەلەپ قىلىدۇ؛ كوسىنۇس ئارىلىقى بۇنىڭدىن باشقا نۆل بولمىغان ۋېكتورلارنىمۇ تەلەپ قىلىدۇ؛ `numeric` 38 خانىدىن ئېشىپ كەتمەيدىغان ئېنىقلىقنى تەلەپ قىلىدۇ.
- `LocalOnly`: TiKV بىلەن بىر خىللىكى ساقلىغىلى بولمايدىغان ئوپېراتورلار، مەسىلەن، ئۈزۈك نومۇردىن پۈتۈن سانغا ئايلاندۇرۇش، چەكسىز ياكى 38 خانىدىن كۆپ `numeric` قىممەتلىرى، رېگۇلياتىپ ئىپادە `~`/`~*`، C بولمىغان سېلىشتۇرۇش تەرتىپلىرى، `JSONB` ۋە `INET`، شۇنداقلا `Int128`/`Uint128`/`Uuid` لىتېراللىرى ۋە TiPB تەرجىمە قىلغۇچىسى چىقىرالمىغان ئالماشتۇرۇلمىغان پارامېتىرلار.

## مەنىۋىيەت

- ئۈچ قىممەتلىك لوگىكا: `AND` ۋە `OR` قىسقا توك يولى بويىچە ئىجرا قىلىنىدۇ؛ `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` ۋە `NULLIF` PostgreSQL مەنىۋىيىتىگە ئەگىشىدۇ.
- ئېشىپ كېتىش `22003` قا قايتىدۇ؛ نۆلگە بۆلۈش `22012` قا قايتىدۇ.
- توپلام سۈزۈش پەقەت نەتىجىسى `TRUE` بولغان قۇرلارنىلا ساقلايدۇ؛ مەۋجۇت تاللاش ۋېكتورى بىت سەۋىيەسىدە كېسىشمە قىلىنىدۇ.
