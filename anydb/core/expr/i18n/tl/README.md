# anydb_expr

Ang pure-compute na scalar expression kernel ng anydb.

Ang mga expression ay kinocompile sa isang flat slice ng `ExprIr`; ang parehong IR ang nagpapatakbo sa zero-allocation na single-row evaluation at sa `fearless_simd`-based na columnar micro-batch evaluation. Sakop ng mga built-in function ang mga karaniwang PostgreSQL 19 scalar, extended integer, at JSONB.

Wala itong dependency sa parser, catalog, o storage engine, at maaaring patakbuhin nang offline nang walang koneksyon sa database.

## Paggamit

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Constant expression: 2 + 3, nasa read-only segment nang diretso.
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

// Nakumpleto na ang constant folding sa compile time.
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

// Columnar evaluation: sinasala ng parehong IR ang isang micro-batch at ina-update ang selection vector.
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

Tingnan ang `examples/expr.rs` para sa isang kumpletong halimbawa.

## Mga Feature

Sa default, walang dialect feature na naka-enable; tanging ang dialect-agnostic na scalar kernel at PostgreSQL semantics ang kinocompile.

- `pg`: PostgreSQL semantics at pushdown determination.
- `mariadb`: MariaDB arithmetic, `ENUM`/`SET`, `YEAR`, vector text conversion, JSON, at ang `MATCH AGAINST` module.
- `oracle`: Mga function na partikular sa Oracle, kabilang ang `NVL`, `DECODE`, `TO_CHAR`, at mga branch para sa date at regular-expression.

Ang bawat upstream crate ay nag-e-enable lamang ng mga dialect na talagang sinusuri nito; kaya naman, hindi kinocompile ng mga build ng Valkey at control-plane ang mga ekspresyon ng SQL dialect.

## Mga Interface

- `ExprIr`, `ExprId`, `ExprNode`: isang flat na expression tree kung saan nakahiwalay sa dalawang slice ang mga node at argumento, na sumusuporta sa `'static const` na mga constant at compile-time folding.
- `EvalCtx`, `eval_row`: single-row evaluation na paulit-ulit na isinasagawa sa isang fixed stack frame; walang ginagawang allocation ang arithmetic at mga comparison.
- `eval_batch`, `eval_batch_project`: columnar micro-batch evaluation; gumagamit ng SIMD ang filtering at `int4` arithmetic projections, ina-update ang `SelVec`, at naglalabas ng mga resultang pareho sa single-row evaluation.
- `can_cast`, `type_class`: isang compile-time cast matrix na kumikilala sa implicit, assignment, at explicit na mga cast.
- `FuncId`, `FUNC_BY_NAME`: isang built-in function registry na gumagamit ng `phf` perfect hashing.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: pagtukoy sa TiKV pushdown semantics, na naka-memoize sa mga common subexpression sa `ExprIr` na may `O(V + E)` na complexity.
- `SchemaHint`, `ColumnHint`: static na type, `numeric` precision, at text collation para sa mga column at parameter.

## Mga built-in function

- Mga string: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; ang substring search ay sinusuportahan ng `memchr::memmem`.
- Mga regular expression: tanging ang mga user-defined regex operator at `regexp_*` function ang gumagamit ng `regex` at `fancy-regex`.
- Oras at UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, pati na rin ang `uuidv4` at `uuidv7`.
- JSONB: mga function na tumutugma sa `->`, `->>`, `#>`, `#>>`, `@>`, at `?`, na sinusuportahan ng `sonic-rs`.
- Mathematics at hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, at iba pa.
- Mga vector: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; ang micro-kernel ay pareho sa `VectorFloat32` ng TiKV.
- Ang mga check para sa overflow at division-by-zero para sa mga extended integer (`i8` hanggang `u128`) ay ipinapasa sa `anydb_int`.

## TiKV pushdown

- `ExactPushable`: mga operator na ang semantics ay ganap na katumbas ng TiKV, kabilang ang three-valued logic, `IS NULL`, integer at fixed-length binary comparison, `vec_l2_norm`, at `vec_dims`.
- `GuardPushable`: maaari lamang i-push pagkatapos patunayan ng execution layer ang mga kinakailangang kondisyon. Ang mga floating-point operator ay nangangailangan na ang mga operand at resulta ay finite; ang integer division ay nangangailangan ng non-zero divisor at quotient na hindi mag-o-overflow; ang mga vector-distance operator ay nangangailangan na hindi mag-o-overflow ang `f32` accumulation; ang cosine distance ay nangangailangan din ng non-zero vector; ang `numeric` ay nangangailangan ng precision na hindi lalampas sa 38 digit.
- `LocalOnly`: mga operator na hindi mapapanatiling consistent sa TiKV, tulad ng float-to-integer conversion, mga unbounded o >38-digit na `numeric` value, regex `~`/`~*`, mga non-C collation, `JSONB`, at `INET`, gayundin ang mga `Int128`/`Uint128`/`Uuid` literal at mga hindi pa napapalitang parameter na hindi kayang i-emit ng TiPB compiler.

## Semantika

- Three-valued logic: short-circuit ang `AND` at `OR`; ang `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, at `NULLIF` ay sumusunod sa semantika ng PostgreSQL.
- Ang overflow ay nagbabalik ng `22003`; ang division by zero ay nagbabalik ng `22012`.
- Pinapanatili lamang ng batch filtering ang mga row na ang resulta ay `TRUE`; ang umiiral na selection vector ay pinagsasalo sa pamamagitan ng bitwise intersection.
