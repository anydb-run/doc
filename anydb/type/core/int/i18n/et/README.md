# anydb_int

Fikseeritud laiusega täisarvude tuum, mida jagab anydb'i mootor.

Hõlmab `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` ja `u128`. Kõik operatsioonid on kontrollitud: ülerühtumine, jagamine nulliga ja kehtetu nihutus annavad igaüks tagasi erineva vea.

Wrapperi tüüpide nimed on nimetatud biti laiuse järgi; `Int16` tähistab 16-bitist märgiga täisarvu. SQL dialektides on `int2`, `int4` ja `int8` nimetatud baitude arvu järgi, mis erineb selle moduuli biti laiuse järgi nimetamisest – kihtidevahelisel kaardistamisel tuleb seda erinevust arvestada.

Puuduvad välised runtime'i sõltuvused; ehitatud `#![no_std]` abil. Kümnendvormindamine kasutab paagi puhverit, väljundsiht määrab kutsuja.

## Kasutamine

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Ülerühtumisel tagastatakse `None`; `try_*` säilitab konkreetse vea põhjuse.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binaarne kodeerimine/dekodeerimine kasutab fikseeritud laiusega big-endian vormingut.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Kümnendtekst väljastatakse `Display` kaudu, alumisel tasemel taaskasutatakse paagi puhverit.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: kõigi kümme laiust jagavad kontrollitud aritmeetika, bitioperatsioonid, nihutused ning teksti/binaarse kodeerimise ja dekodeerimise.
- `checked_*`: ülerühtumisel või jagamisel nulliga tagastatakse `None`, vastavalt standardraamatukogu käitumisele.
- `try_*`: liitmine, lahutamine, korrutamine, jagamine ja moodul tagastavad `ExtIntError` ning eristavad `OutOfRange` ja `DivisionByZero`.
- `parse_text`: kümnendparsimine, toetab valikulist märki; mittemärgiga tüübid lükkavad negatiivse märki tagasi, esimesed ja viimased ASCII tühikud ignoreeritakse.
- `ExtIntError`: `InvalidInput` (vigase vorminguga tekst), `OutOfRange` (vahemikust väljas), `DivisionByZero` (jagamine nulliga), `InvalidShift` (kehtetu nihutus) ja `BufferTooSmall` (sihtpufer on liiga väike).
- `encode_be` / `decode_be`: fikseeritud laiusega big-endian baite kodeerimine/dekodeerimine; pikkuse mittetähisel tagastatakse viga.
- `encode_memcmp` / `decode_memcmp`: järjepidevust säilitav big-endian kodeerimine, taaskasutatav indeksi võtmetele ja sarnastele stsenaariumidele.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: laiuste vahelised teisendused; vahemikust väljal tagastatakse `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkreetsed tüübid.
