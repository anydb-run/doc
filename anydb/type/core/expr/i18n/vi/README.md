# anydb_expr

Hạt nhân biểu thức vô hướng tính toán thuần túy của anydb.

Biểu thức được biên dịch thành lát phẳng `ExprIr`; cùng một biểu diễn trung gian này vừa điều khiển tính toán đơn hàng không cấp phát, vừa điều khiển tính toán vi lô theo cột dựa trên `fearless_simd`. Các hàm tích hợp bao gồm các hàm vô hướng phổ biến của PostgreSQL 19, số nguyên mở rộng và JSONB.

Nó không phụ thuộc trình phân tích cú pháp, danh mục hay công cụ lưu trữ, có thể chạy ngoại tuyến mà không cần kết nối cơ sở dữ liệu.

## Cách sử dụng

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Biểu thức hằng số: 2 + 3, được lưu trực tiếp trong đoạn chỉ đọc.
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

// Gập hằng số được thực hiện tại thời điểm biên dịch.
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

// Tính toán theo cột: cùng một biểu diễn trung gian lọc các vi lô và cập nhật vector lựa chọn.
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

Xem `examples/expr.rs` để biết ví dụ đầy đủ.

## Các tính năng

Mặc định không kích hoạt tính năng phương ngữ nào; chỉ biên dịch các lõi vô hướng độc lập với phương ngữ và ngữ nghĩa PostgreSQL.

- `pg`: Ngữ nghĩa PostgreSQL và phán đoán đẩy xuống.
- `mariadb`: Phép toán số học MariaDB, `ENUM`/`SET`, `YEAR`, chuyển đổi vector sang văn bản, JSON và mô-đun `MATCH AGAINST`.
- `oracle`: Các hàm riêng của Oracle, bao gồm `NVL`, `DECODE`, `TO_CHAR`, nhánh ngày tháng và biểu thức chính quy.

Mỗi crate thượng nguồn chỉ kích hoạt phương ngữ mà nó thực sự tính toán; do đó bản dựng Valkey và mặt phẳng điều khiển không biên dịch biểu thức phương ngữ SQL.

## Giao diện

- `ExprIr`, `ExprId`, `ExprNode`: Một cây biểu thức phẳng, trong đó nút và tham số được lưu trong hai lát riêng biệt, hỗ trợ hằng số `'static const` và gập tại thời điểm biên dịch.
- `EvalCtx`, `eval_row`: Tính toán đơn hàng lặp trên khung ngăn xếp cố định; phép toán số học và so sánh không cấp phát bộ nhớ.
- `eval_batch`, `eval_batch_project`: Tính toán vi lô theo cột; lọc và chiếu phép toán `int4` sử dụng SIMD, cập nhật `SelVec`, và tạo kết quả nhất quán với tính toán đơn hàng.
- `can_cast`, `type_class`: Ma trận chuyển đổi tại thời điểm biên dịch, dùng để phân biệt chuyển đổi ngầm định, chuyển đổi gán và chuyển đổi tường minh.
- `FuncId`, `FUNC_BY_NAME`: Bảng đăng ký hàm tích hợp sử dụng băm hoàn hảo `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Bộ phán đoán ngữ nghĩa đẩy xuống TiKV, ghi nhớ các biểu thức con chung trong `ExprIr`, độ phức tạp `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Kiểu tĩnh của cột và tham số, độ chính xác `numeric` và quy tắc sắp xếp văn bản.

## Các hàm tích hợp sẵn

- Chuỗi: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; tìm kiếm chuỗi con do `memchr::memmem` hỗ trợ.
- Biểu thức chính quy: Chỉ toán tử regex do người dùng định nghĩa và các hàm `regexp_*` sử dụng `regex` và `fancy-regex`.
- Thời gian và UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, cùng với `uuidv4` và `uuidv7`.
- JSONB: Các hàm tương ứng với `->`, `->>`, `#>`, `#>>`, `@>` và `?`, được hỗ trợ bởi `sonic-rs`.
- Toán học và băm: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, v.v.
- Vector: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; vi lõi nhất quán với `VectorFloat32` của TiKV.
- Kiểm tra tràn và chia cho không đối với số nguyên mở rộng (từ `i8` đến `u128`) được ủy thác cho `anydb_int`.

## Đẩy xuống TiKV

- `ExactPushable`: Toán tử có ngữ nghĩa hoàn toàn tương đương TiKV, bao gồm logic ba giá trị, `IS NULL`, so sánh số nguyên và nhị phân độ dài cố định, `vec_l2_norm` và `vec_dims`.
- `GuardPushable`: Chỉ có thể đẩy xuống sau khi lớp thực thi chứng minh các điều kiện cần thiết. Toán tử dấu phẩy động yêu cầu toán hạng và kết quả đều hữu hạn; phép chia số nguyên yêu cầu số chia khác không và thương không tràn; toán tử khoảng cách vector yêu cầu cộng dồn `f32` không tràn; khoảng cách cosin còn yêu cầu vector khác không; `numeric` yêu cầu độ chính xác không vượt 38 chữ số.
- `LocalOnly`: Toán tử không thể duy trì ngữ nghĩa nhất quán với TiKV, như chuyển dấu phẩy động sang số nguyên, giá trị `numeric` không giới hạn hoặc vượt 38 chữ số, biểu thức chính quy `~`/`~*`, quy tắc sắp xếp không phải C, `JSONB` và `INET`, cũng như hằng số `Int128`/`Uint128`/`Uuid` và tham số chưa thay thế mà trình biên dịch TiPB không thể tạo ra.

## Ngữ nghĩa

- Logic ba giá trị: `AND` và `OR` hỗ trợ tính toán ngắn mạch; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` và `NULLIF` tuân theo ngữ nghĩa PostgreSQL.
- Tràn trả về `22003`; chia cho không trả về `22012`.
- Lọc lô chỉ giữ lại hàng có kết quả là `TRUE`; vector lựa chọn hiện có sẽ được thực hiện phép AND theo bit.
