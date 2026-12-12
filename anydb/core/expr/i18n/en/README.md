# anydb_expr

The pure-compute scalar expression kernel of anydb.

Expressions are compiled into a flat slice of `ExprIr`; the same IR drives both zero-allocation single-row evaluation and `fearless_simd`-based columnar micro-batch evaluation. Built-in functions cover common PostgreSQL 19 scalars, extended integers, and JSONB.

It has no dependency on a parser, catalog, or storage engine, and can run offline without a database connection.

## Usage

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Constant expression: 2 + 3, resides directly in the read-only segment.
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

// Constant folding is completed at compile time.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Single-row evaluation: column values are supplied by the evaluation context.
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

// Columnar evaluation: the same IR filters a micro-batch and updates the selection vector.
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

See `examples/expr.rs` for a complete example.

## Features

By default, no dialect features are enabled; only the dialect-agnostic scalar kernel and PostgreSQL semantics are compiled.

- `pg`: PostgreSQL semantics and pushdown determination.
- `mariadb`: MariaDB arithmetic, `ENUM`/`SET`, `YEAR`, vector text conversion, JSON, and the `MATCH AGAINST` module.
- `oracle`: Oracle-specific functions, including `NVL`, `DECODE`, `TO_CHAR`, date and regular-expression branches.

Each upstream crate enables only the dialects it actually evaluates; Valkey and control-plane builds therefore do not compile SQL dialect expressions.

## Interfaces

- `ExprIr`, `ExprId`, `ExprNode`: a flat expression tree where nodes and arguments are stored in two separate slices, supporting `'static const` constants and compile-time folding.
- `EvalCtx`, `eval_row`: single-row evaluation executed iteratively on a fixed stack frame; arithmetic and comparisons perform no allocations.
- `eval_batch`, `eval_batch_project`: columnar micro-batch evaluation; filtering and `int4` arithmetic projections use SIMD, update the `SelVec`, and produce results consistent with single-row evaluation.
- `can_cast`, `type_class`: a compile-time cast matrix distinguishing implicit, assignment, and explicit casts.
- `FuncId`, `FUNC_BY_NAME`: a built-in function registry using `phf` perfect hashing.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV pushdown semantics determination, memoized over common subexpressions in `ExprIr` with `O(V + E)` complexity.
- `SchemaHint`, `ColumnHint`: static type, `numeric` precision, and text collation for columns and parameters.

## Built-in functions

- Strings: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; substring search is backed by `memchr::memmem`.
- Regular expressions: only user-defined regex operators and `regexp_*` functions use `regex` and `fancy-regex`.
- Time and UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, as well as `uuidv4` and `uuidv7`.
- JSONB: functions corresponding to `->`, `->>`, `#>`, `#>>`, `@>`, and `?`, backed by `sonic-rs`.
- Math and hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, and more.
- Vectors: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; the micro-kernel is consistent with TiKV's `VectorFloat32`.
- Overflow and division-by-zero checks for extended integers (`i8` through `u128`) are delegated to `anydb_int`.

## TiKV pushdown

- `ExactPushable`: operators whose semantics are fully equivalent to TiKV, including three-valued logic, `IS NULL`, integer and fixed-length binary comparisons, `vec_l2_norm`, and `vec_dims`.
- `GuardPushable`: pushable only after the execution layer proves the required conditions. Floating-point operators require operands and results to be finite; integer division requires a non-zero divisor and a quotient that does not overflow; vector-distance operators require that `f32` accumulation does not overflow; cosine distance additionally requires non-zero vectors; `numeric` requires precision not exceeding 38 digits.
- `LocalOnly`: operators that cannot be kept consistent with TiKV, such as float-to-integer conversion, unbounded or >38-digit `numeric` values, regex `~`/`~*`, non-C collations, `JSONB`, and `INET`, as well as `Int128`/`Uint128`/`Uuid` literals and unreplaced parameters that the TiPB compiler cannot emit.

## Semantics

- Three-valued logic: `AND` and `OR` short-circuit; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, and `NULLIF` follow PostgreSQL semantics.
- Overflow returns `22003`; division by zero returns `22012`.
- Batch filtering retains only rows whose result is `TRUE`; an existing selection vector is intersected bitwise.
