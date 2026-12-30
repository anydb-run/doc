# Nạp nóng và đẩy đa đầu cuối

Sau khi hoàn tất việc cấp hoặc gia hạn chứng chỉ, AnyDB sẽ tự động phân phối chứng chỉ đến các dịch vụ nội bộ và nút cạnh bên ngoài, tránh sao chép thủ công khóa riêng hoặc khởi động lại tiến trình trên môi trường sản xuất。

## Liên kết không khởi động lại với dịch vụ email

Dịch vụ email AnyDB (TLS ẩn trên \`465\` và STARTTLS tường minh trên \`587\`) đọc trực tiếp chứng chỉ và khóa riêng được lưu trữ mã hóa từ bảng hệ thống \`anydb.tls_cert_store\`：

- Quy trình tự động hóa chứng chỉ sau khi hoàn tất cấp hoặc gia hạn sẽ ghi chứng chỉ mới nhất vào \`anydb.tls_cert_store\`。
- Dịch vụ email sau khi phát hiện phiên bản chứng chỉ được cập nhật sẽ tự động nạp nóng, kết nối trên môi trường sản xuất không bị gián đoạn, cũng không cần khởi động lại tiến trình。
- Nếu cần ghi chứng chỉ thủ công hoặc từ pipeline bên ngoài, cũng có thể gọi giao diện cổng quản lý \`POST /api/v1/tls-cert/upsert\` (các phiên bản sau sẽ đồng thời cung cấp hàm SQL mã hóa, xem thêm [Phân công mặt phẳng điều khiển và token](../deploy/control.md))。

## Gắn CDN đám mây và đẩy TCP

- Gắn CDN: Khi có chứng chỉ mới hoặc được cập nhật, trigger sẽ tạo tác vụ thế hệ mới cho tất cả các gắn CDN đang kích hoạt, hỗ trợ đồng bộ chứng chỉ tự động cho Alibaba Cloud CDN / ESA, Cloudflare SaaS và Tencent Cloud EdgeOne, đồng thời dọn dẹp chứng chỉ đám mây hết hạn theo ngày。
- Đẩy TCP: Hỗ trợ đẩy chứng chỉ đến các điểm đầu mục tiêu bên ngoài đã cấu hình; khi kích hoạt mục tiêu hoặc chứng chỉ được cập nhật, quy trình đẩy sẽ được tự động khởi động thông qua trigger \`anydb.invoke('/cert/push')\`。

## Cảnh báo và chẩn đoán sự cố

- Sau khi các tác vụ cấp, đẩy hoặc dọn dẹp hàng ngày đã cạn kiệt số lần thử lại, hệ thống sẽ ghi vào \`ops.err_log\` và thông qua trigger \`anydb.invoke('/cert/alert')\` khởi động hàm cảnh báo để gửi thông báo。
- Nếu hàm tạm thời không khả dụng, tác vụ quét định kỳ đã đăng ký \`cert-scan\` sẽ tự động tiếp quản các tác vụ đang chờ xử lý sau khi hàm được khôi phục。
- Các thất bại liên quan đến việc gửi trigger hoặc bản ghi ngắt mạch chống vòng lặp có thể được tra cứu theo [Trigger gọi hàm](../fn/trigger.md) tại \`anydb.trigger_error\`。

## Bước tiếp theo

- [Khai thông và triển khai](./provision.md)：Xem lại các bước triển khai bảng trạng thái chứng chỉ, trigger và tác vụ định kỳ。
- [Khai thông email và xác thực tên miền](../mail/provision.md)：Sử dụng chứng chỉ tên miền đã được chuẩn bị sẵn tự động để kích hoạt gửi và nhận email mã hóa。
