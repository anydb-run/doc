# anydb_expr

ਕਿਸੇ ਵੀ ਡਾਟਾਬੇਸ ਲਈ ਸ਼ੁੱਧ-ਕੰਪਿਊਟ ਸਕੇਲਰ ਐਕਸਪ੍ਰੈਸ਼ਨ ਕਰਨਲ।

ਐਕਸਪ੍ਰੈਸ਼ਨਾਂ ਨੂੰ `ExprIr` ਦੇ ਇੱਕ ਸਮਤਲ ਸਲਾਈਸ ਵਿੱਚ ਕੰਪਾਈਲ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; ਇਹੀ IR ਸਿਫ਼ਰ-ਐਲੋਕੇਸ਼ਨ ਵਾਲੇ ਸਿੰਗਲ-ਰੋ ਮੁਲਾਂਕਣ ਅਤੇ `fearless_simd`-ਆਧਾਰਿਤ ਕਾਲਮੀ ਮਾਈਕ੍ਰੋ-ਬੈਚ ਮੁਲਾਂਕਣ ਦੋਵਾਂ ਨੂੰ ਚਲਾਉਂਦਾ ਹੈ। ਅੰਦਰੂਨੀ ਫੰਕਸ਼ਨਾਂ ਵਿੱਚ ਆਮ PostgreSQL 19 ਸਕੇਲਰ, ਵਿਸਤਾਰਿਤ ਪੂਰਨ ਅੰਕ ਅਤੇ JSONB ਸ਼ਾਮਲ ਹਨ।

ਇਸਨੂੰ ਪਾਰਸਰ, ਕੈਟਲਾਗ ਜਾਂ ਸਟੋਰੇਜ ਇੰਜਣ ਦੀ ਕੋਈ ਨਿਰਭਰਤਾ ਨਹੀਂ ਹੈ ਅਤੇ ਇਹ ਡਾਟਾਬੇਸ ਕਨੈਕਸ਼ਨ ਤੋਂ ਬਿਨਾਂ ਆਫ਼ਲਾਈਨ ਚੱਲ ਸਕਦਾ ਹੈ।

## ਵਰਤੋਂ

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// ਸਥਿਰ ਐਕਸਪ੍ਰੈਸ਼ਨ: 2 + 3, ਜੋ ਸਿੱਧਾ ਰੀਡ-ਓਨਲੀ ਸੈਗਮੈਂਟ ਵਿੱਚ ਰਹਿੰਦਾ ਹੈ।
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

// ਸਥਿਰ-ਮੁੱਲ ਫੋਲਡਿੰਗ ਕੰਪਾਈਲ ਸਮੇਂ ਹੀ ਪੂਰੀ ਹੋ ਜਾਂਦੀ ਹੈ।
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

// ਕਾਲਮੀ ਮੁਲਾਂਕਣ: ਇਹੀ IR ਇੱਕ ਮਾਈਕ੍ਰੋ-ਬੈਚ ਨੂੰ ਫਿਲਟਰ ਕਰਦਾ ਹੈ ਅਤੇ ਚੋਣ ਵੈਕਟਰ ਨੂੰ ਅੱਪਡੇਟ ਕਰਦਾ ਹੈ।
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

ਪੂਰੇ ਉਦਾਹਰਨ ਲਈ `examples/expr.rs` ਵੇਖੋ।

## ਫੀਚਰ

ਡਿਫਾਲਟ ਤੌਰ 'ਤੇ ਕੋਈ ਵੀ ਡਾਇਲੈਕਟ ਫੀਚਰ ਸਕ੍ਰਿਯ ਨਹੀਂ ਹੁੰਦਾ; ਕੇਵਲ ਡਾਇਲੈਕਟ-ਤਟਸਥ ਸਕੇਲਰ ਕਰਨਲ ਅਤੇ PostgreSQL ਸੈਮੈਂਟਿਕਸ ਹੀ ਕੰਪਾਈਲ ਹੁੰਦੇ ਹਨ।

- `pg`: PostgreSQL ਸੈਮੈਂਟਿਕਸ ਅਤੇ ਪੁਸ਼ਡਾਊਨ ਨਿਰਧਾਰਣ।
- `mariadb`: MariaDB ਅੰਕਗਣਿਤ, `ENUM`/`SET`, `YEAR`, ਵੈਕਟਰ ਟੈਕਸਟ ਰੂਪਾਂਤਰਣ, JSON ਅਤੇ `MATCH AGAINST` ਮੋਡੀਊਲ।
- `oracle`: Oracle-ਵਿਸ਼ੇਸ਼ ਫੰਕਸ਼ਨ, ਜਿਨ੍ਹਾਂ ਵਿੱਚ `NVL`, `DECODE`, `TO_CHAR`, ਤਾਰੀਖ ਅਤੇ ਰੈਗੂਲਰ-ਐਕਸਪ੍ਰੈਸ਼ਨ ਸ਼ਾਖਾਵਾਂ ਸ਼ਾਮਲ ਹਨ।

ਹਰ ਅੱਪਸਟ੍ਰੀਮ ਕ੍ਰੇਟ ਕੇਵਲ ਉਹੀ ਡਾਇਲੈਕਟ ਚਾਲੂ ਕਰਦਾ ਹੈ ਜਿਨ੍ਹਾਂ ਦਾ ਇਹ ਵਾਸਤਵ ਵਿੱਚ ਮੁਲਾਂਕਣ ਕਰਦਾ ਹੈ; ਇਸ ਲਈ Valkey ਅਤੇ ਕੰਟਰੋਲ-ਪਲੇਨ ਬਿਲਡ SQL ਡਾਇਲੈਕਟ ਐਕਸਪ੍ਰੈਸ਼ਨਾਂ ਨੂੰ ਕੰਪਾਈਲ ਨਹੀਂ ਕਰਦੇ।

## ਇੰਟਰਫੇਸ

- `ExprIr`, `ExprId`, `ExprNode`: ਇੱਕ ਸਮਤਲ ਐਕਸਪ੍ਰੈਸ਼ਨ ਟ੍ਰੀ, ਜਿਸ ਵਿੱਚ ਨੋਡ ਅਤੇ ਆਰਗਿਊਮੈਂਟ ਦੋ ਵੱਖਰੀਆਂ ਸਲਾਈਸਾਂ ਵਿੱਚ ਸੰਭਾਲੇ ਜਾਂਦੇ ਹਨ, ਅਤੇ ਜੋ `'static const` ਸਥਿਰਾਂਕਾਂ ਤੇ ਕੰਪਾਈਲ-ਟਾਈਮ ਫੋਲਡਿੰਗ ਦਾ ਸਮਰਥਨ ਕਰਦਾ ਹੈ।
- `EvalCtx`, `eval_row`: ਇੱਕ ਸਥਿਰ ਸਟੈਕ ਫ੍ਰੇਮ ਉੱਤੇ ਦੁਹਰਾਵੀ ਢੰਗ ਨਾਲ ਚੱਲਣ ਵਾਲਾ ਇਕ-ਪੰਕਤੀ ਮੁਲਾਂਕਣ; ਅੰਕਗਣਿਤ ਅਤੇ ਤੁਲਨਾਵਾਂ ਕੋਈ ਐਲੋਕੇਸ਼ਨ ਨਹੀਂ ਕਰਦੀਆਂ।
- `eval_batch`, `eval_batch_project`: ਕਾਲਮੀ ਮਾਈਕ੍ਰੋ-ਬੈਚ ਮੁਲਾਂਕਣ; ਫਿਲਟਰਿੰਗ ਅਤੇ `int4` ਅੰਕਗਣਿਤ ਪ੍ਰੋਜੈਕਸ਼ਨ SIMD ਦੀ ਵਰਤੋਂ ਕਰਦੇ ਹਨ, `SelVec` ਨੂੰ ਅੱਪਡੇਟ ਕਰਦੇ ਹਨ, ਅਤੇ ਇਕ-ਪੰਕਤੀ ਮੁਲਾਂਕਣ ਨਾਲ ਸੰਗਤ ਨਤੀਜੇ ਦਿੰਦੇ ਹਨ।
- `can_cast`, `type_class`: ਇੱਕ ਕੰਪਾਈਲ-ਟਾਈਮ ਕਾਸਟ ਮੈਟ੍ਰਿਕਸ ਜੋ ਅੰਤਰਨਿਹਿਤ, ਅਸਾਈਨਮੈਂਟ ਅਤੇ ਸਪਸ਼ਟ ਕਾਸਟਾਂ ਵਿੱਚ ਭੇਦ ਕਰਦੀ ਹੈ।
- `FuncId`, `FUNC_BY_NAME`: `phf` ਪਰਫੈਕਟ ਹੈਸ਼ਿੰਗ ਦੀ ਵਰਤੋਂ ਕਰਨ ਵਾਲੀ ਇੱਕ ਬਿਲਟ-ਇਨ ਫੰਕਸ਼ਨ ਰਜਿਸਟਰੀ।
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV ਪੁਸ਼ਡਾਊਨ ਸੈਮੈਂਟਿਕਸ ਦਾ ਨਿਰਧਾਰਣ, ਜਿਸਨੂੰ `ExprIr` ਵਿੱਚ ਆਮ ਸਬਐਕਸਪ੍ਰੈਸ਼ਨਾਂ ਉੱਤੇ ਮੈਮੋਇਜ਼ ਕੀਤਾ ਜਾਂਦਾ ਹੈ ਅਤੇ ਜਿਸਦੀ ਜਟਿਲਤਾ `O(V + E)` ਹੈ।
- `SchemaHint`, `ColumnHint`: ਕਾਲਮਾਂ ਅਤੇ ਪੈਰਾਮੀਟਰਾਂ ਲਈ ਸਥਿਰ ਟਾਈਪ, `numeric` ਪ੍ਰਿਸ਼ਟਤਾ ਅਤੇ ਟੈਕਸਟ ਕੋਲੇਸ਼ਨ।

## ਬਿਲਟ-ਇਨ ਫੰਕਸ਼ਨ

- ਸਟ੍ਰਿੰਗਾਂ: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; ਸਬਸਟ੍ਰਿੰਗ ਖੋਜ `memchr::memmem` ਦੁਆਰਾ ਸੰਭਾਲੀ ਜਾਂਦੀ ਹੈ।
- ਰੈਗੂਲਰ ਐਕਸਪ੍ਰੈਸ਼ਨਾਂ: ਕੇਵਲ ਯੂਜ਼ਰ-ਪਰਿਭਾਸ਼ਿਤ regex ਓਪਰੇਟਰ ਅਤੇ `regexp_*` ਫੰਕਸ਼ਨ ਹੀ `regex` ਅਤੇ `fancy-regex` ਦੀ ਵਰਤੋਂ ਕਰਦੇ ਹਨ।
- ਸਮਾਂ ਅਤੇ UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, ਨਾਲ ਹੀ `uuidv4` ਅਤੇ `uuidv7`।
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, ਅਤੇ `?` ਨਾਲ ਸੰਬੰਧਿਤ ਫੰਕਸ਼ਨ, ਜਿਨ੍ਹਾਂ ਨੂੰ `sonic-rs` ਦੁਆਰਾ ਸੰਭਾਲਿਆ ਜਾਂਦਾ ਹੈ।
- ਗਣਿਤ ਅਤੇ ਹੈਸ਼ਿੰਗ: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, ਅਤੇ ਹੋਰ।
- ਵੈਕਟਰ: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; ਮਾਈਕ੍ਰੋ-ਕਰਨਲ TiKV ਦੇ `VectorFloat32` ਨਾਲ ਸੰਗਤ ਹੈ।
- ਵਿਸਤਾਰਿਤ ਪੂਰਨ ਅੰਕਾਂ (`i8` ਤੋਂ `u128` ਤੱਕ) ਲਈ ਓਵਰਫਲੋ ਅਤੇ ਸਿਫ਼ਰ ਨਾਲ ਭਾਗ ਦੀਆਂ ਜਾਂਚਾਂ `anydb_int` ਨੂੰ ਸੌਂਪੀਆਂ ਜਾਂਦੀਆਂ ਹਨ।

## TiKV ਪੁਸ਼ਡਾਊਨ

- `ExactPushable`: ਉਹ ਓਪਰੇਟਰ ਜਿਨ੍ਹਾਂ ਦੀ ਸੈਮੈਂਟਿਕ TiKV ਨਾਲ ਪੂਰੀ ਤਰ੍ਹਾਂ ਸਮਤੁੱਲ ਹੈ, ਜਿਨ੍ਹਾਂ ਵਿੱਚ ਤਿੰਨ-ਮੁੱਲ ਤਰਕ, `IS NULL`, ਪੂਰਨ ਅੰਕ ਅਤੇ ਨਿਸ਼ਚਿਤ-ਲੰਬਾਈ ਵਾਲੀਆਂ ਬਾਈਨਰੀ ਤੁਲਨਾਵਾਂ, `vec_l2_norm`, ਅਤੇ `vec_dims` ਸ਼ਾਮਲ ਹਨ।
- `GuardPushable`: ਨਿਕਾਸ ਕਰਨਯੋਗ ਸਿਰਫ਼ ਉਸ ਵੇਲੇ ਜਦੋਂ ਨਿਰਪਾਦਨ ਪਰਤ ਲੋੜੀਂਦੀਆਂ ਸ਼ਰਤਾਂ ਨੂੰ ਸਾਬਤ ਕਰ ਲੈਂਦੀ ਹੈ। ਫਲੋਟਿੰਗ-ਪੁਆਇੰਟ ਓਪਰੇਟਰਾਂ ਲਈ ਓਪਰੈਂਡ ਅਤੇ ਨਤੀਜੇ ਸੀਮਿਤ ਹੋਣੇ ਚਾਹੀਦੇ ਹਨ; ਪੂਰਨ ਅੰਕ ਭਾਗ ਦੇਣ ਲਈ ਗੈਰ-ਸਿਫ਼ਰ ਭਾਜਕ ਅਤੇ ਓਵਰਫਲੋ ਨਾ ਹੋਣ ਵਾਲਾ ਭਾਗਫਲ ਲੋੜੀਂਦਾ ਹੈ; ਵੈਕਟਰ-ਦੂਰੀ ਓਪਰੇਟਰਾਂ ਲਈ `f32` ਸੰਚਿਤੀ ਓਵਰਫਲੋ ਨਾ ਹੋਵੇ; ਕੋਸਾਈਨ ਦੂਰੀ ਲਈ ਵਾਧੂ ਤੌਰ 'ਤੇ ਗੈਰ-ਸਿਫ਼ਰ ਵੈਕਟਰ ਲੋੜੀਂਦੇ ਹਨ; `numeric` ਲਈ ਸ਼ੁੱਧਤਾ 38 ਅੰਕਾਂ ਤੋਂ ਵੱਧ ਨਹੀਂ ਹੋਣੀ ਚਾਹੀਦੀ।
- `LocalOnly`: ਉਹ ਓਪਰੇਟਰ ਜਿਨ੍ਹਾਂ ਨੂੰ TiKV ਨਾਲ ਸੰਗਤ ਨਹੀਂ ਰੱਖਿਆ ਜਾ ਸਕਦਾ, ਜਿਵੇਂ ਫਲੋਟ ਤੋਂ ਪੂਰਨ ਅੰਕ ਵਿੱਚ ਰੂਪਾਂਤਰਣ, ਅਸੀਮਿਤ ਜਾਂ >38-ਅੰਕ `numeric` ਮੁੱਲ, ਰੈਗੈਕਸ `~`/`~*`, ਗੈਰ-C ਕੋਲੇਸ਼ਨਾਂ, `JSONB`, ਅਤੇ `INET`, ਨਾਲ ਹੀ `Int128`/`Uint128`/`Uuid` ਲਿਟਰਲ ਅਤੇ ਅਣ-ਬਦਲੇ ਪੈਰਾਮੀਟਰ ਜਿਨ੍ਹਾਂ ਨੂੰ TiPB ਕੰਪਾਇਲਰ ਜਾਰੀ ਨਹੀਂ ਕਰ ਸਕਦਾ।

## ਅਰਥ-ਵਿਗਿਆਨ

- ਤਿੰਨ-ਮੁੱਲ ਤਰਕ: `AND` ਅਤੇ `OR` ਸ਼ਾਰਟ-ਸਰਕਿਟ ਕਰਦੇ ਹਨ; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, ਅਤੇ `NULLIF` PostgreSQL ਦੇ ਅਰਥ-ਵਿਗਿਆਨ ਦੀ ਪਾਲਣਾ ਕਰਦੇ ਹਨ।
- ਓਵਰਫਲੋ `22003` ਵਾਪਸ ਕਰਦਾ ਹੈ; ਸਿਫ਼ਰ ਨਾਲ ਭਾਗ ਦੇਣ `22012` ਵਾਪਸ ਕਰਦਾ ਹੈ।
- ਬੈਚ ਫਿਲਟਰਿੰਗ ਕੇਵਲ ਉਹਨਾਂ ਕਤਾਰਾਂ ਨੂੰ ਰੱਖਦੀ ਹੈ ਜਿਨ੍ਹਾਂ ਦਾ ਨਤੀਜਾ `TRUE` ਹੋਵੇ; ਮੌਜੂਦਾ ਚੋਣ ਵੈਕਟਰ ਨੂੰ ਬਿਟਵਾਈਜ਼ ਇੰਟਰਸੈਕਸ਼ਨ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
