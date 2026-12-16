# anydb_cli

`anydb` là điểm truy cập dòng lệnh thống nhất cho anydb: đây vừa là một client tương tác thuần Rust cho PostgreSQL v3, vừa là công cụ vận hành toàn diện cho các tổ chức, cơ sở dữ liệu, vai trò, sao chép và thanh toán. Tên tệp nhị phân là `anydb`, tên crate là `anydb_cli`, và nó cố tình tránh phụ thuộc vào `app/embed` để có thể được xây dựng song song với engine nhúng.

Lớp giao thức tái sử dụng trực tiếp định dạng khung và giao thức truyền TLS từ [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), cùng các gói khởi tạo, SCRAM-SHA-256, `RowDescription` và mã hóa/giải mã `DataRow` từ [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Các lệnh không gian khóa và kiểm tra sức khỏe được truy cập qua PD HTTP API v2 và không yêu cầu khởi chạy môi trường thực hành TiKV client.

## Tính năng

- Trên môi trường thực hành `hio` đơn lõi, kết nối, TLS và yêu cầu PD HTTP đều được xử lý trên lõi hiện tại, không có trạng thái dùng chung giữa các luồng.
- `clap_args` xử lý phân tích dòng lệnh và hỗ trợ tự động `--version` / `--help`; mỗi lệnh con đều có trang trợ giúp riêng.
- `serde_nt` đọc cấu hình NestedText; thứ tự ưu tiên được cố định là dòng lệnh > biến môi trường > `.nt` > mặc định.
- Xác thực hỗ trợ văn bản rõ, MD5 và SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` và `--no-tls` điều khiển bảo mật truyền tải; `--no-tls` có ưu tiên cao nhất.
- Kết quả được xuất thống nhất dưới dạng bảng căn lề, CSV hoặc JSON; trong JSON, số nguyên, số dấu phẩy động và giá trị Boolean giữ nguyên kiểu gốc, còn tất cả các giá trị khác đều được xuất dưới dạng chuỗi.
- Khi máy chủ trả về `42501`, tiến trình thoát với mã khác không và in ra một HINT có thể hành động.

## Xây dựng và chạy

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Bạn cũng có thể chạy trực tiếp:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Tùy chọn toàn cục

| Tùy chọn | Mô tả |
| --- | --- |
| `--host <HOST>` | Địa chỉ PostgreSQL / anydbd, mặc định `127.0.0.1` |
| `--port <PORT>` | Cổng, mặc định `5432` |
| `--user <USER>` | Vai trò đăng nhập, có thể viết dưới dạng `role@org` |
| `--password <PASSWORD>` | Mật khẩu; nếu không cung cấp, sẽ đọc từ `PGPASSWORD` |
| `--database <DATABASE>` | Cơ sở dữ liệu mục tiêu |
| `--org <ORG>` | Tổ chức phiên; có ưu tiên cao hơn tổ chức trong `role@org` |
| `--keyspace-prefix <PREFIX>` | Tiền tố không gian khóa API v2, mặc định `anydb` |
| `--pd <PD>` | Địa chỉ HTTP PD, mặc định `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Buộc sử dụng văn bản thuần, bỏ qua `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; mặc định `table` |
| `--config <PATH>` | Đọc một tệp cấu hình `.nt` |

Một `--keyspace-prefix` được cung cấp rõ ràng sẽ được gửi đến anydbd dưới dạng tham số khởi tạo `keyspace` và đồng thời được các lệnh con `keyspace` / `doctor` sử dụng để truy cập PD API v2.

Việc định tuyến đăng nhập được điều chỉnh theo `pg/server`:

1. `--org` được truyền qua tham số khởi tạo `org` và `options=-c org=...`.
2. `--user role@org` truyền trực tiếp tên vai trò tổng hợp đến máy chủ để phân giải.
3. SNI TLS sử dụng `--host`; khi một chứng chỉ ghi đè quy ước `<org>.domain`, máy chủ sẽ phân giải org từ nhãn ngoài cùng bên trái.

## Tệp cấu hình

Ví dụ cấu hình NestedText:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` đóng vai trò là giá trị dự phòng cho `statement_timeout` chỉ khi không có tham số thời gian chờ nào được chỉ định rõ trong `org create` / `org set-timeout`. CLI không áp đặt giới hạn cứng toàn cục; giới hạn thực tế là giá trị nhỏ nhất khác không giữa các lớp org, cơ sở dữ liệu, vai trò và phiên.

## Lệnh con

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` có thể lặp lại. Ở chế độ tương tác, các câu lệnh kết thúc bằng `;`, còn `\q`, `quit` hoặc `exit` sẽ kết thúc phiên. `RowDescription` và `DataRow` được phân tích trực tiếp bởi lớp giao thức; chế độ bảng thu thập các hàng để tính độ rộng cột; CSV / JSON cũng được hỗ trợ.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` mặc định chỉ thực hiện tải; nếu keyspace không tồn tại, hãy thêm `--auto-create` để gửi yêu cầu `POST /pd/api/v2/keyspaces`. `state` trả về mã thoát khác không khi trạng thái không phải là `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` thực thi `SET anydb.org` trong phiên hiện tại và không được lưu giữ sau khi quá trình thoát; các lệnh tiếp theo nên truyền rõ `--org acme`.

Các tham số thời gian chờ hỗ trợ các hậu tố `ms`, `s`, `m`, `h` và `d`, tạo ra `CREATE ORG ... WITH (...)` hoặc `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Khi `SET` vượt quá giới hạn hiện tại của org hoặc đặt giới hạn nội bộ org thành `0`, máy chủ trả về `42501`; CLI hiển thị nguyên văn và đề xuất giảm giá trị hoặc liên hệ `OrgAdmin`. `RESET` khiến lớp con kế thừa lại giới hạn của org.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Các vai trò được lưu trữ trong `SYS_META_ROLE` (bảng vật lý 14) và được cô lập theo org; một vai trò có cùng tên sẽ không hiển thị trong các org khác. `--conn-limit` và các giới hạn thời gian chờ cũng bị ràng buộc bởi trần của org.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` thực hiện phân trang tập hợp khóa thông qua `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), tính toán luồng băm XOF xác định 256-bit (`ihash`) theo từng hàng với bộ nhớ O(1). Mỗi khối so sánh số hàng và băm; khi phát hiện sai khác đầu tiên, lệnh sẽ xuất ra số hàng đã xác minh và trả về mã thoát khác không. `--sslmode` / `--no-tls` được áp dụng đồng thời cho cả hai đầu.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Các truy vấn chỉ đọc đối với `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` và `pg_billing_usage_daily`. `export` tự động chuyển sang CSV khi định dạng toàn cục là `table`; sử dụng `--format json` để xuất dưới dạng JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Kiểm tra tuần tự phiên bản PD, trạng thái keyspace của API v2, số lượng Region, danh sách Store (bao gồm `slow_score` nếu PD cung cấp), kết nối plaintext và phản hồi `SSLRequest` trên cổng PostgreSQL. Mã thoát khác không sẽ được trả về khi các phép kiểm tra PD, TiKV (số lượng Region hoặc trạng thái Store) hay PostgreSQL thất bại, hoặc khi một keyspace bị thiếu hoặc vô hiệu hóa, một Store ngoại tuyến hoặc đã bị xóa, hoặc `slow_score` vượt quá 1; toàn bộ kết quả chẩn đoán vẫn được hiển thị.

## Ghi chú về TLS

- `disable`: Chỉ gửi `StartupMessage` dạng plaintext.
- `allow`: Đầu tiên gửi `StartupMessage` dạng plaintext; nếu máy chủ từ chối (ví dụ: `28000`), kết nối lại và nâng cấp lên TLS thông qua `SSLRequest`. Tương thích với libpq.
- `prefer`: Đầu tiên gửi `SSLRequest`; nâng cấp lên TLS nếu máy chủ chấp nhận, chuyển về plaintext nếu bị từ chối hoặc quá trình bắt tay thất bại.
- `require`: Nâng cấp TLS là bắt buộc, nhưng chứng chỉ không được xác thực (tương thích với ngữ nghĩa của libpq).
- `verify-ca`: Xác thực chuỗi chứng chỉ nhưng không xác thực tên miền; `verify-full`: xác thực cả chuỗi chứng chỉ và tên miền. Chứng chỉ gốc được đọc từ `SSL_CERT_FILE` trước; nếu không, các kho chứng chỉ hệ thống phổ biến (Debian, RHEL, Alpine và các đường dẫn khác) sẽ được kiểm tra tuần tự, cuối cùng chuyển về thư mục `SSL_CERT_DIR`.

## Các hạn chế đã biết

- `repl slot-status` xuất ra LSN thô từ `pg_replication_slots`; độ trễ đầu cuối cho `pgoutput` và `ResolvedTs` của TiKV yêu cầu kết nối trực tiếp đến môi trường chạy TiKV/CDC, mà CLI này không thiết lập.
- `doctor` báo cáo trạng thái PD, keyspace, tổng số Region, sức khỏe Store (bao gồm `slow_score` do PD cung cấp) và khả năng kết nối đến cổng PG; phân bố Region theo từng bảng và phát hiện điểm nóng yêu cầu thêm các giao diện thống kê của PD.

## Kiểm thử

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Phạm vi kiểm thử:

- Phân tích cú pháp `clap_args`, thứ tự ưu tiên cấu hình `serde_nt`, `--sslmode` / `--no-tls`, và định dạng mục tiêu `role@org`.
- Tạo SQL, phân tích cú pháp thời lượng, định dạng JSON/CSV và logic phân đoạn băm.
- Một trình phản hồi PG Wire mô phỏng nhẹ được xây dựng trên bộ lắng nghe `pg/net`: xác thực cleartext và SCRAM-SHA-256, `shell -c`, xác thực chuyển tiếp DDL `billing current` và `org create`, và chuyển tiếp mã `42501`.
- `sslmode=allow` kết nối lại và nâng cấp lên TLS sau khi plaintext bị từ chối với mã `28000`; kết nối vẫn có thể tái sử dụng sau lỗi `hash_page`.
- Simulates các endpoint PD và PG để xác minh rằng `doctor` trả về mã thoát khác không khi một Store ngoại tuyến hoặc quá tải, thiếu số lượng Region, hoặc TLS bắt buộc bị từ chối.
