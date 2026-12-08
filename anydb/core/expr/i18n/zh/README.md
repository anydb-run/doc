# anydb_expr

anydb 的纯计算标量表达式内核。

表达式编译为扁平切片 `ExprIr`，同一份 IR 同时驱动零分配单行求值与基于 `fearless_simd` 的列式微批求值。内置函数覆盖 PostgreSQL 19 常用标量、扩展整型与 JSONB。

不依赖解析器、目录与存储引擎，可以脱离数据库连接离线运行。

## 使用

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// 常量表达式：2 + 3，直接驻留只读段。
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

// 常量折叠在编译期完成。
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// 单行求值：列值由求值上下文提供。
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

// 列式求值：同一份 IR 过滤微批并更新选择向量。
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

完整示例见 `examples/expr.rs`。

## 特性

默认不启用任何方言特性，只编译与方言无关的标量内核与 PostgreSQL 语义。

- `pg`：PostgreSQL 语义与下推判定。
- `mariadb`：MariaDB 算术、`ENUM`/`SET`、`YEAR`、向量文本转换、JSON 与 `MATCH AGAINST` 模块。
- `oracle`：Oracle 专用函数，包括 `NVL`、`DECODE`、`TO_CHAR`、日期与正则分支。

各上层 crate 只开启自己实际求值的方言，Valkey 与控制面构建因此不会编译 SQL 方言表达式。

## 接口

- `ExprIr`、`ExprId`、`ExprNode`：扁平表达式树，节点与参数分存两个切片，支持 `'static const` 常量与编译期折叠。
- `EvalCtx`、`eval_row`：单行求值，使用固定栈帧迭代执行，算术与比较不分配。
- `eval_batch`、`eval_batch_project`：列式微批求值，过滤与 `int4` 算术投影走 SIMD，更新 `SelVec`，结果与单行求值一致。
- `can_cast`、`type_class`：编译期转换矩阵，区分隐式、赋值与显式。
- `FuncId`、`FUNC_BY_NAME`：`phf` 完美散列的内置函数注册表。
- `is_tikv_pushable`、`TiKvPushdownPolicy`、`PushdownGuard`：TiKV 下推语义判定，按 `ExprIr` 公共子表达式记忆化，复杂度 `O(V + E)`。
- `SchemaHint`、`ColumnHint`：列与参数的静态类型、`numeric` 精度与文本排序规则。

## 内置函数

- 字符串：`lower`、`upper`、`casefold`、`length`、`substr`、`strpos`、`replace`、`split_part`、`like`、`ilike`、`format`，子串搜索基于 `memchr::memmem`。
- 正则：仅用户正则算子与 `regexp_*` 函数使用 `regex` 与 `fancy-regex`。
- 时间与 UUID：`now`、`date_trunc`、`extract`、`age`、`timezone`，以及 `uuidv4`、`uuidv7`。
- JSONB：`->`、`->>`、`#>`、`#>>`、`@>`、`?` 对应的函数，基于 `sonic-rs`。
- 数学与哈希：`abs`、`ceil`、`floor`、`round`、`sqrt`、`power`、`crc32` 等。
- 向量：`vec_l1_distance`、`vec_l2_distance`、`vec_cosine_distance`、`vec_negative_inner_product`、`vec_l2_norm`、`vec_dims`，微核与 TiKV `VectorFloat32` 一致。
- 扩展整型 `i8` 到 `u128` 的溢出与除零检查委托 `anydb_int`。

## TiKV 下推

- `ExactPushable`：三值逻辑、`IS NULL`、整型与定长二进制比较、`vec_l2_norm` 与 `vec_dims` 等语义完全等价的算子。
- `GuardPushable`：需要执行层证明条件后才可下推。浮点算子要求操作数与结果有限；整型除法要求除数非零且商不溢出；向量距离要求 `f32` 累加不溢出；余弦距离还要求非零向量；`numeric` 要求精度不超过 38。
- `LocalOnly`：浮点转为整数、无界或超 38 位 `numeric`、正则 `~`/`~*`、非 C 排序规则、`JSONB` 与 `INET` 等无法与 TiKV 保持一致的算子，以及 TiPB 编译器无法落地的 `Int128`/`Uint128`/`Uuid` 字面量与未替换参数。

## 语义

- 三值逻辑：`AND`、`OR` 短路；`NOT`、`IS [NOT] DISTINCT FROM`、`CASE`、`COALESCE`、`NULLIF` 与 PostgreSQL 一致。
- 溢出返回 `22003`，除零返回 `22012`。
- 批处理过滤只保留结果为 `TRUE` 的行，已有选择向量按位取交集。
