# Thư mục tổ chức AnyDB

Tổ chức được chia sẻ xuyên suốt các engine. Thư mục hệ thống ánh xạ nguồn tin cậy và số gắn kết trong nguồn sang số tổ chức. Các nguồn khác nhau có thể dùng cùng một số gắn kết. Hệ thống nghiệp vụ giữ quan hệ thành viên, dự án và thanh toán của riêng mình.

## Trạng thái tổ chức

`TiKvOrgStore::set_org_suspended` chỉ cập nhật bản ghi chính của tổ chức. Đăng nhập, cấp quyền kết nối, gắn kết người dùng và tạo cơ sở dữ liệu đều dùng chung `OrgMeta::check_engine`, kiểm tra tổ chức khả dụng trước rồi mới kiểm tra quyền engine. Khi khôi phục tổ chức, giữ nguyên các engine và đăng nhập bị vô hiệu hóa riêng lẻ. Thử lại việc tạo tổ chức sẽ không đặt lại trạng thái.

Vô hiệu hóa một tổ chức chỉ ghi một bản ghi, cấu hình trùng lặp sẽ không ghi thêm. Worker nhận được sự kiện vô hiệu hóa thì ngắt các kết nối cũ theo số tổ chức và mốc thời điểm cấp quyền đầu tiên. Khi kết nối ngủ đông được đánh thức vẫn dùng mốc thời gian đó. Vô hiệu hóa và khôi phục được xử lý riêng biệt ngay cả khi nằm trong cùng một lô thông báo; thông báo vô hiệu hóa đến muộn không được ngắt kết nối đã xác thực lại sau khôi phục. Truy vấn thông thường không cần tra ngược thư mục tổ chức cho mục đích này.

Khi lệnh quản trị trả về, trạng thái tổ chức đã được commit. Ngắt kết nối giữa các nút vẫn phụ thuộc vào việc thông báo được gửi đến. Tài khoản đọc chính sách và mức sử dụng được triển khai độc lập cần thu hồi riêng.

## Tạo cơ sở dữ liệu

`TiKvOrgStore::create_db` khử trùng lặp theo nguồn, tổ chức, không gian tên và số ticket. Tên hiển thị là duy nhất theo tổ chức, không gian và engine. Engine cài đặt tài nguyên một cách idempotent thông qua `DbEngine`; thư mục hệ thống cuối cùng phát hành người dùng và đăng nhập chuyên dụng. Sau khi mất kết nối, tái sử dụng cùng các tham số và chuỗi kiểm tra. Replay không đặt lại mật khẩu hay khôi phục quyền đã thu hồi.

Tên vật lý của cơ sở dữ liệu và tên đăng nhập mặc định dùng định dạng `db_<库号>`. Số logic của Valkey chỉ ảnh hưởng phạm vi khóa của chính cơ sở dữ liệu đó, chuyển logic database sẽ không thay đổi tổ chức, số cơ sở dữ liệu hay người dùng tính phí. Truy vấn nghiệp vụ thông thường không phân tích tài nguyên theo tên hiển thị.

## Gắn cùng một người dùng cho hai đăng nhập

Chương trình quản trị xác thực trước, xác nhận cả hai đăng nhập đều thuộc tổ chức hiện tại. Ví dụ dưới đây liên kết đăng nhập Valkey với đăng nhập PostgreSQL có sẵn trước khi mở kết nối. Xem ví dụ đầy đủ tại `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Khi truyền `None`, đăng nhập chưa gắn kết sẽ nhận số người dùng mới. Khi truyền đăng nhập nguồn, nguồn đó phải đã được gắn kết. Cả hai đăng nhập đều phải được phép đăng nhập. Gắn kết trùng lặp sẽ trả về số đã có, chuyển gắn sang người dùng khác sẽ thất bại.
- Truyền số tổ chức và `owner.get()` cho cơ sở dữ liệu quản trị. Số vai trò chỉ hợp lệ trong phạm vi engine; tên hay số trùng không chứng minh được cùng một người dùng. Khi đăng nhập cũ chưa gắn kết, chỉ dùng nhóm mặc định.
- `TiKvOrgStore::bind_user` trả về số người dùng và dấu thời gian commit tùy chọn. Khi có ghi, cần làm vô hiệu bộ đệm đăng nhập. Khi thao tác qua `EngineCtx::bind_user` của host PostgreSQL sẽ thông báo cho các bộ đệm đăng nhập đã đăng ký. Phiên đang đăng nhập cần xác thực lại mới nhận được thân phận mới.
- Số người dùng được lưu cùng bản ghi đăng nhập trong TiKV. Ở giai đoạn hiện tại, việc gắn kết cần gọi giao diện Rust. Chính sách và mức sử dụng có thể truy cập bằng `hivk` hoặc `valkey-cli`.
