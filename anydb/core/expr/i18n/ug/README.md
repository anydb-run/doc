# anydb_expr

anydb نىڭ پۈتۈنلۈك ھېسابلاش سكالار ئىپرىسسىيە كېرنىلى.

ئىپرىسسىيەلەر تەڭپەشلىك پارچا `ExprIr` غا تەرجىمە قىلىنىدۇ، بىر خىل IR ئوخشاش ۋاقىتتا نۆل تەقسىمات يەككە قاتار ھېسابلاش ۋە `fearless_simd` گە ئاساسلانغان ستونلۇق كىچىك پارتىيە ھېسابلاشنى قوزغىتىدۇ. كىرىلگەن فۇنكسىيەلەر PostgreSQL 19 نىڭ كۆپ ئىشلىتىلىدىغان سكالار، كېڭەيتىلگەن پۈتۈن سان ۋە JSONB نى قاپلايدۇ.

پارسىل، كاتالوگ ۋە ساقلاش ھەممىسىگە باغلىمىسىز، مەلۇمات مەنبە بىلەن ئۇلىنىشتىن مۇستەقىل ئوفلاين ئىشلىتالايدۇ.

## ئىشلىتىش

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// تۇراقلىق ئىپرىسسىيە: 2 + 3، بىۋاسىتە پەقەت ئوقۇش سەكسىگە ئورۇنلىشىدۇ.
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

// تۇراقلىق قىسقارتىش تىزىلما جەريانىدا تاماملىنىدۇ.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// يەككە قاتار ھېسابلاش: ستون قىممىتى ھېسابلاش مۇھىتى تەرىپىدىن بېرىلىدۇ.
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

// ستونلۇق ھېسابلاش: بىر خىل IR كىچىك پارتىيەنى سۈزىدۇ ۋە تاللاش ۋېكتورىنى يېڭىلايدۇ.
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

تولۇق مىسال `examples/expr.rs` دە كۆرۈڭ.

## ئالاھىدىلىكلەر

دەفتىرىدە ھېچقانداق دىئالېكت ئالاھىدىلىكى ئاكتىپلىنمىس، پەقەت دىئالېكتسىز سكالار كېرنىل ۋە PostgreSQL سېمانتىكىسى تىزىلىدۇ.

- `pg`: PostgreSQL سېمانتىكىسى ۋە تۆۋەنگە ئېشىتىش قارارى.
- `mariadb`: MariaDB ئارىتېمېتىكىسى، `ENUM`/`SET`، `YEAR`، ۋېكتور-ماتېن تەرجىمىسى، JSON ۋە `MATCH AGAINST` مودۇلى.
- `oracle`: Oracle غا ئالاھىدە ئىشلىتىلىدىغان فۇنكسىيەلەر، شۇنىڭدا `NVL`، `DECODE`، `TO_CHAR`، چېسلا ۋە رېگۇلاي ئىپرىسسىيە تارمىقى كىرىدۇ.

ھەر ئۈستى Crate پەقەت ھەقىقىي ھېسابلايدىغان دىئالېكتىنى ئېچىدۇ، Valkey ۋە كونترول قاتلام قۇرۇلۇشى شۇڭا SQL دىئالېكت ئىپرىسسىيىلىرىنى تىزىمايدۇ.

## ئارائۈزە

- `ExprIr`، `ExprId`، `ExprNode`: تەڭپەشلىك ئىپرىسسىيە دەرەخ، تۈن ۋە پارامېتىر ئىككى پارچىدا ئايرىم ساقلىنىدۇ، `'static const` تۇراقلىقلار ۋە تىزىلما قىسقارتىشىنى قوللايدۇ.
- `EvalCtx`، `eval_row`: يەككە قاتار ھېسابلاش، مۇقىم ستېك رامكىسى بىلەن تەكرارلاپ ئىجرا قىلىنىدۇ، ئارىتېمېتىكا ۋە سېلىشتۇرما تەقسىمات قىلمايدۇ.
- `eval_batch`، `eval_batch_project`: ستونلۇق كىچىك پارتىيە ھېسابلاش، سۈزۈش ۋە `int4` ئارىتېمېتىكىلىق پرويېكسىيە SIMD دىن ئۆتىدۇ، `SelVec` نى يېڭىلايدۇ، نەتىجە يەككە قاتار ھېسابلاش بىلەن ئوخشاش.
- `can_cast`، `type_class`: تىزىلما مەزگىللىك ئالماشتۇرۇش ماترىسى، ئىملىق، قىممەت بەر ۋە ئاشكارا تۈرلىرىنى پەرقلەندۈرىدۇ.
- `FuncId`، `FUNC_BY_NAME`: `phf` پۈتۈن سىچاق ھېسابلىغان كىرىلگەن فۇنكسىيەلىك رېجىستىر.
- `is_tikv_pushable`، `TiKvPushdownPolicy`، `PushdownGuard`: TiKV تۆۋەنگە ئېشىتىش سېمانتىكىلىك قارارى، `ExprIr` ئومۇمىي يان ئىپرىسسىيە بويىچە خاتىرەلەش، مۇرەككەپلىك `O(V + E)`.
- `SchemaHint`، `ColumnHint`: ستون ۋە پارامېتىرلارنىڭ سىتاتىك تىپى، `numeric` ئېنىقلىق دەرىجىسى ۋە ماتېن سىرتىلاش قoidalىرى.

## كىرىلگەن فۇنكسىيەلەر

- ماتېن: `lower`، `upper`، `casefold`، `length`، `substr`، `strpos`، `replace`، `split_part`، `like`، `ilike`، `format`، يان ماتېن ئىزدىشى `memchr::memmem` گە ئاساسلانغان.
- رېگۇلاي: پەقەت ئىشلەتكۈچى رېگۇلاي ئاپېراتورى ۋە `regexp_*` فۇنكسىيەلىرى `regex` ۋە `fancy-regex` نى ئىشلىتىدۇ.
- ۋاقىت ۋە UUID: `now`، `date_trunc`، `extract`، `age`، `timezone`، ھەمدە `uuidv4`، `uuidv7`.
- JSONB: `->`، `->>`، `#>`، `#>>`، `@>`، `?` غا ماس كېلىدىغان فۇنكسىيەلەر، `sonic-rs` گە ئاساسلانغان.
- ماتېماتىكا ۋە خەش: `abs`، `ceil`، `floor`، `round`، `sqrt`، `power`، `crc32` ۋە باشقا.
- ۋېكتور: `vec_l1_distance`، `vec_l2_distance`، `vec_cosine_distance`، `vec_negative_inner_product`، `vec_l2_norm`، `vec_dims`، مىكرو كېرنىل TiKV `VectorFloat32` بىلەن ئوخشاش.
- كېڭەيتىلگەن پۈتۈن سان `i8` دىن `u128` غىچە بولغان ئېشىش ۋە نۆلگە بۆلۈش تەكشۈرۈش `anydb_int` غا تاپشۇرۇلىدۇ.

## TiKV تۆۋەنگە ئېشىتىش

- `ExactPushable`: ئۈچ قىممەتلىك لوگىكا، `IS NULL`، پۈتۈن سان ۋە مۇقىم ئۇزۇنلۇقلۇق بىنار سېلىشتۇرما، `vec_l2_norm` ۋە `vec_dims` قاتارلىق سېمانتىكىسى تولۇق ئوخشاش ئاپېراتورلار.
- `GuardPushable`: ئىجرا قاتلىمى شەرتىنى ئىسپاتلىشتىن كېيىن تۆۋەنگە ئېشىتكىلى بولىدۇ. خاراكتېرلىك سان ئاپېراتورى ئوپېيراندلار ۋە نەتىجىنىڭ مەدىم بولۇشىنى تەلەپ قىلىدۇ؛ پۈتۈن سان بۆلۈش بۆلۈنۈچىنىڭ نۆل بولماسلىقى ۋە نەتىجىنىڭ ئېشىماسلىقىنى تەلەپ قىلىدۇ؛ ۋېكتور ئارىلىقى `f32` يىغىندىسىنىڭ ئېشىماسلىقىنى تەلەپ قىلىدۇ؛ كوسىنۇس ئارىلىقى شۇنداقلا نۆل بولمىغان ۋېكتورنى تەلەپ قىلىدۇ؛ `numeric` نىڭ ئېنىقلىق دەرىجىسى 38 دىن ئېشىپ كەتمەسلىكىنى تەلەپ قىلىدۇ.
- `LocalOnly`: خاراكتېرلىك ساننى پۈتۈن سانغا ئالماشتۇرۇش، چېگراسىز ياكى 38 ئورۇندىن ئېشىك `numeric`، رېگۇلاي `~`/`~*`، C سىرتىلاش قoidalىرى دېگەن بولمىغان ھالەتلەردە `JSONB` ۋە `INET` قاتارلىق TiKV بىلەن بىر خىللىقنى ساقلىيالمايدىغان ئاپېراتورلار، شۇنداقلا TiPB تىزىغۇچىسى ھەققەندەلالايدىغان `Int128`/`Uint128`/`Uuid` لىتېراللىرى ۋە ئالماشتۇرۇلماي تۇرغان پارامېتىرلار.

## سېمانتىكا

- ئۈچ قىممەتلىك لوگىكا: `AND`، `OR` قىسقىسى؛ `NOT`، `IS [NOT] DISTINCT FROM`، `CASE`، `COALESCE`، `NULLIF` PostgreSQL بىلەن بىر خىل.
- ئېشىش `22003` قايتۇرىدۇ، نۆلگە بۆلۈش `22012` قايتۇرىدۇ.
- پارتىيەلىك سۈزۈش پەقەت نەتىجىسى `TRUE` بولغان قاتارلارنى ساقلايدۇ، مەۋجۇت تاللاش ۋېكتورى بىت بويىچە كېسىشىمە ئېلىنىدۇ.
