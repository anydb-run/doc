# anydb_fts_core

Nhân xử lý phân từ và truy vấn toàn văn đa ngôn ngữ, độc lập với phương ngữ SQL và công cụ lưu trữ cụ thể; lớp dưới dựa trên [mcut](https://crates.io/crates/mcut) để cắt từ cho văn bản tiếng Trung và hỗn hợp, kết hợp [lexf](https://crates.io/crates/lexf) để quy nhất dạng từ, đồng thời phục vụ tái sử dụng bởi `core/expr`, `engine/fts` và mô-đun tìm kiếm toàn văn Valkey.

## Khả năng chính

- Thống nhất `TsConfig` (hỗ trợ tự động phát hiện ngôn ngữ, tiếng Trung giản thể và phồn thể, tiếng Anh, Pháp, Đức, Tây Ban Nha, Nga, Ả Rập, Do Thái, Nhật, Hàn và các ngôn ngữ khác)
- Xây dựng và tuần tự hóa `TsVector` (giữ thông tin vị trí từ bắt đầu từ 1 để hỗ trợ truy vấn khoảng cách cụm từ `<->` và `<N>`)
- Phân tích và thực thi `TsQuery` (khớp tiền tố, lọc theo trọng số, toán tử Boolean và cụm từ, tính điểm liên quan bằng `ts_rank`)
