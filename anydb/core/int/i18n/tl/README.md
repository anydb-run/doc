# anydb_int

Pinagsasaluhang fixed-width integer core ng anydb engine.

Saklaw nito ang `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, at `u128`. Sinusuri ang lahat ng operasyon: ang overflow, division by zero, at invalid shift ay nagbabalik bawat isa ng natatanging error.

Ang mga pangalan ng wrapper type ay batay sa bit width; ang `Int16` ay isang 16-bit signed integer. Sa mga SQL dialect, ang `int2`, `int4`, at `int8` ay pinangalanan ayon sa bilang ng byte, na naiiba sa bit-width naming ng module na ito—tandaan ang pagkakaibang ito kapag nagmamapa sa pagitan ng mga layer.

Walang external runtime dependency; binuo gamit ang `#![no_std]`. Gumagamit ng stack buffer ang decimal formatting, at ang caller ang pumipili ng output destination.

## Paggamit

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Nagbabalik ng None ang overflow; pinapanatili ng try_* ang partikular na dahilan.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Gumagamit ng fixed-width big-endian ang binary encode/decode.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Inilalabas ang decimal text sa pamamagitan ng Display, na muling gumagamit ng stack buffer sa ilalim.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: checked arithmetic, bitwise operations, shifts, at text/binary encoding/decoding na pinagsasaluhan ng lahat ng sampung width.
- `checked_*`: nagbabalik ng `None` kapag may overflow o division by zero, nang alinsunod sa standard library.
- `try_*`: nagbabalik ng `ExtIntError` ang addition, subtraction, multiplication, division, at remainder, at inilalarawan ang pagkakaiba ng `OutOfRange` sa `DivisionByZero`.
- `parse_text`: decimal parsing na may opsyonal na sign; tinatanggihan ng mga unsigned type ang minus sign, at binabalewala ang leading/trailing ASCII whitespace.
- `ExtIntError`: `InvalidInput` (hindi wastong text), `OutOfRange` (lampas sa saklaw), `DivisionByZero`, `InvalidShift`, at `BufferTooSmall` (masyadong maliit ang destination buffer).
- `encode_be` / `decode_be`: fixed-width big-endian byte encoding/decoding; nagbabalik ng error kapag hindi tugma ang haba.
- `encode_memcmp` / `decode_memcmp`: order-preserving big-endian encoding na maaaring gamitin muli para sa mga index key at katulad na gamit.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: mga conversion sa pagitan ng iba't ibang width; nagbabalik ng `OutOfRange` kapag lampas sa saklaw.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: mga konkretong type.
