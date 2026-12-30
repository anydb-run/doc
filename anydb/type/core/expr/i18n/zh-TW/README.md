# anydb_expr

anydb 的純計算標量表達式核心。

表達式被編譯為 `ExprIr` 的扁平切片；同一中間表示既驅動零分配單行求值，也驅動基於 `fearless_simd` 的列式微批次求值。內建函數涵蓋常見的 PostgreSQL 19 標量、擴展整數及 JSONB。

它不依賴解析器、目錄或儲存引擎，可無資料庫連線離線運行。

## 用法

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// 常量表達式：2 + 3，直接駐留在唯讀段中。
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

// 常量摺疊在編譯時完成。
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// 單行評估：欄位值由評估情境提供。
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

// 列式求值：同一中間表示對微批次進行過濾並更新選擇向量。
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

完整範例請參見 `examples/expr.rs`。

## 功能

預設不啟用任何方言特性；僅編譯與方言無關的標量核心及 PostgreSQL 語義。

- `pg`：PostgreSQL 語義及下推判定。
- `mariadb`：MariaDB 算術、`ENUM`/`SET`、`YEAR`、向量文字轉換、JSON 以及 `MATCH AGAINST` 模組。
- `oracle`：Oracle 專用函數，包括 `NVL`、`DECODE`、`TO_CHAR`、日期及正規表示式分支。

每個上游 crate 僅啟用其實際求值的方言；因此 Valkey 和控制平面構建不會編譯 SQL 方言表達式。

## 介面

- `ExprIr`、`ExprId`、`ExprNode`：一個扁平的表達式樹，其中節點和參數儲存在兩個獨立的切片中，支援 `'static const` 常量和編譯時摺疊。
- `EvalCtx`、`eval_row`：在固定棧幀上迭代執行的單行求值；算術和比較操作不分配記憶體。
- `eval_batch`、`eval_batch_project`：列式微批求值；過濾和 `int4` 算術投影使用 SIMD，更新 `SelVec`，並產生與單行求值一致的結果。
- `can_cast`、`type_class`：一個編譯時轉換矩陣，用於區分隱式轉換、賦值轉換和顯式轉換。
- `FuncId`、`FUNC_BY_NAME`：使用 `phf` 完美雜湊的內建函數註冊表。
- `is_tikv_pushable`、`TiKvPushdownPolicy`、`PushdownGuard`：TiKV 下推語義的判定器，針對 `ExprIr` 中的公共子表達式進行記憶化，複雜度為 `O(V + E)`。
- `SchemaHint`、`ColumnHint`：列和參數的靜態類型、`numeric` 精度以及文字排序規則。

## 內建函數

- 字串：`lower`、`upper`、`casefold`、`length`、`substr`、`strpos`、`replace`、`split_part`、`like`、`ilike`、`format`；子字串搜尋由 `memchr::memmem` 提供支援。
- 正規表示式：僅使用者定義的 regex 運算子和 `regexp_*` 函數使用 `regex` 和 `fancy-regex`。
- 時間和 UUID：`now`、`date_trunc`、`extract`、`age`、`timezone`，以及 `uuidv4` 和 `uuidv7`。
- JSONB：對應 `->`、`->>`、`#>`、`#>>`、`@>` 和 `?` 的函數，由 `sonic-rs` 提供支援。
- 數學和雜湊：`abs`、`ceil`、`floor`、`round`、`sqrt`、`power`、`crc32` 等。
- 向量：`vec_l1_distance`、`vec_l2_distance`、`vec_cosine_distance`、`vec_negative_inner_product`、`vec_l2_norm`、`vec_dims`；微核心與 TiKV 的 `VectorFloat32` 一致。
- 擴展整數（`i8` 到 `u128`）的溢位和除零檢查委託給 `anydb_int`。

## TiKV 推下

- `ExactPushable`：語義與 TiKV 完全等效的運算子，包括三值邏輯、`IS NULL`、整數和固定長度二進位比較、`vec_l2_norm` 以及 `vec_dims`。
- `GuardPushable`：僅在執行層證明滿足所需條件後方可下推。浮點運算子要求操作數和結果均為有限值；整數除法要求除數非零且商不溢位；向量距離運算子要求 `f32` 累加不溢位；餘弦距離還要求向量非零；`numeric` 要求精度不超過 38 位。
- `LocalOnly`：無法與 TiKV 保持語義一致的運算子，如浮點數轉整數、無界或超過 38 位的 `numeric` 值、正規表示式 `~`/`~*`、非 C 排序規則、`JSONB` 和 `INET`，以及 TiPB 編譯器無法產生的 `Int128`/`Uint128`/`Uuid` 字面量和未替換參數。

## 語義

- 三值邏輯：`AND` 和 `OR` 支援短路求值；`NOT`、`IS [NOT] DISTINCT FROM`、`CASE`、`COALESCE` 和 `NULLIF` 遵循 PostgreSQL 語義。
- 溢位返回 `22003`；除零返回 `22012`。
- 批次過濾僅保留結果為 `TRUE` 的行；已有的選擇向量將進行按位與運算。
