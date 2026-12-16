# anydb_expr

Hạt nhân biểu thức vô hướng tính toán thuần túy của anydb.

Các biểu thức được biên dịch thành một lát phẳng của `ExprIr`; cùng một IR này điều khiển cả việc đánh giá một hàng không cấp phát bộ nhớ và việc đánh giá vi lô cột dựa trên `fearless_simd`. Các hàm tích hợp sẵn bao gồm các hàm vô hướng phổ biến của PostgreSQL 19, số nguyên mở rộng và JSONB.

Nó không phụ thuộc vào bộ phân tích cú pháp, danh mục hay công cụ lưu trữ, và có thể chạy ngoại tuyến mà không cần kết nối cơ sở dữ liệu.

## Cách sử dụng

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Biểu thức hằng số: 2 + 3, nằm trực tiếp trong phân đoạn chỉ đọc.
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

// Việc gấp hằng số được hoàn tất tại thời điểm biên dịch.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Đánh giá một hàng: các giá trị cột được cung cấp bởi ngữ cảnh đánh giá.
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

// Đánh giá cột: cùng một IR này lọc một vi lô và cập nhật véc-tơ lựa chọn.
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

Xem `examples/expr.rs` để biết một ví dụ hoàn chỉnh.

## Các tính năng

Theo mặc định, không có tính năng phương ngữ nào được bật; chỉ có hạt nhân vô hướng độc lập với phương ngữ và ngữ nghĩa PostgreSQL được biên dịch.

- `pg`: Ngữ nghĩa PostgreSQL và xác định đẩy xuống.
- `mariadb`: Phép toán số học của MariaDB, `ENUM`/`SET`, `YEAR`, chuyển đổi văn bản véc-tơ, JSON và mô-đun `MATCH AGAINST`.
- `oracle`: Các hàm đặc thù của Oracle, bao gồm `NVL`, `DECODE`, `TO_CHAR`, các nhánh ngày tháng và biểu thức chính quy.

Mỗi crate thượng nguồn chỉ kích hoạt các dialect mà nó thực sự đánh giá; do đó, các bản build Valkey và control-plane không biên dịch các biểu thức dialect SQL.

## Giao diện

- `ExprIr`, `ExprId`, `ExprNode`: một cây biểu thức phẳng trong đó các nút và đối số được lưu trong hai slice riêng biệt, hỗ trợ các hằng số `'static const` và thu gọn tại thời điểm biên dịch.
- `EvalCtx`, `eval_row`: đánh giá một hàng được thực thi lặp trên một khung ngăn xếp cố định; các phép số học và so sánh không thực hiện cấp phát bộ nhớ.
- `eval_batch`, `eval_batch_project`: đánh giá vi-batch dạng cột; lọc và chiếu phép số học `int4` sử dụng SIMD, cập nhật `SelVec`, và tạo ra kết quả nhất quán với đánh giá một hàng.
- `can_cast`, `type_class`: một ma trận ép kiểu tại thời điểm biên dịch phân biệt các kiểu ép ngầm định, gán, và tường minh.
- `FuncId`, `FUNC_BY_NAME`: một sổ đăng ký hàm tích hợp sẵn sử dụng băm hoàn hảo `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: xác định ngữ nghĩa đẩy xuống TiKV, được ghi nhớ qua các biểu thức con chung trong `ExprIr` với độ phức tạp `O(V + E)`.
- `SchemaHint`, `ColumnHint`: kiểu tĩnh, độ chính xác `numeric`, và sắp xếp văn bản cho các cột và tham số.

## Các hàm tích hợp sẵn

- Chuỗi: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; tìm kiếm chuỗi con được hỗ trợ bởi `memchr::memmem`.
- Biểu thức chính quy: chỉ các toán tử regex do người dùng định nghĩa và các hàm `regexp_*` sử dụng `regex` và `fancy-regex`.
- Thời gian và UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, cũng như `uuidv4` và `uuidv7`.
- JSONB: các hàm tương ứng với `->`, `->>`, `#>`, `#>>`, `@>`, và `?`, được hỗ trợ bởi `sonic-rs`.
- Toán học và băm: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, và nhiều hơn.
- Vector: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; vi-kernel nhất quán với `VectorFloat32` của TiKV.
- Các kiểm tra tràn số và chia cho không đối với số nguyên mở rộng (`i8` đến `u128`) được ủy thác cho `anydb_int`.

## Đẩy xuống TiKV

- `ExactPushable`: các toán tử có ngữ nghĩa hoàn toàn tương đương với TiKV, bao gồm logic ba giá trị, `IS NULL`, so sánh số nguyên và nhị phân độ dài cố định, `vec_l2_norm`, và `vec_dims`.
- `GuardPushable`: chỉ có thể đẩy xuống sau khi lớp thực thi chứng minh được các điều kiện yêu cầu. Các toán tử số thực yêu cầu toán hạng và kết quả phải hữu hạn; phép chia số nguyên yêu cầu số chia khác không và thương không bị tràn; các toán tử khoảng cách vector yêu cầu việc tích lũy `f32` không bị tràn; khoảng cách cosine ngoài ra còn yêu cầu các vector khác không; `numeric` yêu cầu độ chính xác không vượt quá 38 chữ số.
- `LocalOnly`: các toán tử không thể duy trì nhất quán với TiKV, chẳng hạn như chuyển đổi số thực sang số nguyên, giá trị `numeric` không giới hạn hoặc >38 chữ số, biểu thức chính quy `~`/`~*`, bảng sắp xếp không phải C, `JSONB` và `INET`, cùng các literal `Int128`/`Uint128`/`Uuid` và các tham số chưa thay thế mà trình biên dịch TiPB không thể xuất ra.

## Ngữ nghĩa

- Logic ba giá trị: `AND` và `OR` thực hiện ngắt ngắn; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` và `NULLIF` tuân theo ngữ nghĩa của PostgreSQL.
- Tràn số trả về `22003`; chia cho không trả về `22012`.
- Lọc theo lô chỉ giữ lại các hàng có kết quả là `TRUE`; vector lựa chọn hiện có sẽ được giao theo phép toán bit.
