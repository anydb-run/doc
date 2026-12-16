# anydb_int

Fikseeritud laiusega täisarvutuum, mida jagab anydb mootor.

Hõlmab tüüpe `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` ja `u128`. Kõik operatsioonid on kontrollitud: ülevool, nulliga jagamine ja vigased nihked tagastavad igaüks eraldi vea.

Wrappertüüpide nimed järgivad bittide laiust; `Int16` on 16-bittine märgiga täisarv. SQL murdekeeltes nimetakse `int2`, `int4` ja `int8` baide kaupa, mis erineb selle mooduli bittide laiuse järgse nimekannast – pidage vahe silmas kihtidevahelise kaardistamise korral.

Ühtegi välist ajajooksu sõltuvust pole; ehitatud `#![no_std]` abil. Kümme alusel formaadi loomisel kasutatakse virnabufrit, väljundsiht määrab kutsuja.

## Kasutamine

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Ülevool tagastab None; try_* säilitab konkreetse põhjuse.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binaarse kodeerimise/dekodeerimise puhul kasutatakse fikseeritud laiusega big-endian'i.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Kümme alusel teksti väljastatakse Display kaudu, kasutades alusena virnabufrit.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: kontrollitud aritmeetika, bititasemel operatsioonid, nihked ning teksti ja binaari kodeerimine/dekodeerimine, ühised kõigile kümme laiust.
- `checked_*`: tagastab `None` ülevoolu või nulliga jagamise korral, vastavalt standardraamatukogule.
- `try_*`: liitmine, lahutamine, korrutamine, jagamine ja jääk tagastavad `ExtIntError`, eristades `OutOfRange` viga `DivisionByZero` veast.
- `parse_text`: kümme alusel parsimine valikulise märgiga; märgita tüübid lükkavad miinusmärgi tagasi ning algus- ja lõpptühikud (ASCII) eiratakse.
- `ExtIntError`: `InvalidInput` (ebakorrektselt vormistatud tekst), `OutOfRange` (vahemikust väljas), `DivisionByZero`, `InvalidShift` ja `BufferTooSmall` (sihtbufer on liiga väike).
- `encode_be` / `decode_be`: fikseeritud laiusega big-endian'i baitide kodeerimine/dekodeerimine; pikkuse mittevastavus tagastab vea.
- `encode_memcmp` / `decode_memcmp`: järjekorda säilitav big-endian'i kodeerimine, mida saab taaskasutada indeksivõtmete ja sarnaste juhtumite puhul.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: laiusteüleised teisendused; vahemikust väljas olev väärtus tagastab `OutOfRange` vea.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkreetsed tüübid.
