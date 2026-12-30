# mcut_bench

Công cụ đánh giá độc lập, so sánh ngang hiệu năng thông lượng, bộ nhớ heap khởi động lạnh và mức sử dụng RSS của tiến trình giữa [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) và các thư viện phân từ Rust phổ biến ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) trên cùng một kho ngữ liệu và tiêu chí tối ưu hóa biên dịch.

Công cụ này chỉ dùng để đánh giá và thu thập dữ liệu cục bộ, không phát hành ra bên ngoài.

## Cách chạy

```bash
# Chạy đánh giá bộ nhớ và thông lượng tiến trình con độc lập cho mọi engine
cargo run --profile bench -p mcut_bench

# Xuất kết quả JSON thu thập để trình tạo biểu đồ SVG và tài liệu sử dụng
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Sinh biểu đồ SVG so sánh và ghi vào tài liệu đánh giá tiếng Anh/Trung
./bench/bench.js --local

# In kết quả phân từ Precise / Search cho các câu kiểm thử tiếng Trung giản thể, phồn thể và hỗn hợp thông dụng
cargo run --profile bench -p mcut_bench -- --sample
```

## Thiết kế đánh giá

- Cách ly tiến trình: chế độ điều khiển mặc định sẽ sinh tiến trình con `--worker <engine>` độc lập cho mỗi engine, tránh việc bộ đệm tĩnh nội bộ hoặc từ điển đã tải của các thư viện làm ô nhiễm lẫn nhau bộ nhớ heap và `Max RSS`.
- Thống kê bộ nhớ: thông qua bộ đếm nguyên tử `#[global_allocator]` tùy chỉnh, ghi nhận thời gian thực số byte heap còn sống, đỉnh heap và số lần cấp phát, đồng thời dùng `libc::getrusage` để thu thập tập trú lưu cao nhất thực tế của hệ thống (`Max RSS`).
- Phạm vi kịch bản: so sánh đồng thời `mcut-stream` (bộ từ điển lớn mặc định), `mcut-sm` (bộ từ điển nhỏ), `mcut-zh` với các đường chuẩn phổ biến, bao phủ câu ngắn tiếng Trung giản thể (`zh_short`), văn bản dài tiếng Trung giản thể (`zh_doc`), văn bản dài tiếng Trung phồn thể (`zht_doc`), chế độ tìm kiếm tiếng Trung (`zh_search`), văn bản dài tiếng Nhật (`ja_doc`), văn bản dài tiếng Thái (`th_doc`) và văn bản dài hỗn hợp bảy ngôn ngữ (`mixed_doc`).
- Phạm vi đối chứng: `charabia` được bật trong phạm vi có thể dùng ngoại tuyến `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` (không bao gồm các tính năng `japanese` và `korean` cần tải từ điển lớn qua mạng trong giai đoạn biên dịch).
