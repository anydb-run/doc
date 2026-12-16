# anydb_int

Lõi số nguyên có độ dài cố định, được chia sẻ bởi công cụ anydb.

Bao phủ `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` và `u128`. Mọi thao tác đều được kiểm tra: tràn số, chia cho không và dịch chuyển không hợp lệ đều trả về một lỗi riêng biệt.

Tên các kiểu bao bọc tuân theo độ rộng bit; `Int16` là số nguyên có dấu 16 bit. Trong các phương ngữ SQL, `int2`, `int4` và `int8` được đặt tên theo số byte, khác với cách đặt tên theo độ rộng bit của mô-đun này—hãy lưu ý sự khác biệt khi ánh xạ giữa các lớp.

Không có phụ thuộc runtime bên ngoài; được xây dựng với `#![no_std]`. Định dạng thập phân sử dụng bộ đệm ngăn xếp, với đích đầu ra do người gọi lựa chọn.

## Cách sử dụng

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Tràn số trả về None; try_* giữ lại nguyên nhân cụ thể.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Mã hóa/giải mã nhị phân sử dụng big-endian có độ dài cố định.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Văn bản thập phân được xuất ra qua Display, tái sử dụng bộ đệm ngăn xếp bên dưới.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: phép toán số học có kiểm tra, phép toán bit, dịch chuyển và mã hóa/giải mã văn bản/nhị phân được chia sẻ cho cả mười độ rộng.
- `checked_*`: trả về `None` khi tràn số hoặc chia cho không, nhất quán với thư viện chuẩn.
- `try_*`: phép cộng, trừ, nhân, chia và lấy phần dư trả về `ExtIntError`, phân biệt `OutOfRange` với `DivisionByZero`.
- `parse_text`: phân tích cú pháp thập phân với dấu tùy chọn; các kiểu không có dấu sẽ từ chối dấu trừ, và khoảng trắng ASCII ở đầu hoặc cuối sẽ bị bỏ qua.
- `ExtIntError`: `InvalidInput` (văn bản không hợp lệ), `OutOfRange` (ngoài phạm vi), `DivisionByZero`, `InvalidShift` và `BufferTooSmall` (bộ đệm đích quá nhỏ).
- `encode_be` / `decode_be`: mã hóa/giải mã byte big-endian có độ dài cố định; sự không khớp về độ dài sẽ trả về lỗi.
- `encode_memcmp` / `decode_memcmp`: mã hóa big-endian bảo toàn thứ tự, có thể tái sử dụng cho khóa chỉ mục và các trường hợp tương tự.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: chuyển đổi giữa các độ rộng; giá trị ngoài phạm vi sẽ trả về `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: các kiểu cụ thể.
