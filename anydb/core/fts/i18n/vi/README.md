# anydb_fts_core

Lõi phân từ và truy vấn toàn văn đa ngôn ngữ, độc lập với phương ngữ SQL và công cụ lưu trữ cụ thể. Lớp dưới sử dụng [mcut](https://crates.io/crates/mcut) để phân từ văn bản tiếng Trung và văn bản đa ngôn ngữ, đồng thời kết hợp [lexf](https://crates.io/crates/lexf) để chuẩn hóa hình thái từ, phục vụ chia sẻ chung cho `core/expr`, `engine/fts` và module tìm kiếm toàn văn Valkey.

## Chức năng cốt lõi

- `TsConfig` thống nhất (hỗ trợ tự động phát hiện ngôn ngữ, tiếng Trung giản thể và phồn thể, cùng tiếng Anh, tiếng Pháp, tiếng Đức, tiếng Tây Ban Nha, tiếng Nga, tiếng Ả Rập, tiếng Do Thái, tiếng Nhật và tiếng Hàn)
- Xây dựng và tuần tự hóa `TsVector` (giữ thông tin vị trí từ bắt đầu từ 1 để hỗ trợ truy vấn độ gần cụm từ bằng `<->` và `<N>`)
- Phân tích và thực thi `TsQuery` (khớp tiền tố, lọc theo trọng số, toán tử Boolean và cụm từ, cùng điểm xếp hạng liên quan `ts_rank`)
