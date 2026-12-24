# anydbd

`anydbd` là tiến trình daemon dịch vụ của anydb: liên kết trình lắng nghe PostgreSQL trên `N` nhân làm việc, do nhân Infra độc lập đảm nhận catalog CDC, GC và tính phí, đồng thời cung cấp endpoint quản lý Prometheus.

Sản phẩm hướng đến các trường hợp cần chạy nhiều dịch vụ tương thích PostgreSQL đa tổ chức trên máy đơn hoặc trong container. Mỗi nhân công việc liên kết trình lắng nghe `SO_REUSEPORT` riêng, không có bộ điều phối trung tâm; mỗi phiên chỉ thuộc về một nhân.

Khởi động cụm thực tế đi qua `server::run_topology`: `anydb::run_topology` thiết lập cấu hình liên kết `N + 1` (nhân Infra + nhân công việc), mỗi nhân công việc liên kết trình lắng nghe riêng, nhân công việc đầu tiên đồng thời đảm nhận phía quản lý.

Khi bật đồng thời nhiều tính năng engine, ngoài việc liên kết trình lắng nghe PostgreSQL, cùng một nhân làm việc còn liên kết các cổng mặc định cho engine còn lại theo mô tả `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`), tất cả giao thức dùng chung một vòng lặp sự kiện `hio`. Xử lý giao thức của engine không phải PostgreSQL sẽ do crate dịch vụ tương ứng kết nối sau; việc lắp ráp hiện tại phụ trách lắng nghe, số lượng nhân làm việc và tắt máy thanh lịch.

Tính năng `pg` bật đồng thời dịch vụ Wire và endpoint quản lý; khi chỉ bật `mariadb`, `oracle` hoặc `valkey`, `serve` chỉ liên kết cổng mặc định của engine tương ứng, endpoint quản lý không khả dụng. Mỗi tính năng đơn lẻ đều biên dịch độc lập, không kéo theo ngăn xếp giao thức không liên quan.

## Quản lý tổ chức và nhóm tính toán

Triển khai chuyên dụng có thể đặt `ANYDB_VALKEY_PLANE=sys` để mở thư mục tổ chức, hoặc đặt thành `usage` để mở truy vấn mức sử dụng của tổ chức này. Hai chế độ được triển khai riêng, sử dụng không gian khóa và thông tin xác thực độc lập. Khi khởi động phải cung cấp `ANYDB_VALKEY_PASSWORD`. Nếu không thiết lập mục đích, trình lắng nghe thông thường không cung cấp các lệnh này. `SELECT` không thể chuyển đổi mục đích. Xem chi tiết tại [Giao diện quản lý](https://atomgit.com/anydb/anydb/tree/main/app/admin/api).

Trạng thái vô hiệu hóa tổ chức được lưu trong không gian khóa hệ thống. Khi thư mục PostgreSQL và thư mục hệ thống tách riêng, các nút công việc sẽ đăng ký thêm siêu dữ liệu tổ chức, khôi phục đăng ký theo tiến độ riêng. Valkey tái sử dụng luồng thay đổi hệ thống. Sau khi gửi lệnh vô hiệu hóa, các nút chỉ đóng kết nối cũ khi nhận được thông báo. Tài khoản quản lý và tài khoản đọc mức sử dụng được triển khai riêng cần thu hồi quyền độc lập.

Bản nguyên mẫu sử dụng định dạng ghi nhận tổ chức và cơ sở dữ liệu mới. Khi chuyển phiên bản, dùng không gian khóa trống để khởi tạo lại nhóm tính toán và quyền tài khoản. Dịch vụ không tự động di chuyển dữ liệu cũ.

Đồng thời thiết lập `ANYDB_POLICY_SOCKET` và `ANYDB_POLICY_PASSWORD` để các nhân công việc PostgreSQL và Valkey đọc thư viện quản lý qua socket cục bộ. Trước tiên dùng `anydb_admin::AdminExt::set_policy_password` để mở tài khoản chỉ đọc cho dịch vụ. Thiếu hoặc để trống một trong hai biến sẽ báo lỗi. Nếu cả hai đều không thiết lập, sử dụng nhóm mặc định cục bộ, giới hạn CPU mỗi yêu cầu là 1 giây.

Mỗi nhân công việc lưu cache thời hạn theo tổ chức và người dùng đã liên kết. Nhóm chỉ đọc của người dùng chưa liên kết là 1. Nền tảng dùng số hiệu nhóm để cấu hình băm `group`, tài khoản tổ chức chỉ đọc. Lần đọc đầu hợp nhất các yêu cầu đồng thời, khi cache trúng thì không cần chờ thư viện quản lý. Người dùng hoạt động kích hoạt làm mới nền sau khi cache đủ 2,5 giây, sau 5 giây bắt buộc phải lấy giá trị mới. Người dùng rảnh rỗi không kích hoạt thăm dò.

Đọc nhóm bao gồm chờ hàng đợi tối đa 2 giây, thời gian chờ không tính vào CPU nghiệp vụ. Không có chính sách hợp lệ thì từ chối thực thi, PostgreSQL sẽ hoàn tác giao dịch đang mở. Yêu cầu đã bắt đầu tiếp tục dùng ngân sách ban đầu. Cấu hình nhóm không thay đổi quyền thư viện hay mức sử dụng lịch sử.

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
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Trước tiên khởi động PD và TiKV. Chỉ định địa chỉ PD qua `--pd-endpoint-li` hoặc tệp cấu hình. Dịch vụ phân tích không gian khóa qua PD và kết nối TiKV; lần đầu tạo không gian khóa cần bật `--auto-create-keyspace`.

Dừng tiến trình dùng `SIGTERM` hoặc `SIGINT`: dịch vụ ngừng nhận kết nối mới, kết nối nhàn rỗi nhận `FATAL 57P01` rồi đóng; phiên vẫn hoạt động chờ tối đa `--shutdown-grace-ms`, hết thời gian thì hoàn tác qua token hủy và giải phóng.

`anydb_conn{state="active"|"idle"}` trên `/metrics` lấy từ từng `ServerStat`, phản ánh số phiên và kết nối đang chờ hiện tại, không phải số lần thực thi câu lệnh.

### Xây dựng gỡ lỗi

Trong không gian làm việc, bản xây dựng phát triển và kiểm thử của `anydb_srv` bật tối ưu hóa cấp một, giữ lại khẳng định gỡ lỗi và mở rộng ngoại lệ. Điều này giúp thu nhỏ bảng mở rộng ngăn xếp của bản xây dựng toàn giao thức, tránh vượt phạm vi độ lệch của định dạng mở rộng nén macOS.

Dùng `cargo build -p anydb_srv --all-features --bin anydbd` để xây dựng máy chủ, sau đó thực hiện `size -m target/debug/anydbd` để xem kích thước `__eh_frame`.

## Dòng lệnh

- `--config <PATH>`: đọc tệp cấu hình `.nt`.
- `--keyspace <NAME>`: tên keyspace API v2, mặc định `anydb`.
- `--keyspace-id <24-BIT>`: định danh keyspace tường minh.
- `--auto-create-keyspace <true|false>`: tạo keyspace qua PD API v2 khi không tồn tại, mặc định bật; chỉ định `false` tường minh ghi đè giá trị mặc định.
- `--worker-core-cnt <N>`: số nhân làm việc SQL; ngoài ra có 1 nhân Infra.
- `--pin-cpu-li <0,2,4>`: danh sách CPU liên kết tường minh.
- `--default-org-timeout <MS>`: Mẫu thời gian tạo cho `CREATE ORG`, mặc định `0` là không giới hạn.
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

Độ ưu tiên cố định là: dòng lệnh > tệp `.nt` > mặc định tích hợp sẵn.

## Tệp cấu hình

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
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
  flush_interval_ms: 60000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` và `autoid.max_entry` đều có thể sử dụng, hai tham số này tương đương nhau.

`default_org_timeout` chỉ ảnh hưởng đến mẫu thời gian tạo khi `CREATE ORG` không chỉ định rõ hạn mức, không phải giới hạn cứng thời gian chạy.

## Ghi hàng loạt mức sử dụng

`usage.flush_interval_ms` kiểm soát khoảng cách nền ghi mức sử dụng vào TiKV, mặc định 60 giây. Truy vấn kiểm tra giới hạn CPU theo thời gian thực dựa trên nhóm tính toán. Hai cấu hình độc lập.

Thư viện nghiệp vụ tổng hợp nano giây CPU luồng theo số người dùng ổn định, người dùng không xác định được liệt kê riêng. Lưu trữ tính theo thay đổi ròng cục bộ của mỗi tiến trình, kiểm tra mỗi phút xem tăng giảm có đạt 128 MB không, phần còn lại chờ đến đúng giờ UTC để gửi. Thư mục tổ chức và thư viện chuyên dụng truy vấn mức sử dụng không kết nối vào hàng đợi tính phí. Thống kê chẩn đoán phía quản lý hiển thị theo vai trò không còn ghi vào thư viện tính phí.

Cùng một bộ thu thập hợp nhất các phần tăng của các tổ chức, bắt đầu đếm sau khi nhận bản ghi đầu tiên. Truy vấn liên tục không trì hoãn việc gửi. Khi rảnh không ghi mức sử dụng cơ sở dữ liệu, mỗi nút của mỗi công cụ chỉ cập nhật tiến độ gửi vào đầu giờ. Khi số mục cần ghi đạt một nửa dung lượng, làm mới rõ hoặc tắt máy bình thường sẽ cố gắng gửi sớm. Mỗi lần làm mới chia khối theo không gian khóa mục tiêu, thất bại thì tái sử dụng số hiệu lô để thử lại.

Dịch vụ PostgreSQL đơn vòng lặp sự kiện thu thập phần tăng theo nhịp tim mỗi 10 giây và kiểm tra có hết hạn không. Với cấu hình mặc định, phần tăng vừa bỏ lỡ nhịp tim có thể phải chờ khoảng 70 giây mới bắt đầu ghi. Dịch vụ đa nhân đánh thức bộ thu thập khi nhận phần tăng.

Tắt máy PostgreSQL đa nhân sẽ chờ các nhân công việc hoàn tất và nhận các phần tăng còn lại. Valkey chờ bên ghi đăng ký trước khi lắng nghe nghiệp vụ; tắt máy bình thường chờ tối đa 1 giây để làm rỗng hàng đợi. Hết thời gian vẫn cố gắng gửi dữ liệu đã nhận và giữ trạng thái báo thiếu. Tiến trình thoát bất thường có thể mất các phần tăng chưa gửi. Rút ngắn khoảng cách có thể giảm cửa sổ rủi ro vận hành bình thường, nhưng cũng tăng số lần ghi.

## Công bố mức sử dụng từng cơ sở dữ liệu

Nền đáng tin cậy gọi `server::ledger::publish_database`, truyền kho lưu mức sử dụng không gian khóa nghiệp vụ, kết nối thư viện tính phí, biên nhận mở cơ sở dữ liệu đã xác minh qua thư mục và `end_hour`. Mỗi cơ sở dữ liệu do một tác vụ công bố xử lý theo trình tự thời gian. Truy vấn thông thường không kết nối thư viện tính phí.

- `end_hour` là giờ kết thúc không tính vào thống kê. Tổng lũy theo tháng dương lịch UTC, 0 giờ ngày 1 tháng sau dùng để quyết toán tháng trước.
- Tự động đọc tiến độ nút từ ảnh chụp nhanh TiKV của công cụ nghiệp vụ. Nút đang đăng ký, hoạt động và báo thiếu đều tham gia đối chiếu. Thời gian kết thúc yêu cầu vượt thời gian xác nhận của nút chậm nhất thì từ chối công bố. Dùng `TiKvUsageStore::source_progress` để kiểm tra. Lập lịch tự động nền và sửa lỗi báo thiếu vẫn cần tích hợp.
- Người dùng mặc định giữ giá trị không dù rảnh rỗi. Mức sử dụng chưa phân bổ liệt kê riêng dưới số người dùng không. Tổng hợp toàn cơ sở dữ liệu và chi tiết đến từ cùng một lần đọc, không được tính thu lặp. Công bố thất bại thì thử lại cùng lô trước.

Chạy `./app/admin/test.sh --ledger` tại thư mục gốc của kho. Cần có image Docker kiểm thử, `valkey-server` và `valkey-cli`. Có thể dùng `VALKEY_SERVER` để chỉ định đường dẫn chương trình. Script khởi động TiKV và Valkey tạm thời, xác minh phát lại hai nút, dung lượng qua tháng, từ chối báo cáo thiếu và truy vấn chỉ đọc; sau khi thoát thì dọn dẹp. Nếu chỉ định `ANYDB_TEST_PD` thì tái sử dụng cụm kiểm thử bên ngoài và giữ lại dữ liệu kiểm thử trong đó.

## Xác minh thu hồi nền của Valkey

Chạy `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test`, kiểm tra xem sau khi khởi động lại các tác vụ tồn đọng có được xóa hết không, sau mỗi vòng đạt giới hạn có thể tiếp tục ngay không, và khi rảnh có ngừng quét không. Dữ liệu phạm vi nhỏ được xóa từng khóa, dữ liệu phạm vi lớn có thể thu hồi theo lô. Kiểm tra đối chiếu hàng đợi chờ thu hồi; không thể suy ra số tác vụ đã xử lý hay dung lượng lưu trữ từ số lần xóa toàn bộ một đoạn.

## Giao diện quản lý

- `GET /healthz`: kiểm tra trạng thái sẵn sàng, trả về `ok`.
- `GET /livez`: kiểm tra trạng thái hoạt động, trả về `ok`.
- `GET /metrics`: dữ liệu dạng văn bản của Prometheus, bao gồm số lượng kết nối, độ trễ TSO, `slow_score` của TiKV, độ trễ CDC, ghi xóa dữ liệu tính phí, lùi lại paging/bucket, phân tích khóa, thử lại Region và độ trễ sao chép. Số lượng kết nối và số lượt yêu cầu lấy từ bộ đếm thời gian thực của các lõi làm việc, sẽ thay đổi ngay lập tức sau khi truy vấn.

Mỗi kết nối đến giao diện quản lý được xử lý trong một tác vụ riêng biệt; yêu cầu đọc đầu vào có giới hạn thời gian, số lượng kết nối đồng thời có giới hạn; máy khách phản hồi chậm sẽ không gây tắc nghẽn cho `/metrics`, `/healthz` hoặc `/livez`.

## Mạng và nhân hệ thống

Bộ lắng nghe bật `SO_REUSEPORT` và `TCP_DEFER_ACCEPT`, đồng thời thiết lập keep-alive và `TCP_USER_TIMEOUT` ở mức cố gắng hết sức cho các kết nối. Chỉ dựa vào tự động điều chỉnh của sysctl qua `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, không ép buộc `SO_RCVBUF`, nhằm tránh vô hiệu hóa cơ chế tự động điều chỉnh cửa sổ nhận dữ liệu.
