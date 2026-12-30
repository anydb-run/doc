# nt_bench

Khi đánh giá trình phân tích cú pháp và thư viện tuần tự hóa, chỉ thống kê thời gian không thể phản ánh áp lực bộ nhớ do cấp phát trên heap gây ra.

`nt_bench` cung cấp một tiêu chuẩn đối chiếu cho [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) và [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Lấy [`nested-text`](https://docs.rs/nested-text) làm đường cơ sở, đồng thời đo thời gian trung bình và số lần cấp phát heap mỗi thao tác.

Trước khi kết thúc benchmark, kiểm tra chéo kết quả vòng lặp giải tuần tự hóa và tuần tự hóa, đảm bảo ngữ nghĩa của hai bên so sánh là nhất quán.

## Sử dụng

```bash
cargo run --profile bench -p nt_bench
```

Mẫu được tạo trong bộ nhớ: 200 từ điển lồng nhau, mỗi mục gồm hai chuỗi, một danh sách ba phần tử và một từ điển con hai khóa（trong đó `desc` là giá trị nhiều dòng gồm ba dòng）.

Mỗi thao tác được khởi động nóng 10 lần trước, sau đó đo thời gian 200 vòng, in ra thời gian trung bình và số lần cấp phát mỗi thao tác.

## So sánh hiệu năng

Đo thực tế trên `aarch64`, `--profile bench`（`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`）:

| Hoạt động                   | Triển khai lần này             | [`nested-text`](https://docs.rs/nested-text) | Số lần phân bổ  |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Xác thực cú pháp            | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849     |
| Phân tích thành cây giá trị | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849   |
Giải tuần tự hóa (sở hữu) | 130 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                         | 2,438 so với 17,682 |
Giải tuần tự hóa (mượn) | 101 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                         | 638 so với 17,682   |
Tuần tự hóa           | 40 µs (`serde_nt::to_string`) | 289 µs (`to_string`)                        | 2 so với 10,415     |

Thời gian tuyệt đối thay đổi theo phần cứng và tham số biên dịch; so sánh bội số theo chiều ngang có giá trị tham khảo hơn.

## Giải thích

- Đường cơ sở sử dụng `loads`, `from_str` và `to_string` của `nested-text`, với cấu hình build tối ưu giống như kho lưu trữ này.
- Số lần cấp phát được thống kê qua wrapper `GlobalAlloc`, cả `alloc` và `realloc` đều được tính một lần.
- Mẫu được tạo trong bộ nhớ, không đọc/ghi đĩa, loại trừ nhiễu từ đọc/ghi tệp.
- Trước khi kết thúc, kiểm tra kết quả giải tuần tự hóa của hai bản triển khai là nhất quán, phiên bản mượn và phiên bản sở hữu giống nhau từng trường, và đầu ra tuần tự hóa có thể được phân tích vòng lại.
