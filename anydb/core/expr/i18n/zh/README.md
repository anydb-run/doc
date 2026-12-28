# anydb_expr

anydb 的纯计算标量表达式内核。

表达式被编译为 `ExprIr` 的扁平切片；同一中间表示既驱动零分配单行求值，也驱动基于 `fearless_simd` 的列式微批次求值。内置函数涵盖常见的 PostgreSQL 19 标量、扩展整数及 JSONB。

它不依赖解析器、目录或存储引擎，可无数据库连接离线运行。

## 用法

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// 常量表达式：2 + 3，直接驻留在只读段中。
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

// 常量折叠在编译时完成。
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

// 列式求值：同一中间表示对微批次进行过滤并更新选择向量。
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

完整示例请参见 `examples/expr.rs`。

## 特性

默认不启用任何方言特性；仅编译与方言无关的标量内核及 PostgreSQL 语义。

- `mariadb`：MariaDB 算术、`ENUM`/`SET`、`YEAR`、向量文本转换、JSON 以及 `MATCH AGAINST` 模块。
- `oracle`：Oracle 专用函数，包括 `NVL`、`DECODE`、`TO_CHAR`、日期及正则表达式分支。

每个上游 crate 仅启用其实际求值的方言；因此 Valkey 和控制平面构建不会编译 SQL 方言表达式。

## 接口

- `ExprIr`、`ExprId`、`ExprNode`：一个扁平的表达式树，其中节点和参数存储在两个独立的切片中，支持 `'static const` 常量和编译时折叠。
- `EvalCtx`、`eval_row`：在固定栈帧上迭代执行的单行求值；算术和比较操作不分配内存。
- `eval_batch`、`eval_batch_project`：列式微批求值；过滤和 `int4` 算术投影使用 SIMD，更新 `SelVec`，并生成与单行求值一致的结果。
- `can_cast`、`type_class`：一个编译时转换矩阵，用于区分隐式转换、赋值转换和显式转换。
- `FuncId`、`FUNC_BY_NAME`：使用 `phf` 完美哈希的内置函数注册表。
- `SchemaHint`、`ColumnHint`：列和参数的静态类型、`numeric` 精度以及文本排序规则。

## 字符长度和数组转换

`varchar(n)` 和 `char(n)` 按 Unicode 码点计算长度。省略长度时，`varchar` 不限长度，`char` 按一个字符处理。`char(n)` 会在短字符串末尾补足空格。

写入列时，超出声明宽度的部分只能包含普通空格，否则返回 `22001`。显式转换会截取前缀。数组中的每个非空元素遵循同一规则，转换保留数组的维度、下界和空值。

```sql
SELECT '树🌳长'::varchar(2);
SELECT octet_length('树'::char(2));
SELECT ARRAY['中文长', NULL]::varchar(2)[];
```

三条查询分别返回 `树🌳`、`4` 和 `{中文,NULL}`。第二条按字节计数，汉字占三个字节，补齐的空格占一个字节。

## 内置函数

- 字符串：`lower`、`upper`、`casefold`、`length`、`substr`、`strpos`、`replace`、`split_part`、`like`、`ilike`、`format`；子串搜索由 `memchr::memmem` 提供支持。
- 正则表达式：仅用户定义的 regex 运算符和 `regexp_*` 函数使用 `regex` 和 `fancy-regex`。
- 时间和 UUID：`now`、`date_trunc`、`extract`、`age`、`timezone`，以及 `uuidv4` 和 `uuidv7`。
- JSONB：对应 `->`、`->>`、`#>`、`#>>`、`@>` 和 `?` 的函数，由 `sonic-rs` 提供支持。
- 数学和哈希：`abs`、`ceil`、`floor`、`round`、`sqrt`、`power`、`crc32` 等。
- 向量：`vec_l1_distance`、`vec_l2_distance`、`vec_cosine_distance`、`vec_negative_inner_product`、`vec_l2_norm`、`vec_dims`；委托 `anydb_tuple::VectorFloat32Ref`（`vec_dist` SIMD 内核），语义与 pgvector 一致。
- 扩展整数（`i8` 到 `u128`）的溢出和除零检查委托给 `anydb_int`。

## 语义

- 三值逻辑：`AND` 和 `OR` 支持短路求值；`NOT`、`IS [NOT] DISTINCT FROM`、`CASE`、`COALESCE` 和 `NULLIF` 遵循 PostgreSQL 语义。
- 溢出返回 `22003`；除零返回 `22012`。
- 批量过滤仅保留结果为 `TRUE` 的行；已有的选择向量将进行按位与运算。
