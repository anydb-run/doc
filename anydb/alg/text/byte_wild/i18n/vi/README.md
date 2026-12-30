# Khớp ký tự đại diện byte

Khớp trực tiếp bất kỳ chuỗi byte nào, bao gồm chuỗi không byte và UTF-8 không hợp lệ, không cần giải mã ký tự. Thích hợp cho việc lọc khóa, quy tắc máy chủ và phép so sánh `LIKE` trong SQL. Phép khớp bao phủ toàn bộ đầu vào và không cấp phát bộ nhớ trong suốt quá trình.

## Ký tự đại diện byte

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` phân biệt chữ hoa chữ thường. `*` khớp với độ dài bất kỳ, `?` khớp với một byte. `[a-z]` và `[z-a]` biểu thị cùng một khoảng, ký tự `^` ở đầu dùng để phủ định tập hợp. Dấu gạch chéo ngược dùng để thoát byte tiếp theo, dấu ngoặc vuông trái không có dấu đóng sẽ được khớp theo dạng nguyên văn.

## LIKE trong SQL

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % khớp với bất kỳ số lượng ký tự nào, còn `_` khớp với một ký tự chứ không phải một byte.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Chỉ gộp chữ hoa và chữ thường của các chữ cái tiếng Anh.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' chuyển dấu phần trăm ngay sau nó thành giá trị nguyên văn.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Mẫu không được kết thúc bằng ký tự thoát.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: phân biệt chữ hoa chữ thường, mặc định dùng dấu gạch chéo ngược để thoát.
- `like_match_ci`: không phân biệt chữ hoa chữ thường của các chữ cái tiếng Anh, mặc định dùng dấu gạch chéo ngược để thoát.
- `like_match_with`: tùy chỉnh ký tự thoát, truyền `None` để tắt tính năng thoát, dùng `Fold::Ascii` để gộp chữ cái tiếng Anh.

`_` được đếm theo mã điểm Unicode, một chữ Hán hoặc một biểu tượng cảm xúc đều chiếm một `_`. Việc kiểm tra thoát được thực hiện trước ký tự đại diện, do đó `ESCAPE '%'` có thể khớp với dấu phần trăm nguyên văn. Khi cần gộp chữ hoa chữ thường Unicode đầy đủ, trước tiên hãy chuyển cả hai đầu sang chữ thường, sau đó dùng `like_match`.

## Lựa chọn

`LIKE` chỉ giữ lại vị trí lùi của `%` cuối cùng, việc lùi chỉ tiến về phía sau. Khi mẫu cố định, thời gian thực hiện tăng tuyến tính theo độ dài văn bản, trường hợp xấu nhất không vượt quá độ dài văn bản nhân với độ dài mẫu. Chuỗi nguyên văn ở đầu được so sánh bằng một lần cắt lát, các chuỗi nguyên văn liên tiếp có phân biệt chữ hoa chữ thường sau `%` được định vị bằng một lần tìm kiếm ký tự.

Ký tự đại diện byte cũng chỉ ghi lại vị trí của ký tự đại diện có độ dài thay đổi cuối cùng, nhưng việc lùi có thể so sánh lặp lại phần hậu tố của mẫu, mẫu dài và đầu vào có nhiều phần lặp lại sẽ làm tăng thời gian thực hiện.

Cả hai đều hướng đến mẫu ngắn và văn bản ngắn. Khi cần khớp lặp lại cùng một mẫu trên văn bản rất dài, nên chuyển sang dùng chỉ mục đảo ngược hoặc biểu thức chính quy đã được biên dịch trước.
