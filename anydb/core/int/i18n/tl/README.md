# anydb_int

Maging common na fixed-width integer core para sa lahat ng anydb engine.

Saklaw ang `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, at `u128`. Lahat ng operasyon ay may pag-check: ang overflow, division by zero, at ilegal na shift ay magbabalik ng malinaw na error sa bawat isa.

Ang mga pangalan ng wrapper type ay batay sa bit width; ang `Int16` ay 16-bit na signed number. Ang `int2`, `int4`, at `int8` sa SQL dialect ay batay sa bilang ng byte, na iba sa bit-width naming ng module na ito, kaya bigyang-pansin ang pagkakaiba kapag nagmamapa sa pagitan ng mga layer.

Walang external runtime dependency, gumagamit ng `#![no_std]`. Ang decimal formatting ay gumagamit ng stack buffer, at ang output target ay itatatakda ng tumatawag.

## Paggamit

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Ang overflow ay nagbabalik ng None; pinapanatili ng try_* ang partikular na dahilan.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Ang binary encoding at decoding ay fixed-width big-endian.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Ang decimal text ay inilalabas sa pamamagitan ng Display, at ang underlying layer ay muling gumagamit ng stack buffer.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Mga interface

- `ExtInt`: Pagsusuri, bitwise operations, shifting, text, at binary encoding/decoding na pinagsasaluhan ng sampung width.
- `checked_*`: Nagbabalik ng `None` kapag may overflow o division by zero, naaayon sa standard library.
- `try_*`: Ang addition, subtraction, multiplication, division, at remainder ay nagbabalik ng `ExtIntError`, na nag-iiba sa pagitan ng `OutOfRange` at `DivisionByZero`.
- `parse_text`: Decimal parsing na sumusuporta sa opsyonal na plus o minus sign; tinatanggihan ng unsigned types ang minus sign, at binabalewala ang ASCII whitespace sa simula at dulo.
- `ExtIntError`: `InvalidInput` (ilegal na text), `OutOfRange` (lampas sa saklaw), `DivisionByZero`, `InvalidShift`, at `BufferTooSmall` (kulang ang target buffer).
- `encode_be` / `decode_be`: Fixed-width big-endian byte encoding at decoding; nagbabalik ng error kung hindi tugma ang haba.
- `encode_memcmp` / `decode_memcmp`: Order-preserving big-endian encoding, para muling magamit sa mga sitwasyon tulad ng mga index key.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Cross-width conversion; nagbabalik ng `OutOfRange` kapag lampas sa saklaw.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: Mga partikular na type.
