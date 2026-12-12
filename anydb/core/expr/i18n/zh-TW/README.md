# anydb_expr

anydb 的純計算標量表達式內核。

表達式編譯為扁平切片 `ExprIr`，同一份 IR 同時驅動零分配的單行求值與基於 `fearless_simd` 的列式微批求值。內建函數涵蓋 PostgreSQL 19 常用標量、擴展整型與 JSONB。

不依賴解析器、目錄與儲存引擎，可以脫離資料庫連線離線執行。

## 使用

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// 常量表達式：2 + 3，直接駐留於唯讀段。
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

// 常量摺疊於編譯期完成。
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// 單行求值：列值由求值上下文提供。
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

// 列式求值：同一份 IR 過濾微批並更新選擇向量。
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

完整範例見 `examples/expr.rs`。

## 特性

預設不啟用任何方言特性，只編譯與方言無關的標量內核與 PostgreSQL 語義。

- `pg`：PostgreSQL 語義與下推判定。
- `mariadb`：MariaDB 算術、`ENUM`/`SET`、`YEAR`、向量文字轉換、JSON 與 `MATCH AGAINST` 模組。
- `oracle`：Oracle 專用函數，包括 `NVL`、`DECODE`、`TO_CHAR`、日期與正規表示式分支。

各上層 crate 只啟用自己實際求值的方言，Valkey 與控制面建置因此不會編譯 SQL 方言表達式。

## 介面

- `ExprIr`、`ExprId`、`ExprNode`：扁平表達式樹，節點與參數分別存放於兩個切片，支援 `'static const` 常量與編譯期摺疊。
- `EvalCtx`、`eval_row`：單行求值，使用固定堆疊框架迭代執行，算術與比較不分配。
- `eval_batch`、`eval_batch_project`：列式微批求值，過濾與 `int4` 算術投影走 SIMD，更新 `SelVec`，結果與單行求值一致。
- `can_cast`、`type_class`：編譯期轉換矩陣，區分隱式、賦值與顯式。
- `FuncId`、`FUNC_BY_NAME`：`phf` 完美雜湊的內建函數註冊表。
- `is_tikv_pushable`、`TiKvPushdownPolicy`、`PushdownGuard`：TiKV 下推語義判定，按 `ExprIr` 公共子表達式記憶化，複雜度 `O(V + E)`。
- `SchemaHint`、`ColumnHint`：列與參數的靜態型別、`numeric` 精度與文字排序規則。

## 內建函數

- 字串：`lower`、`upper`、`casefold`、`length`、`substr`、`strpos`、`replace`、`split_part`、`like`、`ilike`、`format`，子字串搜尋基於 `memchr::memmem`。
- 正規表示式：僅使用者正規表示式運算子與 `regexp_*` 函數使用 `regex` 與 `fancy-regex`。
- 時間與 UUID：`now`、`date_trunc`、`extract`、`age`、`timezone`，以及 `uuidv4`、`uuidv7`。
- JSONB：`->`、`->>`、`#>`、`#>>`、`@>`、`?` 對應的函數，基於 `sonic-rs`。
- 數學與雜湊：`abs`、`ceil`、`floor`、`round`、`sqrt`、`power`、`crc32` 等。
- 向量：`vec_l1_distance`、`vec_l2_distance`、`vec_cosine_distance`、`vec_negative_inner_product`、`vec_l2_norm`、`vec_dims`，微核與 TiKV `VectorFloat32` 一致。
- 擴展整型 `i8` 到 `u128` 的溢出與除零檢查委託 `anydb_int`。

## TiKV 下推

- `ExactPushable`：三值邏輯、`IS NULL`、整型與定長二進位比較、`vec_l2_norm` 與 `vec_dims` 等語義完全等價的運算子。
- `GuardPushable`：需要執行層證明條件後才可下推。浮點運算子要求運算元與結果有限；整型除法要求除數非零且商不溢出；向量距離要求 `f32` 累加不溢出；餘弦距離還要求非零向量；`numeric` 要求精度不超過 38。
- `LocalOnly`：浮點轉為整數、無界或超過 38 位 `numeric`、正規 `~`/`~*`、非 C 排序規則、`JSONB` 與 `INET` 等無法與 TiKV 保持一致的運算子，以及 TiPB 編譯器無法落地的 `Int128`/`Uint128`/`Uuid` 字面量與未替換參數。

## 語義

- 三值邏輯：`AND`、`OR` 短路；`NOT`、`IS [NOT] DISTINCT FROM`、`CASE`、`COALESCE`、`NULLIF` 與 PostgreSQL 一致。
- 溢出傳回 `22003`，除零傳回 `22012`。
- 批次處理過濾只保留結果為 `TRUE` 的資料列，既有選擇向量按位取交集。
