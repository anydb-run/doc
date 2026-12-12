# anydb_int

Zajedničko jezgro cijelih brojeva fiksne širine koje koriste anydb motori.

Obuhvaća `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` i `u128`. Sve operacije provjeravaju: prelijevanje, dijeljenje nulom i nevaljani pomaci vraćaju jasno definiranu pogrešku.

Nazivi omotačkih tipova temelje se na širini bita: `Int16` upravo je 16-bitni predznačeni broj. SQL dijalekti `int2`, `int4` i `int8` nazvani su prema broju bajtova i razlikuju se od naziva širine bita u ovom modulu; pri preslikavanju između slojeva obratite pozornost na tu razliku.

Nema vanjskih ovisnosti u vrijeme izvođenja; koristi `#![no_std]`. Decimalno oblikovanje koristi međuspremnik na steku, a odredište izlaza određuje pozivatelj.

## Upotreba

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Prelijevanje vraća None; try_* čuva konkretan razlog.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binarno kodiranje i dekodiranje je fiksne širine u velikom-endijan formatu.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Decimalni tekst ispisuje se putem Displaya, a u pozadini se ponovno koristi međuspremnik na steku.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Sučelja

- `ExtInt`: provjerene operacije, bitne operacije, pomaci te tekstualno i binarno kodiranje/dekodiranje zajednički za svih deset širina.
- `checked_*`: prelijevanje ili dijeljenje nulom vraća `None`, u skladu sa standardnom bibliotekom.
- `try_*`: zbrajanje, oduzimanje, množenje, dijeljenje i ostatak vraćaju `ExtIntError`, razlikujući `OutOfRange` od `DivisionByZero`.
- `parse_text`: decimalno parsiranje, podržava neobavezni predznak; bezpredznačni tipovi odbijaju negativni predznak, a početne i završne ASCII praznine se zanemaruju.
- `ExtIntError`: `InvalidInput` (nevažeći tekst), `OutOfRange` (izvan raspona), `DivisionByZero`, `InvalidShift` i `BufferTooSmall` (nedovoljan ciljni međuspremnik).
- `encode_be` / `decode_be`: kodiranje i dekodiranje bajtova fiksne širine u velikom-endijan formatu; neusklađena duljina vraća pogrešku.
- `encode_memcmp` / `decode_memcmp`: kodiranje u velikom-endijan formatu koje čuva poredak, za ponovnu uporabu u scenarijima kao što su indeksni ključevi.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: pretvorbe između širina; izvan raspona vraća `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkretni tipovi.
