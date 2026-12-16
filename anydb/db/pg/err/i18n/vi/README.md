# anydb_pg_err

Các bản chẩn đoán PostgreSQL 19, thư mục SQLSTATE, cùng siêu dữ liệu về kiểu dùng chung và hàm tích hợp sẵn trong `db/pg/*`.

## Cấu trúc mô-đun

- `pg_err`: `PgDiag` là tải trọng chẩn đoán cho các kết nối PostgreSQL, được đặt biệt danh cho `anydb_base::SqlDiag` dùng chung.
- `pg_err_gen`: Các hằng số SQLSTATE, tên điều kiện và mẫu thông báo được tạo tự động; cung cấp `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` và `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` duy trì các OID và OID mảng từ `pg_type`, đóng vai trò là nguồn duy nhất về số hiệu kiểu PostgreSQL trong toàn bộ không gian làm việc.
- `pg_type`: `PgTypeMeta` cung cấp một cách thống nhất `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` và `typelem` của mỗi kiểu, đồng thời hỗ trợ ánh xạ tên kiểu mở rộng và phân giải tên kiểu.
- `builtin`: Một kho đăng ký đầy đủ các tên hàm tích hợp sẵn, được chia sẻ bởi trình liên kết, trình giải mã và từ điển `pg_proc`.

## Tính năng

Không có tính năng nào được bật theo mặc định. `errmsg-lookup` chỉ được bật khi một công cụ hoặc bài kiểm tra cần tra ngược các mẫu thông báo PostgreSQL theo SQLSTATE; các bản dựng sản xuất không đi kèm bảng này theo mặc định:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Siêu dữ liệu kiểu

`OidMap` và `PgTypeMeta` được chia sẻ bởi `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` và `db/pg/sysview`. Các giá trị `typlen` trong các hàng của thư mục `pg_type` và mô tả hàng, cũng như các thông báo kiểu mở rộng cho sao chép logic, đều được lấy từ đây để tránh việc mỗi lớp phải duy trì bảng số liệu riêng.

Các kiểu mở rộng bao gồm `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` và `clob`. Các OID cho cả kiểu vô hướng và mảng một chiều đều nằm trong phạm vi được dành riêng sau `OidMap::EXT_BASE`.
