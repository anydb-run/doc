# anydb_valkey_lua

AnyDB Valkey(Redis) tương thích kịch bản Lua 5.1 và runtime Valkey 9 Function, dùng máy ảo bất đồng bộ không ngăn xếp/thanh ghi theo cơ chế hợp tác để điều khiển lệnh lưu trữ, không pool luồng và không chặn xuyên nhân.

## Mặc định RESP2, `setresp(3)` kích hoạt RESP3

- Định chuẩn theo đặc tả Valkey upstream, mỗi lệnh gọi `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL`, `FCALL_RO` đều khởi tạo độc lập môi trường chạy kịch bản bằng RESP2, không kế thừa hay làm nhiễu phiên bản giao thức ở cấp kết nối client.
- Bên trong kịch bản và Function đồng thời gắn bảng giao diện toàn cục `redis` và `server`, có thể kích hoạt RESP3 qua `redis.setresp(3)` hoặc `server.setresp(3)` (cũng có thể gọi `setresp(2)` bất cứ lúc nào để chuyển về), các lệnh `call` / `pcall` tiếp theo cùng giá trị trả về sẽ thực hiện chuyển đổi kiểu hai chiều theo phiên bản giao thức mới nhất.
- Ở chế độ RESP3, hỗ trợ ánh xạ đầy đủ các kiểu đặc biệt `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` và `{ set = ... }`; khi trả về cho client, hệ thống tự động mã hóa hoặc hạ cấp đầu ra theo phiên bản đã đàm phán trong phiên kết nối.
