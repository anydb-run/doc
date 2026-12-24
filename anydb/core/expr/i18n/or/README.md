# anydb_expr

anydbର ଶୁଦ୍ଧ-କମ୍ପ୍ୟୁଟ୍ ସ୍କେଲାର ଏକ୍ସପ୍ରେସନ୍ କର୍ଣ୍ଣେଲ୍।

ଅଭିବ୍ୟକ୍ତିଗୁଡ଼ିକୁ `ExprIr`ର ଏକ ସମତଳ ସ୍ଲାଇସ୍‌ରେ କମ୍ପାଇଲ୍ କରାଯାଏ; ସେହି ମଧ୍ୟବର୍ତ୍ତୀ ନିରୂପଣ ଏକପଟେ ଶୂନ୍ୟ-ଆବଣ୍ଟନ ଏକ-ଲାଇନ୍ ମୂଲ୍ୟାୟନକୁ, ଅନ୍ୟପଟେ `fearless_simd` ଆଧାରିତ କଲମ୍-ଆଧାରିତ ସୂକ୍ଷ୍ମ-ବ୍ୟାଚ୍ ମୂଲ୍ୟାୟନକୁ ପରିଚାଳିତ କରେ। ଅନ୍ତର୍ନିହିତ ଫଙ୍କସନ୍‌ଗୁଡ଼ିକ ସାଧାରଣ PostgreSQL 19 ସ୍କାଲାର୍, ବିସ୍ତାରିତ ପୂର୍ଣ୍ଣସଂଖ୍ୟା ଏବଂ JSONBକୁ ଅନ୍ତର୍ଭୁକ୍ତ କରେ।

ଏହା ପାର୍ସର୍, ଡାଇରେକ୍ଟୋରି କିମ୍ବା ଷ୍ଟୋରେଜ୍ ଇଞ୍ଜିନ୍‌ ଉପରେ ନିର୍ଭର କରେ ନାହିଁ, ଏବଂ ଡାଟାବେସ୍ ସଂଯୋଗ ବିନା ଅଫ୍‌ଲାଇନ୍‌ରେ ଚାଲିପାରେ।

## ବ୍ୟବହାର

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// ସ୍ଥିରାଙ୍କ ଅଭିବ୍ୟକ୍ତି: 2 + 3, ସିଧାସଳଖ କେବଳ-ପଢ଼ାଯୋଗ୍ୟ ଅଂଶରେ ରହେ।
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

// ସ୍ଥିରାଙ୍କ ଫୋଲ୍ଡିଂ କମ୍ପାଇଲ୍ ସମୟରେ ସମ୍ପୂର୍ଣ୍ଣ ହୁଏ।
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// ଏକକ-ରୋ ମୂଲ୍ୟାୟନ: କଲମ୍‌ନ୍ ମୂଲ୍ୟଗୁଡ଼ିକ ମୂଲ୍ୟାୟନ ପରିବେଶ ଦ୍ୱାରା ଯୋଗାଯାଏ।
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

// କଲମ୍-ଆଧାରିତ ମୂଲ୍ୟାୟନ: ସେହି ମଧ୍ୟବର୍ତ୍ତୀ ନିରୂପଣ ସୂକ୍ଷ୍ମ-ବ୍ୟାଚ୍‌ଗୁଡ଼ିକୁ ଫିଲ୍ଟର୍ କରେ ଏବଂ ସିଲେକ୍ସନ୍ ଭେକ୍ଟର୍‌କୁ ଅପଡେଟ୍ କରେ।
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

ସମ୍ପୂର୍ଣ୍ଣ ଉଦାହରଣ ପାଇଁ `examples/expr.rs` ଦେଖନ୍ତୁ।

## ବୈଶିଷ୍ଟ୍ୟ

ଡିଫଲ୍ଟରେ କୌଣସି ଡାଏଲେକ୍ଟ ବୈଶିଷ୍ଟ୍ୟ ସକ୍ରିୟ ନୁହେଁ; କେବଳ ଡାଏଲେକ୍ଟ-ନିରପେକ୍ଷ ସ୍କାଲାର୍ କୋର୍ ଏବଂ PostgreSQL ସେମାଣ୍ଟିକ୍‌କୁ କମ୍ପାଇଲ୍ କରାଯାଏ।

- `pg`: PostgreSQL ସେମାଣ୍ଟିକ୍ ଏବଂ ପୁଶ୍‌ଡାଉନ୍ ନିର୍ଣ୍ଣୟ।
- `mariadb`: MariaDB ଗଣନା, `ENUM`/`SET`, `YEAR`, ଭେକ୍ଟର୍ ଟେକ୍ସଟ୍ ରୂପାନ୍ତରଣ, JSON ଏବଂ `MATCH AGAINST` ମଡ୍ୟୁଲ୍।
- `oracle`: Oracle-ନିର୍ଦ୍ଦିଷ୍ଟ ଫଙ୍କସନ୍, ଯେଉଁଥିରେ `NVL`, `DECODE`, `TO_CHAR`, ତାରିଖ ଏବଂ ରେଗୁଲାର୍ ଏକ୍ସପ୍ରେସନ୍ ଶାଖା ଅନ୍ତର୍ଭୁକ୍ତ।

ପ୍ରତ୍ୟେକ ଅପଷ୍ଟ୍ରିମ୍ crate କେବଳ ନିଜେ ପ୍ରକୃତରେ ମୂଲ୍ୟାୟନ କରୁଥିବା ଡାଏଲେକ୍ଟକୁ ସକ୍ରିୟ କରେ; ତେଣୁ Valkey ଏବଂ କଣ୍ଟ୍ରୋଲ୍ ପ୍ଲେନ୍ ବିଲ୍ଡଗୁଡ଼ିକ SQL ଡାଏଲେକ୍ଟ ଅଭିବ୍ୟକ୍ତିକୁ କମ୍ପାଇଲ୍ କରେ ନାହିଁ।

## ଇଣ୍ଟରଫେସ୍

- `ExprIr`, `ExprId`, `ExprNode`: ଏକ ସମତଳ ଅଭିବ୍ୟକ୍ତି ଗଛ, ଯେଉଁଠାରେ ନୋଡ୍ ଏବଂ ପାରାମିଟର୍‌କୁ ଦୁଇଟି ସ୍ୱତନ୍ତ୍ର ସ୍ଲାଇସ୍‌ରେ ସଂରକ୍ଷଣ କରାଯାଏ ଏବଂ `'static const` ସ୍ଥିରାଙ୍କ ଓ କମ୍ପାଇଲ୍-ସମୟ ଫୋଲ୍ଡିଂକୁ ସମର୍ଥନ କରେ।
- `EvalCtx`, `eval_row`: ସ୍ଥିର ଷ୍ଟାକ୍ ଫ୍ରେମ୍‌ରେ ପୁନରାବୃତ୍ତିକ ଭାବେ ନିଷ୍ପାଦିତ ଏକ-ଲାଇନ୍ ମୂଲ୍ୟାୟନ; ଗଣନା ଏବଂ ତୁଳନା ପ୍ରଚାଳନା କୌଣସି ମେମୋରି ଆବଣ୍ଟନ କରେ ନାହିଁ।
- `eval_batch`, `eval_batch_project`: କଲମ୍-ଆଧାରିତ ସୂକ୍ଷ୍ମ-ବ୍ୟାଚ୍ ମୂଲ୍ୟାୟନ; ଫିଲ୍ଟରିଂ ଏବଂ `int4` ଗଣନା ପ୍ରକ୍ଷେପଣରେ SIMD ବ୍ୟବହାର କରାଯାଏ, `SelVec`କୁ ଅପଡେଟ୍ କରାଯାଏ ଏବଂ ଏକ-ଲାଇନ୍ ମୂଲ୍ୟାୟନ ସହ ସୁସଙ୍ଗତ ଫଳାଫଳ ଉତ୍ପନ୍ନ ହୁଏ।
- `can_cast`, `type_class`: ଅନ୍ତର୍ନିହିତ ରୂପାନ୍ତରଣ, ଆସାଇନ୍‌ମେଣ୍ଟ ରୂପାନ୍ତରଣ ଏବଂ ସ୍ପଷ୍ଟ ରୂପାନ୍ତରଣକୁ ପୃଥକ କରିବା ପାଇଁ ଏକ କମ୍ପାଇଲ୍-ସମୟ ରୂପାନ୍ତରଣ ମ୍ୟାଟ୍ରିକ୍ସ।
- `FuncId`, `FUNC_BY_NAME`: `phf` ପରଫେକ୍ଟ ହ୍ୟାଶ୍ ବ୍ୟବହାର କରୁଥିବା ଅନ୍ତର୍ନିହିତ ଫଙ୍କସନ୍ ରେଜିଷ୍ଟ୍ରି।
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV ପୁଶ୍‌ଡାଉନ୍ ସେମାଣ୍ଟିକ୍‌ର ନିର୍ଣ୍ଣୟକାରୀ, ଯାହା `ExprIr`ରେ ଥିବା ସାଧାରଣ ଉପ-ଅଭିବ୍ୟକ୍ତିଗୁଡ଼ିକୁ ମେମୋରାଇଜ୍ କରେ, ଜଟିଳତା `O(V + E)`।
- `SchemaHint`, `ColumnHint`: କଲମ୍ ଏବଂ ପାରାମିଟର୍‌ର ସ୍ଥିର ପ୍ରକାର, `numeric` ପ୍ରିସିଜନ୍ ଏବଂ ଟେକ୍ସଟ୍ ସୋର୍ଟିଂ ନିୟମ।

## ଅନ୍ତର୍ନିହିତ ଫଙ୍କସନ୍

- ଷ୍ଟ୍ରିଂ: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; ସବ୍‌ଷ୍ଟ୍ରିଂ ଖୋଜା `memchr::memmem` ଦ୍ୱାରା ସମର୍ଥିତ।
- ରେଗୁଲାର୍ ଏକ୍ସପ୍ରେସନ୍: କେବଳ ବ୍ୟବହାରକାରୀ-ନିର୍ଦ୍ଦିଷ୍ଟ regex ଅପରେଟର୍ ଏବଂ `regexp_*` ଫଙ୍କସନ୍ `regex` ଓ `fancy-regex` ବ୍ୟବହାର କରେ।
- ସମୟ ଏବଂ UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, ଏବଂ `uuidv4` ଓ `uuidv7`।
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>` ଏବଂ `?` ସହ ସମ୍ବନ୍ଧିତ ଫଙ୍କସନ୍, ଯେଉଁଗୁଡ଼ିକ `sonic-rs` ଦ୍ୱାରା ସମର୍ଥିତ।
- ଗଣିତ ଏବଂ ହ୍ୟାଶ୍: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ଇତ୍ୟାଦି।
- ଭେକ୍ଟର୍: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; ସୂକ୍ଷ୍ମ କୋର୍ TiKVର `VectorFloat32` ସହ ସୁସଙ୍ଗତ।
- `i8`ରୁ `u128` ପର୍ଯ୍ୟନ୍ତ ବିସ୍ତାରିତ ପୂର୍ଣ୍ଣସଂଖ୍ୟାର ଓଭରଫ୍ଲୋ ଏବଂ ଶୂନ୍ୟରେ ଭାଗ ନିରୀକ୍ଷଣ `anydb_int`କୁ ସୁପୁର୍ଦ୍ଦ କରାଯାଏ।

## TiKV ପୁଶ୍ଡାଉନ୍

- `ExactPushable`: TiKV ସହ ସେମାଣ୍ଟିକ୍ ଭାବେ ସମ୍ପୂର୍ଣ୍ଣ ସମତୁଲ୍ୟ ଅପରେଟର୍, ଯେଉଁଥିରେ ତ୍ରିମୂଲ୍ୟ ଯୁକ୍ତି, `IS NULL`, ପୂର୍ଣ୍ଣସଂଖ୍ୟା ଏବଂ ସ୍ଥିର-ଦୈର୍ଘ୍ୟ ବାଇନାରି ତୁଳନା, `vec_l2_norm` ଓ `vec_dims` ଅନ୍ତର୍ଭୁକ୍ତ।
- `GuardPushable`: କେବଳ ନିଷ୍ପାଦନ ସ୍ତରରେ ଆବଶ୍ୟକ ସର୍ତ୍ତଗୁଡ଼ିକ ପୂରଣ ହେଉଛି ବୋଲି ପ୍ରମାଣିତ ହେବା ପରେ ହିଁ ପୁଶ୍‌ଡାଉନ୍ କରାଯାଇପାରେ। ଫ୍ଲୋଟିଂ-ପଏଣ୍ଟ ଅପରେଟର୍ ପାଇଁ ଅପରେଣ୍ଡ ଏବଂ ଫଳାଫଳ ଉଭୟ ସସୀମ ହେବା ଆବଶ୍ୟକ; ପୂର୍ଣ୍ଣସଂଖ୍ୟା ଭାଗ ପାଇଁ ଭାଜକ ଶୂନ୍ୟ ନୁହେଁ ଏବଂ ଭାଗଫଳ ଓଭରଫ୍ଲୋ ହୁଏ ନାହିଁ ବୋଲି ଆବଶ୍ୟକ; ଭେକ୍ଟର୍ ଦୂରତା ଅପରେଟର୍ ପାଇଁ `f32` ସଂଯୋଜନ ଓଭରଫ୍ଲୋ ହୁଏ ନାହିଁ ବୋଲି ଆବଶ୍ୟକ; କୋସାଇନ୍ ଦୂରତା ପାଇଁ ଭେକ୍ଟର୍ ଶୂନ୍ୟ ନୁହେଁ ବୋଲି ମଧ୍ୟ ଆବଶ୍ୟକ; `numeric` ପାଇଁ ପ୍ରିସିଜନ୍ 38 ବିଟ୍‌ରୁ ଅଧିକ ହେବା ଉଚିତ ନୁହେଁ।
- `LocalOnly`: TiKV ସହିତ ସେମାଣ୍ଟିକ୍ ସୁସଙ୍ଗତତା ରଖି ହେଉନଥିବା ଅପରେଟର୍ — ଯେପରିକି ଫ୍ଲୋଟିଂ-ପଏଣ୍ଟକୁ ପୂର୍ଣ୍ଣାଙ୍କରେ ରୂପାନ୍ତର, ଅସୀମ କିମ୍ବା 38 ବିଟ୍‌ରୁ ଅଧିକ ପ୍ରେସିଜନ ଥିବା `numeric` ମୂଲ୍ୟ, ରେଗୁଲାର୍ ଏକ୍ସପ୍ରେସନ୍ `~`/`~*`, C-ବ୍ୟତୀତ collation, `JSONB` ଏବଂ `INET`, ଏବଂ TiPB କମ୍ପାଇଲର୍ ଦ୍ୱାରା ଉତ୍ପାଦିତ ହେଉନଥିବା `Int128`/`Uint128`/`Uuid` ଲିଟେରାଲ୍ ଏବଂ ଅପ୍ରତିସ୍ଥାପିତ ପାରାମିଟର୍।

## ଅର୍ଥବିଜ୍ଞାନ

- ତ୍ରି-ମୂଲ୍ୟ ତାର୍କିକତା: `AND` ଏବଂ `OR` short-circuit evaluation ସମର୍ଥନ କରେ; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` ଏବଂ `NULLIF` PostgreSQL ସେମାଣ୍ଟିକ୍ ଅନୁସରଣ କରେ।
- overflow ହେଲେ `22003` ଫେରାଏ; ଶୂନ୍ୟରେ ଭାଗକରିତେ `22012` ଫେରାଏ।
- ବଲ୍କ ଫିଲ୍ଟର କେବଳ ଫଳାଫଳ `TRUE` ଥିବା ଧାଡ଼ିଗୁଡ଼ିକୁ ରଖେ; ପୂର୍ବରୁ ଥିବା ସେଲେକ୍ସନ ଭେକ୍ଟର ଉପରେ bit-wise AND ଅପରେସନ୍ କରାଯିବ।
