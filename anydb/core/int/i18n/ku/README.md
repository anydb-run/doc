# anydb_int

Gira hejmarên temam bi firehiya sabît a ji motorên anydb re hevpar e.

Digire nav xwe `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` û `u128`. Hemû hesabkirin bi kontrolê tên kirin: zêdebûn, dabeşkirin bi sifir û veguhastina neqanûnî her yek ve şaşiyekî zelal vedigerînin.

Navên cureyên pêçayî li gorî firehiya bitan tên navandin; `Int16` hejmareke 16-bitî ya bi nîşan e. Di dialektên SQL de `int2`, `int4` û `int8` li gorî hejmara baytan tên navandin, ku ji navdana firehiya bitan a vê modulê cuda ne; dema têkildarkirina navbera qatan dikin, baldar bin ku wan ji hev veqetînin.

Tu girêdayîbûna derve ya dema xebatê tune ye û `#![no_std]` tê bikaranîn. Formatkirina dekasî tampona stekê bi kar tîne, lê armancê derxistinê aliyê bangker diyar dike.

## Bikaranîn

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Zêdebûn None vedigerîne; try_* sedema taybet diparêze.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Kodkirin û vekodkirina bînarî bi firehiya sabît û big-endian e.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Nivîsa dekasî bi rêya Display tê derxistin, li binê xwe tampona stekê ji nû ve bi kar tîne.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Navber

- `ExtInt`: hesabkirinên kontrolkirî, operasyonên bitî, veguhastin, û kodkirin û vekodkirina nivîsî û bînarî ji bo her deh firehiyan hevpar e.
- `checked_*`: zêdebûn an dabeşkirin bi sifir `None` vedigerînin, wekî pirtûkxaneya standard.
- `try_*`: zêdekirin, kêmkirin, çarpkirin, dabeşkirin û mayî `ExtIntError` vedigerînin û `OutOfRange` ji `DivisionByZero` cuda dikin.
- `parse_text`: analîza dekasî, nîşana erênî an neyînî ya vebijarkî piştgirî dike; cureyên bênîşan nîşana neyînî red dikin û val
- `ExtIntError`: `InvalidInput` (nivîsa neqanûnî), `OutOfRange` (derveyî sînorê), `DivisionByZero`, `InvalidShift` û `BufferTooSmall` (bafereya armancê têr nake).
- `encode_be` / `decode_be`: kodkirin/vekodkirina byteyên big-endian bi firehiya sabît; heke dirêjahî li hev neyê, xeletî vedigere.
- `encode_memcmp` / `decode_memcmp`: kodkirina big-endian a rêzparêz, ji bo dubare bikaranîna di rewşên wekî mifteyên îndekskirinê de.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: veguherîna di navbera firehiyên cuda de; di rewşa derketina ji sînorê de `OutOfRange` vedigere.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: cureyên taybet.
