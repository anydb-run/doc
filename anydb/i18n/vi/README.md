# AnyDB

AnyDB là một cơ sở dữ liệu phân tán, đa giao thức được viết hoàn toàn bằng Rust. Được xây dựng trên kho lưu trữ khóa-giá trị [TiKV](https://github.com/tikv/tikv) và cơ chế lập lịch không khóa theo từng lõi, hiện tại AnyDB cung cấp PostgreSQL (PG) và Valkey (Redis) làm các dòng chính, đồng thời không ngừng củng cố nền tảng chung về tổ chức, danh mục, giao dịch, chỉ mục và thu gom rác. MariaDB (MySQL) và Oracle (IvorySQL) vẫn giữ nguyên bản triển khai và bài kiểm tra nhưng bị vô hiệu hóa mặc định và chuyển vào lộ trình phát triển.

AnyDB hợp nhất nhiều giao thức trên một nền tảng lưu trữ phân tán, đa người thuê và đo lường duy nhất, loại bỏ nhu cầu duy trì các cụm riêng biệt cho từng công cụ khác nhau. Nó cũng hỗ trợ mở rộng quy mô ngang trơn tru lên đến mức hàng chục triệu và có thể quản lý hàng triệu kết nối rảnh.

Ngoài việc hoạt động như một cơ sở dữ liệu chính độc lập, AnyDB có thể được gắn trực tiếp làm bản sao của một cơ sở dữ liệu chính PostgreSQL (PG) hoặc Valkey (Redis) hiện có để sao lưu ngoại vi, giảm tải phân tích chỉ đọc và di chuyển tăng dần. Các khả năng tương tự cho MariaDB và Oracle vẫn nằm trong lộ trình phát triển.

## Hỗ trợ Giao thức

PostgreSQL và Valkey được kích hoạt mặc định trên máy chủ và có thể được cắt giảm chọn lọc bằng các cờ tính năng Cargo. MariaDB và Oracle không thuộc bộ tính năng mặc định và yêu cầu bật chọn rõ ràng. Mỗi giao thức lắng nghe trên một cổng riêng và cô lập Keyspace của riêng mình bằng một tiền tố có thể cấu hình, cho phép một cụm TiKV duy nhất chứa nhiều phiên bản AnyDB mà không gây nhiễu lẫn nhau.

| Giao thức | Cổng mặc định | Cờ tính năng | Trạng thái mặc định | Phạm vị tương thích và sao chép |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Đã bật | Giao thức PostgreSQL 19 và sao chép logic hai chiều qua `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Đã bật | Giao thức Valkey 9.2 (mặc định RESP2, nâng cấp lên RESP3 qua `HELLO 3`), Lua 5.1/Hàm (mặc định RESP2, bật RESP3 qua `setresp(3)`), và sao chép `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Tắt, lộ trình | Giao thức MariaDB 11.8 và sao chép Binlog hai chiều |
| Oracle(IvorySQL) | `1521` | `oracle` | Tắt, lộ trình | Ngữ nghĩa dựa trên [IvorySQL](https://github.com/IvorySQL/IvorySQL), giao thức TNS và luồng thay đổi logic |

Các bài kiểm tra hồi quy đầu-cuối bao phủ khả năng tương thích quy trình cốt lõi với các ứng dụng và công cụ quản trị mã nguồn mở có sẵn tại [compat](https://atomgit.com/anydb/compat).

## Bản sao và Sao lưu ngoại vi

Bằng cách nạp luồng sao chép gốc của mỗi giao thức, AnyDB có thể đồng bộ hóa dữ liệu với vai trò một bản sao mà không cần sửa đổi cơ sở dữ liệu chính hoặc mã ứng dụng hiện có:

- Sao lưu phục hồi sau thảm họa tại địa điểm khác: đăng ký nhận các thay đổi từ một cơ sở dữ liệu chính thượng nguồn qua các trung tâm dữ liệu và lưu trữ tập trung chúng trong cùng một cụm TiKV.
- Phân tán tải chỉ đọc và báo cáo: xử lý các truy vấn nghiệp vụ chỉ đọc, xuất dữ liệu thống kê và kéo bản sao lưu để giảm tải cho cơ sở dữ liệu chính nguồn.
- Ngăn ngừa vòng lặp hai chiều và chuyển đổi theo giai đoạn: sử dụng định danh nguồn gốc giao dịch để ngăn chặn vòng lặp sao chép, đồng thời hỗ trợ so sánh ghi kép và diễn tập chuyển đổi trong quá trình di chuyển.

## Đa người thuê và quản trị

- Cách ly tổ chức và cơ sở dữ liệu: hỗ trợ định danh tổ chức `u64` và định danh cơ sở dữ liệu `u64`. Một tổ chức không hoạt động chỉ tiêu thụ khoảng 1 KB siêu dữ liệu và không được cấp các luồng riêng hoặc các Vùng trống.
- Lập lịch kết nối và khử nước: triển khai ghim theo lõi và vòng lặp sự kiện mạng không khóa bằng [hio](https://crates.io/crates/hio). Trạng thái kết nối không hoạt động có thể được khử nước và tạm giữ để kiểm soát mức bộ nhớ tối thiểu.
- Quản trị thời gian chờ bốn cấp: giá trị nhỏ nhất khác không trong số các cấp tổ chức, cơ sở dữ liệu, người dùng và phiên được dùng làm giới hạn thời gian chờ, cung cấp ràng buộc đồng nhất đối với truy vấn chậm và giao dịch chạy dài.
- Đo lường mức sử dụng và phân bổ chi phí: cung cấp thống kê thời gian thực về lượt đọc-ghi, tài nguyên tính toán và dung lượng lưu trữ theo tổ chức, cơ sở dữ liệu và người dùng, giúp dễ dàng xây dựng hệ thống tính phí đa tổ chức.

## Container quy mô lớn và phân đoạn từ tiếng Trung

- Lưu trữ hàng trăm triệu container: các container Hash, Set, ZSet, List, Stream và Bitmap trong Valkey (Redis) được chia thành các khóa con có phiên bản và lưu trữ trong TiKV. Các container lớn được xóa thông qua chuyển đổi phiên bản kết hợp với dọn dẹp nền bất đồng bộ, trong khi việc đánh thức các hàng đợi chặn được điều khiển bởi luồng thay đổi và thông báo giữa các lõi.
- Phân đoạn từ tiếng Trung và tìm kiếm toàn văn: cả tìm kiếm toàn văn SQL và Valkey Search đều sử dụng [mcut](https://crates.io/crates/mcut) để phân đoạn từ tiếng Trung và [lexf](https://crates.io/crates/lexf) để chuẩn hóa dạng từ nhằm xây dựng chỉ mục đảo.

## Lộ trình: MariaDB và Oracle

Phạm vi bàn giao hiển thị cho người dùng trong giai đoạn này bao gồm PostgreSQL, Valkey và nền tảng chung. Các bộ giao thức, phương ngữ, chế độ xem hệ thống, sao chép và tương thích của MariaDB và Oracle vẫn được giữ trong kho lưu trữ và cổng kiểm thử hồi quy, nhưng không thuộc về bản phân phối mặc định:

- Các tính năng Cargo mặc định của `app/srv` và `app/embed` chỉ bao gồm `pg`, `valkey`, `builtin_all` và `pg_abi`; việc xây dựng MariaDB hoặc Oracle yêu cầu thêm tính năng `mariadb` hoặc `oracle` một cách rõ ràng.
- Các cấu hình container và phát triển cục bộ mặc định đặt `mariadb.enabled` và `oracle.enabled` thành `false`; các cấu hình tích hợp chuyên dụng có thể bật lại chúng.
- Các thẻ tác vụ của chúng nằm trong `issue/next/`, được nhóm theo bộ tương thích, quản trị, sao chép, ứng dụng hệ sinh thái và hiệu năng. Dòng chính hiện tại không phân bổ các luồng đồng thời cho chúng.
- `./test.sh` và `./sh/clippy.sh` tiếp tục sử dụng `--all-features`, do đó các bài kiểm tra hiện có cho cả hai công cụ vẫn đóng vai trò là cổng kiểm thử hồi quy chứ không phải mục tiêu chấp nhận hiện tại.

Việc bật lại chúng đòi hỏi phải xử lý hết tồn đọng P0/P1 của PostgreSQL, Valkey và nền tảng chung, cung cấp ít nhất một lộ trình chấp nhận ứng dụng thực tế có thể tái hiện, và xác nhận rằng chúng không chiếm lại các đường dẫn thực thi hoặc giao thức dùng chung.

## Cấu trúc mô-đun

| Thư mục | Trách nhiệm |
| --- | --- |
| `core/` | Các kiểu độc lập với giao thức, mã hóa số học, tuần tự hóa bộ ba và đánh giá biểu thức theo kiểu vector |
| `codec/` | Công cụ mã hóa nhị phân và tạo mã |
| `kv/` | Lớp truyền tải TiKV gRPC, kiểm soát luồng, các trình xử lý Keyspace và điều phối giao dịch |
| `engine/` | Siêu dữ liệu danh mục, AutoID, chỉ mục, lưu trữ giao dịch, DDL trực tuyến, phân vùng và tìm kiếm toàn văn |
| `pg/` | Giao thức mạng PostgreSQL, đầu vào mạng, SPI, sao chép logic và máy chủ |
| `sql/` | Phân tích cú pháp SQL, bộ tối ưu hóa, tạo kế hoạch thực thi, chế độ xem hệ thống, ngôn ngữ thủ tục và trình kích hoạt |
| `plugin/` | Các plugin mở rộng tích hợp sẵn và bộ chuyển đổi tương thích PG C ABI |
| `app/` | Môi trường chạy nhúng, tiến trình nền dịch vụ và các công cụ dòng lệnh |
| `tests/` | Các đánh giá tương thích cốt lõi và các trường hợp kiểm thử xác thực đầu cuối |

## Bắt đầu nhanh bằng container

Sao chép kho lưu trữ triển khai container [AnyDB độc lập](https://github.com/anydb-run/docker) để khởi chạy một cụm demo hoặc môi trường phát triển cục bộ với bảng điều khiển tích hợp chỉ bằng một cú nhấp chuột:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Cụm lõi tối giản (lưu trữ dữ liệu được gắn tại ./data/pd và ./data/tikv)
./up.js

# Hoặc khởi chạy môi trường phát triển cục bộ một cú nhấp chuột với pgAdmin 4 không cần mật khẩu và bảng điều khiển phpMyAdmin
./dev.js
```

Đối với mạng ở Trung Quốc đại lục, bạn có thể sử dụng URL AtomGit `https://atomgit.com/anydb/docker.git` thay thế; xem [docker](https://atomgit.com/anydb/docker) để biết thêm thông tin về các tùy chọn và tham số cấu hình.

## Xây dựng và Chạy

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Các tệp cấu hình sử dụng định dạng [NestedText](https://nestedtext.org/) và được phân tích bởi [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: Tên Keyspace của API v2.
- `auto_create_keyspace`: có tự động tạo Keyspace thông qua PD nếu không tồn tại hay không.
- `worker_core_cnt`: số lượng lõi worker. Một lõi cơ sở hạ tầng bổ sung sẽ được tự động cấp phát cho CDC và GC.
- `plain_listen`: địa chỉ lắng nghe cho các dịch vụ văn bản thuần.
- `admin_listen`: địa chỉ lắng nghe cho giao diện quản trị và các chỉ số giám sát.
- `default_org_timeout`: mẫu thời gian chờ mặc định cho các org mới được tạo, tính bằng mili giây (`0` có nghĩa là không giới hạn).
- `tls_mode`: chế độ bảo mật truyền tải; hỗ trợ `disabled`, `allow`, và `require`.
- `tikv.pd_endpoint_li`: danh sách các địa chỉ nút PD được phân tách bằng dấu phẩy.

Xem [bench](https://atomgit.com/anydb/bench) để biết các bài kiểm tra tải hiệu năng và kết quả so sánh.
