# anydb_expr

ناوکی دەربڕینی اسکالاریی خاوێنی هەژمارکردن بۆ anydb.

دەربڕینەکان بۆ پەڕەی تەختی `ExprIr` کۆمپایل دەکرێن؛ هەمان IR هەم هەژمارکردنی یەک‌ڕیزی بێ‌تەرخان و هەم هەژمارکردنی مایکڕۆبەچەکی ستوونی بە پشتبەستن بە `fearless_simd` بەڕێوە دەبات. فانکشنە ناوخۆییەکان اسکالارە باوەکانی PostgreSQL 19، ژمارە درێژکراوەکان و JSONB دەگرێتەوە.

بە پارسەر، کاتالۆگ و ئەنژینی هەڵگرتن پشت نادات و دەتوانێت بەبێ پەیوەندییەکی داتابەیس بە شێوەی ئۆفلاین کار بکات.

## بەکارهێنان

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// دەربڕینی نەگۆڕ: 2 + 3، ڕاستەوخۆ لە بەشی تەنهاخوێندنەوەدا جێگیر دەکرێت.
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

// پێچانەوەی نەگۆڕ لە کاتی کۆمپایلکردندا تەواو دەکرێت.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// هەژمارکردنی یەک‌ڕیز: بەهاکانی ستوون لەلایەن کۆنتێکستی هەژمارکردنەوە دابین دەکرێن.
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

// هەژمارکردنی ستوونی: هەمان IR مایکڕۆبەچەکان فلتەر دەکات و ڤێکتەری هەڵبژاردن نوێ دەکاتەوە.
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

نموونەی تەواو لە `examples/expr.rs` ببینە.

## تایبەتمەندییەکان

بە شێوەی بنەڕەتی هیچ تایبەتمەندییەکی دیالێکت چالاک ناکرێت؛ تەنها ناوکی اسکالاریی سەربەخۆ لە دیالێکت و سیمانتیکی PostgreSQL کۆمپایل دەکرێت.

- `pg`: سیمانتیکی PostgreSQL و هەڵسەنگاندنی دابەزاندن.
- `mariadb`: هەژمارکردنی MariaDB، `ENUM`/`SET`، `YEAR`، گۆڕینی دەقی ڤێکتەری، JSON و مۆدیولی `MATCH AGAINST`.
- `oracle`: فانکشنە تایبەتەکانی Oracle، لەوانە `NVL`، `DECODE`، `TO_CHAR`، بەروار و لقە ڕێکوپێکەکان.

هەر crateیەکی سەرەوە تەنها ئەو دیالێکتە چالاک دەکات کە بەڕاستی هەژمارکردنی بۆ دەکات؛ بۆیە Valkey و بنیاتنانی ڕووکاری کۆنترۆڵ دەربڕینی دیالێکتی SQL کۆمپایل ناکەن.

## ڕووکارەکان

- `ExprIr`، `ExprId`، `ExprNode`: دارێکی دەربڕینی تەخت کە گرێ و پارامەتەرەکانی لە دوو پەڕەدا هەڵدەگیرێن؛ پشتگیری لە نەگۆڕی `'static const` و پێچانەوەی کاتی کۆمپایل دەکات.
- `EvalCtx`، `eval_row`: هەژمارکردنی یەک‌ڕیز کە بە چوارچێوەی ستەکی جێگیر بە شێوەی دووبارەکاری جێبەجێ دەکرێت؛ هەژمارکردنی ئەندازەیی و بەراورد هیچ شتێک تەرخان ناکات.
- `eval_batch`، `eval_batch_project`: هەژمارکردنی مایکڕۆبەچکی ستوونی کە فلتەرکردن و پڕۆجێکتی هەژمارکردنی `int4` بە ڕێگای SIMD دەڕوات، `SelVec` نوێ دەکاتەوە، ئەنجامەکەی لەگەڵ هەژمارکردنی یەک‌ڕیز یەکسانە.
- `can_cast`، `type_class`: ماتریسی گۆڕینی کاتی کۆمپایل کە جیاوازی لەنێوان گۆڕینی شاراوە، تەرخانکردن و ئاشکرا دەکات.
- `FuncId`، `FUNC_BY_NAME`: تۆماری فانکشنە ناوخۆییەکان بە هاشکردنی تەواوی `phf`.
- `is_tikv_pushable`، `TiKvPushdownPolicy`، `PushdownGuard`: هەڵسەنگاندنی سیمانتیکی دابەزاندنی TiKV کە بەپێی ژێردەربڕینە هاوبەشەکانی `ExprIr` مێمۆرایز دەکرێت و ئاڵۆزییەکەی `O(V + E)`ە.
- `SchemaHint`، `ColumnHint`: جۆری جێگیری ستوون و پارامەتەر، وردیی `numeric` و ڕێساکانی ڕیزکردنی دەق.

## فانکشنە ناوخۆییەکان

- زنجیرە: `lower`، `upper`، `casefold`، `length`، `substr`، `strpos`، `replace`، `split_part`، `like`، `ilike`، `format`؛ گەڕان بە ناو ژێرزنجیرەدا بە پشتبەستن بە `memchr::memmem`ە.
- ڕێکوپێک: تەنها ئۆپەراتەرە ڕێکوپێکەکانی بەکارهێنەر و فانکشنەکانی `regexp_*` لە `regex` و `fancy-regex` بەکار دەهێنن.
- کات و UUID: `now`، `date_trunc`، `extract`، `age`، `timezone`، هەروەها `uuidv4` و `uuidv7`.
- JSONB: فانکشنە پەیوەندیدارەکانی `->`، `->>`، `#>`، `#>>`، `@>`، `?`، کە لە `sonic-rs`ەوە بەکارهێنراون.
- بیرکار و هاش: `abs`، `ceil`، `floor`، `round`، `sqrt`، `power`، `crc32` و هتد.
- ڤێکتەر: `vec_l1_distance`، `vec_l2_distance`، `vec_cosine_distance`، `vec_negative_inner_product`، `vec_l2_norm`، `vec_dims`؛ مایکڕۆکۆرەکانیان لەگەڵ `VectorFloat32`ی TiKV یەکسانن.
- پشکنینی تاشین و دابەشکردن بە سفر بۆ ژمارە درێژکراوەکانی `i8` تا `u128` بە `anydb_int` سپێردراوە.

## دابەزاندنی TiKV

- `ExactPushable`: ئۆپەراتەرەکانی بە تەواوی هاوتای سیمانتیکی لە لۆژیکی سێ‌بەهایى، `IS NULL`، بەراوردی ژمارە تەواو و باینریی درێژی‌جێگیر، `vec_l2_norm` و `vec_dims` و هتد.
- `GuardPushable`: تەنها دوای سەلماندنی مەرجەکان لەلایەن چینەی جێبەجێکردنەوە دەتوانرێت دابەزێندرێت. ئۆپەراتەرە فڵۆتەکان پێویستە ئۆپەڕەند و ئەنجامەکانیان سنووردار بن؛ دابەشکردنی ژمارە تەواو پێویستە دابەشکەر سفر نەبێت و دابەشکراوەکە تاش نەکات؛ دووریی ڤێکتەر پێویستە کۆکردنەوەی `f32` تاش نەکات؛ دووریی کۆساین هەروەها پێویستە ڤێکتەرەکان سفر نەبن؛ `numeric`یش پێویستە وردییەکەی لە 38 زیاتر نەبێت.
- `LocalOnly`: ئۆپەراتەرەکانی ناتوانن لەگەڵ TiKV یەکسانی بپارێزن، وەک گۆڕینی فڵۆت بۆ ژمارە تەواو، `numeric`ی بێ‌سنوور یان زیاتر لە 38 بیت، ڕێکوپێکی `~`/`~*`، ڕێسای ڕیزکردنی جگە لە C، `JSONB` و `INET`؛ هەروەها لیتراڵەکانی `Int128`/`Uint128`/`Uuid` و پارامەتەرە نەگۆڕدراوەکان کە کۆمپایلەری TiPB ناتوانێت جێبەجێیان بکات.

## سیمانتیک

- لۆژیکی سێ‌بەهایى: `AND` و `OR` بە شێوەی کورت‌ڕێ دەکەن؛ `NOT`، `IS [NOT] DISTINCT FROM`، `CASE`، `COALESCE`، `NULLIF` و PostgreSQL یەکسانن.
- تاشین `22003` دەگەڕێنێتەوە و دابەشکردن بە سفر `22012` دەگەڕێنێتەوە.
- فلتەری بەچکی تەنها ئەو ڕیزانە دەهێڵێتەوە کە ئەنجامیان `TRUE`ە؛ ڤێکتەری هەڵبژاردنی هەبوو بە شێوەی بیت‌بەیت وەش دەکرێت.
