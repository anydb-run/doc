# anydb_expr

ਕਿਸੇ ਵੀ ਡਾਟਾਬੇਸ ਲਈ ਸ਼ੁੱਧ-ਕੰਪਿਊਟ ਸਕੇਲਰ ਐਕਸਪ੍ਰੈਸ਼ਨ ਕਰਨਲ।

ਅਭਿਵਿਅਕਤੀ ਨੂੰ `ExprIr` ਦੇ ਸਮਤਲ ਸਲਾਈਸ ਵਿੱਚ ਕੰਪਾਈਲ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; ਇਹੋ ਵਿਚਕਾਰਲੀ ਨੁਮਾਇੰਦਗੀ ਨਾ ਸਿਰਫ਼ ਸਿਫ਼ਰ-ਅਲਾਟਮੈਂਟ ਵਾਲੀ ਇਕ-ਪੰਕਤੀ ਮੁਲਾਂਕਣ ਨੂੰ, ਸਗੋਂ `fearless_simd` ਉੱਤੇ ਆਧਾਰਿਤ ਕਾਲਮੀ ਮਾਈਕਰੋ-ਬੈਚ ਮੁਲਾਂਕਣ ਨੂੰ ਵੀ ਸੰਚਾਲਿਤ ਕਰਦੀ ਹੈ। ਅੰਤਰਨਿਹਿਤ ਫੰਕਸ਼ਨਾਂ ਵਿੱਚ ਆਮ PostgreSQL 19 ਸਕੇਲਰ, ਵਿਸਤਾਰਿਤ ਪੂਰਨ ਅੰਕ ਅਤੇ JSONB ਸ਼ਾਮਲ ਹਨ।

ਇਹ ਪਾਰਸਰ, ਡਾਇਰੈਕਟਰੀ ਜਾਂ ਸਟੋਰੇਜ਼ ਇੰਜਣ ਉੱਤੇ ਨਿਰਭਰ ਨਹੀਂ ਕਰਦਾ ਅਤੇ ਡਾਟਾਬੇਸ ਕਨੈਕਸ਼ਨ ਤੋਂ ਬਿਨਾਂ ਆਫ਼ਲਾਈਨ ਚੱਲ ਸਕਦਾ ਹੈ।

## ਵਰਤੋਂ

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// ਸਥਿਰ ਅਭਿਵਿਅਕਤੀ: 2 + 3, ਜੋ ਸਿੱਧਾ ਕੇਵਲ-ਪੜ੍ਹਨਯੋਗ ਭਾਗ ਵਿੱਚ ਰਹਿੰਦੀ ਹੈ।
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

// ਸਥਿਰ-ਮੁੱਲ ਫੋਲਡਿੰਗ ਕੰਪਾਈਲ ਸਮੇਂ ਹੋ ਜਾਂਦੀ ਹੈ।
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// ਸਿੰਗਲ-ਰੋ ਮੁਲਾਂਕਣ: ਕਾਲਮ ਮੁੱਲ ਮੁਲਾਂਕਣ ਸੰਦਰਭ ਦੁਆਰਾ ਦਿੱਤੇ ਜਾਂਦੇ ਹਨ।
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

// ਕਾਲਮੀ ਮੁਲਾਂਕਣ: ਇਹੋ ਵਿਚਕਾਰਲੀ ਨੁਮਾਇੰਦਗੀ ਮਾਈਕਰੋ-ਬੈਚਾਂ ਨੂੰ ਫਿਲਟਰ ਕਰਦੀ ਹੈ ਅਤੇ ਚੋਣ ਵੈਕਟਰ ਨੂੰ ਅੱਪਡੇਟ ਕਰਦੀ ਹੈ।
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

ਪੂਰਾ ਉਦਾਹਰਨ ਲਈ `examples/expr.rs` ਵੇਖੋ।

## ਫੀਚਰ

ਡਿਫਾਲਟ ਤੌਰ 'ਤੇ ਕੋਈ ਵੀ ਡਾਇਲੈਕਟ ਵਿਸ਼ੇਸ਼ਤਾ ਸਕ੍ਰਿਅਤ ਨਹੀਂ ਹੁੰਦੀ; ਕੇਵਲ ਡਾਇਲੈਕਟ-ਨਿਰਪੇਖ ਸਕੇਲਰ ਕੋਰ ਅਤੇ PostgreSQL ਸਮੀਕਰਨ ਹੀ ਕੰਪਾਈਲ ਕੀਤੇ ਜਾਂਦੇ ਹਨ।

- `pg`: PostgreSQL ਸਮੀਕਰਨ ਅਤੇ ਪੁਸ਼ਡਾਊਨ ਨਿਰਧਾਰਣ।
- `mariadb`: MariaDB ਅੰਕਗਣਿਤ, `ENUM`/`SET`, `YEAR`, ਵੈਕਟਰ-ਆਧਾਰਿਤ ਟੈਕਸਟ ਰੂਪਾਂਤਰਨ, JSON ਅਤੇ `MATCH AGAINST` ਮੋਡੀਊਲ।
- `oracle`: Oracle-ਵਿਸ਼ੇਸ਼ ਫੰਕਸ਼ਨ, ਜਿਨ੍ਹਾਂ ਵਿੱਚ `NVL`, `DECODE`, `TO_CHAR`, ਤਾਰੀਖ਼ਾਂ ਅਤੇ ਰੈਗੂਲਰ ਐਕਸਪ੍ਰੈਸ਼ਨ ਸ਼ਾਖਾਵਾਂ ਸ਼ਾਮਲ ਹਨ।

ਹਰ ਅੱਪਸਟ੍ਰੀਮ crate ਕੇਵਲ ਉਸੇ ਡਾਇਲੈਕਟ ਨੂੰ ਸਕ੍ਰਿਅਤ ਕਰਦਾ ਹੈ ਜਿਸਦੀ ਉਹ ਵਾਸਤਵ ਵਿੱਚ ਮੁਲਾਂਕਣ ਲਈ ਵਰਤੋਂ ਕਰਦਾ ਹੈ; ਇਸ ਲਈ Valkey ਅਤੇ ਕੰਟਰੋਲ ਪਲੇਨ ਬਿਲਡਾਂ ਵਿੱਚ SQL ਡਾਇਲੈਕਟ ਅਭਿਵਿਅਕਤੀਆਂ ਕੰਪਾਈਲ ਨਹੀਂ ਹੁੰਦੀਆਂ।

## ਇੰਟਰਫੇਸ

- `ExprIr`, `ExprId`, `ExprNode`: ਇੱਕ ਸਮਤਲ ਅਭਿਵਿਅਕਤੀ-ਵ੍ਰਿਖ, ਜਿਸ ਵਿੱਚ ਨੋਡ ਅਤੇ ਪੈਰਾਮੀਟਰ ਦੋ ਵੱਖਰੇ ਸਲਾਈਸਾਂ ਵਿੱਚ ਸੰਭਾਲੇ ਜਾਂਦੇ ਹਨ ਅਤੇ ਜੋ `'static const` ਸਥਿਰਾਂ ਅਤੇ ਕੰਪਾਈਲ-ਸਮੇਂ ਫੋਲਡਿੰਗ ਦਾ ਸਮਰਥਨ ਕਰਦਾ ਹੈ।
- `EvalCtx`, `eval_row`: ਇੱਕ ਸਥਿਰ ਸਟੈਕ ਫ੍ਰੇਮ ਉੱਤੇ ਪੁਨਰਾਵਰਤੀ ਤੌਰ 'ਤੇ ਨਿਫ਼ਰ ਕੀਤੀ ਜਾਣ ਵਾਲੀ ਇਕ-ਪੰਕਤੀ ਮੁਲਾਂਕਣ ਪ੍ਰਕਿਰਿਆ; ਅੰਕਗਣਿਤ ਅਤੇ ਤੁਲਨਾ ਸੰਚਾਲਨ ਕੋਈ ਮੈਮੋਰੀ ਅਲਾਟ ਨਹੀਂ ਕਰਦੇ।
- `eval_batch`, `eval_batch_project`: ਕਾਲਮੀ ਮਾਈਕਰੋ-ਬੈਚ ਮੁਲਾਂਕਣ; ਫਿਲਟਰਿੰਗ ਅਤੇ `int4` ਅੰਕਗਣਿਤ ਪ੍ਰੋਜੈਕਸ਼ਨ SIMD ਦੀ ਵਰਤੋਂ ਕਰਦੇ ਹਨ, `SelVec` ਨੂੰ ਅੱਪਡੇਟ ਕਰਦੇ ਹਨ ਅਤੇ ਇਕ-ਪੰਕਤੀ ਮੁਲਾਂਕਣ ਨਾਲ ਸੰਗਤ ਨਤੀਜੇ ਉਤਪੰਨ ਕਰਦੇ ਹਨ।
- `can_cast`, `type_class`: ਇੱਕ ਕੰਪਾਈਲ-ਸਮੇਂ ਰੂਪਾਂਤਰਣ ਮੈਟ੍ਰਿਕਸ, ਜੋ ਅੰਤਰਨਿਹਿਤ ਰੂਪਾਂਤਰਨ, ਅਸਾਈਨਮੈਂਟ ਰੂਪਾਂਤਰਨ ਅਤੇ ਸਪਸ਼ਟ ਰੂਪਾਂਤਰਨ ਵਿੱਚ ਫ਼ਰਕ ਕਰਦਾ ਹੈ।
- `FuncId`, `FUNC_BY_NAME`: `phf` ਪਰਫੈਕਟ ਹੈਸ਼ ਦੀ ਵਰਤੋਂ ਕਰਨ ਵਾਲਾ ਅੰਤਰਨਿਹਿਤ ਫੰਕਸ਼ਨ ਰਜਿਸਟਰੀ।
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV ਪੁਸ਼ਡਾਊਨ ਸਮੀਕਰਨ ਦੇ ਨਿਰਧਾਰਕ, ਜੋ `ExprIr` ਵਿੱਚ ਸਾਂਝੇ ਉਪ-ਅਭਿਵਿਅਕਤੀਆਂ ਲਈ ਮੈਮੋਰਾਈਜ਼ੇਸ਼ਨ ਕਰਦੇ ਹਨ ਅਤੇ ਜਿਨ੍ਹਾਂ ਦੀ ਜਟਿਲਤਾ `O(V + E)` ਹੈ।
- `SchemaHint`, `ColumnHint`: ਕਾਲਮਾਂ ਅਤੇ ਪੈਰਾਮੀਟਰਾਂ ਦੇ ਸਥਿਰ ਪ੍ਰਕਾਰ, `numeric` ਸਟੀਕਤਾ ਅਤੇ ਟੈਕਸਟ ਸੋਰਟਿੰਗ ਨਿਯਮ।

## ਬਿਲਟ-ਇਨ ਫੰਕਸ਼ਨ

- ਸਟਰਿੰਗਾਂ: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; ਸਬਸਟਰਿੰਗ ਖੋਜ `memchr::memmem` ਦੁਆਰਾ ਸੰਚਾਲਿਤ ਹੈ।
- ਰੈਗੂਲਰ ਐਕਸਪ੍ਰੈਸ਼ਨ: ਕੇਵਲ ਉਪਭੋਗਤਾ-ਪਰਿਭਾਸ਼ਿਤ regex ਓਪਰੇਟਰ ਅਤੇ `regexp_*` ਫੰਕਸ਼ਨ ਹੀ `regex` ਅਤੇ `fancy-regex` ਦੀ ਵਰਤੋਂ ਕਰਦੇ ਹਨ।
- ਸਮਾਂ ਅਤੇ UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, ਅਤੇ `uuidv4` ਤੇ `uuidv7`।
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>` ਅਤੇ `?` ਨਾਲ ਸੰਬੰਧਿਤ ਫੰਕਸ਼ਨ, ਜੋ `sonic-rs` ਦੁਆਰਾ ਸੰਚਾਲਿਤ ਹਨ।
- ਗਣਿਤ ਅਤੇ ਹੈਸ਼: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ਆਦਿ।
- ਵੈਕਟਰ: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; ਮਾਈਕਰੋ-ਕੋਰ TiKV ਦੇ `VectorFloat32` ਨਾਲ ਸੰਗਤ ਹੈ।
- `i8` ਤੋਂ `u128` ਤੱਕ ਵਿਸਤਾਰਿਤ ਪੂਰਨ ਅੰਕਾਂ ਦੇ ਓਵਰਫਲੋ ਅਤੇ ਸਿਫ਼ਰ ਨਾਲ ਭਾਗ ਦੀਆਂ ਜਾਂਚਾਂ `anydb_int` ਨੂੰ ਸੌਂਪੀਆਂ ਜਾਂਦੀਆਂ ਹਨ।

## TiKV ਪੁਸ਼ਡਾਊਨ

- `ExactPushable`: ਉਹ ਓਪਰੇਟਰ ਜਿਨ੍ਹਾਂ ਦੀ ਸਮੀਕਰਨ TiKV ਨਾਲ ਪੂਰੀ ਤਰ੍ਹਾਂ ਸਮਤੁੱਲ ਹੈ, ਜਿਨ੍ਹਾਂ ਵਿੱਚ ਤਿੰਨ-ਮੁੱਲ ਤਰਕ, `IS NULL`, ਪੂਰਨ ਅੰਕ ਅਤੇ ਸਥਿਰ-ਲੰਬਾਈ ਬਾਈਨਰੀ ਤੁਲਨਾਵਾਂ, `vec_l2_norm` ਅਤੇ `vec_dims` ਸ਼ਾਮਲ ਹਨ।
- `GuardPushable`: ਉਹ ਓਪਰੇਟਰ ਜਿਨ੍ਹਾਂ ਨੂੰ ਕੇਵਲ ਨਿਫ਼ਰਨ ਵਾਲੇ ਪੱਧਰ ਉੱਤੇ ਲੋੜੀਂਦੀਆਂ ਸ਼ਰਤਾਂ ਪੂਰੀਆਂ ਹੋਣ ਦਾ ਪ੍ਰਮਾਣ ਮਿਲਣ ਤੋਂ ਬਾਅਦ ਹੀ ਪੁਸ਼ਡਾਊਨ ਕੀਤਾ ਜਾ ਸਕਦਾ ਹੈ। ਫਲੋਟਿੰਗ-ਪੁਆਇੰਟ ਓਪਰੇਟਰਾਂ ਲਈ ਆਪਰੈਂਡ ਅਤੇ ਨਤੀਜਾ ਦੋਵੇਂ ਸੀਮਿਤ ਮੁੱਲ ਹੋਣੇ ਚਾਹੀਦੇ ਹਨ; ਪੂਰਨ-ਅੰਕ ਭਾਗ ਲਈ ਭਾਜਕ ਗੈਰ-ਸਿਫ਼ਰ ਅਤੇ ਭਾਗਫਲ ਓਵਰਫਲੋ-ਮੁਕਤ ਹੋਣਾ ਚਾਹੀਦਾ ਹੈ; ਵੈਕਟਰ ਦੂਰੀ ਓਪਰੇਟਰਾਂ ਲਈ `f32` ਸੰਚਿਤੀ ਓਵਰਫਲੋ ਨਹੀਂ ਹੋਣੀ ਚਾਹੀਦੀ; ਕੋਸਾਈਨ ਦੂਰੀ ਲਈ ਵੈਕਟਰ ਗੈਰ-ਸਿਫ਼ਰ ਵੀ ਹੋਣਾ ਚਾਹੀਦਾ ਹੈ; `numeric` ਲਈ ਸਟੀਕਤਾ 38 ਅੰਕਾਂ ਤੋਂ ਵੱਧ ਨਹੀਂ ਹੋਣੀ ਚਾਹੀਦੀ।
- `LocalOnly`: ਉਹ ਓਪਰੇਟਰ ਜਿਨ੍ਹਾਂ ਦੀ ਸਮੀਕਰਨ TiKV ਨਾਲ

## ਅਰਥ-ਵਿਗਿਆਨ

- ਤਿੰਨ-ਮੁੱਲ ਤਰਕ: `AND` ਅਤੇ `OR` ਛੋਟਾ-ਸਰਕਿਟ ਮੁਲਾਂਕਣ ਕਰਦੇ ਹਨ; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` ਅਤੇ `NULLIF` PostgreSQL ਸਿਮੈਂਟਿਕਸ ਦੀ ਪਾਲਣਾ ਕਰਦੇ ਹਨ।
- ਓਵਰਫਲੋ ਹੋਣ 'ਤੇ `22003` ਮਿਲਦਾ ਹੈ; ਸਿਫ਼ਰ ਨਾਲ ਭਾਗ ਹੋਣ 'ਤੇ `22012` ਮਿਲਦਾ ਹੈ।
- ਬੈਚ ਫਿਲਟਰਿੰਗ ਕੇਵਲ ਉਹਨਾਂ ਪੰਕਤੀਆਂ ਨੂੰ ਰੱਖਦੀ ਹੈ ਜਿਨ੍ਹਾਂ ਦਾ ਨਤੀਜਾ `TRUE` ਹੋਵੇ; ਮੌਜੂਦਾ ਚੋਣ ਵੈਕਟਰਾਂ ਉੱਤੇ ਬਿਟਵਾਈਜ਼ AND ਸੰਕਰਿਆ ਕੀਤੀ ਜਾਵੇਗੀ।
