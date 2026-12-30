# Binary Encoding and Decoding of Decimal Numbers

Converts between PostgreSQL's binary numeric format and decimal coefficients. Only the field contents are read or written; the length prefix is handled by the caller. Common integer coefficients are grouped directly on the stack; decoding borrows from the input, and a decimal string is constructed only when the value exceeds the integer range.

This package handles `NUMERIC`. Dates, times, and intervals are handled by [pg_temporal_wire](../../../pg_temporal_wire) in the same workspace. Database type conversions and protocol error mappings remain in `db/pg/proto`.

## Usage

```rust
use pg_numeric_wire::Numeric;

fn main() {
  let mut buf = Vec::new();
  Numeric::write_i128(&mut buf, -12345, 2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(-12345, 2));
  buf.clear();
  Numeric::write_coefficient(&mut buf, "123", -2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(12300, 0));
}
```

The actual value is obtained by multiplying the coefficient by ten raised to the negative of the scale. `write_i128` accepts a non-negative scale; `write_coefficient` accepts a decimal integer string with an optional sign and also supports negative scales. `Special::write` writes NaN or positive/negative infinity. Writes are appended to the existing buffer, and the original content is preserved when parameters are invalid.

`Numeric::decode` validates the entire data segment and returns the integer coefficient and scale, the exact decimal text, or a special value. The display scale is at most 16383; the weight is a signed short integer, and the group count is an unsigned short integer. Extra bytes, invalid groups, and non-zero digits beyond the display precision all produce an error.
