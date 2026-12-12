# anydb_expr

Nhân biểu thức vô hướng thuần tính toán của anydb.

Biểu thức được biên dịch thành lát cắt phẳng `ExprIr`; cùng một IR vừa điều khiển tính toán một hàng không cấp phát, vừa điều khiển tính toán vi lô theo cột dựa trên `fearless_simd`. Các hàm tích hợp sẵn bao phủ các hàm vô hướng thường dùng của PostgreSQL 19, các kiểu số nguyên mở rộng và JSONB.

Không phụ thuộc vào bộ phân tích cú pháp, danh mục hay công cụ lưu trữ; có thể chạy ngoại tuyến độc lập với kết nối cơ sở dữ liệu.

## Sử dụng

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Biểu thức hằng số: 2 + 3, lưu trực tiếp trong đoạn chỉ đọc.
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

// Gập hằng số được hoàn tất tại thời điểm biên dịch.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Tính toán một hàng: giá trị cột do ngữ cảnh tính toán cung cấp.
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

// Tính toán theo cột: cùng một IR lọc vi lô và cập nhật vector lựa chọn.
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

Xem ví dụ đầy đủ tại `examples/expr.rs`.

## Tính năng

Mặc định không kích hoạt bất kỳ tính năng phương ngữ nào, chỉ biên dịch nhân vô hướng độc lập với phương ngữ và ngữ nghĩa PostgreSQL.

- `pg`: Ngữ nghĩa PostgreSQL và phán quyết đẩy xuống.
- `mariadb`: Phép toán số học của MariaDB, `ENUM`/`SET`, `YEAR`, chuyển đổi vector sang văn bản, JSON và mô-đun `MATCH AGAINST`.
- `oracle`: Các hàm chuyên dụng của Oracle, bao gồm `NVL`, `DECODE`, `TO_CHAR`, phân nhánh ngày tháng và chính quy.

Mỗi crate cấp cao hơn chỉ bật phương ngữ mà nó thực sự tính toán; do đó Valkey và bản dựng mặt phẳng điều khiển sẽ không biên dịch các biểu thức phương ngữ SQL.

## Giao diện

- `ExprIr`, `ExprId`, `ExprNode`: Cây biểu thức phẳng, nút và tham số lưu riêng trong hai lát cắt, hỗ trợ hằng số `'static const` và gập tại thời điểm biên dịch.
- `EvalCtx`, `eval_row`: Tính toán một hàng, dùng khung ngăn xếp cố định để thực thi lặp; phép toán số học và so sánh không cấp phát bộ nhớ.
- `eval_batch`, `eval_batch_project`: Tính toán vi lô theo cột; lọc và chiếu phép toán `int4` chạy qua SIMD, cập nhật `SelVec`, kết quả nhất quán với tính toán một hàng.
- `can_cast`, `type_class`: Ma trận chuyển đổi tại thời điểm biên dịch, phân biệt ngầm định, gán và tường minh.
- `FuncId`, `FUNC_BY_NAME`: Bảng đăng ký hàm tích hợp sẵn sử dụng băm hoàn hảo `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Phán quyết ngữ nghĩa đẩy xuống của TiKV, ghi nhớ theo biểu thức con chung của `ExprIr`, độ phức tạp `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Kiểu tĩnh của cột và tham số, độ chính xác `numeric` và quy tắc sắp xếp văn bản.

## Hàm tích hợp sẵn

- Chuỗi: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; tìm kiếm chuỗi con dựa trên `memchr::memmem`.
- Chính quy: Chỉ toán tử chính quy do người dùng định nghĩa và các hàm `regexp_*` sử dụng `regex` và `fancy-regex`.
- Thời gian và UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, cùng với `uuidv4`, `uuidv7`.
- JSONB: Các hàm tương ứng với `->`, `->>`, `#>`, `#>>`, `@>`, `?`, dựa trên `sonic-rs`.
- Toán học và băm: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, v.v.
- Vector: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; vi nhân nhất quán với `VectorFloat32` của TiKV.
- Kiểm tra tràn và chia cho không của các số nguyên mở rộng từ `i8` đến `u128` được ủy thác cho `anydb_int`.

## Đẩy xuống TiKV

- `ExactPushable`: Các toán tử có ngữ nghĩa hoàn toàn tương đương, bao gồm logic ba giá trị, `IS NULL`, so sánh số nguyên và nhị phân độ dài cố định, `vec_l2_norm` và `vec_dims`.
- `GuardPushable`: Cần lớp thực thi chứng minh điều kiện trước khi đẩy xuống. Toán tử dấu phẩy động yêu cầu toán hạng và kết quả hữu hạn; phép chia số nguyên yêu cầu số chia khác không và thương không tràn; khoảng cách vector yêu cầu phép cộng `f32` không tràn; khoảng cách cosin còn yêu cầu vector khác không; `numeric` yêu cầu độ chính xác không vượt quá 38.
- `LocalOnly`: Các toán tử không thể duy trì tính nhất quán với TiKV, chẳng hạn chuyển đổi dấu phẩy động sang số nguyên, `numeric` không giới hạn hoặc trên 38 bit, chính quy `~`/`~*`, quy tắc sắp xếp không phải C, `JSONB` và `INET`; cùng các literal `Int128`/`Uint128`/`Uuid` và tham số chưa thay thế mà trình biên dịch TiPB không thể triển khai.

## Ngữ nghĩa

- Logic ba giá trị: `AND`, `OR` có đoản mạch; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` nhất quán với PostgreSQL.
- Tràn trả về `22003`, chia cho không trả về `22012`.
- Lọc theo lô chỉ giữ lại các hàng có kết quả là `TRUE`; vector lựa chọn hiện có được giao theo bit.
