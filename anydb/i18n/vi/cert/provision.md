# Kích hoạt và triển khai

Module tự động hóa chứng chỉ của AnyDB dựa trên "bảng trạng thái cơ sở dữ liệu + trigger SQL + quét định kỳ + runtime hàm" để tự động cấp phát và gia hạn chứng chỉ trên toàn bộ quy trình, đồng thời ghi chứng chỉ vào `anydb.tls_cert_store` để dịch vụ email và cơ sở dữ liệu nạp nóng không cần khởi động lại.

Mã nguồn module nằm ở `proto/cert/`, toàn bộ trạng thái quy trình được lưu bền vững trong bảng cơ sở dữ liệu, không phụ thuộc bộ nhớ để giữ trạng thái tác vụ, sau khi tiến trình khởi động lại sẽ tự động khôi phục.

## Thành phần và phụ thuộc

- `pg_cron`：sau khi kích hoạt `cron.nt`, sử dụng tác vụ định kỳ để định kỳ đánh thức quét toàn bộ (`worker:///cert/scan`).
- Runtime hàm：kích hoạt `worker.nt`, triển khai hàm tự động hóa chứng chỉ và gắn với cơ sở dữ liệu.
- Giao diện DNS tên miền：hỗ trợ tự động đọc/ghi và dọn dẹp bản ghi `TXT` xác thực ACME `DNS-01` thông qua Cloud DNS API của Alibaba Cloud, Huawei Cloud, Tencent Cloud.

## Các bước triển khai

1. Nhập các script khởi tạo trong `proto/cert/sql/` vào cơ sở dữ liệu đích (tạo bảng, hàm trạng thái, trigger và tác vụ quét định kỳ).
   - Trigger đánh thức hàm thông qua `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')`, xem chi tiết tại [Trigger gọi hàm](../fn/trigger.md).
   - Script tác vụ định kỳ `50_cron.sql` sẽ đăng ký tác vụ quét mỗi phút：

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Triển khai hàm tự động hóa chứng chỉ (`proto/cert/package/worker/`), đảm bảo đường dẫn mà `anydb.invoke` sử dụng ánh xạ tới cùng một điểm nhập hàm, và cấu hình khóa hàm theo [Kích hoạt và triển khai](../fn/provision.md) (bảo mật Cloud DNS và khóa tài khoản ACME được lưu bằng mã hóa phong bì, không ghi vào gói mã nguồn).
3. Đăng ký tên miền cần quản lý chứng chỉ tự động và tài khoản DNS tương ứng trong các bảng trạng thái `cert.*`.

`proto/cert/deploy.js` đã đóng gói quy trình nhập SQL và triển khai hàm nêu trên, có thể tham khảo làm đầu vào triển khai tự động.

## Máy trạng thái cấp phát và dọn dẹp

- Cấp phát chứng chỉ：lần lượt qua tạo đơn mới, chờ DNS challenge có hiệu lực, poll đơn ACME, nộp CSR và lưu chứng chỉ; khi thất bại thì chuyển sang exponential backoff, sau khi hết số lần thử lại sẽ ghi vào `ops.err_log` và kích hoạt hàm cảnh báo.
- Dọn dẹp DNS challenge：sau khi bản ghi xác thực hết hạn sẽ tự động vào hàng chờ dọn dẹp; trước khi sửa DNS, kiểm tra xác nhận bản ghi thuộc quyền quản lý, tránh nhầm lẫn xóa bản ghi `TXT` không do hệ thống này quản lý.

## Bước tiếp theo

- [Nạp nóng và đẩy đa đầu](./sync.md)：tìm hiểu cách chứng chỉ được nạp nóng vào dịch vụ email, đẩy đến Cloud CDN hoặc đích TCP.
- [Kích hoạt email và xác thực tên miền](../mail/provision.md)：tái sử dụng chứng chỉ TLS đã được tự động cấp phát trong dịch vụ email.
