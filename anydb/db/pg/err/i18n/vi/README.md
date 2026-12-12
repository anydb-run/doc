# anydb_pg_err

Chẩn đoán PostgreSQL 19, danh mục SQLSTATE, cùng siêu dữ liệu về kiểu và hàm tích hợp sẵn dùng chung trong `db/pg/*`.

## Cấu trúc mô-đun

- `pg_err`: `PgDiag` là tải trọng chẩn đoán trên đường truyền PostgreSQL, được đặt biệt danh thành `anydb_base::SqlDiag` dùng chung.
- `pg_err_gen`: Các hằng số SQLSTATE, tên điều kiện và mẫu thông báo được sinh ra, đồng thời cung cấp ra bên ngoài `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` và `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` duy trì OID và OID mảng của `pg_type`, là nguồn duy nhất về số hiệu kiểu PostgreSQL trong toàn bộ không gian làm việc.
- `pg_type`: `PgTypeMeta` cung cấp thống nhất `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` và `typelem` cho mỗi kiểu, đồng thời hỗ trợ ánh xạ tên kiểu mở rộng và phân giải tên kiểu.
- `builtin`: Bảng tổng hợp tên hàm tích hợp sẵn, để trình liên kết, trình phân tích ngược và từ điển `pg_proc` cùng truy vấn.

## Tính năng

Tính năng mặc định là rỗng. `errmsg-lookup` chỉ được kích hoạt khi công cụ hoặc bài kiểm tra cần tra ngược mẫu thông báo PostgreSQL theo SQLSTATE; bản dựng sản xuất mặc định không bao gồm bảng này:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Siêu dữ liệu kiểu

`OidMap` và `PgTypeMeta` được dùng chung bởi `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` và `db/pg/sysview`. Các dòng danh mục `pg_type`, `typlen` trong mô tả dòng, và thông báo kiểu mở rộng của sao chép logic đều lấy giá trị từ đây, tránh việc mỗi tầng tự duy trì một bảng số liệu riêng.

Các kiểu mở rộng bao gồm `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` và `clob`. OID của kiểu vô hướng và mảng một chiều đều nằm trong khoảng dự phòng sau `OidMap::EXT_BASE`.
