# anydb_valkey_server

AnyDB Valkey(Redis) là máy chủ đa nhân không trạng thái, đảm nhiệm điều phối yêu cầu, giao dịch phân tán `WATCH`/`MULTI`/`EXEC`, kho logic thưa vô hạn (`u64`), ACL đa người thuê và bus sự kiện cụm Pub/Sub.

## Chính sách giao thức cấp kết nối và cấp kịch bản

- Cổng máy khách mặc định phục vụ bên ngoài bằng RESP2, hỗ trợ chuyển động `HELLO 2` / `HELLO 3` và đồng bộ điều chỉnh danh sách trắng lệnh chế độ đăng ký, phản hồi chặn và định dạng khung đẩy.
- Đường điều phối Lua và Function phía máy chủ (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) mặc định khởi động cầu nối máy chủ bằng RESP2 mỗi lần, khi kịch bản gọi `redis.setresp(3)` / `server.setresp(3)` sẽ chuyển phiên bản giao thức máy chủ, cuối cùng ghi phản hồi giao thức đường dây theo phiên bản đã thương lượng của chính kết nối, hỗ trợ đầy đủ kết nối RESP2 thực thi hàm RESP3 và kết nối RESP3 thực thi hàm RESP2.
