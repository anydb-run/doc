# anydb_int

En kärna med fast bredd för heltal som delas av alla anydb-motorer.

Överskrider `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` och `u128`. Alla operationer utförs med kontroller: överflöde, division med noll respektive ogiltiga skift returnerar tydliga fel.

Namnen på omslutningstyperna baseras på bitbredd: `Int16` är ett 16-bitars tecknat tal. I SQL-dialekter namnges `int2`, `int4` och `int8` efter antal byte, vilket skiljer sig från denna moduls bitbaserade namngivning. Var noga med att skilja på dem vid mappning mellan lager.

Noll externa körtidsberoenden, med `#![no_std]`. Decimal formatering använder en stackbuffert, och utdatamålet bestäms av anroparen.

## Användning

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Vid överflöde returneras None; try_* behåller den specifika orsaken.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binär kodning och avkodning sker med fast bredd och big-endian.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Decimal text matas ut via Display, och den underliggande stackbufferten återanvänds.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Gränssnitt

- `ExtInt`: Kontrollerade operationer, bitoperationer, skift, text- och binär kodning/avkodning som delas av de tio bredderna.
- `checked_*`: Returnerar `None` vid överflöde eller division med noll, i enlighet med standardbiblioteket.
- `try_*`: Addition, subtraktion, multiplikation, division och modulo returnerar `ExtIntError`, med åtskillnad mellan `OutOfRange` och `DivisionByZero`.
- `parse_text`: Decimal parsning som stöder ett valfritt plus- eller minustecken; osignerade typer nekar minustecken, och ASCII-mellanslag i början och slutet ignoreras.
- `ExtIntError`: `InvalidInput` (ogiltig text), `OutOfRange` (gränsöverskridning), `DivisionByZero`, `InvalidShift` och `BufferTooSmall` (otillräcklig målbuffert).
- `encode_be` / `decode_be`: Kodning och avkodning med fast bredd och big-endian; fel returneras om längden inte stämmer.
- `encode_memcmp` / `decode_memcmp`: Bevarande big-endian-kodning, avsedd för återanvändning i bland annat indexnycklar.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Konvertering mellan olika bredder; gränsöverskridning returnerar `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: De konkreta typerna.
