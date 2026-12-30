# Quét biên ghi đa khối

Định vị các bản ghi hoàn chỉnh từ bất kỳ luồng byte nào được chia nhỏ. Bộ quét duy trì trạng thái bắt đầu trường, trạng thái trích dẫn và trạng thái thoát ký tự mà không lưu trữ dữ liệu đầu vào hay cấp phát bộ nhớ. Thích hợp cho việc đọc văn bản được phân tách theo từng khối hoặc gửi các bản ghi đã mã hóa theo từng dòng.

## Cách sử dụng

```rust
use record_boundary::Scanner;

fn main() {
  let mut scan = Scanner::csv(b',', b'"', b'"');
  assert_eq!(scan.feed(b"1,\"two\n"), None);
  assert_eq!(scan.feed(b"lines\"\nnext"), Some(7));
  let mut row = scan.split(b"a,b\r\nc,d");
  assert_eq!(row.next(), Some(&b"a,b\r\n"[..]));
  assert_eq!(row.next(), Some(&b"c,d"[..]));
}
```

`Scanner::csv` lần lượt nhận các tham số là dấu phân tách, dấu ngoặc kép và ký tự thoát. Chỉ dấu ngoặc kép xuất hiện ở đầu trường mới kích hoạt trạng thái trích dẫn. Khi dấu ngoặc kép và ký tự thoát giống nhau, hai dấu ngoặc kép liên tiếp biểu thị một dấu ngoặc kép nguyên văn. Ngay cả khi hai byte này thuộc về các khối dữ liệu khác nhau, bộ quét vẫn xác định chính xác. `Scanner::text` bỏ qua một byte ngay sau ký tự thoát.

`feed` chỉ nhận phần dữ liệu chưa được quét. Độ dài trả về được tính từ vị trí bắt đầu của lát cắt hiện tại và bao gồm cả ký tự xuống dòng kết thúc. Khi đạt đến biên bản ghi, trạng thái sẽ tự động được đặt lại, phần lát cắt còn lại có thể tiếp tục được truyền vào. Trả về `None` cho biết khối hiện tại đã xử lý xong, trạng thái được giữ lại để truyền khối tiếp theo. Gọi `reset` để bỏ bản ghi hiện tại.

`split` trực tiếp trích xuất các bản ghi từ bộ đệm hoàn chỉnh, giữ lại phần cuối dòng và đoạn cuối cùng không có ký tự xuống dòng. Hàm này chỉ phân chia các biên bản ghi. Việc có chấp nhận dấu ngoặc kép chưa đóng khi kết thúc đầu vào hay không, cũng như cách báo cáo lỗi trường, do trình phân tích cú pháp cấp cao hơn quyết định.
