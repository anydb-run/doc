# Mã hóa/giải mã văn bản của trường nhị phân

Đọc văn bản hex và văn bản escape kiểu cũ của các trường nhị phân PostgreSQL. Đầu vào thông thường trực tiếp mượn slice gốc, đầu vào escape tái sử dụng buffer của bên gọi. Khi gửi giá trị giao thức nhị phân, có thể truyền trực tiếp byte gốc.

## Cách sử dụng

```rust
use pg_bytea::{decode, encode};

fn main() {
  let mut scratch = Vec::new();
  let text = encode(&[0, 92, 255]);
  assert_eq!(text, r"\x005cff");
  assert_eq!(decode(text.as_bytes(), &mut scratch).unwrap(), [0, 92, 255]);
  assert_eq!(decode(br"cat\000", &mut scratch).unwrap(), b"cat\0");
}
```

`write` thêm văn bản hex chữ thường có tiền tố `\x` vào buffer có sẵn. `encode` trả về chuỗi mới. Khi không cần tiền tố, có thể dùng `write_hex` hoặc `encode_hex`. Khi thêm số hex không tiền tố vào chuỗi có sẵn, dùng `append_hex`.

`decode` chấp nhận tiền tố `\x` hoặc `\X`, yêu cầu mỗi byte tương ứng với hai chữ số hex liên tiếp, không bỏ qua khoảng trắng. Khi không có tiền tố, hai backslash biểu thị một backslash, escape bát phân ba chữ số chỉ được phép trong khoảng `\000` đến `\377`. Khi gặp lỗi, xóa nội dung tạm và giữ lại dung lượng.

Khi cần giữ độc lập kết quả, dùng `decode_owned`. Khi xử lý riêng các số hex không tiền tố, dùng `decode_hex`. Mảng và tệp nhập có thể đã xử lý escape lớp ngoài, bên gọi nên xác định trước lớp mã hóa của trường.

Khi xuất văn bản hex không tiền tố ra tệp hoặc terminal, `write_hex_to` mã hóa phân lô trên stack, mỗi lần ghi tối đa 512 byte, gặp lỗi ghi sẽ trả về ngay. Khi giải thích escape chỉ cho phép một hoặc hai chữ số hex, dùng `hex_digit` để đọc một ký tự, hoa hay thường đều được.
