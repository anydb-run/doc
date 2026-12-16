# anydb_expr

anydbର ଶୁଦ୍ଧ-କମ୍ପ୍ୟୁଟ୍ ସ୍କେଲାର ଏକ୍ସପ୍ରେସନ୍ କର୍ଣ୍ଣେଲ୍।

ଏକ୍ସପ୍ରେସନ୍‌ଗୁଡ଼ିକୁ `ExprIr`ର ଏକ ସମତଳ ସ୍ଲାଇସ୍‌ରେ କମ୍ପାଇଲ୍ କରାଯାଏ; ସେହି IR ଶୂନ୍ୟ-ଆଲୋକେସନ୍ ଏକକ-ରୋ ଏବଂ `fearless_simd`-ଆଧାରିତ କଲମ୍‌ନାର୍ ମାଇକ୍ରୋ-ବ୍ୟାଚ୍ ମୂଲ୍ୟାୟନ—ଉଭୟକୁ ସମର୍ଥନ କରେ। ଅନ୍ତର୍ନିହିତ ଫଙ୍କସନ୍‌ଗୁଡ଼ିକ ସାଧାରଣ PostgreSQL 19 ସ୍କେଲାର୍, ବିସ୍ତାରିତ ପୂର୍ଣ୍ଣସଂଖ୍ୟା ଏବଂ JSONBକୁ ଅନ୍ତର୍ଭୁକ୍ତ କରେ।

ଏହାର ପାର୍ସର୍, କ୍ୟାଟାଲଗ୍ କିମ୍ବା ଷ୍ଟୋରେଜ୍ ଇଞ୍ଜିନ୍ ଉପରେ କୌଣସି ନିର୍ଭରତା ନାହିଁ ଏବଂ ଏହା ଡାଟାବେସ୍ ସଂଯୋଗ ବିନା ଅଫ୍‌ଲାଇନ୍‌ରେ ଚାଲିପାରେ।

## ବ୍ୟବହାର

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// ସ୍ଥିର ଏକ୍ସପ୍ରେସନ୍: 2 + 3, ସିଧାସଳଖ ରିଡ୍-ଓନ୍ଲି ସେଗ୍ମେଣ୍ଟରେ ରହେ।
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

// କମ୍ପାଇଲ୍ ସମୟରେ ସ୍ଥିର-ଫୋଲ୍ଡିଂ ସମ୍ପୂର୍ଣ୍ଣ ହୋଇଯାଏ।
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

// କଲମ୍‌ନାର୍ ମୂଲ୍ୟାୟନ: ସେହି IR ଏକ ମାଇକ୍ରୋ-ବ୍ୟାଚ୍‌କୁ ଫିଲ୍ଟର୍ କରେ ଏବଂ ସିଲେକ୍ସନ୍ ଭେକ୍ଟର୍‌କୁ ଅପଡେଟ୍ କରେ।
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

ପୂର୍ଣ୍ଣ ଉଦାହରଣ ପାଇଁ `examples/expr.rs` ଦେଖନ୍ତୁ।

## ବୈଶିଷ୍ଟ୍ୟ

ଡିଫଲ୍ଟରେ କୌଣସି ଡାଏଲେକ୍ଟ ବୈଶିଷ୍ଟ୍ୟ ସକ୍ରିୟ ନୁହେଁ; କେବଳ ଡାଏଲେକ୍ଟ-ନିରପେକ୍ଷ ସ୍କେଲାର୍ କର୍ଣ୍ଣେଲ୍ ଏବଂ PostgreSQL ସେମାଣ୍ଟିକ୍ସ କମ୍ପାଇଲ୍ ହୁଏ।

- `pg`: PostgreSQL ସେମାଣ୍ଟିକ୍ସ ଏବଂ ପୁଶ୍‌ଡାଉନ୍ ନିର୍ଣ୍ଣୟ।
- `mariadb`: MariaDB ଅଙ୍କଗଣିତ, `ENUM`/`SET`, `YEAR`, ଭେକ୍ଟର୍ ଟେକ୍ସଟ୍ ରୂପାନ୍ତରଣ, JSON ଏବଂ `MATCH AGAINST` ମଡ୍ୟୁଲ୍।
- `oracle`: Oracle-ନିର୍ଦ୍ଦିଷ୍ଟ ଫଙ୍କସନ୍, ଯେପରିକି `NVL`, `DECODE`, `TO_CHAR`, ତାରିଖ ଏବଂ ରେଗୁଲାର୍-ଏକ୍ସପ୍ରେସନ୍ ଶାଖାଗୁଡ଼ିକ।

ପ୍ରତ୍ୟେକ ଅପଷ୍ଟ୍ରିମ୍ କ୍ରେଟ୍ କେବଳ ସେହି ଡାଏଲେକ୍ଟଗୁଡ଼ିକୁ ସକ୍ରିୟ କରେ ଯାହାକୁ ଏହା ପ୍ରକୃତରେ ମୂଲ୍ୟାୟନ କରେ; ତେଣୁ Valkey ଏବଂ କଣ୍ଟ୍ରୋଲ୍-ପ୍ଲେନ୍ ବିଲ୍ଡଗୁଡ଼ିକ SQL ଡାଏଲେକ୍ଟ ଅଭିବ୍ୟକ୍ତିକୁ କମ୍ପାଇଲ୍ କରେ ନାହିଁ।

## ଇଣ୍ଟରଫେସ୍

- `ExprIr`, `ExprId`, `ExprNode`: ଏକ ସମତଳ ଅଭିବ୍ୟକ୍ତି ଟ୍ରି, ଯେଉଁଠାରେ ନୋଡ୍ ଏବଂ ଆର୍ଗୁମେଣ୍ଟଗୁଡ଼ିକୁ ଦୁଇଟି ପୃଥକ ସ୍ଲାଇସ୍‌ରେ ସଂରକ୍ଷଣ କରାଯାଏ; ଏହା `'static const` କନ୍‌ଷ୍ଟାଣ୍ଟ ଏବଂ କମ୍ପାଇଲ୍-ଟାଇମ୍ ଫୋଲ୍ଡିଂକୁ ସମର୍ଥନ କରେ।
- `EvalCtx`, `eval_row`: ଏକ ସ୍ଥିର ଷ୍ଟାକ୍ ଫ୍ରେମ୍‌ରେ ପୁନରାବୃତ୍ତିମୂଳକ ଭାବେ ପରିଚାଳିତ ଏକକ-ଶ୍ରେଣୀ ମୂଲ୍ୟାୟନ; ଅଙ୍କଗଣିତ ଏବଂ ତୁଳନା କାର୍ଯ୍ୟରେ କୌଣସି ଆଲୋକେସନ୍ ହୁଏ ନାହିଁ।
- `eval_batch`, `eval_batch_project`: କଲମ୍‌ମୂଳକ ମାଇକ୍ରୋ-ବ୍ୟାଚ୍ ମୂଲ୍ୟାୟନ; ଫିଲ୍ଟରିଂ ଏବଂ `int4` ଅଙ୍କଗଣିତ ପ୍ରକ୍ଷେପଣରେ SIMD ବ୍ୟବହାର କରାଯାଏ, `SelVec`କୁ ଅପଡେଟ୍ କରାଯାଏ ଏବଂ ଏକକ-ଶ୍ରେଣୀ ମୂଲ୍ୟାୟନ ସହ ସୁସଙ୍ଗତ ଫଳାଫଳ ଉତ୍ପନ୍ନ କରାଯାଏ।
- `can_cast`, `type_class`: ଏକ କମ୍ପାଇଲ୍-ଟାଇମ୍ କାଷ୍ଟ ମ୍ୟାଟ୍ରିକ୍ସ, ଯାହା ଅନ୍ତର୍ନିହିତ, ଆସାଇନ୍‌ମେଣ୍ଟ ଏବଂ ସ୍ପଷ୍ଟ କାଷ୍ଟଗୁଡ଼ିକୁ ପୃଥକ କରେ।
- `FuncId`, `FUNC_BY_NAME`: `phf` ପରଫେକ୍ଟ ହ୍ୟାଶିଂ ବ୍ୟବହାର କରୁଥିବା ଏକ ଅନ୍ତର୍ନିହିତ ଫଙ୍କସନ୍ ରେଜିଷ୍ଟ୍ରି।
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV ପୁଶ୍‌ଡାଉନ୍ ସେମାଣ୍ଟିକ୍ସ ନିର୍ଣ୍ଣୟ; ଏହା `ExprIr`ରେ ଥିବା ସାଧାରଣ ଉପ-ଅଭିବ୍ୟକ୍ତିଗୁଡ଼ିକ ଉପରେ ମେମୋାଇଜ୍ କରାଯାଏ ଏବଂ ଏହାର ଜଟିଳତା `O(V + E)`।
- `SchemaHint`, `ColumnHint`: କଲମ୍ ଏବଂ ପାରାମିଟରଗୁଡ଼ିକ ପାଇଁ ସ୍ଥିର ଟାଇପ୍, `numeric` ପ୍ରିସିଜନ୍ ଏବଂ ଟେକ୍ସ୍ଟ କୋଲେସନ୍।

## ଅନ୍ତର୍ନିହିତ ଫଙ୍କସନ୍

- ଷ୍ଟ୍ରିଙ୍ଗ୍: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; ସବ୍‌ଷ୍ଟ୍ରିଙ୍ଗ୍ ଖୋଜାକୁ `memchr::memmem` ସମର୍ଥନ କରେ।
- ରେଗୁଲାର୍ ଏକ୍ସପ୍ରେସନ୍: କେବଳ ବ୍ୟବହାରକାରୀ-ନିର୍ଦ୍ଧାରିତ regex ଅପରେଟର୍ ଏବଂ `regexp_*` ଫଙ୍କସନ୍‌ଗୁଡ଼ିକ `regex` ଏବଂ `fancy-regex` ବ୍ୟବହାର କରନ୍ତି।
- ସମୟ ଏବଂ UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, ଏହା ସହିତ `uuidv4` ଏବଂ `uuidv7`।
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, ଏବଂ `?` ସହ ସମ୍ବନ୍ଧିତ ଫଙ୍କସନ୍‌ଗୁଡ଼ିକ, ଯାହା `sonic-rs` ଦ୍ୱାରା ସମର୍ଥିତ।
- ଗଣିତ ଏବଂ ହ୍ୟାଶିଂ: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, ଏବଂ ଅନ୍ୟାନ୍ୟ।
- ଭେକ୍ଟର: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; ମାଇକ୍ରୋ-କର୍ଣ୍ଣେଲ୍ TiKVର `VectorFloat32` ସହ ସୁସଙ୍ଗତ।
- ବିସ୍ତାରିତ ପୂର୍ଣ୍ଣସଂଖ୍ୟା (`i8`ରୁ `u128` ପର୍ଯ୍ୟନ୍ତ) ପାଇଁ ଓଭରଫ୍ଲୋ ଏବଂ ଶୂନ୍ୟରେ ଭାଗକରଣ ଯାଞ୍ଚ `anydb_int`କୁ ସମ୍ପ୍ରଦାନ କରାଯାଇଛି।

## TiKV ପୁଶ୍ଡାଉନ୍

- `ExactPushable`: ଯେଉଁ ଅପରେଟର୍‌ଗୁଡ଼ିକର ସେମାଣ୍ଟିକ୍ସ TiKV ସହ ସମ୍ପୂର୍ଣ୍ଣ ସମତୁଲ୍ୟ, ଯେପରି ତ୍ରି-ମୂଲ୍ୟ ଯୁକ୍ତି, `IS NULL`, ପୂର୍ଣ୍ଣସଂଖ୍ୟା ଏବଂ ସ୍ଥିର-ଦୈର୍ଘ୍ୟ ବାଇନାରି ତୁଳନା, `vec_l2_norm`, ଏବଂ `vec_dims`।
- `GuardPushable`: କାର୍ଯ୍ୟନିର୍ବାହ ସ୍ତର ଆବଶ୍ୟକ ସର୍ତ୍ତଗୁଡ଼ିକୁ ପ୍ରମାଣ କରିବା ପରେ ହିଁ ପୁଶ୍ କରାଯାଇପାରିବ। ଫ୍ଲୋଟିଂ-ପଏଣ୍ଟ ଅପରେଟରଗୁଡ଼ିକ ପାଇଁ ଅପରାଣ୍ଡ ଏବଂ ଫଳାଫଳ ସୀମିତ ହେବା ଆବଶ୍ୟକ; ପୂର୍ଣ୍ଣାଙ୍କ ଭାଗକାର୍ଯ୍ୟ ପାଇଁ ଶୂନ୍ୟେତର ଭାଜକ ଏବଂ ଓଭରଫ୍ଲୋ ନହେଉଥିବା ଭାଗଫଳ ଆବଶ୍ୟକ; ଭେକ୍ଟର-ଦୂରତା ଅପରେଟରଗୁଡ଼ିକ ପାଇଁ `f32` ସଞ୍ଚୟ ଓଭରଫ୍ଲୋ ନହେବା ଆବଶ୍ୟକ; କୋସାଇନ୍ ଦୂରତା ପାଇଁ ଅତିରିକ୍ତ ଭାବେ ଶୂନ୍ୟେତର ଭେକ୍ଟର ଆବଶ୍ୟକ; `numeric` ପାଇଁ 38 ଅଙ୍କରୁ ଅଧିକ ସଂଖ୍ୟାକତା ଥିବା ଚାଲିବ ନାହିଁ।
- `LocalOnly`: TiKV ସହ ସୁସଙ୍ଗତ ରଖାଯାଇପାରୁ ନଥିବା ଅପରେଟରଗୁଡ଼ିକ, ଯେପରିକି ଫ୍ଲୋଟ୍-ରୁ-ପୂର୍ଣ୍ଣାଙ୍କ ରୂପାନ୍ତରଣ, ଅସୀମିତ କିମ୍ବା 38 ଅଙ୍କରୁ ଅଧିକ ଥିବା `numeric` ମୂଲ୍ୟ, regex `~`/`~*`, ଅ-C କୋଲେସନ୍, `JSONB` ଏବଂ `INET`, ଏହା ସହିତ `Int128`/`Uint128`/`Uuid` ଲିଟେରାଲ୍ ଏବଂ TiPB କମ୍ପାଇଲର୍ ଉତ୍ପନ୍ନ କରିପାରୁ ନଥିବା ଅପରିବର୍ତ୍ତିତ ପାରାମିଟର୍।

## ଅର୍ଥବିଜ୍ଞାନ

- ତିନି-ମୂଲ୍ୟ ତର୍କ: `AND` ଏବଂ `OR` ଶର୍ଟ-ସର୍କିଟ୍ ହୁଅନ୍ତି; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` ଏବଂ `NULLIF` PostgreSQL ଅର୍ଥବିଜ୍ଞାନ ଅନୁସରଣ କରନ୍ତି।
- ଓଭରଫ୍ଲୋ ହେଲେ `22003` ଫେରାଏ; ଶୂନ୍ୟରେ ଭାଗ କଲେ `22012` ଫେରାଏ।
- ବ୍ୟାଚ୍ ଫିଲ୍ଟରିଂ କେବଳ ଯେଉଁ ଧାଡ଼ିଗୁଡ଼ିକର ଫଳାଫଳ `TRUE` ହୁଏ, ସେଗୁଡ଼ିକୁ ରଖେ; ପୂର୍ବରୁ ଥିବା ଚୟନ ଭେକ୍ଟର ସହ ବିଟ୍‌ବାର୍ ଇଣ୍ଟରସେକ୍ସନ୍ କରାଯାଏ।
