# anydb_parser

Trình frontend SQL PostgreSQL 19: trình từ hóa DFA quét một lần, `AstArena` phẳng và trình phân tích cú pháp đệ quy xuống.

Bao phủ truy vấn, DML, DDL, quyền, giao dịch, câu lệnh chẩn đoán, mở rộng đa người thuê và lệnh sao chép logic, đồng thời cung cấp kiểu số nguyên mở rộng `i8`..`u128`, tham số `$n` và `:name`.

Định danh và hằng số được mượn trực tiếp từ mã nguồn, từ khóa được phân loại qua bảng `phf` tại thời điểm biên dịch; các nút câu lệnh, biểu thức và mệnh đề nằm trong vùng chứa nút liên tục, định vị bằng `StmtId`, `ExprAstId` và `NodeList`, một nút không sinh `Box` hay `Vec` lồng nhau.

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

Khi chỉ phân tích biểu thức, dùng `parse_expression`:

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

- `SELECT`: `WITH [RECURSIVE]`, phép toán tập hợp, tập hợp nhóm, cửa sổ, `ORDER BY`/`LIMIT`/`FETCH`, khóa hàng, hàm `FROM`, `WITH ORDINALITY` và `ROWS FROM`.
- Toán tử vector `<->`, `<=>`, `<#>`, `<+>` được phân tích theo độ ưu tiên toán tử chung, dùng được cho cột đích, `WHERE` và `ORDER BY`.
- `INSERT`: `VALUES` nhiều hàng, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Kiểm soát cú pháp `DO SELECT` PG 19: thiếu `RETURNING`, thiếu đích phân giải hoặc bí danh `RETURNING WITH` xung đột đều trả về `42601` ở giai đoạn phân tích; khi chỉ viết lại một bên, bí danh tường minh trùng tên `old`/`new` mặc định của bên kia cũng báo lỗi.
- `UPDATE`: gán `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, nguồn kết nối, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/đường dẫn/`PROGRAM`, nguồn truy vấn và mọi dạng tùy chọn.

DDL và quyền:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, cùng các tham số phiên như `tenant` trong `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Ràng buộc cột, ràng buộc bảng, khóa chính và khóa ngoại, `CHECK`, `DEFAULT`, `STORED`/`VIRTUAL` của `GENERATED ... AS (...)`, `UNIQUE NULLS [NOT] DISTINCT`, cột định danh.
- `INDEX` với `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, chỉ mục một phần và phương thức truy cập, bao gồm lớp toán tử `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` của `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (danh sách cột và `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: chuỗi kết nối, danh sách xuất bản, `REFRESH`, `ENABLE`/`DISABLE` và tùy chọn.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- An toàn cấp hàng: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Điều khiển và chẩn đoán:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Các tùy chọn `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` và `FORMAT` của `EXPLAIN`, cùng `DO $$ ... $$`.
- Câu lệnh công cụ cấu trúc: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Các câu lệnh PostgreSQL không được mô hình hóa riêng (như `REINDEX`) sẽ được giữ lại từ khóa và phạm vi dưới dạng `Stmt::Generic` sau khi vượt qua kiểm tra khớp cặp dấu ngoặc; câu lệnh bất hợp lệ bắt đầu bằng từ không xác định hoặc số sẽ báo lỗi trực tiếp.

Giao thức sao chép văn bản của walsender được phân tích bởi một điểm vào độc lập, không đi qua bộ phân tích từ vựng SQL, bao phủ `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` và `START_REPLICATION`.

## Giao diện

### Điểm vào

- `parse`: phân tích nhiều câu lệnh được phân tách bằng `;`, trả về `Parsed` (gồm `AstArena` và danh sách `StmtId` ở tầng cao nhất).
- `parse_with`: phân tích nhiều câu lệnh theo `ParseOpt`, có thể điều chỉnh giảm giới hạn độ sâu đệ quy.
- `parse_expression`: phân tích một biểu thức duy nhất, trả về arena và `ExprAstId`.
- `parse_expression_with`: phân tích một biểu thức duy nhất theo `ParseOpt`.
- `parse_replication_cmd`: phân tích một lệnh sao chép walsender, trả về `ReplicationCmd`.
- `Lexer`: tạo ra từng `Token` một.
- `lookup`: tra cứu bảng từ khóa tại thời điểm biên dịch.

### Bể chứa nút

- `AstArena`: một bể chứa nút duy nhất và bể chứa liên kết nút con; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: các handle chỉ mục kiểu `u32`; `Span` ghi lại khoảng byte.
- `NodeList`: khoảng các nút con liên tiếp, `list_slice` và `list_iter` không cần cấp phát.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` và `Generic`.

### Biểu thức

- `Expr`: tham chiếu cột, hằng số, tham số, toán tử một ngôi/hai ngôi, các vị từ thuộc chuỗi `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, ép kiểu, chỉ mục, chọn trường, gọi hàm, `CASE`, mảng, cấu trúc hàng, truy vấn con, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: tên có phạm vi, các sửa đổi kiểu, chiều mảng và `SqlType` sau khi phân tích.

### Chẩn đoán

- `Error`: loại, thông báo, dòng, cột và độ lệch byte; `sqlstate` trả về `42601`, `54001` hoặc `22025`, `to_pg_diag` đính kèm vị trí trực tuyến.
- Khi độ sâu lồng nhau vượt quá `ParseOpt::max_depth` (mặc định 192, giá trị 0 khôi phục mặc định) sẽ trả về `stack depth limit exceeded`.

## Rào cản kiểm thử hồi quy

Các bài kiểm thử tích hợp đọc tất cả bộ Tier-1 trong `tool/pg_manifest.json`, phân tích từng câu lệnh trong `pg/src/test/regress/sql`.

Chỉ bỏ qua các trường hợp âm có `expected` đánh dấu là lỗi, cũng như các đoạn fixture không gửi đến máy chủ như mở rộng biến psql (`:name`) và bộ đệm truy vấn `\p`/`\r`; tất cả câu lệnh Tier-1 còn lại đều không có lỗi phân tích.
