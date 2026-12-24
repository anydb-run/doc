# anydb_cli

`anydb` là điểm vào CLI thống nhất của anydb: nó vừa là client tương tác thuần Rust cho PostgreSQL v3, vừa là công cụ vận hành tổng hợp dành cho tổ chức, cơ sở dữ liệu, vai trò, nhân bản và hóa đơn. Nháy thực thi đặt tên `anydb`, crate đặt tên `anydb_cli`, và cố ý tránh phụ thuộc `app/embed` để có thể xây song song với engine nhúng.

Tầng giao thức tái sử dụng trực tiếp định dạng khung và truyền TLS trong [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), cùng mã hóa/giải mã gói khởi động, SCRAM-SHA-256, `RowDescription` và `DataRow` trong [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Lệnh không gian khóa và kiểm tra sức khỏe truy cập qua PD HTTP API v2, không cần khởi tạo runtime client TiKV.

## Tính năng

- Dưới runtime `hio` đơn nhân, kết nối, TLS và yêu cầu PD HTTP đều xử lý trên nhân hiện tại, giữa các luồng không chia sẻ trạng thái.
- `clap_args` chịu trách nhiệm phân tích dòng lệnh, hỗ trợ tự động cung cấp `--version` / `--help`; mỗi lệnh con đều có trang trợ giúp riêng.
- `serde_nt` dùng để đọc cấu hình NestedText; thứ tự ưu tiên cố định: dòng lệnh > biến môi trường > tệp `.nt` > giá trị mặc định.
- Xác thực hỗ trợ văn bản rõ, MD5 và SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` và `--no-tls` dùng để kiểm soát bảo mật truyền tải; trong đó `--no-tls` có ưu tiên cao nhất.
- Kết quả thống nhất xuất ra dưới dạng bảng căn thẳng, CSV hoặc JSON; trong JSON, số nguyên, số dấu phẩy động và giá trị boolean giữ nguyên kiểu gốc, mọi giá trị còn lại đều xuất ra dưới dạng chuỗi.
- Khi máy chủ trả về `42501`, tiến trình sẽ kết thúc với mã thoát khác 0 và in ra một dòng HINT có thể thực thi.

## Xây dựng và chạy

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Quý vị cũng có thể chạy trực tiếp:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Tùy chọn toàn cục

| Tùy chọn | Mô tả |
| --- | --- |
| `--host <HOST>` | Địa chỉ PostgreSQL / anydbd, mặc định `127.0.0.1` |
| `--port <PORT>` | Cổng, mặc định `5432` |
| `--user <USER>` | Vai trò đăng nhập, có thể viết dưới dạng `role@org` |
| `--password <PASSWORD>` | Mật khẩu; nếu không cung cấp sẽ đọc từ `PGPASSWORD` |
| `--database <DATABASE>` | Cơ sở dữ liệu mục tiêu |
| `--org <ORG>` | Tổ chức phiên; ưu tiên cao hơn tổ chức trong `role@org` |
| `--keyspace-prefix <PREFIX>` | Tiền tố không gian khóa API v2, mặc định `anydb` |
| `--pd <PD>` | Địa chỉ HTTP PD, mặc định `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Buộc dùng truyền tải văn bản rõ, bỏ qua `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; mặc định `table` |
| `--config <PATH>` | Đọc một tệp cấu hình `.nt` |

`--keyspace-prefix` được cung cấp tường minh sẽ được truyền cho anydbd dưới dạng tham số khởi động `keyspace`, đồng thời dùng cho lệnh con `keyspace` / `doctor` để truy cập PD API v2.

Định tuyến đăng nhập giữ nhất quán với `pg/server`:

1. `--org` được truyền qua tham số khởi động `org` và `options=-c org=...`.
2. `--user role@org` truyền tên vai trò kép trực tiếp cho máy chủ để phân tích.
3. TLS SNI sử dụng `--host`; khi chứng chỉ bao phủ quy ước `<org>.domain`, máy chủ sẽ phân tích org từ nhãn trái cùng.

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

`default_org_timeout` chỉ đóng vai trò giá trị dự phòng cho `statement_timeout` khi không chỉ định tường minh tham số thời gian chờ trong `org create` / `org set-timeout`. CLI không đặt giới hạn cứng toàn cục; ràng buộc thực sự áp dụng là giá trị khác 0 nhỏ nhất trong các tầng org, cơ sở dữ liệu, vai trò và phiên.

## Lệnh con

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` có thể dùng lặp lại. Ở chế độ tương tác, câu lệnh kết thúc bằng `;`, `\q`, `quit` hoặc `exit` để thoát phiên. `RowDescription` và `DataRow` được tầng giao thức phân tích trực tiếp; chế độ bảng thu thập các dòng để tính chiều rộng cột; định dạng CSV / JSON cũng được hỗ trợ.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` mặc định chỉ thực thi thao tác nạp; nếu keyspace không tồn tại, có thêm `--auto-create` để gửi yêu cầu `POST /pd/api/v2/keyspaces`. Khi trạng thái không phải `ENABLED`, `state` sẽ trả về mã thoát khác 0.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` sẽ thực thi `SET anydb.org` trong phiên hiện tại, nhưng thiết lập này không được giữ sau khi tiến trình thoát; các lệnh tiếp theo nên truyền tường minh `--org acme`.

Tham số thời gian chờ hỗ trợ hậu tố `ms`, `s`, `m`, `h` và `d`, sinh ra `CREATE ORG ... WITH (...)` hoặc `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Khi `SET` vượt giới hạn hiện tại của tổ chức, hoặc đặt giới hạn nội bộ tổ chức thành `0`, máy chủ trả về `42501`; CLI hiển thị nguyên lỗi và gợi ý giảm giá trị hoặc liên hệ `OrgAdmin`. `RESET` sẽ khiến các tầng con kế thừa lại giới hạn của tổ chức.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Vai trò lưu trong `SYS_META_ROLE` (bảng vật lý 14), tách biệt theo tổ chức; vai trò cùng tên ở tổ chức khác không hiển thị. `--conn-limit` và giới hạn thời gian chờ cũng bị ràng buộc bởi giới hạn của tổ chức.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` thực thi phân trang theo tập khóa qua `ORDER BY <pk>` (tức `WHERE (pk...) > (last_pk...)`), tính toán tuần tự dòng một băm XOF xác định 256-bit (`ihash`) với bộ nhớ O(1). Mỗi khối so sánh số dòng và giá trị băm; lần phát hiện khác biệt đầu tiên, in ra số dòng đã xác nhận và trả về mã thoát khác 0. `--sslmode` / `--no-tls` được áp dụng đồng thời cho cả hai đầu.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Các truy vấn chỉ đọc đối với `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` và `pg_billing_usage_daily`. Khi định dạng toàn cục là `table`, `export` sẽ tự động chuyển về CSV; sử dụng `--format json` để xuất ra JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Lần lượt kiểm tra phiên bản PD, trạng thái không gian khóa API v2, số lượng Region, danh sách Store (nếu PD cung cấp `slow_score` thì cũng kiểm tra), cùng kết nối văn bản thuần túy và phản hồi `SSLRequest` trên cổng PostgreSQL. Khi thăm dò PD, TiKV (số lượng Region hoặc trạng thái Store) hay PostgreSQL thất bại, hoặc không gian khóa bị thiếu/vô hiệu hóa, Store ngoại tuyến/bị đánh dấu tombstone, hay `slow_score` vượt quá 1, chương trình sẽ trả về mã thoát khác không; tuy nhiên, đầu ra chẩn đoán đầy đủ vẫn được tạo ra.

## Ghi chú liên quan đến TLS

- `disable`: Chỉ gửi `StartupMessage` dạng văn bản thuần túy.
- `allow`: Trước tiên gửi `StartupMessage` dạng văn bản thuần túy; nếu máy chủ từ chối (ví dụ trả về `28000`), kết nối lại và nâng cấp lên TLS thông qua `SSLRequest`. Hành vi tương đồng với libpq.
- `prefer`: Trước tiên gửi `SSLRequest`; nếu máy chủ chấp nhận thì nâng cấp lên TLS, nếu bị từ chối hoặc bắt tay thất bại thì chuyển về kết nối văn bản thuần túy.
- `require`: Bắt buộc nâng cấp TLS nhưng không xác minh chứng chỉ (ngữ nghĩa tương đồng với libpq).
- `verify-ca`: Xác minh chuỗi chứng chỉ nhưng không xác minh tên máy chủ; `verify-full`: Xác minh cả chuỗi chứng chỉ lẫn tên máy chủ. Đầu tiên đọc chứng chỉ gốc từ `SSL_CERT_FILE`; nếu không tìm thấy, lần lượt thử các gói chứng chỉ hệ thống phổ biến (Debian, RHEL, Alpine và các đường dẫn khác), cuối cùng chuyển về thư mục `SSL_CERT_DIR`.

## Các hạn chế đã biết

- `repl slot-status` trả về LSN gốc trong `pg_replication_slots`; độ trễ đầu cuối của `pgoutput` và `ResolvedTs` của TiKV đòi hỏi kết nối trực tiếp với môi trường chạy TiKV/CDC, mà CLI này không thiết lập kết nối như vậy.
- `doctor` sẽ báo cáo trạng thái PD, không gian khóa, tổng số Region, sức khỏe Store (bao gồm `slow_score` do PD cung cấp) và khả năng truy cập cổng PG; phân bố Region ở cấp bảng và phát hiện điểm nóng cần thêm giao diện thống kê của PD.

## Kiểm thử

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Phạm vi bao phủ kiểm thử:

- Phân tích `clap_args`, thứ tự ưu tiên cấu hình `serde_nt`, `--sslmode` / `--no-tls` và định dạng mục tiêu `role@org`.
- Sinh SQL, phân tích thời lượng, định dạng JSON/CSV và logic phân mảnh theo băm.
- Trình phản hồi mô phỏng PG Wire nhẹ được xây dựng dựa trên trình lắng nghe `pg/net`: hỗ trợ xác thực văn bản thuần túy và SCRAM-SHA-256, `shell -c`, `billing current`, xác minh truyền thẳng DDL `org create` và truyền thẳng `42501`.
- `sslmode=allow` sẽ kết nối lại và nâng cấp lên TLS sau khi kết nối văn bản thuần túy bị từ chối do lỗi `28000`; ngay cả khi xảy ra lỗi `hash_page`, kết nối vẫn có thể tái sử dụng.
- Mô phỏng các điểm cuối PD và PG để xác minh xem `doctor` có trả về mã thoát khác không khi Store ngoại tuyến hoặc quá tải, thiếu số đếm Region, hoặc TLS cần thiết bị từ chối.
