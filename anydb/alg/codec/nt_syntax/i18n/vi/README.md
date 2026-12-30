# nt_syntax

Khi phân tích cú pháp [NestedText](https://nestedtext.org), việc tách từ vựng, kiểm tra thụt lề và dựng cây giá trị thành nhiều lượt quét sẽ dẫn đến nhiều lần cấp phát heap và sao chép.

`nt_syntax` hoàn thành kiểm tra cú pháp, phân tích cây giá trị không sao chép, quét luồng theo dòng và trích xuất tập con quốc tế hóa trong một lượt quét duy nhất.

Khóa và giá trị một dòng đều mượn trực tiếp lát cắt đầu vào.

Các lớp trên [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) và [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) đều dựa trên tầng cú pháp này.

## Sử dụng

Xem mã minh họa tại [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Lệnh chạy: `cargo run -p nt_syntax --example parse`

```rust
//! Kiểm tra và phân tích cú pháp NestedText, trích xuất cây tập con i18n kèm số dòng

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("tài liệu không rỗng");
  assert!(matches!(value, Value::Dict(_)));
  let dict = value.as_dict().unwrap();
  assert_eq!(dict[0].1.as_str(), Some("example.com"));
  assert_eq!(dict[2].1.as_list().unwrap().len(), 2);

  let entry_li = parse_tree(src)?;
  assert_eq!(entry_li[0].key, "host");
  assert_eq!(entry_li[2].key, "tag_li");
  Ok(())
}
```

## Giao diện

### check

`pub fn check(src: &str) -> Result<()>`

Kiểm tra cú pháp trong một lượt quét, đồng thời từ chối CR trần trong dòng, tránh lệch vị trí khi ghi ngược theo dòng.

Lỗi cú pháp được ưu tiên hơn lỗi giới hạn tập con; khi đầu vào không hợp lệ sẽ không bị báo nhầm thành giới hạn CR trần.

### validate

`pub fn validate(src: &str) -> Result<()>`

Chỉ kiểm tra cú pháp tài liệu, không dựng container, cũng không nối chuỗi nhiều dòng.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Phân tích tài liệu thành `Value`; tài liệu rỗng hoặc đầu vào chỉ chứa chú thích và dòng trống trả về `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Phân tích cây tập con quốc tế hóa, trả về danh sách `Entry` với số dòng bắt đầu từ 1.

Hỗ trợ từ điển gốc, từ điển lồng nhau, chuỗi một dòng hoặc nhiều dòng và danh sách chuỗi thuần.

Các cách viết vượt quá tập con (không phải từ điển ở cấp cao nhất, tập hợp trong dòng, khóa nhiều dòng, danh sách lồng nhau, CR trần trong dòng) sẽ chạy xong kiểm tra cú pháp trước.

Sau đó mới báo `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Thực hiện `check` trước, rồi quét các đoạn giá trị có thể dịch, trả về khoảng byte, thụt lề, cấu trúc dòng và văn bản; giá trị rỗng không tạo mục.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Phân tích không sao chép tập hợp trong dòng `[...]` hoặc `{...}` thành `Value`.

### line_iter và Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Tạo luồng các `Line` không rỗng và không phải chú thích:

- `line_no`: số dòng
- `start` / `end` / `after`: độ lệch bắt đầu/kết thúc của dòng hiện tại và độ lệch byte bắt đầu của dòng tiếp theo
- `depth` / `rest`: số khoảng trắng thụt lề và nội dung đã bỏ thụt lề

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Cung cấp các phương thức `empty_str`, `as_str`, `as_list`, `as_dict` và `into_owned`.

### Entry và Node

`Entry<'a>` ghi lại khóa từ điển `key`, số dòng `line_no` và nút giá trị `node`.

`Node<'a>` phân biệt `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` và `Dict(Vec<Entry<'a>>)`.

### Item và Kind

`Item<'a>` lưu khoảng byte `span`, số khoảng trắng thụt lề `indent`, cấu trúc dòng `kind` và văn bản `text`.

`Kind<'a>` phân biệt `Block` (khối nhiều dòng `>`), `List` (mục danh sách `-`) và `Dict(&'a str)` (nhãn từ điển có dấu hai chấm).

### render_inline、render_block và push_indent

Các hàm nguyên thủy ghi ngược:

- `render_inline(out, indent, tag, text)`: ghi nhãn và giá trị một dòng; khi `text` chứa xuống dòng hoặc mục danh sách có dạng `key: val` thì chuyển thành khối `>`
- `render_block(out, indent, text)`: ghi ra dưới dạng khối `>` nhiều dòng, chuẩn hóa `\r\n` và `\r` thành `\n`
- `push_indent(out, indent)`: ghi hàng loạt khoảng trắng thụt lề đầu dòng

### SyntaxError và Result

`SyntaxError` được chia thành lỗi cú pháp `Line { line_no, msg }` và giới hạn tập con `Unsupported { line_no, msg }`.

Cung cấp các phương thức `line`, `unsupported`, `is_unsupported` và `dup_key`.

`Result<T>` là bí danh của `Result<T, SyntaxError>`.

## Ngữ nghĩa

- Máy trạng thái hoàn thành phân loại dòng, kiểm tra thụt lề, kiểm tra khóa trùng và dựng cây trong một lượt duyệt; `validate` đi qua cùng máy trạng thái nhưng không cấp phát container
- Khóa một dòng và giá trị một dòng mượn lát cắt đầu vào, chỉ cấp phát chuỗi khi hợp nhất khối `>` nhiều dòng
- Toàn bộ 148 ca kiểm thử trong bộ kiểm thử NestedText chính thức đều vượt qua; 66 ca UTF-8 được so sánh từng mục về văn bản và số dòng, 2 ca không phải UTF-8 khác bị từ chối ở tầng giải mã
- Giới hạn độ sâu lồng nhau là 256; khi vượt quá sẽ trả về lỗi, không làm tràn ngăn xếp của luồng gọi
- Sau khi loại bỏ dòng trống và chú thích, các dòng `>` liền kề cùng thụt lề được hợp nhất thành một giá trị; `span` của `scan` bao phủ toàn bộ đoạn khối nhiều dòng
- Mở rộng hỗ trợ ánh xạ nội tuyến trong danh sách `- <key>: <value>` (khóa chỉ gồm chữ cái ASCII, chữ số và `_`/`-`/`.`); `parse_tree` và `scan` từ chối cách viết này
