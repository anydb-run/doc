# anydb_fts

Ba khả năng cấp hai của anydb: tìm kiếm toàn văn, bảo mật cấp hàng và thông báo sự kiện cụm.

Ba hệ thống con độc lập với nhau, đều được thiết kế theo nguyên tắc sở hữu đơn nhân: phiên, bộ đệm kế hoạch và handle lưu trữ không được chia sẻ xuyên luồng; giữa các nhân chỉ truyền tin qua `hio_mesh`.

## Tìm kiếm toàn văn

`TsVector` lưu giữ các token đã sắp xếp theo thứ tự từ điển, cùng vị trí và trọng số; `TsQuery` hỗ trợ `&`, `|`, `!` và cụm vị trí `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Cấu hình tiếng Anh loại bỏ các từ dừng, nhưng đếm vị trí vẫn tiếp diễn bình thường, do đó khoảng cách trong cụm có chứa từ dừng khớp với PostgreSQL. Phân từ chỉ thực hiện chuyển chữ thường ASCII; ký tự đa byte được giữ nguyên theo byte gốc.

Chỉ mục đảo không nhét toàn bộ một danh sách posting vào một khóa. Tất cả các hàng dùng chung tiền tố `t{phys}_i{idx}{scope}`; `ShardedGin::with_prefix` cho phép engine không phải SQL đổi sang tiền tố logic `v{org}{db}V{ver}`:

- `\x00 || token || \x01 || phân mảnh u48`: phân mảnh được nén, giá trị là `roaring::RoaringBitmap`, mỗi phân mảnh chứa tối đa `2^16` độ lệch tài liệu.
- `\x02 || doc_id`: hàng nén ánh xạ tài liệu tới handle; `\x03 || loại || handle`: ánh xạ handle tới số tài liệu.
- `\x04 || token || \x01 || doc_id`: giá trị tăng `+1` / `-1` được ghi trực tuyến.
- `\x06 || doc_id`: `tsvector` đầy đủ, chỉ được đọc khi cần xác minh chính xác cụm hoặc sắp xếp.
- `\x07 || doc_id`: hàng thống kê BM25, mã hóa độ dài tài liệu và tần suất của từng token, nhờ đó khi sắp xếp không cần đọc lại vector đầy đủ.

Số tài liệu được cấp phát bởi chuỗi `GinDoc` của `anydb_autoid`; khởi động lại, xóa và nén đều không làm lùi số cấp phát.

Đánh giá biểu thức boolean trước tiên biên dịch truy vấn thành chương trình hậu tố, sau đó thực thi lặp lại mà không tạo future đóng gói cho mỗi nút. `Not` quét các hàng tài liệu bằng cách bù trừ theo luồng, không còn vật chất hóa toàn bộ tài liệu trước; các mục phủ định của `And` được trừ trực tiếp khỏi kết quả của mục trước đó. Việc phủ định cụm và phủ định có trọng số vẫn cần xác minh chính xác theo vị trí hoặc trọng số, do đó giữ lại toàn bộ ứng viên và để việc tra bảng thu hẹp kết quả. Việc tra bảng đọc vector và handle theo trang `SCAN_PAGE`, nên truy vấn rộng sẽ không giữ toàn bộ vector cùng lúc trong bộ nhớ.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

Môi trường sản xuất dùng `TiKvGinStore` để liên kết `GinStore` với `SqlTxn` hiện tại; mỗi phương thức đọc-ghi đều kiểm tra và áp dụng `TimeoutBudget` của bên gọi trước, ngân sách hết hạn sẽ trả về `Error::Timeout` trước khi gửi yêu cầu theo lô. Phần còn lại của `GinStore` có thể dùng cho nhúng và kiểm thử.

## Bảo mật cấp hàng

`RlsPolicy` tương ứng với một hàng trong `pg_policy`. `RlsPlanner::compile` biên dịch một `RlsRequest` thành `using`, `check`, rào chắn bảo mật và khóa bộ đệm kế hoạch.

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

Quy tắc kết hợp khớp với PostgreSQL: chính sách `PERMISSIVE` thực hiện `OR` trước, chính sách `RESTRICTIVE` thực hiện `AND` sau, và giữa hai nhóm thực hiện `AND`. Khi không có chính sách nới lỏng nào phù hợp, quyền truy cập bị từ chối theo mặc định. `role_li` của chính sách trống có nghĩa là `PUBLIC`.

`WITH CHECK` bao phủ `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` và `COPY FROM`. Khi câu lệnh cập nhật không ghi `WITH CHECK`, hệ thống quay về `USING`. Xác minh thất bại trả về `Error::RlsViolation` với SQLSTATE là `42501`; thông báo lỗi chỉ ra chính sách đầu tiên thực sự đóng góp vào biểu thức `WITH CHECK`, chứ không phải chính sách chỉ tham gia `USING` hoặc chỉ dùng cho `SELECT`.

Rào chắn `LEAKPROOF` tách vị ngữ của chính sách thành hai phần:

- `barrier.pushdown` chỉ chứa các biểu thức leakproof, có thể đẩy xuống bộ lưu trữ hoặc chỉ mục một cách an toàn;
- `barrier.local` chứa các biểu thức còn lại, bắt buộc phải được đánh giá phía trên rào chắn.

Điều kiện không leakproof do người dùng cung cấp không bao giờ được thực thi trước vị ngữ của chính sách; `1 / (secret - 10)` không thể nhìn thấy các hàng bị chính sách ẩn đi. `AND` được tách thành từng mục; chỉ cần một nhánh trong `OR` không leakproof thì toàn bộ `OR` sẽ được giữ lại ở phía cục bộ.


Khóa bộ đệm kế hoạch `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` bao gồm vai trò hợp lệ sau khi phân tích ngữ cảnh bảo mật của chế độ xem, cùng với phạm vi của chế độ A đã được cố định vào vị ngữ. Chế độ xem `SECURITY DEFINER` khớp chính sách theo vai trò chủ sở hữu và mang theo một cách tường minh các cờ `bypass_rls`/`is_owner` của chủ sở hữu thông qua `SecurityMode::definer`; do đó, người gọi có `BYPASSRLS` hoặc tư cách chủ sở hữu bảng cũng không thể nâng quyền của hàm này; `SECURITY INVOKER` sử dụng các cờ của chính người gọi.

Một câu lệnh `INSERT ... ON CONFLICT DO UPDATE` hoặc `MERGE` có thể đi qua nhiều nhánh. `RlsPlan::branch_check_li` và `branch_using_li` giữ lại vị ngữ riêng cho mỗi hành động; `enforce_branch` và `visible_branch` chỉ xác minh các nhánh thực sự được thực thi, trong khi `enforce` giữ lại phép `AND` thận trọng của tất cả các nhánh.

`FilterPlan::barrier` cho biết liệu vị ngữ của chính sách sau khi hợp nhất với điều kiện của người dùng có còn cần rào chắn hay không; ngay cả khi toàn bộ chính sách đều leakproof, nếu điều kiện của người dùng không leakproof thì cờ này vẫn là true.

## Thông báo cụm

`NotifyBuffer` tạm thời lưu trữ các `NOTIFY` trong phạm vi giao dịch:

- Giới hạn tải trọng là 8000 byte, giới hạn tên kênh là 63 byte;
- Trong cùng một giao dịch, các cặp `(kênh, tải trọng)` được khử trùng;
- `SAVEPOINT` ghi lại độ sâu, `RELEASE` hợp nhất các thông báo ở tầng trong với tầng cha, còn `ROLLBACK TO` chỉ loại bỏ các thông báo ở tầng trong;
- Chỉ khi bên gọi thực hiện `COMMIT`, `commit_buffer` mới ghi thông báo tồn tại vào `MutationOverlay` của cùng một giao dịch.

Khóa của `SYS_NOTIFY_LOG` là:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Tất cả các lượt quét và GC đều bắt đầu từ tiền tố `(org_id, database_id)`, không hiển thị liên tổ chức. Các bucket thời gian phân chia theo TSO vật lý mỗi 60 giây; GC chỉ xóa bucket nguyên vẹn, không chạm vào bucket hiện tại.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` nhận `now_tso` khởi tạo khi được dựng, bắt đầu đăng ký từ dấu thời gian này, không phát lại lịch sử sớm hơn. Mỗi lần `poll` đều quét lại từ mức nước này và loại trùng theo khóa đã lưu trữ: khóa sắp xếp theo `start_ts`, nhưng giao dịch hiển thị theo thứ tự cam kết; nếu dùng thứ tự khóa làm mức nước, các giao dịch dài cam kết muộn sẽ bị bỏ qua vĩnh viễn. Tập hợp loại trùng chính là cái giá cho tính đúng đắn này; `advance_since_ts` đẩy mức nước lên ranh giới cam kết an toàn của GC và dọn tất cả khóa dưới ranh giới đó, giữ kích thước tập hợp có giới hạn trong các đăng ký dài ngày.

`poll` đưa khung `'A'` vào hàng đợi phiên đích, sau đó dùng `CoreWakeGate` của `WakeMatrix` đánh thức Worker Core tương ứng; core đang chạy không tạo lệnh gọi hệ thống, chỉ cạnh trạng thái ngủ mới thực sự đánh thức. `drain_core_frame_li` chuyển toàn bộ khung chờ gửi của một core cho Infra Core, để nó gửi qua mesh; cuối cùng `SessionNotifyQueue` do chính Worker Core giữ và gọi `ready_for_query` để giải phóng.

Khung của mỗi phiên chỉ được gửi tại ranh giới `ReadyForQuery('I')`. Ranh giới `T` hoặc `E` tiếp tục được đệm, do đó thông báo không bị chèn giữa các dòng `DataRow`.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Ràng buộc sử dụng

- Một chỉ mục và một tập hợp đăng ký kênh thuộc sở hữu của một core duy nhất; bên ghi không chia sẻ bộ nhớ, giao giữa các core qua `hio_mesh`.
- Vị trí trong tài liệu dùng `u16`, một tài liệu biểu diễn được 16383 vị trí token.
- Phân từ chỉ gộp hoa/thường ASCII; bộ phân từ không làm stemming, cấu hình `english` chỉ lọc từ dừng.
- Toán hạng của cụm vị trí phải là token hoặc chuỗi cụm; biểu thức con Boolean tham gia `<->` không thể cho ra khoảng vị trí.
- `NotifyHub` đăng ký theo mức nước cấp Hub, dựa vào loại trùng theo khóa để đảm bảo không mất giao dịch cam kết muộn; nhật ký lưu trữ bản thân không phải hàng đợi theo thứ tự cam kết.
- `drain_core_frame_li` là điểm giao nhận giữa các core: khung rời ánh xạ Hub, qua mesh đến Worker sở hữu phiên đó.
- GC xử lý theo bucket thời gian nguyên vẹn, bucket hiện tại không bị dọn sớm.

## Kiểm thử

`engine/fts/tests/` bao phủ:

- Giao từ tần suất cao liên phân mảnh và hợp nhất nén. Bài kiểm bắt đầu cấp số tài liệu từ trước ranh giới phân mảnh, xác minh hợp nhất tự động, xóa tăng thủ công và tính nhất quán tập kết quả trước/sau hợp nhất;
- Cụm `<->` và khoảng cách `<N>`, bia mộ và tái tạo;
- Kết hợp RLS lỏng/chặt, từ chối mặc định, `42501` của `WITH CHECK`, kiểm tra nhánh ON CONFLICT/`MERGE`, rào chắn `LEAKPROOF`, phạm vi chế độ A và khóa bộ đệm kế hoạch;
- Loại trùng thông báo, hoàn tác `SAVEPOINT`, ghi nhật ký cam kết/hoàn tác, cô lập tổ chức và CSDL, không phát lại lịch sử khởi tạo, giao dịch cam kết muộn, giao nhận khung liên core, đánh thức core ngủ, ranh giới khung `ReadyForQuery('I')`.
