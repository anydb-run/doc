# anydb_int

Jedro celoštevilk fiksne dolžine, skupno za pogon anydb.

Obsega `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` in `u128`. Vse operacije so preverjene: preliv, deljenje z nič in neveljaven premik vsak vrnejo ločeno napako.

Imena ovitnih tipov sledijo širini v bitih; `Int16` je 16-bitno celostevilko z znakom. V SQL dialektih so `int2`, `int4` in `int8` poimenovani po številu bajtov, kar se razlikuje od poimenovanja po širini v bitih v tem modulu — to razliko upoštevajte pri preslikovanju med plastmi.

Brez zunanjih odvisnosti v času izvajanja; zgrajeno z `#![no_std]`. Decimalno oblikovanje uporablja zložniški predpomnilnik, cilj izpisa pa določi klicatelj.

## Uporaba

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Preliv vrne None; try_* ohrani konkreten razlog.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binarno kodiranje/dekodiranje uporablja fiksno dolžino in velikokonečevje.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Decimalno besedilo se izpiše prek Display, pri čemer se v ozadju ponovno uporabi zložniški predpomnilnik.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Vmesnik

- `ExtInt`: preverjena aritmetika, bitne operacije, premiki ter besedilno/binarno kodiranje in dekodiranje, skupni za vseh deset širin.
- `checked_*`: ob prelivu ali deljenju z nič vrne `None`, skladno s standardno knjižnico.
- `try_*`: seštevanje, odštevanje, množenje, deljenje in ostanek vrnejo `ExtIntError`, pri čemer ločita `OutOfRange` in `DivisionByZero`.
- `parse_text`: decimalno razčlenjevanje z neobveznim predznakom; tipi brez znaka zavrnejo minus, začetni in končni presledki v ASCII pa se ignorirajo.
- `ExtIntError`: `InvalidInput` (nepravilno oblikovano besedilo), `OutOfRange` (vrednost zunaj območja), `DivisionByZero`, `InvalidShift` in `BufferTooSmall` (ciljni predpomnilnik je premajhen).
- `encode_be` / `decode_be`: kodiranje/dekodiranje bajtov fiksne dolžine v velikokonečevju; neujemanje dolžin vrne napako.
- `encode_memcmp` / `decode_memcmp`: kodiranje v velikokonečevju, ki ohranja vrstni red, primerno za ponovno uporabo pri indeksnih ključih in podobnih primerih.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: pretvorbe med širinami; vrednost zunaj območja vrne `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkretne tipi.
