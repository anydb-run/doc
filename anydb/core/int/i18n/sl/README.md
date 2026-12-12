# anydb_int

Skupno jedro za celoštevilske tipe s fiksno širino, ki ga uporablja mehanizem anydb.

Prekriva `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` in `u128`. Vse operacije vključujejo preverjanja: preliv, deljenje z nič in neveljavni premik vrnejo jasno določeno napako.

Imena ovitnih tipov so poimenovana po širini v bitih: `Int16` je 16-bitno število z znakom. V SQL-ih dialektih so `int2`, `int4` in `int8` poimenovani po številu bajtov, kar se razlikuje od poimenovanja po širini v bitih v tem modulu; pri preslikovanju med plastmi je treba paziti na to razliko.

Ni zunanjih odvisnosti v času izvajanja; uporablja `#![no_std]`. Decimalno oblikovanje uporablja zasilniški pomnilnik na skladu, cilj izpisa pa določi klicatelj.

## Uporaba

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Pri prelivu vrne None; try_* ohrani konkreten razlog.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binarno kodiranje in dekodiranje potekata v fiksni širini v formatu big-endian.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Decimalno besedilo se izpiše prek Display, spodnja plast pa ponovno uporabi zasilniški pomnilnik na skladu.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Vmesniki

- `ExtInt`: preverjene aritmetične operacije, bitne operacije, premiki ter besedilno in binarno kodiranje/dekodiranje za vseh deset širin.
- `checked_*`: pri prelivu ali deljenju z nič vrne `None`, skladno s standardno knjižnico.
- `try_*`: seštevanje, odštevanje, množenje, deljenje in ostanek vrnejo `ExtIntError`, pri čemer se razlikujeta `OutOfRange` in `DivisionByZero`.
- `parse_text`: decimalna analiza z možnostjo predznaka; brezznakovi tipi zavrnejo negativni predznak, začetne in končne presledke v ASCII-ju pa ignorira.
- `ExtIntError`: `InvalidInput` (neveljavno besedilo), `OutOfRange` (prekoračitev meje), `DivisionByZero`, `InvalidShift` in `BufferTooSmall` (ciljni zasilniški pomnilnik je premajhen).
- `encode_be` / `decode_be`: kodiranje in dekodiranje bajtov v fiksni širini v formatu big-endian; neujemanje dolžine vrne napako.
- `encode_memcmp` / `decode_memcmp`: kodiranje v big-endian formatu, ki ohranja vrstni red, namenjeno ponovni uporabi v primerih, kot so indeksni ključi.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: pretvorbe med različnimi širinami; prekoračitev meje vrne `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkretni tipi.
