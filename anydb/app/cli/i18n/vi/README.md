# anydb_cli

`anydb` là điểm truy cập dòng lệnh thống nhất của anydb: vừa là client tương tác PostgreSQL v3 được triển khai hoàn toàn bằng Rust, vừa là công cụ vận hành toàn diện cho tenant, cơ sở dữ liệu, vai trò, sao chép và tính phí. Tên nhị phân là `anydb`, tên crate là `anydb_cli`, cố tình không phụ thuộc vào `app/embed`, do đó có thể xây dựng song song với engine nhúng.

Lớp giao thức tái sử dụng trực tiếp cơ chế phân khung và truyền TLS của [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), cùng gói khởi tạo, SCRAM-SHA-256, và mã hóa/giải mã `RowDescription` với `DataRow` của [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Các lệnh keyspace và kiểm tra được truy cập qua PD HTTP API v2, không cần khởi chạy runtime client TiKV.

## Tính năng

- Runtime `hio` đơn nhân, kết nối, TLS và các yêu cầu PD HTTP đều được xử lý trên cùng một nhân, không có trạng thái chia sẻ giữa các luồng.
- `clap_args` chịu trách nhiệm phân tích dòng lệnh, hỗ trợ tự động `--version` / `--help`; mỗi lệnh con đều có trang trợ giúp riêng.
- `serde_nt` đọc cấu hình NestedText; thứ tự ưu tiên cố định là dòng lệnh > biến môi trường > `.nt` > giá trị mặc định.
- Xác thực hỗ trợ cleartext, MD5 và SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` và `--no-tls` kiểm soát bảo mật truyền tải; `--no-tls` có ưu tiên cao nhất.
- Kết quả được xuất thống nhất dưới dạng bảng căn lề, CSV hoặc JSON; trong JSON, giá trị nguyên, số thực và boolean được giữ nguyên kiểu gốc, các giá trị khác được xuất dưới dạng chuỗi.
- Khi `42501` được máy chủ trả về, tiến trình thoát với mã khác không và in ra HINT có thể thực hiện được.

## Xây dựng và chạy

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Cũng có thể chạy trực tiếp:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Tùy chọn toàn cục

| Tùy chọn | Mô tả |
| --- | --- |
| `--host <HOST>` | Địa chỉ PostgreSQL / anydbd, mặc định `127.0.0.1` |
| `--port <PORT>` | Cổng, mặc định `5432` |
| `--user <USER>` | Vai trò đăng nhập, có thể viết dưới dạng `role@tenant` |
| `--password <PASSWORD>` | Mật khẩu; nếu không cung cấp sẽ đọc từ `PGPASSWORD` |
| `--database <DATABASE>` | Cơ sở dữ liệu mục tiêu |
| `--tenant <TENANT>` | Tenant của phiên; ưu tiên hơn tenant trong `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Tiền tố keyspace của API v2, mặc định `anydb` |
| `--pd <PD>` | Địa chỉ PD HTTP, mặc định `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Bắt buộc dùng văn bản thuần, bỏ qua `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, mặc định `table` |
| `--config <PATH>` | Đọc tệp cấu hình `.nt` |

`--keyspace-prefix` được cung cấp rõ ràng sẽ được gửi tới anydbd dưới dạng tham số khởi tạo `keyspace`, đồng thời được các lệnh con `keyspace` / `doctor` sử dụng để truy cập PD API v2.

Định tuyến đăng nhập tương thích với `pg/server`:

1. `--tenant` được truyền qua tham số khởi tạo `tenant` và `options=-c tenant=...`.
2. `--user role@tenant` trực tiếp giao tên vai trò phức hợp cho máy chủ phân tích.
3. TLS SNI sử dụng `--host`; khi chứng chỉ ghi đè theo quy ước `<tenant>.domain`, máy chủ sẽ lấy tenant dựa trên nhãn ngoài cùng bên trái.

## Tệp cấu hình

Ví dụ cấu hình NestedText:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout` chỉ được dùng làm giá trị dự phòng cho `statement_timeout` khi `tenant create` / `tenant set-timeout` không cung cấp rõ ràng bất kỳ tham số thời gian chờ nào. CLI không áp đặt giới hạn cứng toàn cục; giới hạn cuối cùng được lấy giá trị nhỏ nhất khác không trong bốn tầng: tenant, cơ sở dữ liệu, vai trò và phiên.

## Lệnh con

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` có thể lặp lại. Ở chế độ tương tác, câu lệnh kết thúc bằng `;`, `\q`, `quit`, `exit` để thoát. `RowDescription` và `DataRow` được phân tích trực tiếp bởi lớp giao thức; chế độ bảng sẽ thu thập các hàng để tính toán độ rộng cột; CSV / JSON cũng hỗ trợ tương tự.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` mặc định chỉ tải; nếu không có, thêm `--auto-create` để thực hiện `POST /pd/api/v2/keyspaces`. `state` sẽ trả về mã thoát khác không nếu trạng thái không phải là `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` thực thi `SET anydb.tenant` trong phiên hiện tại, không được lưu giữ sau khi tiến trình thoát; các lệnh tiếp theo cần truyền rõ ràng `--tenant acme`.

Các tham số thời gian chờ hỗ trợ hậu tố `ms`, `s`, `m`, `h`, `d`, tạo ra `CREATE TENANT ... WITH (...)` hoặc `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Khi `SET` vượt quá giới hạn của tenant hiện tại hoặc đặt giới hạn trong tenant thành `0`, máy chủ trả về `42501`; CLI hiển thị nguyên văn và gợi ý giảm giá trị hoặc liên hệ `TenantAdmin`. `RESET` khiến các tầng con kế thừa lại giới hạn của tenant.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Vai trò được lưu trữ trong `SYS_META_ROLE` (bảng vật lý 14), được cô lập theo tenant; các vai trò cùng tên không hiển thị trong các tenant khác. `--conn-limit` và giới hạn thời gian chờ cũng bị ràng buộc bởi trần của tenant.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` thực hiện phân trang keyset theo `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), tính toán tuần tự từng hàng mã băm XOF xác định 256 bit (`ihash`), mức sử dụng bộ nhớ là O(1). Mỗi khối so sánh số hàng và mã băm; tại điểm khác biệt đầu tiên, công cụ sẽ xuất ra số hàng đã xác minh và trả về mã thoát khác không. `--sslmode` / `--no-tls` có hiệu lực đồng thời cho cả hai đầu.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Truy vấn chỉ đọc `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` và `pg_billing_usage_daily`. Khi định dạng toàn cục là `table`, lệnh `export` tự động chuyển sang CSV; có thể dùng `--format json` để xuất ra JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Lần lượt kiểm tra phiên bản PD, trạng thái keyspace của API v2, số lượng Region, danh sách Store (bao gồm `slow_score` nếu PD cung cấp), cũng như khả năng kết nối văn bản thuần túy và phản hồi `SSLRequest` của cổng PostgreSQL. Nếu phát hiện lỗi ở PD, TiKV (số lượng Region hoặc trạng thái Store) hoặc PostgreSQL, hoặc nếu keyspace bị thiếu, chưa được kích hoạt, Store ngoại tuyến, tombstone hoặc `slow_score` cao hơn 1, công cụ sẽ trả về mã thoát khác không, nhưng kết quả chẩn đoán vẫn được xuất ra đầy đủ.

## Giải thích về TLS

- `disable`: Chỉ gửi `StartupMessage` dạng văn bản thuần túy.
- `allow`: Trước tiên gửi `StartupMessage` dạng văn bản thuần túy; nếu máy chủ từ chối (ví dụ `28000`), kết nối lại và nâng cấp lên TLS thông qua `SSLRequest`. Tương thích với libpq.
- `prefer`: Trước tiên gửi `SSLRequest`; nếu máy chủ chấp nhận thì nâng cấp lên TLS, nếu từ chối hoặc bắt tay thất bại thì chuyển về văn bản thuần túy.
- `require`: Bắt buộc phải nâng cấp lên TLS, nhưng không xác minh chứng chỉ (ngữ nghĩa tương tự libpq).
- `verify-ca`: Xác minh chuỗi chứng chỉ nhưng không xác minh tên máy chủ; `verify-full`: Xác minh cả chuỗi chứng chỉ và tên máy chủ. Chứng chỉ gốc ưu tiên đọc từ `SSL_CERT_FILE`, nếu không sẽ lần lượt tìm các bundle hệ thống phổ biến (các đường dẫn của Debian, RHEL, Alpine, v.v.), cuối cùng chuyển về thư mục `SSL_CERT_DIR`.

## Các giới hạn đã biết

- `repl slot-status` xuất ra LSN gốc của `pg_replication_slots`; độ trễ đầu cuối của `pgoutput` và `ResolvedTs` của TiKV yêu cầu kết nối trực tiếp với runtime TiKV/CDC, CLI này không thiết lập kết nối đó.
- `doctor` cung cấp thông tin về PD, keyspace, tổng số Region, tình trạng sức khỏe của Store (bao gồm `slow_score` do PD cung cấp) và khả năng kết nối đến cổng PG; phân tích phân bố Region và điểm nóng theo từng bảng cần thêm các giao diện thống kê của PD.

## Kiểm thử

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Phạm vi kiểm thử:

- Phân tích `clap_args`, thứ tự ưu tiên cấu hình `serde_nt`, `--sslmode` / `--no-tls` và định dạng mục tiêu `role@tenant`.
- Tạo SQL, phân tích thời lượng, định dạng JSON/CSV và logic băm theo khối.
- Sử dụng trình lắng nghe `pg/net` để xây dựng một máy trả lời mock PG Wire nhẹ: xác thực cleartext và SCRAM-SHA-256, `shell -c`, `billing current`, xác minh nguyên văn DDL `tenant create`, cũng như chuyển tiếp `42501`.
- `sslmode=allow` kết nối lại và nâng cấp lên TLS sau khi kết nối văn bản thuần túy bị từ chối bằng `28000`; kết nối vẫn có thể tái sử dụng sau khi `hash_page` xảy ra lỗi.
- Mô phỏng các điểm cuối PD và PG, xác minh rằng `doctor` trả về mã thoát khác không khi Store ngoại tuyến hoặc tải cao, số lượng Region bị thiếu, hoặc TLS bắt buộc bị từ chối.
