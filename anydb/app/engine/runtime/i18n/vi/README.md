# anydb_runtime

Runtime cụm độc lập giao thức, chia sẻ trên mỗi nhân. Các frontend PostgreSQL, MariaDB, Oracle và Valkey dùng chung lớp này, tránh trường hợp frontend nào phụ thuộc ngược vào gói giao thức của frontend khác.

## Nó giải quyết vấn đề gì

Mỗi nhân trên một nút tính toán đều cần phân tích Keyspace, mở catalog, đọc tổ chức và mức sử dụng, đăng ký thay đổi catalog, và đẩy tiến điểm an toàn GC. Những khả năng này không liên quan đến giao thức truyền tải; đặt chúng bên trong gói giao thức sẽ buộc các engine phải phụ thuộc lẫn nhau.

Crate này chỉ giữ lại phần độc lập giao thức:

- Phân tích Keyspace năm chế độ xem (`<prefix>_sys` và bốn `<prefix>_<engine>`)
- Catalog, mặt phẳng tổ chức và tổng hợp mức sử dụng liên engine
- Đăng ký thay đổi catalog tuần tự và chiếu vô hiệu hóa liên nhân
- Đăng ký điểm an toàn PD và đẩy tiến hàng đợi GC catalog

## Cách sử dụng

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Cụm thực tế chuyển sang dùng `CoreClusterRuntime::connect_real`, các giao diện còn lại giữ nguyên.

## Tính năng

- Tính năng rỗng: chỉ dành cho đường dẫn TiKV/PD thực
- `mock`: kích hoạt trình mô phỏng TiKV/PD trong tiến trình, dùng cho kiểm thử và gỡ lỗi trên máy đơn lẻ
- `sql`: đi kèm môi trường thực thi SQL độc lập giao thức `SqlRuntimeEnv`, để các frontend phương ngữ SQL tái sử dụng

`mock` không đưa vào build phát hành; `sql` chỉ đưa vào ngữ cảnh thực thi, phương ngữ, phân từ, phân vùng và khóa tuple, không đưa vào bất kỳ trình phân tích giao thức nào.
