# anydb_pg_err

Thông tin chẩn đoán, danh mục SQLSTATE của PostgreSQL 19, cũng như metadata kiểu và hàm tích hợp sẵn dùng chung trong `db/pg/*`.

## Cấu trúc mô-đun

- `pg_err`: `PgDiag` là payload chẩn đoán cho kết nối PostgreSQL, là alias cho `anydb_base::SqlDiag` dùng chung.
- `pg_err_gen`: các hằng số SQLSTATE, tên điều kiện và mẫu tin nhắn được tạo; cung cấp `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` và `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` duy trì các OID và OID mảng từ `pg_type`, là nguồn duy nhất cho mã số kiểu PostgreSQL trên toàn workspace.
- `pg_type`: `PgTypeMeta` cung cấp thống nhất `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` và `typelem` cho từng kiểu, đồng thời cung cấp ánh xạ tên kiểu mở rộng và phân tích tên kiểu.
- `builtin`: bảng đăng ký đầy đủ tên hàm tích hợp sẵn, dùng chung cho binder, deparser và từ điển `pg_proc`.

## Tính năng

Mặc định không kích hoạt tính năng nào. `errmsg-lookup` chỉ được kích hoạt khi công cụ hoặc kiểm thử cần tra ngược mẫu tin nhắn PostgreSQL thông qua SQLSTATE; ảnh sản xuất mặc định không bao gồm bảng này:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Siêu dữ liệu kiểu

`OidMap` và `PgTypeMeta` được dùng chung bởi `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` và `db/pg/sysview`. Các giá trị `typlen` trong dòng catalog và mô tả dòng của `pg_type`, cũng như khai báo kiểu mở rộng cho sao chép logic, đều bắt nguồn từ đây nhằm tránh việc mỗi lớp tự duy trì bảng số liệu riêng.

Các kiểu mở rộng bao gồm `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` và `clob`. OID của scalar và mảng một chiều đều nằm trong phạm vi dành riêng sau `OidMap::EXT_BASE`.
