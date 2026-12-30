# Lớp thời gian thực thi hàm và dịch vụ mở rộng

Trên nền tảng lưu trữ đối tượng và CSDL quan hệ, AnyDB tích hợp trong cùng tiến trình môi trường thực thi hàm serverless, tác vụ định thời phân tán, cùng hạ tầng truyền thông và tên miền thường dùng cho backend website.

## Lớp thời gian thực thi hàm serverless

Tích hợp engine mã nguồn mở [workerd](https://github.com/cloudflare/workerd) của Cloudflare làm môi trường thực thi hàm serverless, hỗ trợ chạy trực tiếp mã JavaScript và WebAssembly, cho phép agent và nhà phát triển triển khai logic nghiệp vụ ngay cạnh dữ liệu.

- Kết nối trực tiếp cùng tiến trình với CSDL, lưu trữ đối tượng và email:

  Hàm chạy trong cùng hệ thống dịch vụ của AnyDB, thông qua binding nhúng sẵn có thể trực tiếp truy cập CSDL (chỉ đọc hoặc đọc-ghi) của tổ chức, bucket lưu trữ đối tượng và khả năng gửi email.

  Mã nghiệp vụ không cần ghép chuỗi kết nối ngoài và một loạt khóa API bên thứ ba, đồng thời loại bỏ độ trễ bổ sung qua cổng mạng bên ngoài.

  Đồng thời cung cấp quản lý khóa mã hóa, yêu cầu `fetch` chuẩn và kiểm soát chính sách mạng outbound.

- Công bố nguyên tử và kích hoạt sự kiện giao dịch:

  Gói mã được phát hành và chuyển đổi nguyên tử theo danh sách phiên bản, khi triển khai tự động đồng bộ cấu hình tác vụ lập lịch liên quan.

  Cơ chế kích hoạt sự kiện tích hợp dựa trên hộp gửi (outbox) giao dịch cơ sở dữ liệu: khi nghiệp vụ ghi CSDL, đồng thời đăng ký sự kiện kích hoạt trong cùng một giao dịch, đảm bảo việc commit dữ liệu và kích hoạt hàm hoàn toàn nhất quán; nếu gửi thất bại sẽ tự động thử lại theo khoảng thời gian tăng theo cấp số nhân (exponential backoff).

- Cách ly đa tenant và rào chắn tài nguyên:

  Chạy trên sandbox cách ly V8, kiểm soát số instance đồng thời theo core, đồng thời giới hạn bộ nhớ mỗi instance (mặc định 64 MB) và timeout thực thi (mặc định 30 giây), ngăn kịch bản bất thường làm sập node.

## Lớp tác vụ định thời

Lớp điều phối thống nhất xây trên nền tảng key-value phân tán, một engine đồng thời bao phủ tác vụ chu kỳ CSDL và đánh thức định thời hàm serverless, không cần triển khai riêng hệ thống điều phối bên ngoài.

- Tương thích `pg_cron` và điều phối liên dịch vụ:

  Tương thích bản địa trong CSDL với `pg_cron` 1.6, chỉ cần SQL tiêu chuẩn để quản lý tác vụ định kỳ và tác vụ lập lịch một lần, đồng thời có thể truy vấn lịch sử thực thi.

  Động cơ lập lịch chung này còn có thể kích hoạt trực tiếp các hàm không máy chủ (serverless) hoặc luồng sự kiện theo kế hoạch, phù hợp để định kỳ dọn dẹp dữ liệu, tổng hợp báo cáo định thời và đánh thức tác tử (agent) định kỳ.

- Chống chạy lặp phân tán và tự phục hồi sự cố:

  Trạng thái lập lịch được lưu trữ bền vững trong các phân shard key-value phân tán, kết hợp hàng rào kỷ nguyên shard và giấy phép thuê tác vụ (mặc định 30 giây) để nhận và thực thi.

  Mỗi tác vụ đến hạn tại cùng một thời điểm chỉ được nhận bởi đúng một nút chính hợp lệ; nếu nút thực thi gặp sự cố giữa chừng, sau khi giấy phép thuê hết hạn, các nút khác sẽ tự động tiếp quản, đảm bảo không bỏ sót cũng không thực thi lặp.

- Đánh thức theo sự kiện và kiểm soát mức độ song song:

  Vòng lặp lập lịch ngủ và đánh thức chính xác theo thời điểm đến hạn sớm nhất, phản ứng ngay lập tức khi có tác vụ mới ghi vào hoặc chuyển shard, tránh rỗng vòng lặp tần số cao tiêu tốn CPU; đồng thời giới hạn số lượng song song tối đa trên mỗi máy, ngăn chặn kích hoạt tập trung làm sụp hệ thống hạ nguồn.

## Email, chứng chỉ và phân giải tên miền

Hướng tới kịch bản "một câu lệnh đưa toàn bộ website lên mạng", chỉ cần kích hoạt theo nhu cầu để bổ sung đầy đủ hạ tầng mạng và truyền thông thường dùng cho phía sau website, chia sẻ cùng một hệ thống lưu trữ và phân quyền đa người thuê (multi-tenant):

- Dịch vụ email: Kích hoạt theo nhu cầu khả năng nhận thư đến và gửi thư đi, đồng thời hỗ trợ kết hợp với hàm không máy chủ (serverless) để xử lý email.
- Tự động hóa xin chứng chỉ: Xác thực, lưu trữ và phân phát chứng chỉ TLS tên miền tập trung, đơn giản hóa vận hành HTTPS đa tên miền.
- Phân giải tên miền uy tín: Tích hợp dịch vụ phân giải tên miền uy tín UDP/TCP, kết hợp với CSDL và lưu trữ đối tượng để hoàn tất dịch vụ lưu trữ website tại một nơi.

## Bước tiếp theo

- [Tổng quan kiến trúc](./overview.md): Ôn lại cấu trúc phân tầng, quản trị đa người thuê (multi-tenant) và cơ chế tích hợp giữa các tầng.
- [Môi trường phát triển](../deploy/dev.md): Dùng Docker để khởi động nhanh một nút duy nhất để trải nghiệm.
- [Tham chiếu cấu hình](../deploy/config.md): Xem hướng dẫn cấu hình `worker.nt`, `cron.nt`, `mail.nt` và `dns.nt`.
- [Khởi tạo và triển khai thời gian chạy hàm](../fn/provision.md): Phát hành hàm, cấu hình biểu thức lập lịch và quản lý khóa.
- [Phân giải tên miền](../dns/provision.md): Khu vực uy tín, bản ghi và bản ghi tổng hợp động.
- [Tự động hóa chứng chỉ](../cert/provision.md): Cấp và gia hạn tự động cùng nạp nóng không cần khởi động lại.
- [Dịch vụ email](../mail/provision.md): Khởi tạo dịch vụ email, xác thực tên miền và cấu hình tài khoản định tuyến.
