# anydb_int

anydb mootori ühine fikseeritud laiusega täisarvutuuma.

Katavad tüübid `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` ja `u128`. Kõik toimingud sisaldavad kontrolli: ülevoolu, nulliga jagamise ja ebaseadusliku nihke korral tagastatakse vastavalt selge viga.

Pakenditüüpide nimed põhinevad bitilaiusel: `Int16` tähistab 16-bitist märgiga arvu. SQL-i dialektide `int2`, `int4` ja `int8` nimetused põhinevad baitide arvul ning erinevad selle mooduli bitilaiuspõhisest nimetuskonventsioonist; kihtidevahelise kaardistamise korral tuleb neid eristada.

Puuduvad välised käitusajaliste sõltuvused; kasutatakse `#![no_std]`. Kümmesüsteemne vormindamine kasutab hunnikupuhvrit ning väljundi sihtmärgi määrab kutsuja.

## Kasutamine

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Ülevoolu korral tagastatakse None; try_* säilitab konkreetse põhjuse.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binaarne kodeerimine ja dekodeerimine kasutavad fikseeritud laiusega suurotsa vormingut.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Kümnesüsteemne tekst väljundatakse Display kaudu, aluskiht taaskasutab hunnikupuhvrit.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Liidesed

- `ExtInt`: kümme laiust ühendav kontrollitud arvutus, bititoimingud, nihked ning teksti- ja binaarkodeerimine/dekodeerimine.
- `checked_*`: ülevoolu või nulliga jagamise korral tagastatakse `None`, vastavalt standardteekile.
- `try_*`: liitmine, lahutamine, korrutamine, jagamine ja jäägiarvutamine tagastavad `ExtIntError`, eristades `OutOfRange` ja `DivisionByZero`.
- `parse_text`: kümnesüsteemne parsimine, toetab valikulist pluss- või miinusmärki; märgita tüübid lükkavad miinusmärgi tagasi ning alg- ja lõpu ASCII tühikud jäetakse tähelepanuta.
- `ExtIntError`: `InvalidInput` (ebakehtiv tekst), `OutOfRange` (piirist väljas), `DivisionByZero`, `InvalidShift` ja `BufferTooSmall` (sihtpuhver on liiga väike).
- `encode_be` / `decode_be`: fikseeritud laiusega suurotsa baitide kodeerimine ja dekodeerimine; pikkuse mittevastavuse korral tagastatakse viga.
- `encode_memcmp` / `decode_memcmp`: järjekorda säilitav suurotsa kodeerimine, mõeldud taaskasutamiseks näiteks indeksivõtmete puhul.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: laiustevaheline teisendamine; piirist väljas väärtuste korral tagastatakse `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkreetsed tüübid.
