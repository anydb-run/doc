# anydb_int

En kärna för heltal med fast bredd som delas av anydb-motorn.

Omfattar `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` och `u128`. Alla operationer är kontrollerade: överflöde, division med noll samt ogiltiga skiftoperationer returnerar var sin feltyp.

Omslutningstypernas namn baseras på bitbredd; `Int16` representerar ett 16-bitars signerat heltal. I SQL-dialekter namnges `int2`, `int4` och `int8` efter antal byte, vilket skiljer sig från denna moduls namngivning baserad på bitbredd – vid mappning mellan lager bör denna skillnad beaktas.

Inga externa körtidsberoenden; byggs med `#![no_std]`. Decimal formatering använder en stackbuffert, och utdatamålet anges av anroparen.

## Användning

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Returnerar None vid överflöde; try_* behåller den specifika felorsaken.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binär kodning/avkodning använder big-endian-format med fast bredd.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Decimal text skrivs ut via Display, och en stackbuffert återanvänds i underliggande lagret.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: Kontrollerad aritmetik, bitoperationer, skiftoperationer samt text- och binär kodning/avkodning gemensamt för alla tio bredder.
- `checked_*`: Returnerar `None` vid överflöde eller division med noll, i enlighet med standardbibliotekets beteende.
- `try_*`: Addition, subtraktion, multiplikation, division och modulo returnerar `ExtIntError` och skiljer på `OutOfRange` och `DivisionByZero`.
- `parse_text`: Decimal parsning med stöd för valfritt tecken; osignerade typer avvisar minustecken, och ASCII-mellanslag i början och slutet ignoreras.
- `ExtIntError`: `InvalidInput` (text med felaktigt format), `OutOfRange` (värde utanför intervallet), `DivisionByZero` (division med noll), `InvalidShift` (ogiltig skiftoperation) samt `BufferTooSmall` (målbufferten är för liten).
- `encode_be` / `decode_be`: Kodning/avkodning till/från big-endian-byte med fast bredd; fel returneras om längden inte stämmer överens.
- `encode_memcmp` / `decode_memcmp`: Big-endian-kodning som bevarar ordningen, kan återanvändas för indexnycklar och liknande scenarier.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Omvandling mellan bredder; `OutOfRange` returneras om värdet hamnar utanför intervallet.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkreta typer.
