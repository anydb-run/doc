# serde_nt

[NestedText](https://nestedtext.org) dành cho tệp cấu hình và văn bản chỉnh sửa thủ công.

Khi tích hợp với hệ sinh thái [serde](https://serde.rs), việc xây dựng cây trung gian rồi chuyển đổi trước sẽ làm tăng cấp phát heap và chi phí sao chép.

`serde_nt` dựa trên [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) để cung cấp giải tuần tự hóa và tuần tự hóa theo luồng.

Giải tuần tự hóa hỗ trợ mượn không sao chép `&str` và `Cow<str>`, giá trị lá được ánh xạ theo chuỗi thành số, boolean, ký tự và enum.

## Sử dụng

Xem mã nguồn minh họa tại [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Lệnh chạy:`cargo run -p serde_nt --example conf`

```rust
//! Giải tuần tự hóa NestedText thành struct, rồi tuần tự hóa trở lại văn bản

use serde::{Deserialize, Serialize};

#[derive(Debug, PartialEq, Serialize, Deserialize)]
struct Conf {
  host: String,
  port: u16,
  debug: bool,
  tag_li: Vec<String>,
}

fn main() -> serde_nt::Result<()> {
  let text = "host: example.com\nport: 8080\ndebug: no\ntag_li:\n  - alpha\n  - beta\n";
  let conf: Conf = serde_nt::from_str(text)?;
  assert_eq!(conf.port, 8080);

  let out = serde_nt::to_string(&conf)?;
  assert_eq!(serde_nt::from_str::<Conf>(&out)?, conf);
  Ok(())
}
```

## Giao diện

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Giải tuần tự hóa văn bản NestedText thành `T` theo một lượt dạng luồng, không xây dựng cây trung gian, có thể mượn trực tiếp `&str` hoặc `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Từ cây giá trị `nt_syntax::Value` đã được phân tích, giải tuần tự hóa thành `T`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Tuần tự hóa thành văn bản NestedText theo một lượt dạng luồng, không cấp phát cây `Value` trung gian, đầu ra có ký tự xuống dòng ở cuối.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Tuần tự hóa `T` thành `nt_syntax::Value<'static>` có quyền sở hữu.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Ghi cây giá trị `nt_syntax::Value` trở lại văn bản, quy tắc định dạng giống với `to_string`.

### Error và Result

`Error` chứa `Syntax(nt_syntax::SyntaxError)` và `Msg(String)`, cung cấp `Error::msg` để tạo lỗi ngữ nghĩa.

`Result<T>` là bí danh của `Result<T, Error>`.

## Ánh xạ kiểu

- Chuỗi được ánh xạ nguyên trạng; số, boolean (`true`/`yes` và `false`/`no`, không phân biệt chữ hoa chữ thường), `char` và các kiểu `FromStr` được phân tích theo chuỗi
- `Option<T>`:giá trị trống tương ứng `None`, giá trị không trống tương ứng `Some`
- Danh sách, tuple, ánh xạ và struct tương ứng với danh sách và từ điển của NestedText
- Enum tương ứng với chuỗi hoặc từ điển một khóa, hỗ trợ biến thể unit và biến thể có dữ liệu
- Hỗ trợ `#[serde(untagged)]` và `#[serde(borrow)]`; giải tuần tự hóa dạng mượn không sao chép

## Quy tắc ghi trở lại

- Thụt lề cố định 2 dấu cách; chuỗi chứa xuống dòng hoặc khoảng trắng đầu cuối được ghi thành khối nhiều dòng `>`
- Khóa không thể ghi trên một dòng (chứa `: `, khoảng trắng đầu cuối, xuống dòng, hoặc bắt đầu bằng ký tự dẫn cú pháp) được đổi thành khóa nhiều dòng `: `
- Danh sách rỗng ghi `[]`, từ điển rỗng ghi `{}`, chuỗi rỗng ghi `key:`
- `\r\n` và `\r` trần được ghi thống nhất thành `\n`

## Lỗi

NestedText không có ràng buộc lược đồ, lỗi cú pháp được báo theo dòng.

Thông điệp khớp từng ký tự với triển khai chính thức, như `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

Kiểu không khớp của `from_str` và `from_value` được quy về `Error::Msg`, không kèm số dòng.

## Hiệu năng

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) đo thực tế: 200 từ điển lồng nhau, `aarch64`, `--profile bench`, thời gian mỗi thao tác và số lần cấp phát heap.

| Thao tác                    | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Số lần phân bổ  |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Kiểm tra cú pháp            | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849     |
| Phân tích thành cây giá trị | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849   |
| Phản chuỗi hóa (sở hữu)     | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| Phản chuỗi hóa (vay mượn)   | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| Chuỗi hóa                   | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## Giới hạn

- Không hỗ trợ mảng byte, NestedText không có kiểu nhị phân
- Khóa từ điển phải được tuần tự hóa thành chuỗi, dùng danh sách hoặc từ điển làm khóa sẽ báo lỗi

Kiểm thử nhất quán bao phủ 148 trường hợp kiểm thử trong bộ kiểm thử chính thức, tài liệu hợp lệ sau khi ghi lại và phân tích lại vẫn giữ nguyên cây giá trị.

Việc so sánh từng ký tự thông điệp lỗi và số dòng xem tại kiểm thử `nt_syntax`.
