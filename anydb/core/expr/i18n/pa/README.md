# anydb_expr

anydb ਦੇ ਸ਼ੁੱਧ ਗਣਨਾਤਮਕ ਸਕੇਲਰ ਐਕਸਪ੍ਰੈਸ਼ਨ ਕੋਰ।

ਐਕਸਪ੍ਰੈਸ਼ਨਾਂ ਨੂੰ ਫਲੈਟ ਸਲਾਈਸ `ExprIr` ਵਿੱਚ ਕੰਪਾਈਲ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; ਇੱਕੋ IR ਜ਼ੀਰੋ-ਐਲੋਕੇਸ਼ਨ ਸਿੰਗਲ-ਰੋ ਕੰਪਿਊਟੇਸ਼ਨ ਅਤੇ `fearless_simd` ਉੱਤੇ ਆਧਾਰਿਤ ਕਾਲਮ-ਆਧਾਰਿਤ ਮਾਈਕਰੋ-ਬੈਚ ਕੰਪਿਊਟੇਸ਼ਨ ਦੋਵਾਂ ਨੂੰ ਚਲਾਉਂਦਾ ਹੈ। ਬਿਲਟ-ਇਨ ਫੰਕਸ਼

ਪਾਰਸਰ, ਕੈਟਾਲਾਗ ਅਤੇ ਸਟੋਰੇਜ਼ ਇੰਜਣ 'ਤੇ ਨਿਰਭਰ ਨਹੀਂ ਕਰਦਾ, ਡਾਟਾਬੇਸ ਕਨੈਕਸ਼ਨ ਤੋਂ ਬਿਨਾਂ ਔਫਲਾਈਨ ਚਲਾਇਆ ਜਾ ਸਕਦਾ ਹੈ।

## ਵਰਤੋਂ

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// ਸਥਿਰ ਵਿਆਜ: 2 + 3, ਸਿੱਧਾ ਰੀਡ-ਆਨਲੀ ਖੇਤਰ ਵਿੱਚ ਰਹਿੰਦਾ ਹੈ।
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

// ਸਥਿਰ ਫੋਲਡਿੰਗ ਕੰਪਾਈਲ-ਸਮੇਂ 'ਤੇ ਪੂਰੀ ਹੁੰਦੀ ਹੈ।
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// ਇੱਕ-ਰਾਊਂਡ ਮੁਲਾਂਕਣ: ਕਾਲਮ ਮੁੱਲ ਮੁਲਾਂਕਣ ਸੰਦਰਭ ਦੁਆਰਾ ਪ੍ਰਦਾਨ ਕੀਤੇ ਜਾਂਦੇ ਹਨ।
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

// ਕਾਲਮ-ਆਧਾਰਿਤ ਮੁਲਾਂਕਣ: ਉਹੀ IR ਮਾਈਕਰੋ-ਬੈਚਾਂ ਨੂੰ ਫਿਲਟਰ ਕਰਦਾ ਹੈ ਅਤੇ ਸਿਲੈਕਸ਼ਨ ਵੈਕਟਰ ਅੱਪਡੇਟ ਕਰਦਾ ਹੈ।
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

ਪੂਰਾ ਔਰਗਾ `examples/expr.rs` ਵਿੱਚ ਵੇਖੋ।

## ਖਾਸੀਅਤਾਂ

ਡਿਫੌਲਟ ਤੌਰ 'ਤੇ ਕੋਈ ਵੀ ਡਾਇਲੈਕਟ ਖਾਸੀਅਤ ਚਾਲੂ ਨਹੀਂ ਹੁੰਦੀ; ਸਿਰਫ਼ ਡਾਇਲੈਕਟ-ਅਨਿਰਭਿੱਤ ਸਕੈਲਰ ਕੋਰ ਅਤੇ PostgreSQL ਸੈਮਾਂਤਿਕਸ ਕੰਪਾਈਲ ਕੀਤੇ ਜਾਂਦੇ ਹਨ।

- `pg`: PostgreSQL ਸੈਮਾਂਤਿਕਸ ਅਤੇ ਪੁਸ਼ਡਾਊਨ ਨਿਰਧਾਰਣ।
- `mariadb`: MariaDB ਔਰਥਿਮੈਟਿਕ, `ENUM`/`SET`, `YEAR`, ਵੈਕਟਰ-ਟੈਕਸਟ ਕਨਵਰਜ਼ਨ, JSON ਅਤੇ `MATCH AGAINST` ਮੋਡਿਊਲ।
- `oracle`: Oracle-ਵਿਸ਼ੇਸ਼ ਫੰਕਸ਼ਨ, ਜਿਸ ਵਿੱਚ `NVL`, `DECODE`, `TO_CHAR`, ਤਾਰੀਖ ਅਤੇ ਰੈਗੈਗ ਬ੍ਰਾਂਚ ਸ਼ਾਮਲ ਹਨ।

ਹਰ ਉੱਪਰ-ਤਹਿ crate ਸਿਰਫ਼ ਉਹੀ ਡਾਇਲੈਕਟ ਚਾਲੂ ਕਰਦਾ ਹੈ ਜਿਸ ਦਾ ਉਹ ਅਸਲ ਵਿੱਚ ਮੁਲਾਂਕਣ ਕਰਦਾ ਹੈ; ਇਸ ਲਈ Valkey ਅਤੇ ਕੰਟਰੋਲ-ਪਲੇਨ ਬਿਲਡ SQL ਡਾਇਲੈਕਟ ਵਿਆਜ ਕੰਪਾਈਲ ਨਹੀਂ ਕਰਦੇ।

## ਇੰਟਰਫੇਸ

- `ExprIr`, `ExprId`, `ExprNode`: ਫਲੈਟ ਵਿਆਜ ਟ੍ਰੀ, ਨੋਡ ਅਤੇ ਪੈਰਾਮੀਟਰ ਦੋ ਵੱਖਰੇ ਸਲਾਈਸਾਂ ਵਿੱਚ ਸੰਗ੍ਰਹਿਤ, `'static const` ਸਥਿਰਾਂ ਅਤੇ ਕੰਪਾਈਲ-ਸਮੇਂ ਫੋਲਡਿੰਗ ਦਾ ਸਮਰਥਨ।
- `EvalCtx`, `eval_row`: ਇੱਕ-ਰਾਊਂਡ ਮੁਲਾਂਕਣ, ਨਿਰਧਾਰਤ ਸਟੈਕ ਫਰੇਮਾਂ ਨਾਲ ਇਟੇਰੇਟਿਵ ਅੱਪਜੀਅਨ, ਔਰਥਿਮੈਟਿਕ ਅਤੇ ਤੁਲਨਾ ਵਿੱਚ ਕੋਈ ਅਲੋਕੇਸ਼ਨ ਨਹੀਂ।
- `eval_batch`, `eval_batch_project`: ਕਾਲਮ-ਆਧਾਰਿਤ ਮਾਈਕਰੋ-ਬੈਚ ਮੁਲਾਂਕਣ, ਫਿਲਟਰਿੰਗ ਅਤੇ `int4` ਔਰਥਿਮੈਟਿਕ ਪ੍ਰੋਜੈਕਸ਼ਨ SIMD ਰਾਹੀਂ, `SelVec` ਅੱਪਡੇਟ ਕਰਦਾ ਹੈ, ਨਤੀਜੇ ਇੱਕ-ਰਾਊਂਡ ਮੁਲਾਂਕਣ ਨਾਲ ਮੇਲ ਖਾਂਦੇ ਹਨ।
- `can_cast`, `type_class`: ਕੰਪਾਈਲ-ਸਮੇਂ ਕਨਵਰਜ਼ਨ ਮੈਟ੍ਰਿਕਸ, ਅਣਗੌਲੀ, ਅਸਾਈਂਮੈਂਟ ਅਤੇ ਸਪਸ਼ਟ ਵਿੱਚ ਅੰਤਰ ਪੱਕਦਾ ਹੈ।
- `FuncId`, `FUNC_BY_NAME`: `phf` ਪਰਫੈਕਟ ਹੈਸ਼ਿੰਗ ਵਾਲਾ ਬਿਲਟ-ਇਨ ਫੰਕਸ਼ਨ ਰਜਿਸਟਰੀ।
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV ਪੁਸ਼ਡਾਊਨ ਸੈਮਾਂਤਿਕ ਨਿਰਧਾਰਣ, `ExprIr` ਦੇ ਸਾਂਝੇ ਅਧਿਵਿਆਜਾਂ ਨਾਲ ਮੈਮੋਆਈਜ਼ਡ, ਘਾਟੀ `O(V + E)`।
- `SchemaHint`, `ColumnHint`: ਕਾਲਮਾਂ ਅਤੇ ਪੈਰਾਮੀਟਰਾਂ ਲਈ ਸਟੈਟਿਕ ਟਾਈਪਾਂ, `numeric` ਸਟੀਕਤਾ ਅਤੇ ਟੈਕਸਟ ਕੋਲੇਸ਼ਨ ਨਿਯਮ।

## ਬਿਲਟ-ਇਨ ਫੰਕਸ਼ਨ

- ਸਟ੍ਰਿੰਗ: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`, ਸਬਸਟ੍ਰਿੰਗ ਖੋਜ `memchr::memmem` 'ਤੇ ਆਧਾਰਿਤ।
- ਰੈਗੈਗ: ਸਿਰਫ਼ ਯੂਜ਼ਰ ਰੈਗੈਗ ਓਪਰੇਟਰ ਅਤੇ `regexp_*` ਫੰਕਸ਼ਨ `regex` ਅਤੇ `fancy-regex` ਵਰਤਦੇ ਹਨ।
- ਸਮਾਂ ਅਤੇ UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, ਜਿਵੇਂ ਕਿ `uuidv4`, `uuidv7`।
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?` ਲੱਗੇ ਫੰਕਸ਼ਨ, `sonic-rs` 'ਤੇ ਆਧਾਰਿਤ।
- ਗਣਿਤ ਅਤੇ ਹੈਸ਼: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ਆਦਿ।
- ਵੈਕਟਰ: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`, ਮਾਈਕਰੋ-ਕੋਰ TiKV `VectorFloat32` ਨਾਲ ਇੱਕਸਾਰ।
- ਵਿਸਤਾਰਿਤ ਇੰਟੀਜਰਾਂ `i8` ਤੋਂ `u128` ਤੱਕ ਦੀ ਓਵਰਫਲੋ ਅਤੇ ਜ਼ੀਰੋ-ਨਾਲ-ਵਿਭਾਜਨ ਜਾਂਚ `anydb_int` ਨੂੰ ਦਿੱਤੀ ਜਾਂਦੀ ਹੈ।

## TiKV ਪੁਸ਼ਡਾਊਨ

- `ExactPushable`: ਤ੍ਰਿ-ਮੁੱਲ ਲੌਜਿਕ, `IS NULL`, ਇੰਟੀਜਰ ਅਤੇ ਫਿਕਸਡ-ਲੈਂਥ ਬਾਈਨਰੀ ਤੁਲਨਾ, `vec_l2_norm` ਅਤੇ `vec_dims` ਵਰਗੇ ਸੈਮਾਂਤਿਕ ਤੌਰ 'ਤੇ ਪੂਰੀ ਤਰ੍ਹਾਂ ਸਮਾਨ ਓਪਰੇਟਰ।
- `GuardPushable`: ਅੱਪਜੀਅਨ ਪੱਤਰ 'ਤੇ ਸ਼ਰਤਾਂ ਸਾਬਤ ਕਰਨ ਤੋਂ ਬਾਅਦ ਹੀ ਪੁਸ਼ਡਾਊਨ ਕੀਤਾ ਜਾ ਸਕਦਾ ਹੈ। ਫਲੋਟਿੰਗ-ਪੁਆਇੰਟ ਓਪਰੇਟਰ ਓਪਰੈਂਡ ਅਤੇ ਨਤੀਜੇ ਦੀ ਸੀਮਿਤਤਾ ਦੀ ਮੰਗ ਕਰਦੇ ਹਨ; ਇੰਟੀਜਰ ਵਿਭਾਜਨ ਵਿੱਚ ਵਿਭਾਜਕ ਨਾ-ਜ਼ੀਰੋ ਅਤੇ ਪ੍ਰਤੀ ਨਾ-ਓਵਰਫਲੋ ਹੋਣਾ ਚਾਹੀਦਾ ਹੈ; ਵੈਕਟਰ ਦੂਰੀ ਵਿੱਚ `f32` ਜੋੜਨਾ ਓਵਰਫਲੋ ਨਹੀਂ ਹੋਣਾ ਚਾਹੀਦਾ; ਕੋਸਾਈਨ ਦੂਰੀ ਇਕੱਠੇ ਨਾ-ਜ਼ੀਰੋ ਵੈਕਟਰ ਦੀ ਮੰਗ ਕਰਦੀ ਹੈ; `numeric` ਦੀ ਸਟੀਕਤਾ 38 ਤੋਂ ਵੱਧ ਨਹੀਂ ਹੋਣੀ ਚਾਹੀਦੀ।
- `LocalOnly`: ਫਲੋਟ-ਤੋਂ-ਇੰਟੀਜਰ ਕਨਵਰਜ਼ਨ, ਬਿਨਾਂ-ਸੀਮਾ ਜਾਂ 38 ਡਿਜ਼ਟ ਤੋਂ ਵੱਧ `numeric`, ਰੈਗੈਗ `~`/`~*`, ਗੈਰ-C ਕੋਲੇਸ਼ਨ ਨਿਯਮ, `JSONB` ਅਤੇ `INET` ਵਰਗੇ TiKV ਨਾਲ ਇਕਸਾਰ ਨਹੀਂ ਰੱਖੇ ਜਾ ਸਕਣ ਵਾਲੇ ਓਪਰੇਟਰ, ਅਤੇ TiPB ਕੰਪਾਈਲਰ ਦੁਆਰਾ ਹੈਂਡਲ ਨਹੀਂ ਕੀਤੇ ਜਾ ਸਕਣ ਵਾਲੇ `Int128`/`Uint128`/`Uuid` ਲਿਟਰਲ ਅਤੇ ਅਗਸਤਿਤ ਪੈਰਾਮੀਟਰ।

## ਸੈਮਾਂਤਿਕਸ

- ਤ੍ਰਿ-ਮੁੱਲ ਲੌਜਿਕ: `AND`, `OR` ਸ਼ਾਰਟ-ਸਰਕਿਟ; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` PostgreSQL ਨਾਲ ਇਕਸਾਰ।
- ਓਵਰਫਲੋ `22003` ਪਰਿਤੀ ਦਿੰਦਾ ਹੈ, ਜ਼ੀਰੋ-ਨਾਲ-ਵਿਭਾਜਨ `22012` ਪਰਿਤੀ ਦਿੰਦਾ ਹੈ।
- ਬੈਚ ਫਿਲਟਰਿੰਗ ਸਿਰਫ਼ ਉਹ ਰਾਊਂਡ ਰੱਖਦੀ ਹੈ ਜਿਨ੍ਹਾਂ ਦਾ ਨਤੀਜਾ `TRUE` ਹੈ; ਮੌਜੂਦਾ ਸਿਲੈਕਸ਼ਨ ਵੈਕਟਰ ਬੀਟ-ਵਾਈਸ ਅੰਦਰੋਂ ਕੱਟੇ ਜਾਂਦੇ ਹਨ।
