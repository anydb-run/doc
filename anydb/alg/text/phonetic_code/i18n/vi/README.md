# phonetic_code

Thư viện thuật toán mã hóa giọng nói cổ điển `no_std` không phụ thuộc bên ngoài, quy tắc và thứ tự đầu ra tương thích hoàn toàn với `contrib/fuzzystrmatch` của PostgreSQL, bao gồm Soundex, Metaphone một mã, Double Metaphone và mã giọng nói sáu chữ số Daitch-Mokotoff.

- [Tính năng](#tính-năng)
- [Ví dụ sử dụng](#ví-dụ-sử-dụng)
- [Mô tả giao diện](#mô-tả-giao-diện)

## Tính năng

- Không phụ thuộc bên ngoài, không có mã `unsafe`, chỉ cần `core` và `alloc`
- `soundex` trả về mã bốn byte; khi không có chữ cái ASCII, trả về bốn byte không, hành vi tương tự PostgreSQL
- `soundex_difference` thống kê số vị trí giống nhau giữa hai mã Soundex (`0..=4`)
- `metaphone` kiểm tra nghiêm ngặt giới hạn 255 byte cho cả đầu vào và đầu ra, trả về lỗi thông qua `PhoneticErr`
- `double_metaphone` giải mã ký tự UTF-8 `Ç`/`ç` và `Ñ`/`ñ`, đồng thời loại bỏ xung đột byte đầu không phải Latinh, trả về mã chính bốn byte và mã dự phòng khác nhau tùy chọn
- `daitch_mokotoff` phân đoạn dựa trên quy tắc phân nhóm theo byte đầu và xuất ra toàn bộ mã giọng nói sáu chữ số theo thứ tự duyệt cây của PostgreSQL

## Ví dụ sử dụng

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Tính toán mã Soundex bốn byte và độ tương đồng theo bit.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Tính toán Metaphone một mã, đồng thời kiểm tra giới hạn 255 byte và đầu ra khác không.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Tính toán mã chính, mã dự phòng tùy chọn và hiệu quả chuẩn hóa UTF-8 của Double Metaphone.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Xuất ra sáu mã giọng nói Daitch-Mokotoff theo thứ tự của PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Mô tả giao diện

- `soundex(input: &str) -> [u8; 4]`: tạo mã Soundex bốn byte (trả về `[0; 4]` khi không có chữ cái ASCII)
- `soundex_difference(left: &str, right: &str) -> u8`: tính số vị trí giống nhau giữa hai mã Soundex (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: tạo Metaphone một mã, giới hạn đầu vào và đầu ra không quá 255 byte
- `double_metaphone(input: &str) -> (String, Option<String>)`: tạo mã chính bốn byte và mã dự phòng khác nhau tùy chọn
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: tạo toàn bộ mã giọng nói sáu chữ số Daitch-Mokotoff theo thứ tự của PostgreSQL
- `PhoneticErr`: enum lỗi, bao gồm `InputTooLong`, `OutputTooLong` và `ZeroOutputLen`, triển khai `Display` và `core::error::Error`
