<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Nhấp để dùng thử cơ sở dữ liệu phân tán đa giao thức AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB là một cơ sở dữ liệu đa giao thức được viết hoàn toàn bằng Rust, được xây dựng trên một giao diện lưu trữ khóa–giá trị thống nhất, một môi trường chạy đơn nhân chia sẻ không dùng khóa và một công cụ lưu trữ cục bộ có mật độ cao.

Nó tích hợp nhiều giao thức trên nền tảng một công cụ lưu trữ thống nhất, hỗ trợ đa người dùng và đo lường mức sử dụng, loại bỏ nhu cầu duy trì các phiên bản riêng biệt cho từng công cụ. Nó hỗ trợ mở rộng quy mô mượt mà và tạm ngưng hàng triệu kết nối không hoạt động.

Ngoài việc chạy như một cơ sở dữ liệu chính độc lập, AnyDB còn có thể được gắn trực tiếp làm bản sao của một cơ sở dữ liệu chính PostgreSQL (PG) hoặc Valkey (Redis) hiện có để sao lưu từ xa, giảm tải phân tích chỉ đọc và di chuyển dữ liệu theo từng phần. Các tính năng tương đương cho MariaDB và Oracle vẫn đang trong kế hoạch phát triển.

## Hỗ trợ Giao thức

PostgreSQL và Valkey được bật mặc định trên máy chủ và có thể được tinh chỉnh theo yêu cầu thông qua các cờ tính năng của Cargo. MariaDB và Oracle không thuộc bộ tính năng mặc định và phải được bật một cách rõ ràng. Mỗi giao thức lắng nghe trên một cổng riêng và cô lập phạm vi dữ liệu chuyên dụng của mình thông qua các tiền tố không gian khóa, cho phép một phiên bản duy nhất chứa nhiều không gian làm việc mà không gây can thiệp lẫn nhau.

- PostgreSQL (`pg`, được bật mặc định, cổng mặc định `5432`): Giao thức PostgreSQL 19 và sao chép logic hai chiều dựa trên `pgoutput`.
- Valkey (`valkey`, được bật mặc định, cổng mặc định `6379`): Giao thức Valkey 9.2 (mặc định là RESP2, nâng cấp lên RESP3 thông qua `HELLO 3`), Lua 5.1/hàm (mặc định là RESP2, bật RESP3 thông qua `setresp(3)`), và sao chép `PSYNC2`/AOF.
- MariaDB (`mariadb`, bị tắt mặc định, trong kế hoạch phát triển, cổng mặc định `3306`): Giao thức MariaDB 13.2 và sao chép Binlog hai chiều.
- Oracle (`oracle`, bị tắt mặc định, trong kế hoạch phát triển, cổng mặc định `1521`): Ngữ nghĩa dựa trên [IvorySQL](https://github.com/IvorySQL/IvorySQL), giao thức TNS và các luồng thay đổi logic.

Các bài kiểm thử hồi quy đầu cuối bao phủ khả năng tương thích với các luồng công việc cốt lõi của các ứng dụng và công cụ quản lý mã nguồn mở; xem [compat](https://atomgit.com/anydb/compat) để biết chi tiết.

## Nhân bản & Sao lưu ngoại địa điểm

Bằng cách tiếp nhận các luồng nhân bản gốc của từng giao thức, AnyDB có thể đồng bộ dữ liệu dưới dạng bản sao mà không cần sửa đổi các cơ sở dữ liệu primary hay mã ứng dụng hiện có:

- Sao lưu phục hồi thảm họa liên trung tâm dữ liệu: Đăng ký thay đổi trên các cơ sở dữ liệu primary nguồn ở nhiều trung tâm dữ liệu và lưu trữ chúng vào kho key-value thống nhất.
- Giảm tải cho truy vấn chỉ đọc và báo cáo: Xử lý các truy vấn nghiệp vụ chỉ đọc, xuất thống kê và kéo sao lưu nhằm giảm tải cho primary nguồn.
- Chống lặp hai chiều và chuyển đổi theo giai đoạn: Sử dụng định danh nguồn giao dịch để ngăn lặp nhân bản, hỗ trợ so sánh ghi kép và diễn tập chuyển đổi trong quá trình di chuyển.

## Đa người thuê và quản trị

- Cách ly tổ chức và cơ sở dữ liệu: Hỗ trợ định danh tổ chức `u64` và định danh cơ sở dữ liệu `u64`. Một tổ chức nhàn rỗi tiêu thụ khoảng 1 KB siêu dữ liệu và không cấp phát luồng hay arena riêng.
- Lập lịch kết nối và khử nước trạng thái: Liên kết theo từng lõi và vòng lặp sự kiện mạng không khóa được triển khai qua [hio](https://crates.io/crates/hio). Trạng thái kết nối nhàn rỗi có thể được khử nước và treo để giữ bộ nhớ nền trong giới hạn hợp lý.
- Quản trị thời gian chờ bốn cấp: Giá trị nhỏ nhất khác không xuyên suốt các cấp tổ chức, cơ sở dữ liệu, người dùng và phiên đóng vai trò là trần thời gian chờ, áp đặt ràng buộc thống nhất lên các truy vấn chậm và giao dịch chạy lâu.
- Đo lường mức sử dụng và phân bổ chi phí: Mức sử dụng đọc/ghi, tính toán và lưu trữ được theo dõi theo thời gian thực cho từng tổ chức, cơ sở dữ liệu và người dùng, hỗ trợ hệ thống thanh toán đa tổ chức.

## Container siêu lớn & Phân tách từ tiếng Trung

- Lưu trữ container ở quy mô hàng trăm triệu: Các container Hash, Set, ZSet, List, Stream và Bitmap trong Valkey (Redis) được phân rã thành các sub-key có phiên bản và lưu trong kho key-value. Container lớn được xóa bằng cách chuyển phiên bản kết hợp dọn dẹp nền bất đồng bộ, trong khi việc đánh thức hàng đợi chặn được thúc đẩy bởi luồng thay đổi và thông báo liên lõi.
- Phân tách từ tiếng Trung và tìm kiếm toàn văn: Cả tìm kiếm toàn văn SQL và Valkey Search đều sử dụng [mcut](https://crates.io/crates/mcut) để phân tách từ tiếng Trung và [lexf](https://crates.io/crates/lexf) để rút từ gốc, từ đó xây dựng chỉ mục đảo.

## Lộ trình: MariaDB & Oracle

Phạm vi bàn giao hướng tới người dùng trong giai đoạn này bao gồm PostgreSQL, Valkey và cơ sở hạ tầng dùng chung. Các giao thức, phương ngữ, chế độ xem hệ thống, sao chép và bộ kiểm thử tương thích cho MariaDB và Oracle vẫn nằm trong cơ sở mã và các cổng kiểm thử hồi quy nhưng không được đưa vào bản phân phối mặc định:

- Các tính năng Cargo mặc định cho `app/srv` và `app/embed` chỉ bao gồm `pg`, `valkey`, `builtin_all` và `pg_abi`; để xây dựng MariaDB hoặc Oracle cần bật rõ ràng tính năng `mariadb` hoặc `oracle`.
- Các cấu hình container và phát triển cục bộ mặc định đặt `mariadb.enabled` và `oracle.enabled` thành `false`; các hồ sơ tích hợp chuyên dụng có thể bật lại chúng.
- Các thẻ công việc liên quan nằm trong `issue/next/`, được nhóm theo các hạng mục như bộ kiểm thử tương thích, quản trị, sao chép, ứng dụng hệ sinh thái và hiệu năng. Hiện chưa có nhánh phát triển song song nào được giao cho chúng trên nhánh chính hiện tại.
- `./test.sh` và `./sh/clippy.sh` vẫn sử dụng `--all-features`, vì vậy các bài kiểm thử hiện có cho cả hai công cụ vẫn đóng vai trò cổng kiểm thử hồi quy chứ không phải tiêu chí nghiệm thu hiện tại.

Để bật lại chúng, trước tiên phải hoàn thành các hạng mục tồn đọng P0/P1 cho PostgreSQL, Valkey và cơ sở hạ tầng dùng chung, phải cung cấp ít nhất một lộ trình nghiệm thu ứng dụng thực tế có thể tái hiện, và phải xác nhận rằng chúng sẽ không cạnh tranh lại các bộ thực thi hoặc đường dẫn giao thức dùng chung.

## Cấu trúc mô-đun

- `core/`: Các kiểu nguyên thủy độc lập với giao thức, mã hóa số học, tuần tự hóa tuple, cơ sở hạ tầng tìm kiếm toàn văn và đánh giá biểu thức dạng vector.
- `net/`: Các nguyên thủy mạng dùng chung và việc lắp ráp trình lắng nghe trên nhiều giao thức.
- `kv/`: Giao diện lưu trữ thống nhất (`spi`), các định dạng nén gọn, công cụ LSM cục bộ, giao dịch MVCC, định tuyến phân mảnh, RPC và nén bất đồng bộ.
- `engine/`: Siêu dữ liệu danh mục, AutoID, chỉ mục, lưu trữ giao dịch, DDL trực tuyến, phân vùng, tìm kiếm toàn văn, thư mục tổ chức, đo lường mức sử dụng và ghi nhận thay đổi dữ liệu.
- `sql/`: Các phương ngữ SQL, biểu diễn trung gian, tối ưu hóa kế hoạch, bộ thực thi, máy ảo và trình kích hoạt.
- `db/pg/`: Giao thức PostgreSQL, phân tích cú pháp, liên kết, truy cập mạng, công cụ, chế độ xem hệ thống và sao chép logic.
- `db/valkey/`: Giao thức Valkey, lưu trữ, máy chủ, sao chép, hàng đợi, Lua, JSON và tìm kiếm.
- `db/mariadb/`, `db/oracle/`: Giao thức và các triển khai MariaDB và Oracle đang nằm trong lộ trình.
- `plugin/`: Các plugin mở rộng tích hợp sẵn và các bộ điều hợp tương thích với PG C ABI.
- `app/`: Môi trường chạy nhúng, các tiến trình nền dịch vụ, giao diện quản lý và các công cụ dòng lệnh.
- `dev/`: Các stub kiểm thử và môi trường chạy hỗ trợ phát triển.
- `tests/`: Các trường hợp kiểm thử đánh giá tương thích cốt lõi và xác minh đầu cuối.

## Bắt đầu nhanh với container

Sao chép [kho triển khai container AnyDB độc lập](https://github.com/anydb-run/docker) để khởi tạo môi trường phát triển cục bộ một nút hoặc console tích hợp chỉ bằng một lệnh:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Dịch vụ một nút tối giản (dữ liệu được lưu bền vào ./data/anydb)
./up.js

# Hoặc khởi tạo môi trường phát triển cục bộ một cú nhấp chuột bao gồm các console pgAdmin 4, phpMyAdmin và DbGate không cần mật khẩu
./dev.js
```

Đối với mạng tại Trung Quốc đại lục, bạn có thể sử dụng địa chỉ AtomGit `https://atomgit.com/anydb/docker.git` thay thế; để biết thêm thông tin về các tùy chọn và tham số cấu hình, xem [docker](https://atomgit.com/anydb/docker).

## Xây dựng và Chạy

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Chạy kiểm thử

Chạy `./test.sh` tại thư mục gốc của kho để kích hoạt tất cả các tính năng, chạy các kiểm thử thông thường và tổng hợp các lỗi. Trong quá trình phát triển, sử dụng `-p` để chọn các gói và `--test` để chọn các nhóm kiểm thử, tránh biên dịch các kiểm thử không liên quan. Bạn có thể thêm một đoạn tên trường hợp kiểm thử vào cuối.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Các trường hợp kiểm thử về quyền, lệnh, mạng, pipeline và lưu trữ của Valkey lần lượt nằm trong các thư mục `access`, `command`, `network`, `pipeline` và `storage`. Đặt các trường hợp kiểm thử mới vào thư mục tương ứng và đăng ký mô-đun trong `main.rs`. Các kiểm thử yêu cầu bộ cấp phát toàn cục độc lập phải được biên dịch riêng.

Giao diện quản lý có không gian làm việc riêng; chạy `./app/admin/test.sh` để xác minh quyền và khả năng đọc/ghi sử dụng cục bộ. Thêm `--all` cũng sẽ xác minh việc tạo cơ sở dữ liệu thực tế, các nhóm tính toán và quy trình đo lường, nhưng trước tiên bạn phải biên dịch `anydbd`.

### Cấu hình

Các tệp cấu hình sử dụng định dạng [NestedText](https://nestedtext.org/) và được phân tích bởi [serde_nt](https://crates.io/crates/serde_nt):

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
```

- `keyspace_prefix`: Tiền tố không gian khóa được chia sẻ giữa các engine.
- `node_id`: Định danh nút duy nhất trên toàn cục.
- `auto_create_keyspace`: Có tự động tạo không gian khóa nếu nó chưa tồn tại hay không.
- `worker_core_cnt`: Số lượng lõi worker. Hệ thống tự động cấp thêm một lõi cơ sở hạ tầng cho CDC và GC.
- `admin_listen`: Địa chỉ lắng nghe cho giao diện quản lý và các chỉ số giám sát.
- `default_org_timeout`: Mẫu thời gian chờ mặc định cho các tổ chức mới được tạo, tính bằng mili giây (`0` nghĩa là không giới hạn).
- `tls_mode`: Chế độ bảo mật truyền tải; hỗ trợ `disabled`, `allow` và `require`, trong đó hai chế độ sau yêu cầu cấu hình cả `tls_cert` lẫn `tls_key`.
- Các phần cấu hình độc lập cho từng hệ quản trị cơ sở dữ liệu; `enabled` điều khiển việc bật trình lắng nghe, còn `plain_listen` cấu hình địa chỉ lắng nghe dạng văn bản thuần.
- `valkey.inline_value_max_byte`: Kích thước tối đa cho việc gộp giá trị trực tiếp; các giá trị vượt quá giới hạn này sẽ đi theo đường dẫn phân mảnh.

## Các bản phát hành biên dịch sẵn và bản dựng đa nền tảng

Mỗi khi một thẻ `pg-v*` được đẩy lên, quy trình làm việc sẽ đồng thời xây dựng các gói phát hành cho sáu mục tiêu trên Linux, macOS và Windows (MSVC) trong một container Linux (`anydb.pg-<os>-<arch>.tar.zst` và `SHA256SUMS.txt`) rồi công bố lên GitHub Releases.

Quy trình xây dựng thử nghiệm cục bộ, xác minh và phát hành một cú nhấp chuột:

```bash
# Biên dịch chéo và xác minh tất cả các mục tiêu cục bộ bằng Docker (mặc định sử dụng nguồn mirror trong ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Xem trước hoặc thực thi phát hành một cú nhấp chuột (cập nhật VERSION, commit, gắn thẻ và đẩy lên GitHub qua SSH)
./dist.js --dry-run
./dist.js
```

Để biết về các biến môi trường phân lớp (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), cập nhật hình ảnh theo lịch trình và tài liệu về kịch bản quy trình làm việc, xem [Phát hành đa nền tảng và Tích hợp liên tục](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Để xem kết quả kiểm tra tải và so sánh hiệu năng, xem [bench](https://atomgit.com/anydb/bench).
