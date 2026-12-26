<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/vi/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/vi/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/vi/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/vi/mobile.24.svg" width="100%" alt="Bấm để dùng thử AnyDB cơ sở dữ liệu phân tán đa giao thức" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB là cơ sở dữ liệu đa giao thức phân tán được viết hoàn toàn bằng Rust. Nó dựa trên [TiKV](https://github.com/tikv/tikv) key

Nó tích hợp nhiều giao thức trên cùng một nền tảng lưu trữ phân tán, đa người thuê và đo lường mức sử dụng, không cần duy trì các cụm riêng biệt cho từng engine. Nó hỗ trợ mở rộng ngang mượt mà, có thể mở rộng lên hàng chục triệu cấp độ và xử lý được hàng triệu kết nối rảnh rỗi.

Ngoài việc chạy như một cơ sở dữ liệu chính độc lập, AnyDB còn có thể được gắn trực tiếp làm bản sao của cơ sở dữ liệu chính PostgreSQL (PG) hoặc Valkey (Redis) hiện có, dùng để sao lưu từ xa, giải tải phân tích chỉ đọc và di chuyển tăng dần. Các khả năng tương đương cho MariaDB và Oracle vẫn nằm trong lộ trình phát triển.

## Hỗ trợ giao thức

PostgreSQL và Valkey được bật mặc định ở phía máy chủ, có thể tùy chỉnh theo nhu cầu thông qua cờ tính năng Cargo. MariaDB và Oracle không thuộc tập tính năng mặc định, cần bật một cách rõ ràng. Mỗi giao thức lắng nghe trên một cổng độc lập và cô lập không gian khóa riêng thông qua tiền tố có thể cấu hình, cho phép một cụm TiKV duy nhất vận hành nhiều phiên bản AnyDB mà không ảnh hưởng lẫn nhau.

| Giao thức | Cổng mặc định | Cờ tính năng | Trạng thái mặc định | Phạm vi tương thích và sao chép |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Đã bật | Giao thức PostgreSQL 19 và sao chép logic hai chiều dựa trên `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Đã bật | Giao thức Valkey 9.2 (mặc định RESP2, nâng cấp lên RESP3 thông qua `HELLO 3`), Lua 5.1/hàm (mặc định RESP2, bật RESP3 thông qua `setresp(3)`) và sao chép `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Đã tắt, trong lộ trình | Giao thức MariaDB 13.2 và sao chép Binlog hai chiều |
| Oracle(IvorySQL) | `1521` | `oracle` | Đã tắt, trong lộ trình | Ngữ nghĩa dựa trên [IvorySQL](https://github.com/IvorySQL/IvorySQL), giao thức TNS và luồng thay đổi logic |

Các bài kiểm tra hồi quy đầu cuối bao phủ tính tương thích với quy trình làm việc cốt lõi của các ứng dụng mã nguồn mở và công cụ quản lý, xem chi tiết tại [compat](https://atomgit.com/anydb/compat).

## Bản sao và sao lưu từ xa

Bằng cách tiếp nhận các luồng sao chép gốc của từng giao thức, AnyDB có thể đồng bộ dữ liệu dưới dạng bản sao mà không cần sửa đổi cơ sở dữ liệu chính hoặc mã ứng dụng hiện có:

- Sao lưu dự phòng thảm họa từ xa: Đăng ký các thay đổi từ cơ sở dữ liệu chính nguồn ở các trung tâm dữ liệu khác và lưu trữ tập trung chúng vào cùng một cụm TiKV.
- Phân luồng tải chỉ đọc và báo cáo: Xử lý các truy vấn nghiệp vụ chỉ đọc, xuất thống kê và tải xuống bản sao lưu để giảm tải cho cơ sở dữ liệu chính nguồn.
- Ngăn vòng lặp hai chiều và chuyển giao từng giai đoạn: Sử dụng định danh nguồn giao dịch để ngăn vòng lặp sao chép, hỗ trợ so sánh ghi kép và diễn tập chuyển giao trong quá trình di chuyển.

## Đa người thuê và quản trị

- Cô lập tổ chức và cơ sở dữ liệu: Hỗ trợ định danh tổ chức `u64` và định danh cơ sở dữ liệu `u64`. Các tổ chức rảnh rỗi chỉ tiêu thụ khoảng 1 KB siêu dữ liệu, không cấp phát luồng chuyên dụng hay Region trống.
- Lập lịch kết nối và khử nước trạng thái: Sử dụng [hio](https://crates.io/crates/hio) để thực hiện gán với từng lõi và vòng lặp sự kiện mạng không khóa. Trạng thái kết nối rảnh rỗi có thể được khử nước và tạm dừng, giúp kiểm soát mức bộ nhớ cơ bản trong phạm vi hợp lý.
- Quản trị thời gian chờ bốn cấp: Lấy giá trị nhỏ nhất khác không ở các cấp tổ chức, cơ sở dữ liệu, người dùng và phiên làm giới hạn thời gian chờ, áp dụng ràng buộc thống nhất cho truy vấn chậm và giao dịch dài.
- Đo lường mức sử dụng và phân bổ chi phí: Thống kê mức sử dụng đọc-ghi, tính toán và lưu trữ theo thời gian thực theo tổ chức, cơ sở dữ liệu và người dùng, tạo điều kiện xây dựng hệ thống tính phí đa tổ chức.

## Container siêu lớn và phân tích từ tiếng Trung

- Lưu trữ container hàng trăm triệu: Các container Hash, Set, ZSet, List, Stream và Bitmap trong Valkey (Redis) được tách thành các khóa con có phiên bản và lưu vào TiKV. Các container lớn được xóa bằng cách chuyển đổi phiên bản kết hợp với dọn dẹp nền bất đồng bộ, trong khi việc đánh thức hàng đợi bị chặn do luồng thay đổi và thông báo giữa các lõi điều khiển.
- Phân tích từ tiếng Trung và tìm kiếm toàn văn: Cả tìm kiếm toàn văn SQL và Valkey Search đều sử dụng [mcut](https://crates.io/crates/mcut) để phân tích từ tiếng Trung và [lexf](https://crates.io/crates/lexf) để chuẩn hóa hình thức từ, nhằm xây dựng chỉ mục đảo.

## Lộ trình: MariaDB và Oracle

Phạm vi bàn giao cho người dùng ở giai đoạn này bao gồm PostgreSQL, Valkey và các thành phần cơ sở dùng chung. Giao thức, phương ngữ, chế độ xem hệ thống, sao chép và bộ kiểm tra tương thích của MariaDB và Oracle vẫn được giữ trong kho mã nguồn và cổng kiểm tra hồi quy, nhưng không được bao gồm trong bản phát hành mặc định:

- Các tính năng Cargo mặc định của `app/srv` và `app/embed` chỉ bao gồm `pg`, `valkey`, `builtin_all` và `pg_abi`; để xây dựng MariaDB hoặc Oracle, cần bật rõ tính năng `mariadb` hoặc `oracle`.
- Cấu hình container và phát triển cục bộ mặc định đặt `mariadb.enabled` và `oracle.enabled` thành `false`; các cấu hình tích hợp chuyên dụng có thể bật lại chúng.
- Các thẻ nhiệm vụ liên quan nằm trong thư mục `issue/next/`, được nhóm theo các hạng mục như bộ kiểm tra tương thích, quản lý, sao chép, ứng dụng hệ sinh thái và hiệu năng. Dòng chính hiện tại chưa phân bổ kênh phát triển song song cho chúng.
- `./test.sh` và `./sh/clippy.sh` vẫn sử dụng `--all-features`, do đó các bài kiểm tra hiện có cho cả hai engine vẫn đóng vai trò cổng kiểm tra hồi quy chứ không phải mục tiêu chấp nhận hiện tại.

Để bật lại chúng, trước tiên cần hoàn thành các nhiệm vụ tồn đọng P0/P1 của PostgreSQL, Valkey và các thành phần cơ sở dùng chung, cung cấp ít nhất một lộ trình chấp nhận ứng dụng thực có thể tái hiện, và xác nhận rằng chúng sẽ không chiếm dụng lại bộ thực thi dùng chung hoặc đường dẫn giao thức.

## Cấu trúc mô-đun

| Thư mục | Trách nhiệm |
| --- | --- |
| `core/` | Kiểu độc lập với giao thức, mã hóa-giải mã khung, mã hóa số học, tuần tự hóa bộ, cấu trúc cơ sở tìm kiếm toàn văn và đánh giá biểu thức vector hóa |
| `net/` | Nguyên ngữ mạng dùng chung giữa các giao thức và lắp ráp bộ lắng nghe |
| `kv/` | Lớp truyền gRPC TiKV, bộ đồng xử lý, kiểm soát lưu lượng, trình xử lý Keyspace và điều phối giao dịch |
| `engine/` | Siêu dữ liệu danh mục, AutoID, chỉ mục, lưu trữ giao dịch, DDL trực tuyến, phân vùng, tìm kiếm toàn văn, danh mục tổ chức, đo lường mức sử dụng và bắt thay đổi |
| `sql/` | Các phương ngữ SQL, biểu diễn trung gian, tối ưu hóa kế hoạch, trình thực thi, máy ảo và trình kích hoạt |
| `db/pg/` | Giao thức PostgreSQL, phân tích cú pháp, liên kết, truy cập mạng, công cụ, chế độ xem hệ thống và sao chép logic |
| `db/valkey/` | Giao thức Valkey, lưu trữ, máy chủ, sao chép, hàng đợi, Lua, JSON và tìm kiếm |
| `db/mariadb/`, `db/oracle/` | Giao thức và triển khai MariaDB cùng Oracle trong lộ trình phát triển |
| `plugin/` | Các plugin mở rộng tích hợp sẵn và bộ thích ứng tương thích PG C ABI |
| `app/` | Môi trường chạy nhúng, tiến trình nền dịch vụ, giao diện quản lý và công cụ dòng lệnh |
| `dev/` | Đối tượng thay thế kiểm thử và môi trường chạy hỗ trợ phát triển |
| `tests/` | Các trường hợp kiểm thử đánh giá tương thích cốt lõi và xác thực đầu cuối |

## Bắt đầu nhanh bằng container

Sao chép [kho triển khai container AnyDB độc lập](https://github.com/anydb-run/docker), bạn có thể khởi động cụm trình diễn hoặc môi trường phát triển cục bộ có sẵn bảng điều khiển chỉ bằng một lệnh:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Cụm cốt lõi tối thiểu (dữ liệu được gắn bền vững vào ./data/pd và ./data/tikv)
./up.js

# Hoặc khởi động môi trường phát triển cục bộ một chạm, bao gồm bảng điều khiển pgAdmin 4 và phpMyAdmin không cần mật khẩu
./dev.js
```

Đối với mạng tại Trung Quốc đại lục, có thể thay thế bằng địa chỉ AtomGit `https://atomgit.com/anydb/docker.git`; để biết thêm thông tin về các tùy chọn cấu hình và tham số, hãy xem [docker](https://atomgit.com/anydb/docker).

## Biên dịch và chạy

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Chạy kiểm thử

Chạy `./test.sh` tại thư mục gốc của kho, kích hoạt toàn bộ tính năng, thực thi các bài kiểm thử thường quy và tổng hợp các mục thất bại. Khi phát triển, dùng `-p` để chọn gói, `--test` để chọn nhóm kiểm thử, tránh biên dịch các bài kiểm thử không liên quan. Có thể thêm đoạn tên trường hợp kiểm thử ở cuối.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Các trường hợp kiểm thử về quyền, lệnh, mạng, đường ống và lưu trữ của Valkey lần lượt nằm trong `access`, `command`, `network`, `pipeline` và `storage`. Thêm trường hợp kiểm thử mới vào thư mục tương ứng và đăng ký mô-đun trong `main.rs`. Các bài kiểm thử cần bộ cấp phát toàn cục độc lập phải được biên dịch riêng.

Giao diện quản lý có không gian làm việc độc lập; chạy `./app/admin/test.sh` để kiểm tra quyền và đọc ghi mức sử dụng cục bộ. Thêm `--all` để xác minh đồng thời việc mở kho thực, nhóm tính toán và quy trình đo lường; cần xây dựng `anydbd` trước.

### Cấu hình

Tệp cấu hình sử dụng định dạng [NestedText](https://nestedtext.org/), được phân tích bởi [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: Tiền tố không gian khóa dùng chung cho tất cả các engine trong API v2.
- `node_id`: Mã số duy nhất trên toàn hệ thống của nút tính toán.
- `auto_create_keyspace`: Khi không gian khóa chưa tồn tại, có tự động tạo thông qua PD hay không.
- `worker_core_cnt`: Số lõi dành cho tác vụ. Hệ thống sẽ tự động cấp thêm một lõi hạ tầng để phục vụ CDC và GC.
- `admin_listen`: Địa chỉ lắng nghe của giao diện quản trị và các chỉ số giám sát.
- `default_org_timeout`: Mẫu thời gian chờ mặc định cho tổ chức mới tạo, đơn vị là mili giây (`0` có nghĩa là không giới hạn).
- `tls_mode`: Chế độ bảo mật truyền dữ liệu; hỗ trợ `disabled`, `allow` và `require`, hai chế độ sau cần cấu hình đồng thời `tls_cert` và `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: Các khối cấu hình riêng cho từng engine, trong đó `enabled` điều khiển bật/tắt lắng nghe, còn `plain_listen` cấu hình địa chỉ lắng nghe dạng văn bản thuần túy.
- `valkey.inline_value_max_byte`: Giới hạn dung lượng lưu trữ inline cho giá trị; nếu vượt quá sẽ được chuyển sang đường dẫn phân mảnh.
- `tikv.pd_endpoint_li`: Danh sách các địa chỉ nút PD được phân tách bằng dấu phẩy.

## Phát hành tiền biên dịch và xây dựng đa nền tảng

Mỗi lần đẩy thẻ `pg-v*`, quy trình tự động sẽ xây dựng song song trong môi trường chứa Linux sáu gói phát hành cho Linux, macOS và Windows (MSVC) (`anydb.pg-<os>-<arch>.tar.zst` và `SHA256SUMS.txt`), rồi phát hành lên GitHub Releases.

Quy trình chạy thử xây dựng, xác thực và phát hành một chạm tại địa phương:

```bash
# Biên dịch chéo Docker tại địa phương và xác thực toàn bộ mục tiêu (mặc định dùng nguồn image ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Xem trước hoặc thực hiện phát hành một chạm (cập nhật VERSION, commit, gắn thẻ và đẩy lên GitHub qua SSH)
./dist.js --dry-run
./dist.js
```

Biến môi trường phân tầng (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), cập nhật image định kỳ và mô tả kịch bản quy trình tự động, xem chi tiết tại [Phát hành đa nền tảng và tích hợp liên tục](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Để xem kết quả kiểm tra áp lực và so sánh hiệu năng, vui lòng tham khảo [bench](https://atomgit.com/anydb/bench).
