# anydb_parser

PostgreSQL 19 SQL frontend: bộ phân tích từ vựng DFA một lượt, `AstArena` phẳng và trình phân tích cú pháp đệ quy xuống.

Bao phủ truy vấn, DML, DDL, quyền, giao dịch, câu lệnh chẩn đoán, mở rộng đa tổ chức và lệnh sao chép logic; hỗ trợ kiểu số nguyên mở rộng từ `i8` đến `u128` cùng tham số `$n` / `:name`.

Định danh và literal được mượn trực tiếp từ mã nguồn; từ khóa được phân loại qua bảng `phf` thời điểm biên dịch. Nút câu lệnh, biểu thức và mệnh đề nằm trong một vùng chứa nút liên tục, được định vị bằng `StmtId`, `ExprAstId` và `NodeList`; không nút đơn lẻ nào được cấp phát `Box` hay `Vec` lồng nhau.

## Cách sử dụng

Phân tích truy vấn và kiểm tra CTE cùng phép toán tập hợp:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Phân tích CTE đệ quy
  let parsed = parse(
    "WITH RECURSIVE t(n) AS \
     (SELECT 1 UNION ALL SELECT n + 1 FROM t WHERE n < 5) \
     SELECT * FROM t",
  )?;
  let stmt = parsed.stmt(parsed.stmt_li[0]).as_select().unwrap();
  assert!(stmt.with.as_ref().unwrap().recursive);

  let Node::SetExpr(SetExpr::SetOp { all, .. }) = parsed.arena.node(stmt.body) else {
    unreachable!();
  };
  assert!(all);
  Ok(())
}
```

Phân tích DML và kiểm tra xử lý xung đột cùng `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES nhiều hàng, ON CONFLICT và RETURNING
  let parsed = parse(
    "INSERT INTO t (a, b) VALUES (1, 2), (3, 4) \
     ON CONFLICT (a) DO UPDATE SET b = excluded.b RETURNING *",
  )?;
  let Stmt::Insert(insert) = parsed.stmt(parsed.stmt_li[0]) else {
    unreachable!();
  };
  assert!(insert.on_conflict.is_some());
  assert!(!parsed.arena.list_slice(insert.returning_li).is_empty());
  Ok(())
}
```

Dùng `parse_expression` khi chỉ phân tích biểu thức:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Kiểu mở rộng và tham số có tên
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Bao phủ câu lệnh

Truy vấn và thao tác dữ liệu:

- `SELECT`: `WITH [RECURSIVE]`, phép toán tập hợp, tập hợp nhóm, cửa sổ, `ORDER BY`/`LIMIT`/`FETCH`, khóa hàng, hàm trong `FROM`, `WITH ORDINALITY` và `ROWS FROM`.
- Toán tử vector `<->`, `<=>`, `<#>`, `<+>` được phân tích theo độ ưu tiên toán tử chung, có thể xuất hiện trong cột đích, `WHERE` và `ORDER BY`.
- `INSERT`: `VALUES` nhiều hàng, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Cổng cú pháp `DO SELECT` của PG 19: thiếu `RETURNING`, thiếu đích phân giải xung đột, hoặc xung đột bí danh `RETURNING WITH` đều sẽ trả về `42601` ở giai đoạn phân tích; khi chỉ ghi đè một bên, bí danh tường minh gây xung đột với `old`/`new` mặc định của bên kia cũng sẽ kích hoạt lỗi.
- `UPDATE`: gán `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, nguồn kết nối, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/đường dẫn/`PROGRAM`, nguồn dữ liệu truy vấn cùng tất cả dạng tùy chọn.

DDL và quyền:

- `CREATE/ALTER/DROP ORG`, `USE ORG` cùng các tham số phiên đặt qua `SET`/`SHOW`/`RESET` (ví dụ `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Ràng buộc cột, ràng buộc bảng, khóa chính/khóa ngoại, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` với `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` cùng cột định danh.
- `INDEX` với `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, chỉ mục một phần cùng phương thức truy cập (bao gồm lớp toán tử `vector_l2_ops`, `vector_cosine_ops` và `vector_ip_ops` của `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (danh sách cột và `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: chuỗi kết nối, danh sách bản phát hành, `REFRESH`, `ENABLE`/`DISABLE` cùng các tùy chọn.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- An toàn cấp hàng: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Điều khiển và chẩn đoán:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` với tùy chọn `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` và `FORMAT`, cùng `DO $$ ... $$`.
- Câu lệnh tiện ích: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Các câu lệnh PostgreSQL không được mô hình hóa riêng (ví dụ `REINDEX`) sẽ được giữ dưới dạng `Stmt::Generic` với từ khóa và phạm vi của chúng sau khi kiểm tra khớp ngoặc; câu lệnh không hợp lệ bắt đầu bằng từ hoặc số không xác định sẽ bị từ chối dưới dạng lỗi.

Giao thức sao chép văn bản walsender được phân tích qua điểm vào chuyên dụng, bỏ qua bộ phân tích từ vựng SQL, bao gồm `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` và `START_REPLICATION`.

## Giao diện

### Điểm vào

- `parse`: phân tích nhiều câu lệnh phân tách bằng `;`, trả về một `Parsed` (chứa một `AstArena` và danh sách `StmtId` cấp cao nhất).
- `parse_with`: phân tích nhiều câu lệnh theo `ParseOpt`; có thể giảm giới hạn độ sâu đệ quy.
- `parse_expression`: phân tích một biểu thức duy nhất, trả về arena và một `ExprAstId`.
- `parse_expression_with`: phân tích một biểu thức duy nhất theo `ParseOpt`.
- `parse_replication_cmd`: phân tích lệnh sao chép walsender, trả về một `ReplicationCmd`.
- `Lexer`: xuất từng `Token` một.
- `lookup`: tra cứu bảng từ khóa tại thời điểm biên dịch.

### Bể chứa nút

- `AstArena`: một vùng chứa nút duy nhất cùng vùng chứa liên kết nút con; cung cấp phương thức `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: trình xử lý chỉ mục `u32`; `Span` ghi nhận phạm vi byte.
- `NodeList`: phạm vi nút con liên tục; `list_slice` và `list_iter` không cần cấp phát bộ nhớ.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` và `Generic`.

### Biểu thức

- `Expr`: tham chiếu cột, hằng số, tham số, phép toán một ngôi/hai ngôi, vị từ họ `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, ép kiểu, chỉ mục, chọn trường, gọi hàm, `CASE`, mảng, trình tạo hàng, truy vấn con, `EXISTS`, `COLLATE`, `AT TIME ZONE` và `DEFAULT`.
- `TypeName`: tên có định danh, trình sửa đổi kiểu, chiều mảng và `SqlType` sau khi phân tích cú pháp.

### Chẩn đoán

- `Error`: loại, thông điệp, số dòng, số cột và độ lệch byte; `sqlstate` trả về `42601`, `54001` hoặc `22025`; `to_pg_diag` chứa thông tin vị trí.
- Nếu độ sâu lồng nhau vượt quá `ParseOpt::max_depth` (giá trị mặc định 192; giá trị 0 khôi phục giá trị mặc định), sẽ trả về `stack depth limit exceeded`.

## Cổng kiểm tra hồi quy

Các bài kiểm tra tích hợp tải tất cả bộ kiểm tra cấp một từ `tool/pg_manifest.json` và phân tích từng câu lệnh trong `pg/src/test/regress/sql`.

Chỉ bỏ qua các ví dụ phủ định được đánh dấu là lỗi trong `expected` và các đoạn fixture không bao giờ được gửi đến máy chủ (như mở rộng biến psql (`:name`) và lệnh bộ đệm truy vấn `\p`/`\r`); tất cả các câu lệnh cấp một còn lại đều phải phân tích thành công, không có lỗi nào.
