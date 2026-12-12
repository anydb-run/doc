# anydb_expr

anydbର ଶୁଦ୍ଧ ଗଣନା-ମୂଳକ ସ୍କେଲାର ଏକ୍ସପ୍ରେସନ୍ କର୍ଣ୍ଣେଲ୍।

ଏକ୍ସପ୍ରେସନ୍‌ଗୁଡ଼ିକୁ ସମତଳ ସ୍ଲାଇସ୍ `ExprIr` ରେ କମ୍ପାଇଲ୍ କରାଯାଏ; ସମାନ IR ଏକାସାଙ୍ଗେ ଶୂନ୍ୟ-ଆବଣ୍ଟନ ଏକ-ଲାଇନ୍ ମୂଲ୍ୟାୟନ ଏବଂ `fearless_simd`-ଆଧାରିତ କଲମ୍-ଭିତ୍ତିକ ମାଇକ୍ରୋ-ବ୍ୟାଚ୍ ମୂଲ୍ୟାୟନକୁ ଚାଳାଏ। ଅନ୍ତର୍ନିହିତ ଫଙ୍କସନ୍‌ଗୁଡ଼ିକ PostgreSQL 19ରେ ସାଧାରଣତଃ ବ୍ୟବହୃତ ସ୍କେଲାର, ବିସ୍ତାରିତ ପୂର୍ଣ୍ଣସଂଖ୍ୟା ଏବଂ JSONBକୁ ଅନ୍ତର୍ଭୁକ୍ତ କରେ।

ପାର୍ସର୍, ଡିରେକ୍ଟୋରି କିମ୍ବା ଷ୍ଟୋରେଜ୍ ଇଞ୍ଜିନ୍ ଉପରେ ନିର୍ଭର କରେନାହିଁ; ଡାଟାବେସ୍ ସଂଯୋଗ ବିନା ଅଫ୍‌ଲାଇନ୍‌ରେ ଚାଲିପାରେ।

## ବ୍ୟବହାର

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// ସ୍ଥିର ଏକ୍ସପ୍ରେସନ୍: 2 + 3, ସିଧାସଳଖ ରିଡ୍-ଓନ୍ଲି ଅଂଶରେ ରହେ।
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

// ସ୍ଥିର-ମୂଲ୍ୟ ଫୋଲ୍ଡିଂ କମ୍ପାଇଲ୍ ସମୟରେ ସମ୍ପୂର୍ଣ୍ଣ ହୁଏ।
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// ଏକ-ଲାଇନ୍ ମୂଲ୍ୟାୟନ: କଲମ୍ ମୂଲ୍ୟଗୁଡ଼ିକ ମୂଲ୍ୟାୟନ କଣ୍ଟେକ୍ସ୍‌ରୁ ପ୍ରଦାନ କରାଯାଏ।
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

// କଲମ୍-ଭିତ୍ତିକ ମୂଲ୍ୟାୟନ: ସମାନ IR ମାଇକ୍ରୋ-ବ୍ୟାଚ୍‌କୁ ଫିଲ୍ଟର୍ କରେ ଏବଂ ସିଲେକ୍ସନ୍ ଭେକ୍ଟର୍‌କୁ ଅପଡେଟ୍ କରେ।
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

ଡିଫଲ୍ଟରେ କୌଣସି ଡାଏଲେକ୍ଟ ବୈଶିଷ୍ଟ୍ୟ ସକ୍ରିୟ ହୁଏନାହିଁ; କେବଳ ଡାଏଲେକ୍ଟ-ନିରପେକ୍ଷ ସ୍କେଲାର କର୍ଣ୍ଣେଲ୍ ଏବଂ PostgreSQL ସେମାଣ୍ଟିକ୍‌କୁ କମ୍ପାଇଲ୍ କରାଯାଏ।

- `pg`: PostgreSQL ସେମାଣ୍ଟିକ୍ ଏବଂ ପୁଶ୍‌ଡାଉନ୍ ନିର୍ଣ୍ଣୟ।
- `mariadb`: MariaDB ଗଣନା, `ENUM`/`SET`, `YEAR`, ଭେକ୍ଟର୍-ଟେକ୍ସ୍ଟ ରୂପାନ୍ତରଣ, JSON ଏବଂ `MATCH AGAINST` ମଡ୍ୟୁଲ୍।
- `oracle`: Oracle-ନିର୍ଦ୍ଦିଷ୍ଟ ଫଙ୍କସନ୍, ଯେପରିକି `NVL`, `DECODE`, `TO_CHAR`, ତାରିଖ ଏବଂ ରେଗୁଲାର୍ ଏକ୍ସପ୍ରେସନ୍ ବ୍ରାଞ୍ଚ୍।

ପ୍ରତ୍ୟେକ ଉପର-ସ୍ତରୀୟ crate କେବଳ ନିଜେ ବାସ୍ତବରେ ମୂଲ୍ୟାୟନ କରୁଥିବା ଡାଏଲେକ୍ଟକୁ ସକ୍ରିୟ କରେ; ତେଣୁ Valkey ଏବଂ କଣ୍ଟ୍ରୋଲ୍-ପ୍ଲେନ୍ ବିଲ୍ଡ୍‌ଗୁଡ଼ିକ SQL ଡାଏଲେକ୍ଟ ଏକ୍ସପ୍ରେସନ୍ କମ୍ପାଇଲ୍ କରେନାହିଁ।

## ଇଣ୍ଟରଫେସ୍

- `ExprIr`, `ExprId`, `ExprNode`: ସମତଳ ଏକ୍ସପ୍ରେସନ୍ ଟ୍ରି; ନୋଡ୍ ଏବଂ ପାରାମିଟର୍‌କୁ ଦୁଇଟି ସ୍ଲାଇସ୍‌ରେ ଅଲଗା ସଂରକ୍ଷଣ କରାଯାଏ, ଏବଂ `'static const` ସ୍ଥିର ମୂଲ୍ୟ ଓ କମ୍ପାଇଲ୍-ସମୟ ଫୋଲ୍ଡିଂକୁ ସମର୍ଥନ କରେ।
- `EvalCtx`, `eval_row`: ଏକ-ଲାଇନ୍ ମୂଲ୍ୟାୟନ; ସ୍ଥିର ଷ୍ଟାକ୍ ଫ୍ରେମ୍ ବ୍ୟବହାର କରି ଇଟରେଟିଭ୍ ଭାବେ ନିର୍ବାହ କରାଯାଏ, ଗଣନା ଓ ତୁଳନାରେ କୌଣସି ଆବଣ୍ଟନ ହୁଏନାହିଁ।
- `eval_batch`, `eval_batch_project`: କଲମ୍-ଭିତ୍ତିକ ମାଇକ୍ରୋ-ବ୍ୟାଚ୍ ମୂଲ୍ୟାୟନ; ଫିଲ୍ଟରିଂ ଏବଂ `int4` ଗଣନା ପ୍ରକ୍ଷେପଣ SIMD ବ୍ୟବହାର କରେ, `SelVec`କୁ ଅପଡେଟ୍ କରେ ଏବଂ ଫଳାଫଳ ଏକ-ଲାଇନ୍ ମୂଲ୍ୟାୟନ ସହ ସମାନ ରହେ।
- `can_cast`, `type_class`: କମ୍ପାଇଲ୍-ସମୟ ରୂପାନ୍ତରଣ ମ୍ୟାଟ୍ରିକ୍ସ; ଅନ୍ତର୍ନିହିତ, ଆସାଇନ୍‌ମେଣ୍ଟ ଏବଂ ସ୍ପଷ୍ଟ ରୂପାନ୍ତରଣକୁ ପୃଥକ କରେ।
- `FuncId`, `FUNC_BY_NAME`: `phf` ପରଫେକ୍ଟ ହ୍ୟାଶ୍‌ଯୁକ୍ତ ଅନ୍ତର୍ନିହିତ ଫଙ୍କସନ୍ ରେଜିଷ୍ଟ୍ରି।
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV ପୁଶ୍‌ଡାଉନ୍ ସେମାଣ୍ଟିକ୍ ନିର୍ଣ୍ଣୟ; `ExprIr`ର ସାଧାରଣ ଉପ-ଏକ୍ସପ୍ରେସନ୍‌କୁ ମେମୋରାଇଜ୍ କରି ଜଟିଳତା `O(V + E)` ରଖେ।
- `SchemaHint`, `ColumnHint`: କଲମ୍ ଓ ପାରାମିଟର୍‌ର ଷ୍ଟାଟିକ୍ ପ୍ରକାର, `numeric` ପ୍ରିସିଜନ୍ ଏବଂ ଟେକ୍ସ୍ଟ ସୋର୍ଟିଂ ନିୟମ।

## ଅନ୍ତର୍ନିହିତ ଫଙ୍କସନ୍

- ଷ୍ଟ୍ରିଂ: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; ସବ୍‌ଷ୍ଟ୍ରିଂ ଖୋଜା `memchr::memmem` ଉପରେ ଆଧାରିତ।
- ରେଗୁଲାର୍ ଏକ୍ସପ୍ରେସନ୍: କେବଳ ବ୍ୟବହାରକାରୀ-ପରିଭାଷିତ ରେଗୁଲାର୍ ଓପରେଟର୍ ଏବଂ `regexp_*` ଫଙ୍କସନ୍ `regex` ଓ `fancy-regex` ବ୍ୟବହାର କରେ।
- ସମୟ ଓ UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, ଏବଂ `uuidv4`, `uuidv7`।
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?` ସହ ସମ୍ବନ୍ଧିତ ଫଙ୍କସନ୍; `sonic-rs` ଉପରେ ଆଧାରିତ।
- ଗଣନା ଓ ହ୍ୟାଶ୍: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ଇତ୍ୟାଦି।
- ଭେକ୍ଟର୍: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; ମାଇକ୍ରୋ-କର୍ଣ୍ଣେଲ୍ TiKVର `VectorFloat32` ସହ ସମାନ।
- `i8`ରୁ `u128` ପର୍ଯ୍ୟନ୍ତ ବିସ୍ତାରିତ ପୂର୍ଣ୍ଣସଂଖ୍ୟାର ଓଭରଫ୍ଲୋ ଓ ଶୂନ୍ୟରେ ଭାଗ ନିରୀକ୍ଷଣ `anydb_int`କୁ ସୁପ୍ରିତ କରାଯାଏ।

## TiKV ପୁଶ୍‌ଡାଉନ୍

- `ExactPushable`: ତ୍ରି-ମୂଲ୍ୟ ଲଜିକ୍, `IS NULL`, ପୂର୍ଣ୍ଣସଂଖ୍ୟା ଓ ସ୍ଥିର-ଦୈର୍ଘ୍ୟ ବାଇନାରି ତୁଳନା, `vec_l2_norm` ଓ `vec_dims` ଭଳି ସେମାଣ୍ଟିକ୍‌ରେ ସମ୍ପୂର୍ଣ୍ଣ ସମତୁଲ୍ୟ ଓପରେଟର୍।
- `GuardPushable`: ପୁଶ୍‌ଡାଉନ୍ ପାଇଁ ନିର୍ବାହ ସ୍ତରରେ ସର୍ତ୍ତ ପ୍ରମାଣ ଆବଶ୍ୟକ। ଫ୍ଲୋଟିଂ-ପଏଣ୍ଟ ଓପରେଟର୍‌ଗୁଡ଼ିକ ପାଇଁ ଅପରେଣ୍ଡ ଓ ଫଳାଫଳ ସୀମିତ ହେବା ଆବଶ୍ୟକ; ପୂର୍ଣ୍ଣସଂଖ୍ୟା ଭାଗରେ ହର ଶୂନ୍ୟ ନୁହେଁ ଏବଂ ଭାଗଫଳ ଓଭରଫ୍ଲୋ ହୁଏନାହିଁ ବୋଲି ଆବଶ୍ୟକ; ଭେକ୍ଟର୍ ଦୂରତା ପାଇଁ `f32` ସଂଯୋଜନ ଓଭରଫ୍ଲୋ ହୁଏନାହିଁ ବୋଲି ଆବଶ୍ୟକ; କୋସାଇନ୍ ଦୂରତା ପାଇଁ ଅଶୂନ୍ୟ ଭେକ୍ଟର୍ ମଧ୍ୟ ଆବଶ୍ୟକ; `numeric` ପାଇଁ ପ୍ରିସିଜନ୍ 38ରୁ ଅଧିକ ହେବା ଉଚିତ ନୁହେଁ।
- `LocalOnly`: ଫ୍ଲୋଟିଂ-ପଏଣ୍ଟକୁ ପୂର୍ଣ୍ଣସଂଖ୍ୟାରେ ରୂପାନ୍ତରଣ, ଅସୀମିତ କିମ୍ବା 38 ବିଟ୍‌ରୁ ଅଧିକ `numeric`, ରେଗୁଲାର୍ `~`/`~*`, C-ଛଡ଼ା ସୋର୍ଟିଂ ନିୟମ, `JSONB` ଓ `INET` ଭଳି TiKV ସହ ସମାନତା ବଜାୟ ରଖିହେବ ନାହିଁ ଓପରେଟର୍, ଏବଂ TiPB କମ୍ପାଇଲର୍‌ରେ ଲାଗୁ କରିହେବ ନାହିଁ `Int128`/`Uint128`/`Uuid` ଲିଟେରାଲ୍ ଓ ଅପ୍ରତିସ୍ଥାପିତ ପାରାମିଟର୍।

## ସେମାଣ୍ଟିକ୍

- ତ୍ରି-ମୂଲ୍ୟ ଲଜିକ୍: `AND`, `OR` ଶର୍ଟ-ସର୍କିଟ୍; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` PostgreSQL ସହ ସମାନ।
- ଓଭରଫ୍ଲୋ ହେଲେ `22003` ଫେରାଏ, ଶୂନ୍ୟରେ ଭାଗ ହେଲେ `22012` ଫେରାଏ।
- ବ୍ୟାଚ୍ ଫିଲ୍ଟରିଂ କେବଳ `TRUE` ଫଳାଫଳ ଥିବା ଧାଡ଼ିଗୁଡ଼ିକୁ ରଖେ; ପୂର୍ବରୁ ଥିବା ସିଲେକ୍ସନ୍ ଭେକ୍ଟର୍‌ଗୁଡ଼ିକର ବିଟ୍‌ବାଇଟ୍ ଆଣ୍ଡ୍ କରାଯାଏ।
