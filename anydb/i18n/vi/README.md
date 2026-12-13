# AnyDB

AnyDB là cơ sở dữ liệu phân tán đa giao thức được viết hoàn toàn bằng Rust, xây dựng dựa trên lưu trữ khóa-giá trị [TiKV](https://github.com/tikv/tikv) và lịch trình không khóa trên mỗi lõi, hỗ trợ bản địa bốn giao thức: PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) và Valkey(Redis).

Nó hội tụ nhiều giao thức lên cùng một nền tảng lưu trữ phân tán, đa thuê bao và đo lường, tránh việc phải duy trì cụm riêng cho từng engine; đồng thời hỗ trợ mở rộng ngang mượt mà dưới quy mô mười triệu và quản lý kết nối rảnh ở quy mô hàng triệu.

Ngoài việc chạy như một CSDL chính độc lập, AnyDB cũng có thể được gắn trực tiếp làm CSDL phụ cho các CSDL chính PostgreSQL(PG), MariaDB(MySQL), Oracle, Valkey(Redis) hiện có, phục vụ sao lưu xa, phân luồng phân tích chỉ đọc và di chuyển dần.

## Hỗ trợ giao thức

Máy chủ mặc định kích hoạt toàn bộ giao thức, có thể cắt giảm theo nhu cầu qua công tắc tính năng Cargo; mỗi giao thức lắng nghe trên cổng độc lập và cách ly Keyspace của riêng mình theo tiền tố có thể cấu hình, do đó một cụm TiKV duy nhất có thể chứa nhiều instance AnyDB không can thiệp lẫn nhau.

| Giao thức | Cổng mặc định | Công tắc tính năng | Phạm vi tương thích và sao chép |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Giao thức PostgreSQL 19 và sao chép logic hai chiều `pgoutput` |
| MariaDB(MySQL) | `3306` | `mariadb` | Giao thức MariaDB 11.8 và sao chép Binlog hai chiều |
| Oracle(IvorySQL) | `1521` | `oracle` | Tham chiếu ngữ nghĩa [IvorySQL](https://github.com/IvorySQL/IvorySQL), giao thức TNS và luồng thay đổi logic |
| Valkey(Redis) | `6379` | `valkey` | Giao thức Valkey 9.2 (mặc định RESP2, hỗ trợ `HELLO 3` nâng cấp RESP3), Lua 5.1/Function (mặc định RESP2, hỗ trợ `setresp(3)` kích hoạt RESP3) và sao chép `PSYNC2`/AOF |

Kiểm thử hồi quy end-to-end về tính tương thích luồng chính với ứng dụng mã nguồn mở và công cụ phía quản trị nằm tại [compat](https://atomgit.com/anydb/compat).

## CSDL phụ và sao lưu xa

Nhờ luồng sao chép bản địa của từng giao thức, AnyDB có thể đồng bộ dữ liệu như CSDL phụ mà không cần thay đổi CSDL chính nghiệp vụ và mã ứng dụng hiện có:

- Sao lưu dự phòng thảm họa xa: đăng ký thay đổi từ CSDL chính upstream xuyên trung tâm dữ liệu, lưu trữ tập trung lên cùng một cụm TiKV.
- Phân luồng chỉ đọc và báo cáo: Tiếp nhận truy vấn chỉ đọc nghiệp vụ, xuất thống kê và kéo bản sao lưu, giảm tải cho cơ sở dữ liệu chính nguồn.
- Chống vòng lặp hai chiều và chuyển đổi canary: Tránh sao chép vòng lặp nhờ định danh nguồn giao dịch, hỗ trợ so sánh ghi kép và diễn tập chuyển đổi trong giai đoạn di chuyển.

## Đa người thuê và quản trị

- Cách ly người thuê và cơ sở dữ liệu: Hỗ trợ định danh người thuê cấp `u64` và cơ sở dữ liệu cấp `u64`; người thuê nhàn rỗi chỉ chiếm khoảng 1 KB siêu dữ liệu, không phân bổ luồng độc lập hay Region trống.
- Điều phối kết nối và tách nước: Dựa trên [hio](https://crates.io/crates/hio) thực hiện ràng buộc mỗi lõi và vòng lặp sự kiện mạng không khóa; trạng thái kết nối nhàn rỗi có thể tách nước và tạm giữ để kiểm soát mức bộ nhớ tối thiểu.
- Quản trị thời gian chờ bốn cấp: Lấy giá trị nhỏ nhất khác không theo bốn cấp người thuê, cơ sở dữ liệu, người dùng, phiên làm giới hạn trên thời gian chờ, thống nhất ràng buộc truy vấn chậm và giao dịch dài.
- Phân bổ chi phí sử dụng: Thống kê theo thời gian thực mức dùng đọc-ghi, tính toán và lưu trữ theo người thuê, cơ sở dữ liệu, người dùng, thuận tiện xây dựng hệ thống tính phí đa người thuê.

## Container quy mô lớn và phân từ tiếng Trung

- Lưu trữ container cấp hàng trăm triệu: Hash, Set, ZSet, List, Stream, Bitmap trong Valkey(Redis) được tách theo khóa con có phiên bản và lưu trong TiKV; xóa container lớn hoàn tất qua chuyển phiên bản kết hợp dọn dẹp bất đồng bộ nền, hàng đợi chặn được đánh thức bằng luồng thay đổi và thông báo liên lõi.
- Phân từ tiếng Trung và tìm kiếm toàn văn: Tìm kiếm toàn văn SQL và tìm kiếm Valkey cùng dùng [mcut](https://crates.io/crates/mcut) để phân từ tiếng Trung và [lexf](https://crates.io/crates/lexf) để hợp nhất hình từ, xây dựng chỉ mục đảo.

## Cấu trúc mô-đun

| Thư mục | Trách nhiệm |
| --- | --- |
| `core/` | Kiểu độc lập giao thức, mã hóa số học, tuần tự hóa bộ và tính toán biểu thức vector hóa |
| `codec/` | Công cụ mã hóa nhị phân và tạo mã |
| `kv/` | Lớp truyền gRPC TiKV, kiểm soát luồng, trình xử lý Keyspace và điều phối giao dịch |
| `engine/` | Siêu dữ liệu thư mục, AutoID, chỉ mục, lưu trữ giao dịch, DDL trực tuyến, phân vùng và tìm kiếm toàn văn |
| `pg/` | Giao thức dòng PostgreSQL, truy cập mạng, SPI, sao chép logic và máy chủ |
| `sql/` | Phân tích SQL, bộ tối ưu, sinh kế hoạch thực thi, chế độ xem hệ thống, ngôn ngữ thủ tục và trình kích hoạt |
| `plugin/` | Plugin mở rộng tích hợp và thích ứng tương thích PG C ABI |
| `app/` | Môi trường chạy nhúng, tiến trình nền dịch vụ và công cụ dòng lệnh |
| `tests/` | Trường hợp đánh giá tương thích cốt lõi và xác thực đầu-cuối |

## Khởi động nhanh container

Clone repo triển khai container AnyDB độc lập [tại đây](https://github.com/anydb-run/docker) là có thể trải nghiệm cụm demo hoặc môi trường phát triển cục bộ có tích hợp bảng điều khiển với một nút bấm:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Cụm demo tối thiểu (dữ liệu được mount bền vững tại ./data/pd và ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Hoặc khởi động môi trường phát triển cục bộ một nút bấm có bảng điều khiển pgAdmin không cần mật khẩu
cd dev && ./up.js
```

Mạng nội địa có thể dùng thay thế bằng địa chỉ AtomGit `https://atomgit.com/anydb/docker.git`; xem thêm thông tin cấu hình và tham số tại [docker](https://atomgit.com/anydb/docker).

## Biên dịch và chạy

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Tệp cấu hình dùng định dạng [NestedText](https://nestedtext.org/) (được phân tích bởi [serde_nt](https://crates.io/crates/serde_nt)):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: Tên Keyspace của API v2.
- `auto_create_keyspace`: Có tự động tạo Keyspace qua PD khi chưa tồn tại hay không.
- `worker_core_cnt`: Số lõi làm việc, ngoài ra tự phân bổ 1 lõi hạ tầng phụ trách CDC và GC.
- `plain_listen`: Địa chỉ lắng nghe dịch vụ không mã hóa.
- `admin_listen`: Địa chỉ lắng nghe phía quản trị và chỉ số giám sát.
- `default_tenant_timeout`: Mẫu thời gian chờ mặc định cho người thuê mới tạo (mili giây, `0` nghĩa là không giới hạn).
- `tls_mode`: Chế độ bảo mật truyền, hỗ trợ `disabled`, `allow`, `require`.
- `tikv.pd_endpoint_li`: Danh sách địa chỉ nút PD ngăn cách bằng dấu phẩy.

Kết quả kiểm tra tải hiệu năng và so sánh xem tại [bench](https://atomgit.com/anydb/bench).
