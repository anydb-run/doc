# anydb_pg_engine

Động cơ PostgreSQL 19 nhúng. Nó tích hợp thư mục, phiên, DDL, DML, chương trình con, trạng thái phụ và sao chép logic thành một mô-đun tĩnh được điều khiển bởi máy chủ giao thức dòng.

## Các vấn đề được giải quyết

Ngăn xếp thực thi của PostgreSQL lớn hơn rất nhiều so với bản thân giao thức dòng. Việc trộn động cơ và máy chủ giao thức vào cùng một crate lớp ứng dụng sẽ buộc các động cơ khác cũng phải liên kết trình phân tích cú pháp và bộ thực thi này, khiến lớp ứng dụng ngày càng phình to và khó kiểm toán.

Crate này chỉ giữ lại phần động cơ PostgreSQL:

- Lưu trữ bền vững thư mục, tổ chức thư mục và bộ đệm mô tả
- Thực thi phiên: toàn bộ đường ống `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, phân vùng, chỉ mục, trình kích hoạt và chương trình con PL/pgSQL
- Trạng thái phụ (HNSW, GIN, tìm kiếm toàn văn, ghi tràn)
- Sao chép logic hai chiều và máy chủ mở rộng plugin

Keyspace độc lập với giao thức, đăng ký thay đổi thư mục, GC và cấu hình được lấy từ [`anydb_runtime`](https://crates.io/crates/anydb_runtime); máy chủ giao thức dòng được lấy từ `anydb_pg_server`.

## Cách sử dụng

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` tích hợp xác thực tổ chức thực tế, sao chép đến, `pgoutput` đi và các loại máy chủ giao thức dòng; lớp ứng dụng có thể đăng ký trực tiếp — không cần mã stub.

## Các tính năng

- Không kích hoạt bất kỳ tính năng nào: lõi động cơ
- `mock`: kích hoạt trình giả lập TiKV/PD nhúng, dùng để kiểm thử và gỡ lỗi trên một nút
- `pg_abi`: liên kết với máy chủ mở rộng C gốc
- `builtin_all` và các tính năng tiện ích mở rộng riêng lẻ (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): kích hoạt các tiện ích mở rộng tích hợp sẵn

`mock` bị loại bỏ trong bản build phát hành.
