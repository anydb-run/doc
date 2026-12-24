# anydb_int

Jedro celih števil s fiksno širino, ki ga deli mehanik anydb.

Obsega `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` in `u128`. Vse operacije so preverjene: preliv, deljenje z nič in neveljavni premik vrnejo različne napake.

Imena ovitnih tipov so poimenovana po širini v bitih; `Int16` predstavlja 16-bitno celo število z znakom. V SQL-dialektih so `int2`, `int4` in `int8` poimenovani po številu bajtov, kar se razlikuje od poimenovanja po širini v bitih v tem modulu — pri preslikovanju med plastmi je treba to razliko upoštevati.

Brez zunanjih odvisnosti v času izvajanja; ustvarja se z `#![no_std]`. Decimalno oblikovanje uporablja zasilniški pomnilnik, cilj izpisa pa določi klicatelj.

## Uporaba

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Ob prelivu vrne None; try_* ohrani konkreten razlog za napako.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binarno kodiranje/odkodiranje uporablja fiksnoširinski format z velikim koncem.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Decimalno besedilo se izpiše prek Display, pri čemer se v ozadju ponovno uporablja zasilniški pomnilnik.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: preverjene aritmetične operacije, bitne operacije in premiki ter besedilno/binarno kodiranje in odkodiranje, ki jih deli vseh deset širin.
- `checked_*`: ob prelivu ali deljenju z nič vrne `None`, skladno z vedenjem standardne knjižnice.
- `try_*`: seštevanje, odštevanje, množenje, deljenje in ostanek vrnejo `ExtIntError` ter razlikujejo med `OutOfRange` in `DivisionByZero`.
- `parse_text`: decimalna analiza z neobveznim predznakom; tipi brez znaka zavrnejo minus, začetni in končni ASCII presledki pa se ignorirajo.
- `ExtIntError`: `InvalidInput` (nepravilno oblikovano besedilo), `OutOfRange` (izven območja), `DivisionByZero` (deljenje z nič), `InvalidShift` (neveljavni premik) in `BufferTooSmall` (ciljni pomnilnik je premajhen).
- `encode_be` / `decode_be`: kodiranje/odkodiranje bajtov s fiksno širino in velikim koncem; ob neujemanju dolžine vrne napako.
- `encode_memcmp` / `decode_memcmp`: kodiranje z velikim koncem, ki ohranja zaporedje in ga je mogoče ponovno uporabiti za indeksne ključe ter podobne primere.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: pretvorbe med različnimi širinami; ob prehodu območja vrne `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkretne tipi.
