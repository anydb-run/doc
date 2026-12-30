# anydb_int

Lõi số nguyên có độ rộng cố định được chia sẻ bởi engine anydb.

Bao gồm `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` và `u128`. Mọi thao tác đều được kiểm tra: tràn số, chia cho không và dịch chuyển không hợp lệ mỗi loại đều trả về một lỗi riêng.

Tên các kiểu bao bọc được đặt theo số bit; `Int16` biểu thị số nguyên có dấu 16 bit. Trong các dialect SQL, `int2`, `int4` và `int8` được đặt tên theo số byte, khác với cách đặt tên theo số bit của module này — cần lưu ý sự khác biệt này khi ánh xạ giữa các lớp.

Không phụ thuộc runtime bên ngoài; được xây dựng với `#![no_std]`. Định dạng thập phân sử dụng bộ đệm ngăn xếp, đích đầu ra do bên gọi chỉ định.

## Cách sử dụng

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Trả về None khi tràn số; các hàm try_* giữ nguyên nguyên nhân lỗi cụ thể.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Mã hóa/giải mã nhị phân sử dụng định dạng big-endian có độ rộng cố định.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Văn bản thập phân được xuất qua Display, lớp dưới cùng tái sử dụng bộ đệm ngăn xếp.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: Các phép toán số học có kiểm tra, phép toán bit, dịch chuyển và mã hóa/giải mã văn bản/nhị phân, được chia sẻ bởi cả mười độ rộng.
- `checked_*`: Trả về `None` khi tràn số hoặc chia cho không, nhất quán với hành vi của thư viện chuẩn.
- `try_*`: Phép cộng, trừ, nhân, chia và lấy dư trả về `ExtIntError`, đồng thời phân biệt `OutOfRange` và `DivisionByZero`.
- `parse_text`: Phân tích văn bản thập phân, hỗ trợ dấu bất kỳ; các kiểu không dấu sẽ từ chối dấu âm, khoảng trắng ASCII ở đầu và cuối bị bỏ qua.
- `ExtIntError`: `InvalidInput` (văn bản có định dạng sai), `OutOfRange` (vượt phạm vi), `DivisionByZero` (chia cho không), `InvalidShift` (dịch chuyển không hợp lệ) và `BufferTooSmall` (bộ đệm đích quá nhỏ).
- `encode_be` / `decode_be`: Mã hóa/giải mã byte big-endian có độ rộng cố định; trả về lỗi khi độ dài không khớp.
- `encode_memcmp` / `decode_memcmp`: Mã hóa big-endian bảo toàn thứ tự, có thể tái sử dụng cho khóa chỉ mục và các trường hợp tương tự.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Chuyển đổi giữa các độ rộng; trả về `OutOfRange` khi vượt phạm vi.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: các kiểu cụ thể.
