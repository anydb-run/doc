# anydb_expr

Ang pure-computation scalar expression kernel ng anydb.

Kinocompile ang mga expression sa isang flat slice na `ExprIr`; iisang IR lang ang nagpapatakbo sa zero-allocation single-row evaluation at sa columnar microbatch evaluation na nakabase sa `fearless_simd`. Sakop ng mga built-in function ang mga karaniwang scalar function ng PostgreSQL 19, extended integer types, at JSONB.

Hindi umaasa sa parser, catalog, o storage engine, kaya maaari itong tumakbo nang offline nang walang koneksyon sa database.

## Paggamit

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Constant expression: 2 + 3, direktang nakareside sa read-only segment.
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

// Nakakumpleto ang constant folding sa compile time.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Single-row evaluation: ang mga column value ay ibinibigay ng evaluation context.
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

// Columnar evaluation: sinasala ng parehong IR ang microbatch at ina-update ang selection vector.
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

Ang kumpletong halimbawa ay nasa `examples/expr.rs`.

## Mga feature

Sa default, walang dialect feature ang naka-enable; ang kinocompile lang ay ang dialect-agnostic scalar kernel at ang semantika ng PostgreSQL.

- `pg`: Semantika ng PostgreSQL at pagsusuri sa pushdown.
- `mariadb`: Arithmetic ng MariaDB, `ENUM`/`SET`, `YEAR`, vector text conversion, JSON, at `MATCH AGAINST` module.
- `oracle`: Mga function na partikular sa Oracle, kabilang ang `NVL`, `DECODE`, `TO_CHAR`, mga date, at regular-expression branch.

Bawat upper-level crate ay nag-e-enable lamang ng dialect na talagang ginagamit nito para sa evaluation; kaya hindi kinocompile ng Valkey at control-plane build ang mga SQL-dialect expression.

## Mga interface

- `ExprIr`, `ExprId`, `ExprNode`: Isang flat expression tree kung saan hiwalay na iniimbak ang mga node at parameter sa dalawang slice; sinusuportahan nito ang `'static const` na mga constant at compile-time folding.
- `EvalCtx`, `eval_row`: Single-row evaluation na gumagamit ng fixed stack frame para sa iterative execution; walang allocation para sa arithmetic at comparison.
- `eval_batch`, `eval_batch_project`: Columnar microbatch evaluation; dumaan sa SIMD ang filtering at `int4` arithmetic projection, ina-update ang `SelVec`, at ang resulta ay pareho sa single-row evaluation.
- `can_cast`, `type_class`: Compile-time conversion matrix na nag-iiba sa pagitan ng implicit, assignment, at explicit na conversion.
- `FuncId`, `FUNC_BY_NAME`: Registry ng built-in function na may `phf` perfect hashing.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Pagsus
- `SchemaHint`, `ColumnHint`: ang static na type ng mga column at parameter, ang precision ng `numeric`, at ang mga collation rule ng teksto.

## Mga built-in na function

- Mga string: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; ang substring search ay nakabase sa `memchr::memmem`.
- Mga regular expression: tanging ang mga user regex operator at ang `regexp_*` function ang gumagamit ng `regex` at `fancy-regex`.
- Panahon at UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, pati ang `uuidv4`, `uuidv7`.
- JSONB: ang mga function na tumutugma sa `->`, `->>`, `#>`, `#>>`, `@>`, `?`, nakabase sa `sonic-rs`.
- Matematika at hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, at iba pa.
- Mga vector: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; ang microkernel ay tumutugma sa TiKV `VectorFloat32`.
- Ang overflow at division-by-zero check para sa mga extended integer type mula `i8` hanggang `u128` ay idedeleg sa `anydb_int`.

## TiKV pushdown

- `ExactPushable`: mga operator na may ganap na katumbas na semantika: three-valued logic, `IS NULL`, paghahambing ng integer at fixed-length binary, `vec_l2_norm`, `vec_dims`, at iba pa.
- `GuardPushable`: kailangang patunayan ng execution layer ang mga kondisyon bago maaaring i-pushdown. Ang floating-point operator ay nangangailangan na ang mga operand at result ay finite; ang integer division ay nangangailangan na ang divisor ay hindi zero at walang overflow ang quotient; ang vector distance ay nangangailangan na walang overflow sa `f32` accumulation; ang cosine distance ay nangangailangan ring nonzero vectors; ang `numeric` ay nangangailangan na ang precision ay hindi lumampa sa 38.
- `LocalOnly`: mga operator na hindi maaaring panatilihing consistent sa TiKV: conversion ng floating-point sa integer, unbounded o higit sa 38-bit `numeric`, regex `~`/`~*`, non-C collation, `JSONB`, at `INET`; pati na rin ang mga `Int128`/`Uint128`/`Uuid` literal at unreplaced parameter na hindi maaaring ipatupad ng TiPB compiler.

## Semantika

- Three-valued logic: short-circuit ang `AND` at `OR`; ang `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` ay pareho sa PostgreSQL.
- Ang overflow ay nagbabalik ng `22003`, ang division-by-zero ay nagbabalik ng `22012`.
- Sa batch filtering, ang mga row lamang na may resulta na `TRUE` ang pinapanatili; ang umiiral na selection vector ay isinasailalim sa bitwise intersection.
