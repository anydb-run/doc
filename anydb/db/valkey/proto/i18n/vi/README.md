# anydb_valkey_proto

Gói cốt lõi mã hóa/giải mã giao thức dòng AnyDB Valkey (Redis), cung cấp phân tích khung RESP2/RESP3 không sao chép theo luồng, cấu trúc siêu dữ liệu cho 451 lệnh và bộ ghi phản hồi đa phiên bản.

## Thỏa thuận giao thức và tương thích mặc định với RESP2

- Kết nối client mới và các cuộc gọi script nội bộ đều sử dụng RESP2 làm giao thức khởi tạo mặc định, đồng thời chuyển đổi phiên bản kết nối thông qua `HELLO 2` / `HELLO 3` và `RESET`.
- `ScriptReply` và bộ mã hóa phản hồi tích hợp sẵn quy tắc hạ cấp RESP2 đầy đủ: các giá trị null, boolean, số dấu phẩy động độ chính xác kép, map, set, push và chuỗi verbatim của RESP3 sẽ tự động được ghi thành `$ -1`, `:1 / :0`, chuỗi bulk và mảng phẳng theo quy tắc Valkey 9.2 trong phiên RESP2.
- Lệnh và payload tham số đều được giữ nguyên an toàn nhị phân (slice `&[u8]` gốc), không ép kiểu sang UTF-8 hay cắt bớt ký tự.
