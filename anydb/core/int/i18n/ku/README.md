# anydb_int

Navenda hejmarên tam bi firehiya sabît ku ji motora anydb re tê parvekirin.

Hejmarên `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` û `u128` dihewîne. Hemû operasyon tên kontrolkirin: zêdebûn, dabeşkirin bi sifirê û veguhastinên nebaş her yek xeletiyek cuda vedigerînin.

Navên cureyên wrapper li gorî firehiya bitan tên danîn; `Int16` hejmareke tam a 16-bitî ya bi nîşan e. Di dialektên SQL de, `int2`, `int4` û `int8` li gorî hejmara baytan tên navandin, ku ji navandina firehiya bitan a vê modulê cuda ye—dema ku di navbera qatan de nexşandinê dikin, vê cudahiyê bi bîr bînin.

Tu girêdayîbûnên derveyî yên dema pêkanînê tune ne; bi `#![no_std]` hatiye avakirin. Formatkirina hejmarên ondecîmalî buffereke stackê bi kar tîne, û cihê derketinê ji aliyê bangker ve tê hilbijartin.

## Bikaranîn

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Zêdebûn `None` vedigerîne; try_* sedema taybet diparêze.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Kodkirin/vekodkirina bînarî firehiya sabît a big-endian bi kar tîne.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Nivîsa ondecîmalî bi rêya Display tê derxistin, di binê wê de buffereke stackê ji nû ve tê bikaranîn.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: hesabkirina kontrolkirî, operasyonên bitî, veguhastin û kodkirin/vekodkirina nivîs/bînarî ku di navbera hemû deh firehiyan de tê parvekirin.
- `checked_*`: di dema zêdebûn an dabeşkirin bi sifirê de `None` vedigerîne, bi awayekî lihevhatî bi pirtûkxaneya standard re.
- `try_*`: zêdekirin, kêmkirin, pirkirin, dabeşkirin û mayî `ExtIntError` vedigerînin, û `OutOfRange` ji `DivisionByZero` cuda dikin.
- `parse_text`: xwendina ondecîmalî bi nîşaneke vebijarkî; cureyên bênîşan nîşana minusê red dikin, û valahiyên ASCII yên li pêş û paş tên paşguhkirin.
- `ExtIntError`: `InvalidInput` (nivîsa xerab avakirî), `OutOfRange` (derveyî sînoran), `DivisionByZero`, `InvalidShift` û `BufferTooSmall` (buffera hedefê pir biçûk e).
- `encode_be` / `decode_be`: kodkirin/vekodkirina baytan a big-endian bi firehiya sabît; nehevgirtina dirêjahiyê xeletiyekê vedigerîne.
- `encode_memcmp` / `decode_memcmp`: kodkirina big-endian a ku rêzê diparêze, ji bo mifteyên indeksê û rewşên bi vê re dişibin dikare ji nû ve were bikaranîn.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: veguhertinên di navbera firehiyan de; derveyî sînoran `OutOfRange` vedigerîne.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: cureyên konkret.
