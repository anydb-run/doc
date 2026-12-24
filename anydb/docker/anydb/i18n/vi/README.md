# Xây dựng và phát hành công khai image container AnyDB

Cung cấp định nghĩa image container đa kiến trúc, cấu hình dịch vụ cơ bản và công cụ tự động biên dịch, đẩy lên kho cho AnyDB.

Image được đóng gói dựa trên nền tảng runtime động tối giản, vừa giảm dung lượng vừa giữ lại khả năng tải module mở rộng bên ngoài một cách động, có thể kết nối ngay với cụm lưu trữ khóa-giá trị phân tán và cung cấp dịch vụ tương thích giao thức.

## Mô tả thư mục

- `.dockerignore`: Danh sách trắng cho ngữ cảnh xây dựng, chỉ cho phép các sản phẩm biên dịch chéo và thư mục cấu hình mặc định đi qua
- `Dockerfile`: Định nghĩa ảnh runtime nhẹ phục vụ đóng gói sản phẩm đa kiến trúc
- `Dockerfile.source`: Định nghĩa build nhiều giai đoạn từ nguồn độc lập cho môi trường không có bộ biên dịch chéo
- `dist.js`: Script biên dịch đa kiến trúc, đẩy lên kho công khai và đồng bộ trang giới thiệu dựa trên Bun
- `conf/anydb.nt`: Mẫu cấu hình máy chủ mặc định được đóng gói vào image

## Khởi động nhanh cụm container

Kho triển khai chịu trách nhiệm xây dựng và phát hành các image của PD và TiKV. Image của AnyDB chỉ đóng gói máy chủ, máy khách và cấu hình mặc định của chính nó. Chỉ cần clone kho triển khai là có thể khởi động cụm.

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Khởi động cụm demo tối giản (dữ liệu được lưu trong ./data/pd và ./data/tikv)
./up.js

# Hoặc khởi động môi trường phát triển một chạm trên máy cục bộ, bao gồm pgAdmin và phpMyAdmin không cần mật khẩu (tự động thích ứng với ngôn ngữ hệ thống)
./dev.js
```

Nếu không thể truy cập GitHub, có thể dùng địa chỉ AtomGit để clone: `https://atomgit.com/anydb/docker.git`. Xem thêm giải thích về các thư mục và tùy chọn tại [kho triển khai container](https://github.com/anydb-run/docker).

## Lựa chọn ảnh và chiến lược build

- Nền tảng runtime sử dụng biến thể không đặc quyền [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), chỉ giữ lại thư viện động và chứng chỉ runtime tối thiểu, loại bỏ trình thông dịch lệnh và trình quản lý gói, đồng thời vẫn duy trì khả năng tải module mở rộng bên ngoài một cách động
- Giai đoạn biên dịch bật tối ưu thời liên kết toàn bộ, đơn vị biên dịch đơn, chiến lược dừng ngoại lệ trực tiếp và cắt giảm biểu tượng, sau khi biên dịch chéo trên máy chủ tạo tệp thực thi kép kiến trúc thì nạp trực tiếp vào ảnh nền
- Về cơ sở chỉ lệnh bộ xử lý, nền tảng desktop và server yêu cầu hỗ trợ bộ chỉ lệnh AVX2 và AES, nền tảng nhúng và server mật độ cao yêu cầu hỗ trợ bộ chỉ lệnh mã hóa mở rộng và vector

## Biên dịch và phát hành lên công cộng

### Yêu cầu môi trường

- Runtime Bun cần thiết để chạy script phát hành
- Cấu hình công cụ chỉ định phiên bản compiler Rust nightly và thành phần mã nguồn thư viện chuẩn
- Zig và bộ build bọc dùng cho biên dịch chéo đa kiến trúc
- Môi trường engine container đã xác thực đăng nhập trước vào kho ảnh công cộng đích

### Quy trình phát hành một chạm

Sau khi vào thư mục đóng gói image, có thể thực hiện xem trước, đẩy lên kho công khai chính thức, chỉ cập nhật trang giới thiệu hoặc xác minh đơn kiến trúc cục bộ tùy theo nhu cầu:

```bash
cd anydb/docker/anydb

# Xem trước ngữ cảnh nhận diện, tên kho, phiên bản và chuỗi lệnh sắp thực thi
./dist.js --dry-run

# Biên dịch chéo sản phẩm cho hai kiến trúc, tạo image manifest hỗn hợp, đẩy lên kho công khai và đồng bộ trang giới thiệu tiếng Anh
./dist.js

# Chỉ đồng bộ trang giới thiệu tiếng Anh của kho lên Docker Hub, không kích hoạt biên dịch và đẩy image
./dist.js --readme-only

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
- `--readme`: Chỉ định rõ đường dẫn tài liệu dùng để cập nhật trang giới thiệu kho Docker Hub (mặc định ưu tiên sử dụng tài liệu gốc của kho triển khai, khi vượt hạn mức sẽ chuyển về tài liệu nguồn thuần tiếng Anh tích hợp sẵn)
- `--readme-only`: Chỉ đồng bộ cập nhật trang giới thiệu kho Docker Hub, bỏ qua biên dịch và đẩy image
- `--no-readme`: Sau khi đẩy image, bỏ qua việc đồng bộ trang giới thiệu kho Docker Hub
- `--dry-run`: Chỉ in kết quả phân tích và kế hoạch lệnh, không kích hoạt biên dịch hay đẩy ảnh thực

### Build nhiều giai đoạn từ nguồn độc lập

Trong môi trường CI không cài đặt sẵn trình biên dịch chéo, có thể chạy tệp mô tả đa giai đoạn tiêu chuẩn tại thư mục gốc của không gian làm việc mã nguồn chính để hoàn tất đóng gói và đẩy lên:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
