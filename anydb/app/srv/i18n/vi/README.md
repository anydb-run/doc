# anydbd

`anydbd` là tiến trình daemon dịch vụ của anydb: liên kết trình lắng nghe PostgreSQL trên `N` nhân làm việc, do nhân Infra độc lập đảm nhận catalog CDC, GC và tính phí, đồng thời cung cấp endpoint quản lý Prometheus.

Nó hướng đến các kịch bản cần chạy dịch vụ tương thích PostgreSQL đa người thuê trên một máy hoặc trong container. Mỗi nhân làm việc liên kết trình lắng nghe `SO_REUSEPORT` riêng, không có bộ điều phối trung tâm; mỗi phiên chỉ thuộc về một nhân.

Khởi động cụm thực tế chạy qua `server::run_topology`: `anydb::run_topology` thiết lập cấu trúc liên kết `N + 1` (nhân Infra + nhân làm việc), mỗi nhân làm việc liên kết trình lắng nghe riêng, nhân làm việc đầu tiên đồng thời đảm nhận endpoint quản lý. Cấu hình `--mock` vẫn chạy `serve` đơn luồng, dùng để điều khiển trực tiếp trong kiểm thử có tính xác định.

Khi bật đồng thời nhiều tính năng engine, ngoài việc liên kết trình lắng nghe PostgreSQL, cùng một nhân làm việc còn liên kết các cổng mặc định cho engine còn lại theo mô tả `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`), tất cả giao thức dùng chung một vòng lặp sự kiện `hio`. Xử lý giao thức của engine không phải PostgreSQL sẽ do crate dịch vụ tương ứng kết nối sau; việc lắp ráp hiện tại phụ trách lắng nghe, số lượng nhân làm việc và tắt máy thanh lịch.

Tính năng `pg` bật đồng thời dịch vụ Wire và endpoint quản lý; khi chỉ bật `mariadb`, `oracle` hoặc `valkey`, `serve` chỉ liên kết cổng mặc định của engine tương ứng, endpoint quản lý không khả dụng. Mỗi tính năng đơn lẻ đều biên dịch độc lập, không kéo theo ngăn xếp giao thức không liên quan.

## Plugin tùy chỉnh

`ServerApp` mặc định tải tất cả mở rộng tích hợp được bật bởi tính năng hiện tại, và có thể chồng thêm mở rộng tùy chỉnh lên trên. Plugin không trạng thái do `with_auto_plugin` tự động cài đặt khi khởi động, `with_plugin` chỉ đăng ký mở rộng và chờ `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Ví dụ mở rộng tùy chỉnh")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Plugin giữ trạng thái nội bộ nhân như `Rc`, `Cell` dùng `with_plugin_factory` hoặc `with_auto_plugin_factory`; closure nhà máy truyền qua các nhân, bản thân thực thể plugin không yêu cầu `Send`, được mỗi nhân làm việc tái tạo:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Xem ví dụ đầy đủ tại `examples/custom_plugin.rs`.

Mở rộng tích hợp không cần thiết có thể cắt bớt trong `Cargo.toml`, đồng thời giữ lại tính năng engine cần thiết:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Bật những gì trong `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` thì chỉ biên dịch những đó; mở rộng không bật cùng phụ thuộc sẽ không vào tệp nhị phân.

## Xây dựng và chạy

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` dùng cụm có tính xác định trong tiến trình, phù hợp cho phát triển và kiểm thử tích hợp. Không có tham số này thì đọc `--pd-endpoint-li`, phân tích keyspace qua PD, phát hiện store và thiết lập client TiKV thực.

Dừng tiến trình dùng `SIGTERM` hoặc `SIGINT`: dịch vụ ngừng nhận kết nối mới, kết nối nhàn rỗi nhận `FATAL 57P01` rồi đóng; phiên vẫn hoạt động chờ tối đa `--shutdown-grace-ms`, hết thời gian thì hoàn tác qua token hủy và giải phóng.

`anydb_conn{state="active"|"idle"}` trên `/metrics` lấy từ từng `ServerStat`, phản ánh số phiên và kết nối đang chờ hiện tại, không phải số lần thực thi câu lệnh.

## Dòng lệnh

- `--config <PATH>`: đọc tệp cấu hình `.nt`.
- `--keyspace <NAME>`: tên keyspace API v2, mặc định `anydb`.
- `--keyspace-id <24-BIT>`: định danh keyspace tường minh.
- `--auto-create-keyspace <true|false>`: tạo keyspace qua PD API v2 khi không tồn tại, mặc định bật; chỉ định `false` tường minh ghi đè giá trị mặc định.
- `--worker-core-cnt <N>`: số nhân làm việc SQL; ngoài ra có 1 nhân Infra.
- `--pin-cpu-li <0,2,4>`: danh sách CPU liên kết tường minh.
- `--default-tenant-timeout <MS>`: mẫu thời gian tạo cho `CREATE TENANT`, mặc định `0` nghĩa là không giới hạn.
- `--tls-mode <disabled|allow|require>`: chế độ bảo mật truyền tải; `disabled` tường minh không bị cặp chứng chỉ ghi đè thành `allow`.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: chứng chỉ và khóa riêng của máy chủ.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: địa chỉ lắng nghe văn bản thuần và TLS độc lập; cả hai đồng thời có hiệu lực.
- `--admin-listen <ADDR>`: địa chỉ endpoint quản lý, mặc định `127.0.0.1:9187`.
- `--pg-port <PORT>`: cổng trong tên tệp socket cục bộ.
- `--uds-dir <DIR>`: thư mục socket cục bộ; sau khi thiết lập sẽ lắng nghe thêm `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: thời gian ân hạn khi tắt máy, mặc định `30000`.
- `--grpc-compression <none|gzip>` cùng `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: nén gRPC TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: bộ đệm AutoID.
- `--pd-endpoint-li <A,B>`: địa chỉ PD phân tách bằng dấu phẩy.
- `--mock`: dùng cụm có tính xác định trong tiến trình.

Độ ưu tiên cố định là: dòng lệnh > tệp `.nt` > mặc định tích hợp sẵn.

## Tệp cấu hình

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` và `autoid.max_entry` đều có thể sử dụng, hai tham số này tương đương nhau.

`default_tenant_timeout` chỉ ảnh hưởng đến mẫu thời gian tạo khi `CREATE TENANT` không chỉ định rõ giới hạn, chứ không phải giới hạn cứng trong quá trình vận hành.

## Giao diện quản lý

- `GET /healthz`: kiểm tra trạng thái sẵn sàng, trả về `ok`.
- `GET /livez`: kiểm tra trạng thái hoạt động, trả về `ok`.
- `GET /metrics`: dữ liệu dạng văn bản của Prometheus, bao gồm số lượng kết nối, độ trễ TSO, `slow_score` của TiKV, độ trễ CDC, ghi xóa dữ liệu tính phí, lùi lại paging/bucket, phân tích khóa, thử lại Region và độ trễ sao chép. Số lượng kết nối và số lượt yêu cầu lấy từ bộ đếm thời gian thực của các lõi làm việc, sẽ thay đổi ngay lập tức sau khi truy vấn.

Mỗi kết nối đến giao diện quản lý được xử lý trong một tác vụ riêng biệt; yêu cầu đọc đầu vào có giới hạn thời gian, số lượng kết nối đồng thời có giới hạn; máy khách phản hồi chậm sẽ không gây tắc nghẽn cho `/metrics`, `/healthz` hoặc `/livez`.

## Mạng và nhân hệ thống

Bộ lắng nghe bật `SO_REUSEPORT` và `TCP_DEFER_ACCEPT`, đồng thời thiết lập keep-alive và `TCP_USER_TIMEOUT` ở mức cố gắng hết sức cho các kết nối. Chỉ dựa vào tự động điều chỉnh của sysctl qua `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, không ép buộc `SO_RCVBUF`, nhằm tránh vô hiệu hóa cơ chế tự động điều chỉnh cửa sổ nhận dữ liệu.
