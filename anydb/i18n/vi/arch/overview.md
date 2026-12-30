# Tổng quan kiến trúc

AnyDB tích hợp kết nối giao thức, môi trường chạy hàm, cơ sở dữ liệu quan hệ và lưu trữ đối tượng mã xóa trong cùng một nền tảng tiến trình, có thể tách thành các nút vai trò mở rộng/thu nhỏ độc lập theo nhu cầu.

```mermaid
flowchart TD
  subgraph app["Môi trường chạy hàm và dịch vụ mở rộng"]
    direction LR
    WEB["DNS / chứng chỉ / email<br>激huy động theo nhu cầu"]
    WK["Môi trường chạy hàm<br>nhúng workerd"]
    CRON["Công việc định kỳ<br>pg_cron / trigger"]
  end

  subgraph db["Lớp cơ sở dữ liệu và giao diện"]
    direction LR
    PG["Giao thức PostgreSQL<br>pgvector / tìm kiếm toàn văn"]
    KV["Khóa-giá trị phân tán và giao dịch<br>LSM / bộ nhớ đệm hỗn hợp hai cấp"]
    S3["Cổng đối tượng S3<br>9000"]
  end

  subgraph obj["Lớp lưu trữ đối tượng"]
    direction LR
    OBJ[("Lưu trữ đối tượng mã xóa<br>Nén phân tầng / mở rộng nóng trực tuyến")]
    CON["Đồng thuận QuePaxa<br>Định tuyến MementoHash"]
  end

  subgraph base["Động cơ nền"]
    direction LR
    HIO["Môi trường chạy bất đồng bộ hio<br>io_uring / gắn lõi / kết nối ngủ đông"]
    DISK["Phương tiện lưu trữ<br>Thư mục cục bộ / NVMe trần Linux"]
  end

  WEB --> WK
  CRON -. đánh thức .-> WK
  WK ==>|Đọc/ghi SQL| PG
  WK ==>|Đọc/ghi đối tượng| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Thành viên tôpô .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Điều hướng tài liệu phân tầng

- [Lớp lưu trữ đối tượng](./storage.md): Tương thích giao thức S3, mã xóa, nén phân tầng, mở rộng nóng, định tuyến đồng thuận và ghi trực tiếp lên đĩa trần.
- [Lớp cơ sở dữ liệu quan hệ](./db.md): Tương thích PostgreSQL, động cơ khóa-giá trị hướng lưu trữ đối tượng, bộ nhớ đệm hai cấp, tính toán không trạng thái và giao dịch phân tán.
- [Môi trường chạy hàm và dịch vụ mở rộng](./runtime.md): Môi trường chạy hàm `workerd` nhúng, công việc định kỳ phân tán, email, chứng chỉ và phân tích tên miền.

## Các lớp tích hợp với nhau như thế nào

Phân tầng không có nghĩa là nhiều bộ vi dịch vụ chuyển tiếp qua lại. AnyDB tích hợp tất cả khả năng thành một thể thống nhất thông qua hai cơ chế.

- Kết nối trực tiếp cùng tiến trình và chuyển mạch trong suốt xuyên nút:

  Khi triển khai đơn máy, các lớp gọi trực tiếp trong cùng một tiến trình, không có chi phí serialize mạng.

  Sau khi tách thành nhiều máy, cùng một bộ giao diện tự động chuyển thành gọi mạng QUIC giữa các nút (mạng nội bộ mặc định không mã hoá + kiểm tra CRC32C giảm chi phí, mạng công khai kích hoạt xác thực TLS hai chiều), logic lớp trên không thay đổi.

- Cắt bỏ theo nhu cầu và sắp xếp vai trò dạng thư mục:

  Máy chủ hỗ trợ cắt bỏ module theo nhu cầu ở thời điểm biên dịch, khi chạy chỉ cần đặt tệp `.nt` tương ứng vào thư mục cấu hình để xác định vai trò của máy.

  Cùng một ảnh, có thể khởi động nút đơn năng lực đầy đủ hoặc tách thành nút lưu trữ thuần, nút chứng kiến đồng thuận, nút hợp nhất nền hoặc cổng giao thức không trạng thái.

## Quản trị đa người thuê

Cơ chế đa người thuê thống nhất xuyên suốt mọi giao thức, cho phép vô số tổ chức chia sẻ an toàn cùng một cụm.

- Cách ly nhẹ: cách ly không gian dữ liệu và quyền theo tổ chức và cơ sở dữ liệu, tổ chức nhàn rỗi hầu như không chiếm thread và bộ nhớ thường trực.
- Thời gian chờ và hạn mức: hỗ trợ giới hạn thời gian chờ bốn cấp theo tổ chức, cơ sở dữ liệu, vai trò và phiên, thống nhất ràng buộc hạn mức tài nguyên PostgreSQL và S3.
- Đo lường thời gian thực: liên tục thống kê mức sử dụng tính toán, đọc/ghi và lưu trữ theo tổ chức, thuận tiện kết nối trực tiếp với thanh toán và phân bổ chi phí.

## Bước tiếp theo

- [Lớp lưu trữ đối tượng](./storage.md): Tìm hiểu sâu thiết kế nền tảng lưu trữ.
- [Lớp cơ sở dữ liệu quan hệ](./db.md): Tìm hiểu sâu cơ chế giao dịch phân tán và bộ nhớ đệm.
- [Môi trường chạy hàm và dịch vụ mở rộng](./runtime.md): Tìm hiểu sâu môi trường chạy hàm và công việc định kỳ.
- [Môi trường phát triển](../deploy/dev.md): Khởi động nhanh instance nút đơn trên máy cục bộ bằng Docker.
