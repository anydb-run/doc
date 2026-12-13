# Triển khai container AnyDB và phát hành ảnh

Cung cấp ảnh container đa kiến trúc cho AnyDB, cụm demo điều phối cục bộ và công cụ phát hành lên kho công cộng.

Ảnh được đóng gói trên runtime động tối thiểu, cân bằng giữa kích thước nhỏ gọn và khả năng mở rộng bên ngoài, sẵn sàng kết nối cụm TiKV ngay khi triển khai để trải nghiệm dịch vụ giao thức PostgreSQL, MariaDB và Valkey.

## Mô tả thư mục

- `.dockerignore`: Danh sách trắng ngữ cảnh build, chỉ cho phép sản phẩm biên dịch và thư mục cấu hình mặc định
- `.env`: Biến môi trường chứa tag ảnh mặc định và cổng ánh xạ máy chủ cho cụm demo
- `Dockerfile`: Định nghĩa ảnh runtime nhẹ phục vụ đóng gói sản phẩm đa kiến trúc
- `Dockerfile.source`: Định nghĩa build nhiều giai đoạn từ nguồn độc lập cho môi trường không có bộ biên dịch chéo
- `dist.js`: Script biên dịch đa kiến trúc và đẩy lên kho công cộng dựa trên Bun
- `docker-compose.yml`: File điều phối cụm demo một nút, gắn rõ ràng thư mục dữ liệu lưu trữ
- `conf/anydb.nt`: Mẫu cấu hình dịch vụ chính trong container, mặc định kết nối nút PD trong cùng mạng
- `conf/pd.toml`: Cấu hình dịch vụ PD một bản sao
- `conf/tikv.toml`: Cấu hình lưu trữ TiKV bật giao diện thế hệ hai và TTL

## Lựa chọn ảnh và chiến lược build

- Nền tảng runtime sử dụng biến thể không đặc quyền [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), chỉ giữ lại thư viện động runtime tối thiểu và chứng chỉ, loại bỏ trình diễn dịch lệnh và trình quản lý gói, thu nhỏ kích thước vẫn giữ khả năng nạp động mở rộng PostgreSQL bên ngoài
- Giai đoạn biên dịch bật tối ưu thời liên kết toàn bộ, đơn vị biên dịch đơn, chiến lược dừng ngoại lệ trực tiếp và cắt giảm biểu tượng, sau khi biên dịch chéo trên máy chủ tạo tệp thực thi kép kiến trúc thì nạp trực tiếp vào ảnh nền
- Về cơ sở chỉ lệnh bộ xử lý, nền tảng desktop và server yêu cầu hỗ trợ bộ chỉ lệnh AVX2 và AES, nền tảng nhúng và server mật độ cao yêu cầu hỗ trợ bộ chỉ lệnh mã hóa mở rộng và vector

## Khởi động cụm demo

Định nghĩa điều phối dưới đây sẽ khởi động đồng thời nút lập lịch metadata, nút lưu trữ key-value phân tán và dịch vụ chính, đồng thời gắn trực tiếp thư mục dữ liệu lưu trữ vào thư mục làm việc của máy chủ, thuận tiện quan sát ghi đĩa và bảo toàn trạng thái sau khi tạo lại container.

1. Tạo thư mục gắn lưu trữ trên máy chủ và khởi động cụm ở nền:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Quan hệ ánh xạ volume dữ liệu giữa máy chủ và container như sau:

- `./data/pd` gắn vào `/pd-data` của nút lập lịch, dùng để lưu trữ lâu dài trạng thái tô pô cụm và phân phối dấu thời gian
- `./data/tikv` gắn vào `/tikv-data` của nút lưu trữ, dùng để lưu trữ lâu dài dữ liệu key-value nền và nhật ký

3. Kiểm tra trạng thái sức khỏe cụm và probe thăm dò tích hợp:

```bash
# Xem trạng thái chạy container và kết quả kiểm tra sức khỏe
docker compose ps

# Chạy công cụ chẩn đoán tích hợp, kiểm tra kết nối nút metadata, engine lưu trữ và cổng giao thức
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Truy cập probe sức khỏe và probe hoạt động phía quản trị
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Sử dụng các cổng giao thức để trải nghiệm đọc ghi:

```bash
# Kết nối cổng giao thức PostgreSQL
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Kết nối cổng giao thức MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Kết nối cổng giao thức Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Xem thư mục lưu trữ, dừng và đặt lại dữ liệu:

```bash
# Kiểm tra tệp dữ liệu lưu trữ trong thư mục gắn của máy chủ
ls -lh data/tikv data/pd

# Chỉ dừng và gỡ container, giữ dữ liệu đĩa máy chủ để khôi phục lần sau
docker compose down

# Dọn thư mục dữ liệu cục bộ khi cần khởi tạo cụm hoàn toàn mới
rm -rf data/pd data/tikv
```

Nếu máy chủ đã bật ngữ cảnh daemon đặt tên riêng, hãy thêm tham số `--context` hoặc xuất biến môi trường tương ứng trước khi chạy lệnh điều phối.

## Biên dịch và phát hành lên công cộng

### Yêu cầu môi trường

- Runtime Bun cần thiết để chạy script phát hành
- Cấu hình công cụ chỉ định phiên bản compiler Rust nightly và thành phần mã nguồn thư viện chuẩn
- Zig và bộ build bọc dùng cho biên dịch chéo đa kiến trúc
- Môi trường engine container đã xác thực đăng nhập trước vào kho ảnh công cộng đích

### Quy trình phát hành một chạm

Sau khi vào thư mục container, có thể chạy xem trước, đẩy chính thức lên công cộng hoặc kiểm chứng kiến trúc đơn cục bộ theo nhu cầu:

```bash
cd anydb/docker/anydb

# Xem trước ngữ cảnh nhận diện, tên kho, phiên bản và chuỗi lệnh sắp thực thi
./dist.js --dry-run

# Biên dịch chéo sản phẩm kép kiến trúc, tạo ảnh manifest hỗn hợp và đẩy lên kho công cộng
./dist.js

# Chỉ build ảnh kiến trúc hiện tại ở cục bộ để kiểm chứng, không đẩy lên công cộng
./dist.js --no-push --platforms linux/arm64
```

Mô tả tùy chọn script thường dùng:

- `--image`: Ghi đè tên kho ảnh đích, khi không truyền thì ưu tiên đọc biến môi trường hoặc kho mặc định của tài khoản đã đăng nhập
- `--tag`: Thêm tag ảnh cho đợt phát hành chỉ định, mặc định đồng thời phát hành tag phiên bản, tag phiên bản kèm tóm tắt commit và tag mới nhất mặc định
- `--platforms`: Ghi đè danh sách nền tảng build đích, mặc định bao gồm kiến trúc bộ xử lý PC và máy chủ cloud phổ biến
- `--glibc`: Ghi đè hậu tố phiên bản tương thích tối thiểu của thư viện nền đích
- `--context`: Chỉ định rõ tên ngữ cảnh engine container, khi không truyền thì tự động dò lần lượt các nút hoạt động
- `--builder`: Ghi đè tên instance bộ build đa kiến trúc
- `--skip-build`: Bỏ qua bước build compiler, trực tiếp tái sử dụng sản phẩm phát hành có sẵn trong thư mục đích cục bộ để đóng gói lại
- `--no-push`: Tắt hành động đẩy lên công cộng, khi build đơn nền tảng thì nạp trực tiếp vào kho ảnh cục bộ
- `--dry-run`: Chỉ in kết quả phân tích và kế hoạch lệnh, không kích hoạt biên dịch hay đẩy ảnh thực

### Build nhiều giai đoạn từ nguồn độc lập

Trong môi trường CI không có bộ biên dịch chéo cài sẵn, có thể chạy tệp mô tả nhiều giai đoạn tiêu chuẩn ở thư mục gốc vùng làm việc mã nguồn để hoàn tất đóng gói và đẩy:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
