# Cụm trực tuyến

Chuyển từ máy đơn sang cụm trực tuyến mà không cần thay ảnh hay giới thiệu thành phần điều phối bên ngoài.

Chỉ cần chuẩn bị một thư mục cấu hình [NestedText](https://nestedtext.org/) cho từng máy chủ và đặt vào `/etc/anydb`, bạn có thể triển khai cụm ba nút đối xứng cao khả dụng, hoặc tiến xa hơn tách riêng theo vai trò thành kiến trúc lưu trữ - tính toán phân ly.

Môi trường sản xuất đồng thời hỗ trợ hai phương pháp cài đặt: tải gói nhị phân Linux từ GitHub Releases và giao cho systemd quản lý, hoặc chạy container trực tiếp bằng ảnh Docker chính thức.

## Cài đặt nhị phân (khuyến nghị cho máy trần trực tuyến)

Ví dụ dưới đây tải gói nén của kiến trúc tương ứng từ GitHub Releases và xác minh băm SHA-256, hãy thay `VERSION` bằng số phiên bản phát hành mục tiêu (ví dụ `v0.1.0`), thay `ARCH` bằng `x86_64` hoặc `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Gói nén được giải nén thống nhất vào thư mục con `anydb/`, tránh gây ô nhiễm thư mục làm việc hiện tại, cấu trúc bên trong như sau:

- `anydb/anydbd`: chương trình chính phía máy chủ
- `anydb/anydb`: client dòng lệnh và công cụ
- `anydb/conf/`: thư mục cấu hình mặc định cho đơn nút (chứa `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: mẫu đơn vị dịch vụ systemd
- `anydb/LICENSE`: giấy phép mã nguồn mở

Cài đặt binary, thư mục cấu hình và đơn vị dịch vụ systemd vào đường dẫn hệ thống, đồng thời tạo thư mục dữ liệu:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

Trong môi trường sản xuất, hãy đặt `ANYDB_POSTGRESQL_PASSWORD` thông qua `/etc/default/anydb` hoặc tệp ghi đè systemd (`sudo systemctl edit anydb`), tránh ghi cứng mật khẩu vào tệp đơn vị; token quản trị của tenant gốc `adb1` hãy lấy bằng `anydb init` sau khi triển khai lần đầu.

Ý nghĩa và giá trị mặc định của các trường trong tệp cấu hình xem tại [Tham khảo tệp cấu hình](./config.md).

## Lập kế hoạch cổng và mạng

Ngoài các cổng hướng ra ngoài (`5432`, `9000`, `9187`), giao tiếp QUIC giữa các nút sẽ chiếm ba cổng UDP liên tiếp bắt đầu từ `peer_listen` (mặc định từ `9200` đến `9202`).

Trước khi triển khai, hãy mở thông nhóm cổng UDP này trên tường lửa nội mạng của cụm.

`admin_listen` cung cấp kiểm tra sức khỏe, chỉ số giám sát và giao diện quản trị; trong môi trường sản xuất hãy gắn với địa chỉ nội mạng hoặc cục bộ, tránh phơi nhiễm trực tiếp ra mạng công cộng.

## Kịch bản 1: Cụm khả dụng cao đối xứng ba nút

Giả sử ba máy chủ nội mạng lần lượt là `10.0.0.1` (nút 1), `10.0.0.2` (nút 2), `10.0.0.3` (nút 3), cùng tạo thành hồ đối tượng mã xóa `2+1` với đồng thuận witness ba bản sao, cho phép một nút xuống mà không mất dữ liệu, không gián đoạn dịch vụ.

Trên nút 1, tạo thư mục cấu hình `./conf` và ghi bốn tệp sau:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 10.0.0.1:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

Trên nút 2 và nút 3, sử dụng cùng thư mục đó, chỉ thay `node_id`, `admin_listen` và `peer_listen` trong `node.nt` lần lượt thành nút 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) và nút 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Khởi động dịch vụ trên ba máy chủ bằng một trong các cách sau.

Cách A: Khởi động systemd trên bare metal

Sao chép cấu hình vào `/etc/anydb`, ghi mật khẩu cơ sở dữ liệu vào `/etc/default/anydb` rồi khởi động:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Cũng có thể kiểm tra lệnh khởi động trực tiếp ở chế độ tiền cảnh:

```sh
anydbd --conf-dir /etc/anydb
```

Cách B: Khởi động container Docker

Trên ba máy chủ, lần lượt gắn (mount) thư mục cấu hình và dữ liệu cục bộ, khởi động container ở chế độ mạng host:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Sau khi cả ba nút đã khởi động xong, kiểm tra trạng thái sẵn sàng của các nút và trạng thái đồng thuận witness:

Trước tiên lấy thông tin xác thực quản trị từ token tenant gốc `adb1` dùng một lần trong phản hồi của nút, sau đó thực hiện các truy vấn giao diện quản trị dưới đây.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Lúc này, ghi dữ liệu vào cổng `5432` hoặc `9000` của bất kỳ nút nào cũng được định tuyến qua phân mảnh và lớp đối tượng để tự động hoàn tất lưu trữ bền vững xuyên nút; phía nghiệp vụ chỉ cần ghép nối trình cân bằng tải lớp bốn thông thường ở đầu vào phía trước để cung cấp điểm truy cập thống nhất hướng ra ngoài.

## Kịch bản 2: Tách cụm theo vai trò — phân tách lưu trữ và tính toán

Khi thông lượng nghiệp vụ tiếp tục tăng, có thể tách riêng triển khai lưu trữ có trạng thái và cổng tính toán không trạng thái, cho phép mở rộng hoặc thu gọn độc lập từng lớp.

- Cổng gateway giao thức không trạng thái độc lập (ví dụ nút 4 `10.0.0.4`):

  Trong `node.nt`, tắt lưu trữ cục bộ và đồng thuận, chỉ giữ danh sách định tuyến trỏ đến cụm phía sau, và trong thư mục cấu hình chỉ đặt `pg.nt` hoặc `s3.nt`.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 10.0.0.4:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Nút compact bất đồng bộ độc lập:

  Trên máy có chi phí thấp, cấu hình `compact.nt`, chạy `anydbd --roles compact` hoặc tiến trình daemon độc lập `anydb-compactd`.

  Chuyển hoạt động hợp nhất LSM và thu gom rác khỏi các nút truy vấn trực tuyến.

- Củng cố TLS hai chiều xuyên trung tâm dữ liệu:

  Khi các nút giao tiếp qua mạng công cộng, bắt buộc phải cấu hình đầy đủ `peer_ca_cert`, `peer_cert` và `peer_key` trong đoạn `tls` của `node.nt`, kích hoạt xác thực và mã hóa hai chiều QUIC giữa các nút.

- Ghi trực tiếp NVMe trần trên Linux:

  Nút lưu trữ trong môi trường sản xuất có thể khai báo đường dẫn thiết bị khối trần trong `nvme_li` của `obj.nt`.

  Khi khởi tạo lần đầu ổ trống dạng trần, phải xác nhận danh tính thiết bị một cách tường minh qua `--roles obj --init-raw-cluster <định danh cụm 32 ký tự hex> --init-raw-device <số thiết bị chính:số thiết bị phụ:số byte>`, tránh ghi nhầm vào ổ hệ thống.

## Các bước tiếp theo

- [Khởi tạo và quản lý thông tin xác thực](./init.md): Hoàn tất khởi tạo thống nhất toàn bộ engine trên các nút cụm thông qua `admin_uds` và `anydb init`.
- [Kích hoạt và phân quyền PostgreSQL](../pg/provision.md): Kết nối cơ sở dữ liệu, quản lý tài nguyên đa tổ chức, sử dụng extension tích hợp sẵn và truy vấn mức sử dụng.
- [Kích hoạt và triển khai lưu trữ đối tượng](../storage/provision.md): Lấy khóa truy cập và đọc/ghi đối tượng qua AWS CLI hoặc SDK.
- [Mở rộng trực tuyến và vận hành lưu trữ đối tượng](../storage/ops.md): Kiểm tra trước, mở rộng nóng, phân lưu theo trọng số và rút dần giao dịch êm ái.
- [Kích hoạt và triển khai runtime hàm](../fn/provision.md): Triển khai hàm, quản lý khóa và cấu hình bộ kích hoạt.
- [Tham khảo tệp cấu hình](./config.md): Tra cứu mô tả đầy đủ của mọi tệp cấu hình `.nt` và biến môi trường.
- [Tổng quan kiến trúc](../arch/overview.md): tìm hiểu thiết kế phân tầng, quản trị đa tenant và phương thức tích hợp giữa các tầng (chi tiết xem [Lớp lưu trữ đối tượng](../arch/storage.md) và [Lớp cơ sở dữ liệu quan hệ](../arch/db.md)).
