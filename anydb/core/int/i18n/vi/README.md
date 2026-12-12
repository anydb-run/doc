# anydb_int

Nhân integer độ rộng cố định dùng chung cho mọi engine anydb.

Bao phủ `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, `u128`. Mọi phép toán đều có kiểm tra: tràn, chia cho không và dịch chuyển không hợp lệ lần lượt trả về lỗi rõ ràng.

Tên kiểu bao bọc đặt theo độ rộng bit, `Int16` tức số có dấu 16 bit. Trong SQL, `int2`, `int4`, `int8` được đặt tên theo số byte, khác với cách đặt tên theo độ rộng bit của module này; cần chú ý phân biệt khi ánh xạ giữa các lớp.

Không phụ thuộc runtime bên ngoài, sử dụng `#![no_std]`. Định dạng thập phân dùng bộ đệm trên ngăn xếp, đích đầu ra do bên gọi quyết định.

## Cách sử dụng

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Tràn sẽ trả về None; các hàm try_* giữ lại nguyên nhân cụ thể.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Mã hóa/giải mã nhị phân theo big-endian độ rộng cố định.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Văn bản thập phân được xuất qua Display, lớp dưới tái sử dụng bộ đệm trên ngăn xếp.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Giao diện

- `ExtInt`: các phép toán có kiểm tra, phép toán bit, dịch chuyển, mã hóa/giải mã văn bản và nhị phân dùng chung cho mười độ rộng.
- `checked_*`: tràn hoặc chia cho không trả về `None`, tương thích với thư viện chuẩn.
- `try_*`: phép cộng, trừ, nhân, chia và lấy dư trả về `ExtIntError`, phân biệt `OutOfRange` và `DivisionByZero`.
- `parse_text`: phân tích văn bản thập phân, hỗ trợ dấu cộng/trừ tùy chọn; kiểu không dấu từ chối dấu âm, khoảng trắng ASCII ở đầu và cuối sẽ bị bỏ qua.
- `ExtIntError`: `InvalidInput` (văn bản không hợp lệ), `OutOfRange` (vượt giới hạn), `DivisionByZero` (chia cho không), `InvalidShift` (dịch chuyển không hợp lệ) và `BufferTooSmall` (bộ đệm đích không đủ).
- `encode_be` / `decode_be`: mã hóa/giải mã byte big-endian độ rộng cố định, trả về lỗi nếu độ dài không khớp.
- `encode_memcmp` / `decode_memcmp`: mã hóa big-endian bảo toàn thứ tự, dùng chung cho các trường hợp như khóa chỉ mục.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: chuyển đổi giữa các độ rộng, trả về `OutOfRange` khi vượt giới hạn.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: các kiểu cụ thể.
