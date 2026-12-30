## Đánh giá hiệu năng

Môi trường đánh giá là Apple M2 Max, sử dụng tệp cấu hình `bench` (bật tối ưu hóa khi liên kết toàn bộ) để đo thực tế; trên mẫu một trăm nghìn khóa, kết quả vector và scalar hoàn toàn nhất quán.

- Giá trị 8 bit (`bits=8`): 8.2557 bits/key, chi phí phát sinh 0.03196, xây dựng 15.92 ms
- Tra cứu đơn điểm giá trị 8 bit: vector 162.65 M op/s, scalar 21.64 M op/s (tăng tốc 7.52 lần)
- Tra cứu theo lô giá trị 8 bit: vector 184.05 M op/s, scalar 21.96 M op/s (tăng tốc 8.38 lần)
- Giá trị 32 bit (`bits=32`): 32.6283 bits/key, chi phí phát sinh 0.01964, xây dựng 10.83 ms
- Tra cứu đơn điểm giá trị 32 bit: vector 67.66 M op/s, scalar 20.95 M op/s (tăng tốc 3.23 lần)
- Tra cứu theo lô giá trị 32 bit: vector 85.45 M op/s, scalar 20.69 M op/s (tăng tốc 4.13 lần)
