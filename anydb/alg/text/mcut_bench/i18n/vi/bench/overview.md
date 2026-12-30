![So sánh mức sử dụng bộ nhớ và thông lượng đa ngôn ngữ giữa mcut và các thư viện tách từ Rust phổ biến](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Nền tảng đo thực tế: **Apple M2 Max** (`darwin · arm64 · đo thực tế tại máy · bench profile (LTO=fat)`), mỗi engine được thu thập dữ liệu cách ly trong tiến trình con độc lập ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Engine | Khởi động lạnh (ms) | Live Heap thường trú (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Phân bổ mỗi lần (ổn định) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 lần / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 lần / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 lần / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 lần / 662424 B |

- **Live Heap bằng 0 và RSS cực thấp**: `mcut-stream` / `mcut-sm` chỉ dùng ánh xạ chỉ đọc theo trang thiếu (page fault) qua `&'static [u8]`, `Init Heap = 0.0 KB`, tiết kiệm khoảng một bậc độ lớn bộ nhớ vật lý so với `jieba-rs` (32,5 MB heap) và `charabia` (44,7 MB heap).
- **Đường nóng phân bổ heap bằng 0**: Giao diện stream `cut_each` thực hiện `0` lần phân bổ heap trong mỗi lần phân đoạn tài liệu; `jieba-rs` và `charabia` lần lượt phát sinh `1` lần và hàng nghìn lần phân bổ heap mỗi lần.
- **Bao phủ đầy đủ giản thể, phồn thể và đa ngôn ngữ**: `mcut-stream` và `mcut-sm` hỗ trợ gốc văn bản tiếng Trung giản thể, tiếng Trung phồn thể, tiếng Nhật, tiếng Thái và văn bản hỗn hợp bảy ngôn ngữ; `charabia` không bao gồm tiếng Nhật trong các tính năng mặc định ngoại tuyến, xem chi tiết trong [bảng đánh giá đầy đủ](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
