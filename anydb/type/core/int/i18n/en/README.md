# anydb_int

Fixed-width integer core shared by the anydb engine.

Covers `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, and `u128`. All operations are checked: overflow, division by zero, and invalid shifts each return distinct errors.

Wrapper types are named by bit width; `Int16` denotes a 16-bit signed integer. In SQL dialects, `int2`, `int4`, and `int8` are named by byte count, which differs from this module's bit-width convention—be mindful of this distinction when mapping across layers.

No external runtime dependencies; built with `#![no_std]`. Decimal formatting uses a stack buffer, with the output target specified by the caller.

## Usage

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Returns None on overflow; try_* preserves the specific error cause.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binary encoding/decoding uses fixed-width big-endian format.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Decimal text is emitted via Display, reusing a stack buffer underneath.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: Checked arithmetic, bitwise operations, shifts, and text/binary encoding and decoding shared across all ten widths.
- `checked_*`: Returns `None` on overflow or division by zero, consistent with standard library behavior.
- `try_*`: Addition, subtraction, multiplication, division, and remainder return `ExtIntError`, distinguishing `OutOfRange` from `DivisionByZero`.
- `parse_text`: Decimal parsing with an optional sign; unsigned types reject a leading minus, and leading/trailing ASCII whitespace is ignored.
- `ExtIntError`: `InvalidInput` (malformed text), `OutOfRange` (out of range), `DivisionByZero` (division by zero), `InvalidShift` (invalid shift), and `BufferTooSmall` (destination buffer too small).
- `encode_be` / `decode_be`: Fixed-width big-endian byte encoding/decoding; returns an error on length mismatch.
- `encode_memcmp` / `decode_memcmp`: Order-preserving big-endian encoding, reusable for index keys and similar use cases.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Cross-width conversions; returns `OutOfRange` when out of range.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: concrete types.
