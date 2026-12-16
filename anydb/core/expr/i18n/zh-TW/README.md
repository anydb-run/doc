# anydb_expr

anydb 的純計算標量表達式核心。

表達式會被編譯為一個平坦的 `ExprIr` 切片；相同的 IR 同時驅動零分配單行評估與基於 `fearless_simd` 的欄位微批次評估。內建函數涵蓋 PostgreSQL 19 的常見標量、擴展整數與 JSONB。

它不依賴解析器、目錄或儲存引擎，可離線執行，無需資料庫連線。

## 用法

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// 常數表達式：2 + 3，直接置於唯讀區段中。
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

// 常數摺疊在編譯時即已完成。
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

// 欄位評估：相同的 IR 篩選微批次並更新選取向量。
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

完整範例請參閱 `examples/expr.rs`。

## 功能

預設情況下，不會啟用任何語系功能；只會編譯與語系無關的標量核心以及 PostgreSQL 語義。

- `pg`：PostgreSQL 語義與推導判定。
- `mariadb`：MariaDB 算術、`ENUM`/`SET`、`YEAR`、向量文字轉換、JSON 以及 `MATCH AGAINST` 模組。
- `oracle`：Oracle 專用函數，包括 `NVL`、`DECODE`、`TO_CHAR`，以及日期與正規表示式分支。

每個上游 crate 只會啟用其實際評估的方言；因此 Valkey 和控制平面構建不會編譯 SQL 方言表達式。

## 介面

- `ExprIr`、`ExprId`、`ExprNode`：一個扁平的表達式樹，節點與參數分別儲存在兩個獨立的切片中，支援 `'static const` 常數與編譯時折疊。
- `EvalCtx`、`eval_row`：在固定堆疊框架上以迭代方式執行的單行評估；算術運算與比較不會進行任何記憶體配發。
- `eval_batch`、`eval_batch_project`：欄位式微批次評估；篩選與 `int4` 算術投影會使用 SIMD、更新 `SelVec`，並產生與單行評估一致的結果。
- `can_cast`、`type_class`：一個編譯時期的型別轉換矩陣，可區分隱式、指派與顯式轉換。
- `FuncId`、`FUNC_BY_NAME`：使用 `phf` 完美雜湊的內建函數註冊表。
- `is_tikv_pushable`、`TiKvPushdownPolicy`、`PushdownGuard`：TiKV 推下語義的判定邏輯，會針對 `ExprIr` 中的公共子表達式進行記憶化，複雜度為 `O(V + E)`。
- `SchemaHint`、`ColumnHint`：針對欄位與參數的靜態型別、`numeric` 精度以及文字排序規則。

## 內建函數

- 字串：`lower`、`upper`、`casefold`、`length`、`substr`、`strpos`、`replace`、`split_part`、`like`、`ilike`、`format`；子字串搜尋由 `memchr::memmem` 支援。
- 正規表示式：只有使用者定義的正規表示式運算子與 `regexp_*` 函數會使用 `regex` 和 `fancy-regex`。
- 時間與 UUID：`now`、`date_trunc`、`extract`、`age`、`timezone`，以及 `uuidv4` 和 `uuidv7`。
- JSONB：對應 `->`、`->>`、`#>`、`#>>`、`@>` 與 `?` 的函數，由 `sonic-rs` 支援。
- 數學與雜湊：`abs`、`ceil`、`floor`、`round`、`sqrt`、`power`、`crc32` 等。
- 向量：`vec_l1_distance`、`vec_l2_distance`、`vec_cosine_distance`、`vec_negative_inner_product`、`vec_l2_norm`、`vec_dims`；微核心與 TiKV 的 `VectorFloat32` 保持一致。
- 針對擴展整數（`i8` 至 `u128`）的溢位與除以零檢查，均委由 `anydb_int` 處理。

## TiKV 推下

- `ExactPushable`：語義與 TiKV 完全等同的運算子，包括三值邏輯、`IS NULL`、整數與固定長度二元比較、`vec_l2_norm` 以及 `vec_dims`。
- `GuardPushable`：僅在執行層證明所需條件成立後方可推入。浮點運算子要求運算數與結果均為有限值；整數除法要求除數非零且商不會溢位；向量距離運算子要求 `f32` 累積值不會溢位；餘弦距離進一步要求向量非零；`numeric` 要求精度不超過 38 位數。
- `LocalOnly`：無法與 TiKV 保持一致的運算子，例如浮點數轉整數、無限制或超過 38 位數的 `numeric` 值、正則表達式 `~`/`~*`、非 C 語言排序規則、`JSONB` 與 `INET`，以及 TiPB 編譯器無法發出的 `Int128`/`Uint128`/`Uuid` 字面量和未替換參數。

## 語義

- 三值邏輯：`AND` 與 `OR` 會進行短路評估；`NOT`、`IS [NOT] DISTINCT FROM`、`CASE`、`COALESCE` 與 `NULLIF` 遵循 PostgreSQL 語義。
- 溢位時回傳 `22003`；除以零時回傳 `22012`。
- 批次篩選僅保留結果為 `TRUE` 的列；既有的選取向量會進行按位元交集運算。
