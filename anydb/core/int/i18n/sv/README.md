# anydb_int

Delad kärna för heltal med fast bredd i anydb-motorn.

Omfattar `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` och `u128`. Alla operationer kontrolleras: överflöde, division med noll och ogiltiga skiftningar returnerar varsin distinkt felkod.

Namnen på omslutningstyperna baseras på bitbredd; `Int16` är ett 16-bitars signerat heltal. I SQL-dialekter namnges `int2`, `int4` och `int8` efter antal byte, vilket skiljer sig från denna moduls namngivning baserad på bitbredd – ha denna skillnad i åtanke vid mappning mellan lager.

Noll externa körtidsberoenden; byggd med `#![no_std]`. Decimal formatering använder en stackbuffert, där mottagaren väljs av anroparen.

## Användning

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Överflöde returnerar None; try_* bevarar den specifika anledningen.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binär kodning/avkodning använder fast bredd med big-endian.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Decimal text skrivs ut via Display, med återanvändning av en stackbuffert under ytan.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: kontrollerad aritmetik, bitvisa operationer, skiftningar samt text-/binär kodning/avkodning som delas av alla tio bredder.
- `checked_*`: returnerar `None` vid överflöde eller division med noll, i enlighet med standardbiblioteket.
- `try_*`: addition, subtraktion, multiplikation, division och rest returnerar `ExtIntError` och skiljer `OutOfRange` från `DivisionByZero`.
- `parse_text`: decimal tolkning med valfritt fortecken; osignerade typer avvisar ett minustecken, och inledande/slutande ASCII-mellanslag ignoreras.
- `ExtIntError`: `InvalidInput` (felaktigt formaterad text), `OutOfRange` (utanför intervallet), `DivisionByZero`, `InvalidShift` och `BufferTooSmall` (mottagarbufferten är för liten).
- `encode_be` / `decode_be`: binär kodning/avkodning med fast bredd och big-endian; en längdavvikelse returnerar ett fel.
- `encode_memcmp` / `decode_memcmp`: ordningsbevarande big-endian-kodning, återanvändbar för indexnycklar och liknande användningsområden.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: konverteringar mellan bredder; värden utanför intervallet returnerar `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkreta typer.
