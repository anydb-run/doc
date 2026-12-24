# anydb_expr

Ang pure-compute na scalar expression kernel ng anydb.

Kinocompile ang mga expression sa isang flat slice ng `ExprIr`; ang parehong intermediate representation ang nagpapatakbo sa zero-allocation single-row evaluation at sa columnar micro-batch evaluation na nakabase sa `fearless_simd`. Sakop ng mga built-in function ang karaniwang mga scalar, extended integer, at JSONB ng PostgreSQL 19.

Hindi ito umaasa sa parser, catalog, o storage engine; maaari itong tumakbo nang offline nang walang koneksyon sa database.

## Paggamit

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Constant expression: 2 + 3, direktang nakalagay sa read-only segment.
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

// Isinasagawa ang constant folding sa panahon ng compilation.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Single-row evaluation: ang mga halaga ng column ay ibinibigay ng evaluation context.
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

// Columnar evaluation: ginagamit ang parehong intermediate representation para i-filter ang mga micro-batch at i-update ang selection vector.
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

Para sa kumpletong halimbawa, tingnan ang `examples/expr.rs`.

## Mga Feature

Sa default, walang anumang feature ng dialect ang naka-enable; kinocompile lamang ang mga dialect-independent na scalar core at ang semantika ng PostgreSQL.

- `pg`: Semantika ng PostgreSQL at mga pagsusuri para sa pushdown.
- `mariadb`: Aritmetika ng MariaDB, `ENUM`/`SET`, `YEAR`, vector text conversion, JSON, at ang `MATCH AGAINST` module.
- `oracle`: Mga function na partikular sa Oracle, kabilang ang `NVL`, `DECODE`, `TO_CHAR`, mga petsa, at mga branch para sa regular expression.

Bawat upstream crate ay nag-e-enable lamang ng dialect na talagang ginagamit nito para sa evaluation; kaya hindi kinocompile ng Valkey at ng control plane ang mga expression na may SQL dialect.

## Mga Interface

- `ExprIr`, `ExprId`, `ExprNode`: Isang flat na expression tree kung saan nakahiwalay sa dalawang independent na slice ang mga node at parameter, na sumusuporta sa `'static const` na mga constant at sa compile-time folding.
- `EvalCtx`, `eval_row`: Single-row evaluation na paulit-ulit na isinasagawa sa isang fixed stack frame; hindi nag-a-allocate ng memory ang mga operasyong aritmetika at paghahambing.
- `eval_batch`, `eval_batch_project`: Columnar micro-batch evaluation; gumagamit ng SIMD para sa filtering at `int4` arithmetic projection, ina-update ang `SelVec`, at bumubuo ng mga resultang pareho sa single-row evaluation.
- `can_cast`, `type_class`: Isang compile-time conversion matrix para matukoy ang pagkakaiba ng implicit, assignment, at explicit na mga conversion.
- `FuncId`, `FUNC_BY_NAME`: Isang registry ng built-in function na gumagamit ng `phf` perfect hash.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Mga pagsusuri para sa semantika ng TiKV pushdown, na nagme-memoize ng mga common subexpression sa `ExprIr` na may `O(V + E)` na complexity.
- `SchemaHint`, `ColumnHint`: Static na type ng mga column at parameter, precision ng `numeric`, at mga text collation rule.

## Mga built-in function

- Mga string: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; ang substring search ay sinusuportahan ng `memchr::memmem`.
- Mga regular expression: Tanging ang mga user-defined regex operator at `regexp_*` function ang gumagamit ng `regex` at `fancy-regex`.
- Oras at UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, pati na rin ang `uuidv4` at `uuidv7`.
- JSONB: Mga function na tumutugma sa `->`, `->>`, `#>`, `#>>`, `@>`, at `?`, na sinusuportahan ng `sonic-rs`.
- Matematika at hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, at iba pa.
- Mga vector: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; ang microkernel ay pareho sa `VectorFloat32` ng TiKV.
- Ang overflow at division-by-zero check para sa mga extended integer (mula `i8` hanggang `u128`) ay ipinapasa sa `anydb_int`.

## TiKV pushdown

- `ExactPushable`: Mga operator na may semantika na ganap na katumbas ng TiKV, kabilang ang three-valued logic, `IS NULL`, paghahambing ng integer at fixed-length binary, `vec_l2_norm`, at `vec_dims`.
- `GuardPushable`: Maaari lamang i-pushdown matapos mapatunayan sa execution layer na natutugunan ang mga kinakailangang kondisyon. Para sa mga floating-point operator, kailangang finite ang mga operand at ang resulta; para sa integer division, kailangang hindi zero ang divisor at hindi mag-overflow ang quotient; para sa mga vector distance operator, kailangang hindi mag-overflow ang `f32` accumulation; para sa cosine distance, kailangan ding hindi zero ang vector; para sa `numeric`, hindi dapat lumampas sa 38 bit ang precision.
- `LocalOnly`: Mga operator na hindi maaaring mapanatili ang semantika na katumbas ng TiKV, tulad ng conversion ng floating-point sa integer, `numeric` value na walang limitasyon o higit sa 38 bit, `~`/`~*` na regular expression, collation na hindi C, `JSONB` at `INET`, pati na rin ang mga literal na `Int128`/`Uint128`/`Uuid` at mga hindi napalitan na parameter na hindi kayang buuin ng TiPB compiler.

## Semantika

- Three-valued logic: Sinusuportahan ng `AND` at `OR` ang short-circuit evaluation; sinusunod ng `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, at `NULLIF` ang semantika ng PostgreSQL.
- Ang overflow ay nagbabalik ng `22003`; ang division by zero ay nagbabalik ng `22012`.
- Pinapanatili lamang ng batch filtering ang mga row na may resultang `TRUE`; isasagawa ang bitwise AND sa kasalukuyang selection vector.
