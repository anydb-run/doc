# anydb_expr

ناوکی دەربڕینی دەگماریی پاک‌حیسابکاریی anydb.

دەربڕینەکان وەک پەڕەیەکی تەختی `ExprIr` کۆمپایل دەکرێن؛ هەمان نوێنەرایەتیی ناوەندی هەم هەڵسەنگاندنی تاکڕیزی بێ‌تەرخانکردن و هەم هەڵسەنگاندنی مایکڕۆبەچەکی ستوونیی بنیاتنراو لەسەر `fearless_simd` بەڕێوە دەبات. فانکشنە ناوخۆییەکان فانکشنە باوەکانی PostgreSQL 19، ژمارە درێژکراوەکان و JSONB دەگرێنەوە.

پشت بە پارتسەر، کاتالۆگ یان ئەنجنی هەڵگرتن نابەستێت و دەتوانێت بەبێ پەیوەندیی داتابەیس بە شێوازی ئۆفلاین کار بکات.

## شێوازی بەکارهێنان

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// دەربڕینی نەگۆڕ: 2 + 3، ڕاستەوخۆ لە بەشی تەنها‌خوێندنەوەدا هەڵدگیرێت.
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

// پێچانەوەی نەگۆڕەکان لە کاتی کۆمپایلکردندا تەواو دەکرێت.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// هەڵسەنگاندنی تاک‌ڕیز: بەهاکانی ستوون لەلایەن چوارچێوەی هەڵسەنگاندنەوە دابین دەکرێن.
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

// هەڵسەنگاندنی ستوونی: هەمان نوێنەرایەتیی ناوەندی مایکڕۆبەچەکان دەپاڵێوێت و ڤێکتەری هەڵبژاردن نوێ دەکاتەوە.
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

بۆ نموونەی تەواو، سەیری `examples/expr.rs` بکە.

## تایبەتمەندییەکان

بە شێوازی بنەڕەتی هیچ تایبەتمەندییەکی شێوازی SQL چالاک ناکرێت؛ تەنها کۆرنە تاکڕیزییەکانی سەربەخۆ لە شێواز و مانای PostgreSQL کۆمپایل دەکرێن.

- `pg`: مانای PostgreSQL و هەڵسەنگاندنی توانای دابەزاندن.
- `mariadb`: هەژمارکردنی MariaDB، `ENUM`/`SET`، `YEAR`، گۆڕینی دەقی ڤێکتەری، JSON و مۆدیولی `MATCH AGAINST`.
- `oracle`: فانکشنە تایبەتەکانی Oracle، لەوانە `NVL`، `DECODE`، `TO_CHAR`، بەروارەکان و ڕیشەپێوەری ڕێکلامە دەستپێشخەرەکان.

هەر crateیەکی سەرەوە تەنها ئەو شێوازانە چالاک دەکات کە ڕاستەوخۆیان هەڵدەسەنگێنێت؛ بۆیە Valkey و بنیاتنانی ڕووی کۆنترۆڵ دەربڕینە شێوازییەکانی SQL کۆمپایل ناکەن.

## ڕووکارەکان

- `ExprIr`، `ExprId`، `ExprNode`: دارێکی دەربڕینی تەخت کە تێیدا گرێ و پارامەتەرەکان لە دوو پەڕەی جیاوازدا هەڵدگیرێن و پشتگیری لە نەگۆڕەکانی `'static const` و پێچانەوەی کاتی کۆمپایل دەکات.
- `EvalCtx`، `eval_row`: هەڵسەنگاندنی تاکڕیزی کە بە شێوازی دووبارە لەسەر فریمێکی ستەکی جێگیر جێبەجێ دەکرێت؛ هەژمارکردن و بەراوردکردن هیچ بیرگەیەک تەرخان ناکەن.
- `eval_batch`، `eval_batch_project`: هەڵسەنگاندنی مایکڕۆبەچکی ستوونی؛ پاڵپێوەنان و پرۆجێکشنی هەژمارکردنی `int4` SIMD بەکار دەهێنن، `SelVec` نوێ دەکەنەوە و ئەنجامێکی هاوتای هەڵسەنگاندنی تاکڕیز بەرهەم دەهێنن.
- `can_cast`، `type_class`: ماتریسێکی گۆڕینی کاتی کۆمپایل کە جیاوازی لەنێوان گۆڕینی نادیار، گۆڕینی دانان و گۆڕینی ڕووندا دەکات.
- `FuncId`، `FUNC_BY_NAME`: تۆمارنامەی فانکشنە ناوخۆییەکان کە هاشی تەواوی `phf` بەکار دەهێنێت.
- `is_tikv_pushable`، `TiKvPushdownPolicy`، `PushdownGuard`: هەڵسەنگێنەرەکانی مانای دابەزاندنی TiKV کە بۆ ژێردەربڕینە باوەکانی ناو `ExprIr` یادگرتن جێبەجێ دەکەن و ئاڵۆزییان `O(V + E)`ە.
- `SchemaHint`، `ColumnHint`: جۆری ستاتیکی ستوون و پارامەتەرەکان، وردیی `numeric` و ڕێساکانی ڕیزکردنی دەق.

## فانکشنە ناوخۆییەکان

- زنجیرەکان: `lower`، `upper`، `casefold`، `length`، `substr`، `strpos`، `replace`، `split_part`، `like`، `ilike`، `format`؛ گەڕان بە زنجیرەی ناوەوە بە `memchr::memmem` پشتگیری دەکرێت.
- ڕێکلامە دەستپێشخەرەکان: تەنها ئۆپەراتەرە پێناسەکراوەکانی regex و فانکشنەکانی `regexp_*`، `regex` و `fancy-regex` بەکار دەهێنن.
- کات و UUID: `now`، `date_trunc`، `extract`، `age`، `timezone`، هەروەها `uuidv4` و `uuidv7`.
- JSONB: فانکشنە هاوتاکانی `->`، `->>`، `#>`، `#>>`، `@>` و `?`، کە بە `sonic-rs` پشتگیری دەکرێن.
- بیرکار و هاش: `abs`، `ceil`، `floor`، `round`، `sqrt`، `power`، `crc32` و هتد.
- ڤێکتەرەکان: `vec_l1_distance`، `vec_l2_distance`، `vec_cosine_distance`، `vec_negative_inner_product`، `vec_l2_norm`، `vec_dims`؛ مایکڕۆکۆرەکە لەگەڵ `VectorFloat32`ی TiKV هاوتایە.
- پشکنینی تێپەڕین و دابەشکردن بە سفر بۆ ژمارە درێژکراوەکان (`i8` تا `u128`) بە `anydb_int` سپێردراوە.

## TiKV pushdown

- `ExactPushable`: ئۆپەراتەرەکانی کە ماناکانیان بە تەواوی لەگەڵ TiKV هاوتایە، لەوانە لۆژیکی سێ‌بەهایى، `IS NULL`، بەراوردکردنی ژمارە و باینری بە درێژی جێگیر، `vec_l2_norm` و `vec_dims`.
- `GuardPushable`: تەنها دوای ئەوەی لە چینە جێبەجێکەرەکەدا دڵنیایی بەدەست بێت کە مەرجە پێویستەکان پڕ کراونەتەوە، دەتوانرێت دابەزێندرێت. ئۆپەراتەرەکانی ژمارەی خاڵی گەڕاو داوا دەکەن هەردوو ئۆپەڕاند و ئەنجام سنووردار بن؛ دابەشکردنی ژمارە داوا دەکەت دابەشکەر سفر نەبێت و دابەشکراو تێپەڕین نەکات؛ ئۆپەراتەرەکانی دووریی ڤێکتەر داوا دەکەن کۆکردنەوەی `f32` تێپەڕین نەکات؛ دووریی کۆساین هەروەها داوا دەکات ڤێکتەرەکان سفر نەبن؛ `numeric` داوا دەکات وردی لە 38 بیت زیاتر نەبێت.
- `LocalOnly`: ئۆپەراتەرەکانی کە ناتوانن مانایان لەگەڵ TiKV هاوتای بێت، وەک گۆڕینی ژمارەی خاڵی گەڕاو بۆ ژمارەی تەواو، بەهاکانی `numeric`ی بێ‌سنوور یان زیاتر لە 38 بیت، ڕێکلامە دەستپێشخەرەکانی `~`/`~*`، ڕێساکانی ڕیزکردنی جگە لە C، `JSONB` و `INET`، هەروەها لیتراڵەکانی `Int128`/`Uint128`/`Uuid` و پارامەتەرە جێگرەوەنەکراوەکان کە کۆمپایلەری TiPB ناتوانێت دروستیان بکات.

## ماناشناسی

- لۆژیکی سێ‌بەهایى: `AND` و `OR` پشتگیری لە هەڵسەنگاندنی کورتکراو دەکەن؛ `NOT`، `IS [NOT] DISTINCT FROM`، `CASE`، `COALESCE` و `NULLIF` پەیڕەوی مانای PostgreSQL دەکەن.
- تێپەڕین `22003` دەگەڕێنێتەوە؛ دابەشکردن بە سفر `22012` دەگەڕێنێتەوە.
- پاڵپێوەنانی بەچکی تەنها ئەو ڕیزانە ڕادەگرێت کە ئەنجامیان `TRUE`ە؛ ڤێکتەری هەڵبژاردنی هەبوو بە شێوازی بیت‌بەبیت وەردەگیرێت.
