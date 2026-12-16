# anydb_pg_engine

Công cụ PostgreSQL 19 chạy trong tiến trình. Nó tích hợp danh mục, phiên làm việc, DDL, DML, các chương trình con, trạng thái cấp hai và sao chép logic vào một mô-đun tĩnh được điều khiển bởi máy chủ giao thức truyền tải.

## Vấn đề mà nó giải quyết

Ngăn xếp thực thi của PostgreSQL lớn hơn nhiều so với bản thân giao thức truyền tải. Việc kết hợp công cụ và máy chủ giao thức vào một crate lớp ứng dụng duy nhất buộc các công cụ khác phải liên kết với trình phân tích cú pháp và bộ thực thi này, đồng thời làm phình to lớp ứng dụng đến mức khó kiểm toán.

Crate này chỉ giữ lại phần công cụ PostgreSQL:

- Lưu trữ danh mục, danh mục tổ chức và bộ đệm mô tả
- Thực thi phiên làm việc: toàn bộ quy trình `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, phân vùng, chỉ mục, trình kích hoạt và các chương trình con PL/pgSQL
- Trạng thái cấp hai (HNSW, GIN, tìm kiếm toàn văn, spill)
- Sao chép logic hai chiều và máy chủ mở rộng plugin

Keyspace độc lập với giao thức, đăng ký thay đổi danh mục, GC và cấu hình đến từ [`anydb_runtime`](https://crates.io/crates/anydb_runtime); máy chủ giao thức truyền tải đến từ `anydb_pg_server`.

## Cách sử dụng

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` kết nối xác thực tổ chức thực tế, sao chép đến, `pgoutput` đi ra và các loại máy chủ giao thức truyền tải; lớp ứng dụng đăng ký trực tiếp nó—không cần các bản nháp giữ chỗ.

## Các tính năng

- Không có tính năng nào được bật: lõi công cụ
- `mock`: bật trình mô phỏng TiKV/PD trong tiến trình để kiểm thử và gỡ lỗi trên một nút duy nhất
- `pg_abi`: liên kết với máy chủ mở rộng C gốc
- `builtin_all` và các tính năng mở rộng riêng lẻ (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): bật các mở rộng tích hợp sẵn

`mock` bị loại khỏi các bản build phát hành.
