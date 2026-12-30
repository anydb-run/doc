## Đánh giá hiệu năng

Môi trường đánh giá là Apple M2 Max, sử dụng tệp cấu hình `bench` (khi bật liên kết toàn phần để tối ưu) đo thực tế, tất cả đường dẫn đều được xác minh chữ ký kết quả xác định nhất quán.

- Byte mẫu gốc: 338583 B
- Byte sau mã hóa: 78088 B (tỷ lệ nén 0.231, giảm khoảng 4.33 lần)
- Kích thước bảng ký hiệu tuần tự hóa: 1885 B
- Thời gian huấn luyện bảng ký hiệu: 1.574 ms
- Thông lượng nén: 573.0 MB/s
- Đường dẫn giải nén vector: 1532.9 MB/s
- Đường dẫn giải nén vô hướng: 1210.6 MB/s (tăng tốc vector 1.27 lần)
