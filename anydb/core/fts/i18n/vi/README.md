# anydb_fts_core

Lõi phân tách từ và truy vấn toàn văn đa ngôn ngữ, tách biệt khỏi các phương ngữ SQL và công cụ lưu trữ cụ thể. Bên trong, sử dụng [mcut](https://crates.io/crates/mcut) để phân tách từ trong văn bản tiếng Trung và văn bản hỗn hợp ngôn ngữ, kết hợp với [lexf](https://crates.io/crates/lexf) để chuẩn hóa hình thái, và được dùng chung bởi `core/expr`, `engine/fts` cùng mô-đun tìm kiếm toàn văn Valkey.

## Các khả năng chính

- `TsConfig` thống nhất (hỗ trợ tự động nhận diện ngôn ngữ, tiếng Trung giản thể/phồn thể, cùng các ngôn ngữ bao gồm tiếng Anh, tiếng Pháp, tiếng Đức, tiếng Tây Ban Nha, tiếng Nga, tiếng Ả Rập, tiếng Do Thái, tiếng Nhật và tiếng Hàn)
- Xây dựng và tuần tự hóa `TsVector` (giữ nguyên vị trí thuật ngữ bắt đầu từ 1 để hỗ trợ truy vấn cụm từ theo khoảng cách `<->` và `<N>`)
- Phân tích cú pháp và đánh giá `TsQuery` (khớp tiền tố, lọc theo trọng số, toán tử Boolean và cụm từ, cùng điểm đánh giá liên quan `ts_rank`)
