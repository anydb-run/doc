# anydb_usage

Viết hàng loạt thay đổi thời gian CPU và lưu trữ của các tổ chức khác nhau vào TiKV. Yêu cầu tiền cảnh chỉ đưa phần gia tăng vào hàng đợi cục bộ. Dịch vụ PostgreSQL và Valkey sử dụng `UsageReceiver::into_metered`, chỉ ghi chi tiết hóa đơn và tiến độ gửi. Các chỉ số chẩn đoán như vai trò đăng nhập, lưu lượng mạng, số lần đọc/ghi được giữ trong tầm nhìn bộ nhớ ở phía quản trị.

## Tổng hợp CPU theo người dùng

Tích lũy nanôgiây CPU thực tế của luồng theo tổ chức, engine, instance CSDL, giờ UTC và mã người dùng CSDL. Khi nhiều kết nối, vai trò và node cùng dùng một mã người dùng thì gộp lại. Các tổ chức, engine hoặc instance CSDL khác nhau cùng mã thì độc lập với nhau. Yêu cầu không gắn mã người dùng được liệt kê riêng. Yêu cầu hệ thống và CSDL quản trị chuyên dụng không tính phí.

`TiKvUsageStore::cpu_usage` đọc khoảng giờ hoàn chỉnh của một CSDL theo `UsagePeriod`, bao gồm điểm đầu, không bao gồm điểm cuối. Một lần đọc phân trang theo phạm vi khóa để lấy tổng nanôgiây của tất cả người dùng, trong đó `None` trong giá trị trả về chỉ rõ lượng dùng chưa gán. Tổng cả CSDL lấy bằng tổng tất cả chi tiết, không lưu trữ hay tính thêm một phần cho cả CSDL. Chỉ đổi đơn vị khi xuất ra, hai câu lệnh mỗi câu 500 nanôgiây cộng lại thành 1 micrôgiây.

`cpu_usage`, `storage_usage` và `database_usage` là giao diện đối chiếu ở tầng dưới, sử dụng khoảng do phía gọi cung cấp. Xuất hóa đơn sử dụng `confirmed_usage`, đồng thời xác minh tiến độ bền vững.

## Đối chiếu cả CSDL

`TiKvUsageStore::database_usage` đọc CPU và dung lượng từ cùng một snapshot TiKV. CPU chỉ đọc khoảng được chỉ định. Dung lượng đọc lịch sử thay đổi của CSDL đó theo người nắm giữ và giờ, phân trang, dùng thay đổi ròng trước kỳ để khôi phục số dư. Giữa các trang chỉ giữ trạng thái tính toán của người nắm giữ hiện tại và các giá trị đọc đã tổng hợp của người dùng.

Ví dụ, tháng trước ghi 24 byte, ngày đầu tháng này không có thao tác nào, cả ngày vẫn có mức chiếm 24 byte·ngày. Khi đọc ở phía nền thì bù tính khoảng thời gian này, không cần ghi record cho CSDL tĩnh theo từng giờ. Thay đổi lịch sử còn dùng để khôi phục số dư đầu kỳ, phải được bảo toàn đầy đủ trước khi đưa vào record chuyển kỳ.

Giá trị trả về phân biệt `Share` theo mã người dùng. CPU thuộc về bên thực thi, dung lượng thuộc về người nắm giữ. Mục chưa gán được liệt kê riêng. Lượng dùng đọc không ghi vào TiKV, càng nhiều thay đổi lịch sử thì cần càng nhiều lượt đọc để tính lại.

## Xả

- `UsageCollector::flush_in` trả về thời gian đến lần gửi tiếp theo. Khi đầu ghi đã đăng ký ở trạng thái rảnh, chỉ chờ đến giờ UTC tròn kế tiếp, không khởi tạo bộ đếm thời gian riêng cho mỗi tổ chức. Tất cả tổ chức cùng một bộ thu thập dùng chung một thời hạn.
- Chi tiết và tiến độ ghi của PostgreSQL nằm ở `<prefix>_pg`, của Valkey ở `<prefix>_valkey`. Thay đổi trong mỗi không gian khóa đích được sắp theo khóa, gửi theo từng khối. Khi thử lại các lô đã gửi thì bỏ qua các khối hoàn tất. Khoảng thời gian thử lại lấy giá trị nhỏ hơn giữa chu kỳ cấu hình và 5 giây, không cần chờ yêu cầu mới.
- Trong triển khai hỗn hợp, PostgreSQL và Valkey mỗi bên tự tổng hợp lượng dùng của tất cả nhân hoạt động. Cả hai cùng dùng chung tầm nhìn phía quản trị, ghi nhận tiến độ gửi độc lập. Tầm nhìn phía quản trị chỉ dùng để quan sát, không được ghi sổ lần hai.

Khi hàng đợi đầy, PostgreSQL thử lại trước lần đo tiếp theo. Nếu thử lại vẫn đầy thì từ chối câu lệnh mới, tránh việc bên gọi nhúng trong cùng một tác vụ phải chờ chính mình tạo chỗ trống trong hàng đợi. Valkey khi chuyển vai trò hoặc CSDL thì giữ gán cũ, đợi hàng đợi có chỗ trống rồi mới chuyển giao. Thời gian chờ không tính vào CPU. Khi ghi bền thất bại và chi tiết CPU chờ ghi đạt ngưỡng, bộ thu thập tạm dừng lấy dữ liệu mới từ hàng đợi, gửi lại theo lô gốc. Khi PostgreSQL dừng, dùng `finish_input` lấy hết dữ liệu còn lại trong hàng đợi rồi gửi lô cuối cùng. Thử lại lô chỉ xử lý được record còn khôi phục được, không thể tìm lại dữ liệu bộ nhớ chưa gửi trước khi tiến trình thoát bất thường.

## Chỉ ghi lượng dùng lưu trữ có thay đổi

Mỗi tiến trình tự tích lũy thay đổi dung lượng cục bộ. CPU mặc định gửi hàng loạt mỗi phút. Khi thay đổi ròng lưu trữ đạt 128 MB, gửi tại biên phút. Các thay đổi khác đợi đến giờ UTC tròn kế tiếp. CSDL không có thay đổi không tạo record. Thoát bình thường, xả tường minh và áp lực dung lượng có thể gửi sớm.

## Khử trùng đa node

Chỉ khử trùng với các lần thử lại cùng lô. Hai node mỗi node tiêu 5 mili giê, dù cùng giá trị vẫn cộng thành 10 mili giê. Hai node mỗi node tăng 80 MB, giữ lại trên máy tương ứng đợi giờ tròn để gửi, không phát truy vấn xuyên node để xác định có vượt 128 MB hay không.

Hai node mỗi node tăng 128 MB, tổng cộng phải tăng 256 MB. TiKV trong cùng một giao dịch đọc hàng loạt tiến độ gửi và các dòng thay đổi, sau khi gộp thì ghi nguyên tử. Thử lại do hết thời gian chờ dùng lại mã lô gốc. Khối đã gửi thì bỏ qua, khối xung đột thì đọc lại. Mỗi đầu ghi phải có mã node riêng, một thay đổi nghiệp vụ chỉ giao cho một đầu ghi.

- Ước tính cục bộ dùng thay đổi ròng do phiên báo cáo, gán vào giờ theo thời điểm thu thập. PostgreSQL tạm tính dữ liệu dòng, xóa chỉ mục thiếu kích thước giá trị gốc đầy đủ. Valkey ghi đè chuỗi tính chênh ròng theo chiều dài cũ mà giao dịch ghi đọc được, đặt hàng loạt cùng khóa chỉ tính giá trị cuối. Dung lượng không rõ người gán được liệt kê riêng. Thay đổi đã triệt tiêu trước khi phiên báo cáo không thể khôi phục.
- Khi có thể lấy được từng thay đổi, dùng `StorageBatch::record` truyền người nắm giữ, thời gian gửi và số byte trước/sau thay đổi. Gọi `advance` theo phút đã xác nhận từ nguồn, rồi gọi `flush` của bộ thu thập. Cùng một lô thay đổi chỉ chọn một nguồn.
- `TiKvUsageStore::storage_usage` dựa trên dung lượng đầu kỳ và khoảng giờ tròn đã xác nhận để trả về dung lượng cuối kỳ và tổng byte·mili giây tích lũy. Truy vấn bỏ qua khoảng tĩnh, tính trực tiếp theo số dư và khoảng cách. Tăng 100 MB rồi nửa giờ sau xóa hết, nếu cả hai thay đổi đều đã báo cáo, tính 50 MB·giờ.

## Xác nhận đã báo đủ

Mỗi node của mỗi engine dùng chung một dòng tiến độ gửi. Khi dịch vụ khởi động, gọi `register_writer`, đăng ký dấu thời gian của tiến trình hiện tại vào TiKV. Nhân hoạt động nhận yêu cầu nghiệp vụ sau khi đăng ký hoàn tất. Số thứ tự lô tăng riêng theo không gian khóa đích, khi phát lại không phụ thuộc thứ tự xử lý của engine khác. Trong quá trình phát hành lăn, mỗi đầu ghi chạy đồng thời cần mã node riêng.

Mỗi giờ tròn, `flush_metered` xử lý trước dữ liệu đã xếp hàng, sau khi tất cả khối đã gửi mới cập nhật tiến độ. Dù node đó không có lượng dùng, vẫn chỉ cập nhật dòng này. Bộ thu thập xác nhận theo phần gia tăng đã chuyển giao. CPU giao sau khi đã khóa sổ thì gán vào giờ chưa khóa sổ, ước tính dung lượng ghi sổ theo thời điểm thu thập. Không thể khôi phục thay đổi chưa chuyển giao hoặc đã triệt tiêu.

`source_progress` trả về mã node và trạng thái. Giờ là giá trị chặn không nằm trong khoảng đã xác nhận.

- `Starting` nghĩa là mã node đã đăng ký, đang đối chiếu thời gian xác nhận của các node trong engine này. Lúc này không được ghi lượng dùng. Đối chiếu thất bại có thể thử lại với cùng mã node, không tạo khoảng trống vô căn cứ.
- `Active` nghĩa là đã cho phép ghi. Sau khi node mất kết nối, tiến độ dừng tại vị trí xác nhận cuối cùng.
- `Closed` cho biết quá trình gửi báo cáo dừng máy đã hoàn tất. Khi vẫn còn đầu ghi, không cần chờ các nút đã đóng. Khi tất cả đã đóng, đọc tối đa đến mốc giờ gần nhất được xác nhận.
- `Gap` cho biết tiếp quản bất thường, dừng máy chưa xả hết hoặc mất bản ghi dung lượng. Có thể tiếp tục thu thập dữ liệu; khởi động lại sẽ không tự động xóa khoảng trống.
- `Unknown` cho biết có dữ liệu ghi chưa được đăng ký. Khi không có bất kỳ bản ghi đăng ký nào hoặc có nguồn không xác định, hệ thống từ chối xác nhận.

`confirmed_usage` đọc mức sử dụng của toàn bộ nút và từng cơ sở dữ liệu thuộc engine đó trong cùng một bản chụp TiKV. Thời điểm xác nhận lấy giá trị nhỏ nhất giữa các nút đang hoạt động và nút thiếu báo cáo. Nút đã đăng ký chỉ có thể giới hạn thời điểm này, không thể đơn lẻ chứng minh mức sử dụng bằng 0. Khoảng trống ở một nút sẽ ngăn tất cả tổ chức thuộc cùng engine đó phát hành dữ liệu các khoảng thời gian sau. Khi xử lý sự cố, trước tiên đối chiếu số nút, thời gian và chi tiết gốc, giữ nguyên tiến độ gửi, tạm dừng kết toán cho các khoảng thời gian bị ảnh hưởng. Việc sửa khoảng trống và xác nhận lại chưa được kết nối.

Lần này đã điều chỉnh định dạng nhị phân của tiến độ gửi. Gắn kết hợp nguyên mẫu sử dụng không gian khóa kiểm thử trống. Đọc định dạng cũ sẽ báo lỗi; không thể xóa trực tiếp các dòng tiến độ rồi phát lại lô cũ.

Dữ liệu trong bộ nhớ chưa gửi, nhiều nút thu thập trùng lặp cùng sự kiện và phát lại với mã lô khác sau khởi động lại đều cần hiệu chuẩn phía upstream. Dữ liệu ước tính không được kết toán trực tiếp.

## Ví dụ đọc

`examples/read_cpu.rs` minh họa việc đọc tin cậy ở chế độ nền một khoảng đã xác nhận. Ví dụ chỉ đọc các không gian khóa hiện có, không tạo tài nguyên. Người dùng phía downstream nên truy vấn qua giao diện hóa đơn chỉ đọc được ủy quyền, không phân phát chứng từ TiKV.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Đầu ra liệt kê trước tiến độ của các nút bắt đầu bằng `source`, sau đó mỗi dòng lần lượt là mã người dùng cơ sở dữ liệu và số nanogiây CPU. Mã người dùng 0 là chưa được gán. Số thứ tự giờ bắt đầu từ mốc Unix epoch; thời điểm xác nhận trong ví dụ cần thay bằng thời hạn mà nguồn thực tế đã báo đủ.
