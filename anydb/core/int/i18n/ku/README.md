# anydb_int

Navenda hejmarên tam ên bi firehiya sabît ku ji aliyê motora anydb ve tê parvekirin.

Dikve `i8`、`u8`、`i16`、`u16`、`i32`、`u32`、`i64`、`u64`、`i128` û `u128`. Hemû operasyon tên kontrolkirin: zêdebûn, dabeşkirin bi sifirê û veguhestina nebaş, her yek ji wan xeletiyek cuda vedigerîne.

Navên cureyên wrapper bi firehiya bitan tên danîn; `Int16` hejmareke tam a nîşandayî ya 16-bitî nîşan dide. Di dialektên SQLê de, `int2`、`int4` û `int8` bi hejmara baytan tên navandin, ku ji awayê navandinê bi firehiya bitan ê vê modulê cuda ye—dema nexşandina di navbera qatan de, ev cudahî bi baldarî li ber çavan bigirin.

Tu girêdayîbûna derveyî ya dema xebitandinê tune ye; bi `#![no_std]` tê avakirin. Formatkirina hejmarên bi bingaha deh tampona stêkê bi kar tîne, armanca derxistinê ji aliyê bangker ve tê diyarkirin.

## Bikaranîn

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Dema zêdebûnê `None` vedigerîne; try_* sedema taybet a xeletiyê diparêze.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Kodkirin/vekirina bînarî formata big-endian a bi firehiya sabît bi kar tîne.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Nivîsa bi bingaha deh bi rêya Display tê derxistin, di binê xwe de tampona stêkê ji nû ve bi kar tîne.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`： Operasyonên hesabî yên bi kontrol, operasyonên bitî, veguhestin û kodkirin/vekirina nivîsî/bînarî ku ji bo hemû deh firehiyan tê parvekirin.
- `checked_*`： Dema zêdebûn an dabeşkirin bi sifirê `None` vedigerîne, bi awayê xebitandina pirtûkxaneya standard re lihevhatî.
- `try_*`： Zêdekirin, kêmkirin, çarpandin, dabeşkirin û modûlo `ExtIntError` vedigerînin û di navbera `OutOfRange` û `DivisionByZero` de cudahiyê dikin.
- `parse_text`： Analîzkirina hejmarên bi bingaha deh, piştgiriya nîşana vebijarkî; cureyên bê nîşan nîşana neyînî red dikin û valahiyên ASCII yên li destpêk û dawiyê tên paşguhkirin.
- `ExtIntError`： `InvalidInput`（nivîs bi formata xelet）、`OutOfRange`（derveyî sînoran）、`DivisionByZero`（dabeşkirin bi sifirê）、`InvalidShift`（veguhestina nebaş） û `BufferTooSmall`（tampona armanç pir biçûk e）.
- `encode_be` / `decode_be`： Kodkirin/vekirina baytan a big-endian bi firehiya sabît; dema dirêjahî li hev nekevin xeletî vedigerîne.
- `encode_memcmp` / `decode_memcmp`： Kodkirina big-endian ku rêzê diparêze, dikare ji bo mifteyên indeks û senaryoyên bi vî rengî ji nû ve bê bikaranîn.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`： Veguherandina di navbera firehiyan de; dema derveyî sînoran be `OutOfRange` vedigerîne.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: cureyên konkret.
