## Đánh giá hiệu năng

Môi trường đánh giá là Apple M2 Max, sử dụng tệp cấu hình `bench` (tối ưu khi bật liên kết toàn phần) đo thực tế, hệ số tải 0.9042, mọi thao tác chèn và xóa đều không mất dữ liệu và kết quả vector với vô hướng nhất quán.

- `Vf8` không gian chiếm dụng: 1.106 B/key (khoảng 8.85 bits/key)
- `Vf8` thông lượng chèn: 57.27 M op/s, thông lượng xóa: 99.28 M op/s
- `Vf8` truy vấn đơn điểm: vector 533.10 M op/s, vô hướng 186.83 M op/s (tăng tốc 2.85 lần)
- `Vf8` truy vấn theo lô: vector 593.25 M op/s, vô hướng 209.03 M op/s (tăng tốc 2.84 lần)
- `Vf16` không gian chiếm dụng: 2.212 B/key
- `Vf16` thông lượng chèn: 55.94 M op/s, thông lượng xóa: 99.08 M op/s
- `Vf16` truy vấn đơn điểm: vector 488.95 M op/s, vô hướng 144.43 M op/s (tăng tốc 3.39 lần)
- `Vf16` truy vấn theo lô: vector 530.92 M op/s, vô hướng 171.24 M op/s (tăng tốc 3.10 lần)
