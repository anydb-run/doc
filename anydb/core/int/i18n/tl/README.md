# anydb_int

Isang fixed-width integer core na ibinabahagi ng anydb engine.

Saklaw nito ang `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, at `u128`. Sinusuri ang lahat ng operasyon: magkakaibang error ang ibinabalik para sa overflow, division by zero, at invalid shift.

Ang mga pangalan ng wrapper type ay batay sa bit width; ang `Int16` ay kumakatawan sa 16-bit signed integer. Sa mga SQL dialect, ang `int2`, `int4`, at `int8` ay pinangalanan ayon sa bilang ng byte, na iba sa bit-width naming convention ng module na ito—dapat tandaan ang pagkakaibang ito kapag nagmamapa sa pagitan ng mga layer.

Walang panlabas na runtime dependency; binuo gamit ang `#![no_std]`. Gumagamit ng stack buffer para sa decimal formatting, at ang output target ay tinutukoy ng tumatawag.

## Paggamit

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Nagbabalik ng None kapag may overflow; pinapanatili ng try_* ang partikular na dahilan ng error.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Gumagamit ng fixed-width big-endian format para sa binary encoding/decoding.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Ang decimal text ay inilalabas sa pamamagitan ng Display, at muling ginagamit ang stack buffer sa ilalim.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: Nagbabahagi ng checked arithmetic, bitwise operations, shift operations, at text/binary encoding/decoding para sa lahat ng sampung width.
- `checked_*`: Nagbabalik ng `None` kapag may overflow o division by zero, alinsunod sa gawi ng standard library.
- `try_*`: Ang addition, subtraction, multiplication, division, at modulo ay nagbabalik ng `ExtIntError`, at pinag-iiba ang `OutOfRange` at `DivisionByZero`.
- `parse_text`: Decimal parsing na sumusuporta sa opsyonal na sign; tinatanggihan ng mga unsigned type ang negatibong sign, at binabalewala ang leading/trailing ASCII whitespace.
- `ExtIntError`: `InvalidInput` (malista ng format na text), `OutOfRange` (labas sa saklaw), `DivisionByZero` (division by zero), `InvalidShift` (invalid shift), at `BufferTooSmall` (masyadong maliit ang target buffer).
- `encode_be` / `decode_be`: Fixed-width big-endian byte encoding/decoding; nagbabalik ng error kapag hindi magkatugma ang haba.
- `encode_memcmp` / `decode_memcmp`: Big-endian encoding na pinapanatili ang pagkakasunod-sunod, na maaaring muling gamitin para sa mga index key at katulad na sitwasyon.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Cross-width conversion; nagbabalik ng `OutOfRange` kapag labas sa saklaw.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: mga konkretong type.
