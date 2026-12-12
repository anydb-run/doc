# anydb_pg_engine

Engine PostgreSQL 19 trong tiến trình. Nó kết hợp catalog, phiên làm việc, DDL, DML, chương trình con, trạng thái lớp hai và sao chép logic thành các mô-đun tĩnh có thể được điều khiển bởi máy chủ giao thức wire.

## Vấn đề nó giải quyết

Ngăn xếp thực thi của PostgreSQL lớn hơn nhiều so với bản thân giao thức wire. Việc trộn lẫn engine và máy chủ giao thức vào cùng một gói lớp ứng dụng sẽ buộc các engine khác phải liên kết với bộ phân tích và bộ thực thi này, đồng thời làm lớp ứng dụng phình to đến mức khó rà soát.

Crate này chỉ giữ lại phần engine PostgreSQL:

- Lưu trữ bền vững catalog, catalog tenant và bộ đệm descriptor
- Chuỗi thực thi đầy đủ của phiên làm việc `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, phân vùng, chỉ mục, trigger và chương trình con PL/pgSQL
- Trạng thái lớp hai (HNSW, GIN, tìm kiếm toàn văn, ghi tràn)
- Sao chép logic hai chiều và host mở rộng plugin

Keyspace độc lập với giao thức, đăng ký thay đổi catalog, GC và cấu hình lấy từ [`anydb_runtime`](https://crates.io/crates/anydb_runtime); máy chủ giao thức wire lấy từ `anydb_pg_server`.

## Cách sử dụng

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` liên kết xác thực tenant thực tế, sao chép đầu vào, đầu ra `pgoutput` và kiểu máy chủ giao thức wire; lớp ứng dụng đăng ký trực tiếp, không cần triển khai giữ chỗ.

## Tính năng

- Tính năng rỗng: bản thân engine
- `mock`: Kích hoạt trình giả lập TiKV/PD trong tiến trình, phục vụ kiểm thử và gỡ lỗi trên máy đơn
- `pg_abi`: Liên kết host mở rộng C bản địa
- `builtin_all` và các tính năng mở rộng riêng lẻ (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): Kích hoạt các mở rộng tích hợp sẵn

`mock` sẽ không được đưa vào bản phát hành.
