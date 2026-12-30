# Tham khảo tệp cấu hình

AnyDB sử dụng cấu hình dạng thư mục [NestedText](https://nestedtext.org/) (`.nt`), tất cả các trường đều được kiểm tra ở chế độ nghiêm ngặt khi khởi động; lỗi chính tả hoặc trường không xác định sẽ trực tiếp từ chối khởi động.

Thứ tự ưu tiên phân giải thư mục cấu hình là: `--conf-dir` trên dòng lệnh > biến môi trường `ANYDB_CONF_DIR` > đường dẫn mặc định `/etc/anydb`.

`node.nt` trong thư mục là tệp bắt buộc; các tệp `.nt` còn lại có thể được thêm vào theo nhu cầu để kích hoạt vai trò tương ứng, hoặc có thể ghi rõ `enabled: false` trong tệp để tắt.

## Bắt buộc: node.nt

`node.nt` xác định danh tính nút, địa chỉ lắng nghe, số lõi, bảo mật truyền tải, cấu trúc đồng thuận và các tham số thời gian chạy dùng chung.

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 127.0.0.1:9187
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

Các trường thường dùng ở cấp cao nhất:

- `node_id`: định danh nút duy nhất trong cụm; `anydbd` yêu cầu số nguyên không âm, `anydb-compactd` cũng hỗ trợ văn bản khác rỗng.
- `worker_core_cnt`: số lõi làm việc.
- `pin_cpu_li`: tùy chọn, danh sách các lõi CPU được ràng buộc, phân cách bằng dấu phẩy (ví dụ `"1,2,3,4"`).
- `data_dir`: thư mục lưu trữ dữ liệu và siêu dữ liệu cục bộ.
- `keyspace_prefix`: tiền tố cô lập không gian khóa logic dùng chung cho các engine.
- `admin_listen`: địa chỉ lắng nghe quản lý và kiểm tra trạng thái qua HTTP, cung cấp `/livez`, `/healthz`, `/metrics` và các giao diện quản lý; môi trường sản xuất nên ràng buộc vào địa chỉ mạng nội bộ hoặc máy cục bộ.
- `admin_uds`: đường dẫn socket Unix quản lý cục bộ (dùng cho các lệnh khởi tạo và khôi phục).
- `node_key`: đường dẫn tệp khóa ký HMAC của nút.
- `uds_dir`: thư mục socket Unix cho giao thức cục bộ.
- `peer_listen`: địa chỉ lắng nghe chính QUIC giữa các nút.
- `peer_listen_li`: tùy chọn, danh sách các địa chỉ lắng nghe bổ sung giữa các nút (không được rỗng hoặc trùng lặp).
- `advertise_endpoint_li`: danh sách các điểm cuối đa mặt phẳng mà nút này công bố ra bên ngoài (mỗi mục hỗ trợ `addr`, tùy chọn `net_class` lấy `private` hoặc `public`, tùy chọn `planes` lấy `control` / `data` / `bulk` / `all`, tùy chọn `nic_group`, tùy chọn `weight` mặc định `100`); `endpoint_li` là bí danh của phiên bản cũ, hai trường này không được xung đột.
- `peer_endpoint_li`: chuỗi địa chỉ các nút đối diện trong cụm, phân cách bằng dấu phẩy.
- `shutdown_grace_ms`: khoảng thời gian chờ để dọn dẹp khi tắt máy một cách an toàn (ms).
- `kv_enabled`: khi không truyền `--roles`, dùng để kiểm soát rõ ràng có kích hoạt vai trò KV hay không.
- `consensus_enabled`: khi không truyền `--roles`, dùng để kiểm soát rõ ràng có kích hoạt vai trò đồng thuận hay không.
- `kv_peer_li`: danh sách địa chỉ đối diện KV dùng cho định tuyến liên nút.
- `obj_peer_li`: danh sách địa chỉ đối diện của bộ lưu trữ đối tượng dùng cho định tuyến liên nút.

Các trường bảo mật truyền tải `tls` (có thể được kế thừa và ghi đè tùy theo nhu cầu bởi các mô-đun giao thức):

- `tls.mode`: mức TLS, nhận các giá trị `disabled`, `allow` hoặc `require`; `tls_mode` ở cấp cao nhất là bí danh, hai trường này không được xung đột.
- `tls.cert`: đường dẫn tệp chuỗi chứng chỉ PEM; `tls_cert` ở cấp cao nhất là bí danh.
- `tls.key`: đường dẫn tệp khóa riêng PEM; `tls_key` ở cấp cao nhất là bí danh.
- `tls.peer_ca_cert`: đường dẫn tệp CA dùng để xác minh chuỗi chứng chỉ, dùng cho TLS hai chiều QUIC giữa các nút.
- `tls.peer_cert`: đường dẫn tệp chuỗi chứng chỉ dùng cho giao tiếp giữa các nút.
- `tls.peer_key`: đường dẫn tệp khóa riêng dùng cho giao tiếp giữa các nút.
- Ba trường `peer_*` trên phải được cấu hình đồng thời hoặc bỏ qua đồng thời, không được chỉ cấu hình một phần hoặc để trống; khi có điểm cuối công bố có thể truy cập từ mạng công cộng và bật xác minh, cả ba trường đều bắt buộc.

Đoạn đồng thuận và phân mảnh `consensus`:

- `cluster_id`: định danh cụm duy nhất khác không trên toàn cục.
- `seed_li`: danh sách địa chỉ các nút hạt giống dùng khi khởi tạo hoặc tham gia cụm.
- `witness_li`: danh sách địa chỉ các nút chứng kiến (`node_id@ip:port` hoặc `ip:port`).
- `consensus_peer_li`: danh sách các thành viên đồng thuận (`node_id@ip:port`).
- `learner`: có khởi động với tư cách người học không có quyền biểu quyết hay không.
- `lease_ttl_ms`: thời gian hiệu lực của thuê bao nút chính (ms).
- `heartbeat_ms`: khoảng thời gian tim đập đồng thuận (ms).
- `election_timeout_ms`: thời gian chờ hết hạn bầu cử (ms).
- `shard_count`: số lượng phân mảnh khi khởi tạo ban đầu.
- `init_shard_li`: danh sách số hiệu phân mảnh được quản lý rõ ràng khi khởi động.

Các đoạn con thời gian chạy tùy chọn khác:

- `storage`: bao gồm `data_dir` và `peer_endpoint_li` phân cách bằng dấu phẩy.
- `autoid`: tinh chỉnh bộ đệm số tự tăng, bao gồm `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: chính sách ghi xuống đĩa và giữ lại dữ liệu đo, bao gồm `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Bộ lưu trữ đối tượng: obj.nt

Xác định đường dẫn NVMe vật lý cục bộ, kho lưu trữ mã sửa lỗi ban đầu và địa chỉ nút đối tượng từ xa.

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
    weight: 100
    tier: standard
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

Giải thích các trường:

- `enabled`: có kích hoạt vai trò bộ lưu trữ đối tượng hay không, mặc định là `true` khi tệp tồn tại.
- `nvme_li`: danh sách thư mục NVMe vật lý cục bộ hoặc thiết bị khối thô, mỗi mục bao gồm `path` bắt buộc, cùng các tùy chọn `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` và `ec_m` phải được điền theo cặp hoặc bỏ qua đồng thời; khi bỏ qua sẽ kế thừa các tham số hình học của kho lưu trữ đầu tiên).
- `pool_li`: danh sách các kho lưu trữ ban đầu, tên kho không được rỗng hoặc trùng lặp, mỗi mục bao gồm:
  - `name`: tên kho lưu trữ.
  - `ec`: tỷ lệ mã sửa lỗi `K+M` (`K >= 1`, ghi thẳng trên một máy là `1+0`); mặc định yêu cầu `K + M <= 32`.
  - `allow_wide_ec`: có cho phép tỷ lệ mã sửa lỗi rộng vượt quá 32 phân mảnh hay không (tối đa `K + M <= 255`).
  - `stripe_byte`: số byte của đơn vị dải, phải lớn hơn `0`, mặc định là `65536`.
  - `weight`: trọng số lập lịch ghi, phải lớn hơn `0`, mặc định là `100`.
  - `tier`: nhãn phân tầng lưu trữ, không được để trống, mặc định là `standard`.
- `obj_peer_li`: danh sách địa chỉ các nút lưu trữ đối tượng từ xa bổ sung.

## Giao thức PostgreSQL: pg.nt

Bật chế độ lắng nghe giao thức tuyến PostgreSQL.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Mô tả các trường:

- `enabled`: có bật cổng PostgreSQL hay không, khi tệp tồn tại mặc định là `true`.
- `plain_listen`: địa chỉ lắng nghe TCP dạng văn bản thuần.
- `tls_listen`: địa chỉ lắng nghe TLS độc lập; sau khi cấu hình yêu cầu chế độ TLS hợp lệ là `allow` hoặc `require` và phải có `cert` cùng `key`.
- `uds_dir`: ghi đè thư mục Unix socket của `node.nt`.
- `tls`: phần ghi đè TLS độc lập, kế thừa cấu hình mặc định `tls` từ `node.nt`.
- `default_org_timeout`: giới hạn thời gian chờ câu lệnh mặc định (ms).

## Cổng lưu trữ đối tượng S3: s3.nt

Bật cổng HTTP lưu trữ đối tượng tương thích S3.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Mô tả các trường:

- `enabled`: có bật cổng S3 hay không, khi tệp tồn tại mặc định là `true`.
- `listen`: địa chỉ lắng nghe HTTP của S3 (đồng nghĩa với `plain_listen`, khi cấu hình cả hai không được xung đột).
- `plain_listen`: địa chỉ lắng nghe văn bản thuần được chỉ định rõ.
- `virtual_host_domain_li`: danh sách tên miền ở chế độ máy chủ ảo, cổng nhúng hiện tại chỉ hỗ trợ tối đa 1 tên miền không trống.

Các trường sau đã được ghi vào định nghĩa chế độ cấu hình nhưng cổng S3 nhúng hiện tại chưa hỗ trợ; khi khởi động nếu điền giá trị không trống sẽ bị từ chối: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (các mục con bao gồm `name`, `pool`, `ec`, `allow_wide_ec`).

## Nén nền: compact.nt

Bật vai trò hợp nhất LSM và thu hồi tệp cô lập ở chế độ không trạng thái chạy nền.

```nt
enabled: true
work_dir: /var/lib/anydb/compact
poll_ms: 1000
heartbeat_ms: 2000
lease_timeout_ms: 10000
gc_grace_ms: 60000
max_job_cnt: 4
bottommost_level: 6
```

Mô tả các trường:

- `enabled`: có bật vai trò nén hay không, khi tệp tồn tại mặc định là `true`.
- `work_dir`: tùy chọn, thư mục tạm để sắp xếp nén cục bộ (khi điền không được để trống).
- `poll_ms`: khoảng thời gian thăm dò tác vụ (ms), phải lớn hơn `0`, mặc định là `1000`.
- `heartbeat_ms`: khoảng thời gian tín hiệu tim mạch hợp đồng thuê (ms), phải lớn hơn `0`, mặc định là `2000`.
- `lease_timeout_ms`: thời gian hết hạn hợp đồng thuê (ms), phải lớn hơn nghiêm ngặt `heartbeat_ms`, mặc định là `10000`.
- `gc_grace_ms`: khoảng thời gian ân hạn an toàn để thu hồi SST đã hết hạn (ms), phải lớn hơn `0`, mặc định là `60000`.
- `max_job_cnt`: số tác vụ nén đồng thời tối đa trong một vòng, phải lớn hơn `0`, mặc định là `4`.
- `bottommost_level`: tầng LSM thấp nhất mục tiêu nén, phải lớn hơn `0`, mặc định là `6`.

## Môi trường thực thi hàm không máy chủ: worker.nt

Cấu hình hàng rào tài nguyên cho các thực thể cô lập của hàm không máy chủ.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Mô tả các trường:

- `enabled`: có bật môi trường thực thi hàm hay không, khi tệp tồn tại mặc định là `true`.
- `max_workers`: số thực thể đồng thời tối đa trên mỗi nhân, phải lớn hơn `0`, mặc định là `8`.
- `mem_limit_mb`: giới hạn bộ nhớ cho mỗi thực thể (MiB), phải lớn hơn `0`, mặc định là `64`.
- `timeout_ms`: giới hạn thời gian chờ cho một lần thực thi (ms), phải lớn hơn `0`, mặc định là `30000`.

## Tác vụ định thời: cron.nt

Cấu hình các tham số vòng lặp lập lịch tác vụ định thời phân tán.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Mô tả các trường:

- `enabled`: có bật bộ lập lịch định thời hay không, khi tệp tồn tại mặc định là `true`.
- `tick_ms`: bước kiểm tra của vòng lặp lập lịch (ms), phải lớn hơn `0`, mặc định là `1000`.
- `max_concurrent`: số tác vụ được kích hoạt đồng thời tối đa trên một thực thể, phải lớn hơn `0`, mặc định là `16`.

## Phân giải tên miền ủy quyền: dns.nt

Bật dịch vụ phân giải tên miền ủy quyền UDP/TCP tích hợp sẵn.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Mô tả các trường:

- `enabled`: có bật dịch vụ phân giải tên miền hay không, khi tệp tồn tại mặc định là `true`.
- `listen_addr`: địa chỉ IP lắng nghe.
- `listen_port`: cổng lắng nghe.
- `max_udp_payload`: số byte tải trọng phản hồi UDP tối đa.
- `rrl_per_sec`: giới hạn tốc độ phản hồi (lần/giây).
- `cache_max_byte`: giới hạn bộ nhớ đệm (byte).
- `soa_mname`: tên máy chủ tên miền chính của SOA.
- `soa_rname`: tên miền email quản trị viên của SOA.
- `soa_serial`: số sê-ri SOA.
- `soa_refresh`: khoảng thời gian làm mới SOA (giây).
- `soa_retry`: khoảng thời gian thử lại SOA (giây).
- `soa_expire`: thời gian hết hạn SOA (giây).
- `soa_minimum`: thời gian tồn tại tối thiểu của bộ nhớ đệm phủ định SOA (giây).
- `root_base`: tiền tố cơ sở của tên miền gốc.

## Dịch vụ thư: mail.nt

Bật giao diện HTTP nhận thư đến, gửi thư đi và chuyển tiếp.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Mô tả các trường:

- `enabled`: có bật dịch vụ thư hay không, khi tệp tồn tại mặc định là `true`.
- `hostname`: tên máy chủ thư công khai.
- `port_li`: cổng lắng nghe, hỗ trợ một chuỗi hoặc danh sách chuỗi (đồng nghĩa với `ports`), mỗi mục phải là số cổng hợp lệ.
- `max_msg_byte`: số byte tối đa cho một thư.
- `auth_cache_ttl_ms`: thời gian tồn tại của bộ nhớ đệm xác thực (ms).
- `auth_cache_max_byte`: giới hạn bộ nhớ đệm xác thực (byte).
- `outbound_concurrency`: số lượng đồng thời tối đa cho việc gửi thư đi.
- `tls_cert_path`: đường dẫn chứng chỉ TLS của dịch vụ thư.
- `tls_key_path`: đường dẫn khóa riêng TLS của dịch vụ thư.
- `tls_enabled`: có bật TLS hay không (chuỗi boolean).
- `mem_budget_byte`: giới hạn ngân sách bộ nhớ (byte).
- `max_received_hops`: giới hạn số bước nhảy `Received` tối đa.
- `strict_dmarc_temp_err`: có xử lý lỗi tạm thời DMARC theo chế độ nghiêm khắc không (chuỗi boolean).
- `fbl_local_parts`: danh sách địa chỉ cục bộ của vòng phản hồi (hỗ trợ chuỗi đơn hoặc danh sách chuỗi).
- `trusted_fbl_domains`: danh sách tên miền vòng phản hồi được tin cậy (hỗ trợ chuỗi đơn hoặc danh sách chuỗi).
- `bucket_resource_id`: mã tài nguyên liên kết với bucket.
- `forward_http_listen`: địa chỉ lắng nghe của dịch vụ chuyển tiếp HTTP (phải là địa chỉ socket hợp lệ).
- `forward_http_trust_proxy`: có tin cậy header của proxy ngược khi chuyển tiếp HTTP không (chuỗi boolean).
- `public_base_url`: URL gốc truy cập bên ngoài (phải bắt đầu bằng `http://` hoặc `https://`).

## Biến môi trường thường dùng

- `ANYDB_CONF_DIR`: chỉ định đường dẫn thư mục cấu hình; có hiệu lực khi không truyền `--conf-dir` qua dòng lệnh, nếu không đặt thì mặc định đọc từ `/etc/anydb`.
- `ANYDB_POSTGRESQL_PASSWORD`: đặt mật khẩu cho siêu người dùng PostgreSQL mặc định.
- Giao diện HTTP quản trị không còn đọc biến môi trường token tĩnh nữa; vui lòng sử dụng token `adb1` do `anydb init` hoặc `anydb recover-root` phát hành, truyền qua `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
