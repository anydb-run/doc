# crc32c_simd

Hårdvaruaccelererat Castagnoli-kontrollsumbibliotek som stöder strömbaserad inkrementell beräkning utan minnesallokering samt säker tabellstyrd fallback i miljöer utan standardbibliotek.

## Huvudfunktioner

- Snabbväg med hårdvaruinstruktioner: På aarch64 används tre parallella CRC-instruktioner med kompileringsfasbaserad tabellfolding av bitförskjutningar, medan x86_64 använder tre SSE4.2-instruktioner i kombination med automatisk dispatch via detektering av körtidsfunktioner.
- Säker fallback vid kompilering: På målplattformar utan stöd för hårdvaruacceleration eller där std-funktioner är inaktiverade sker automatisk fallback till en åtta-kanalig skivbaserad tabellsökning som genereras vid kompilering.
- Strömbaserat gränssnitt utan allokering: Tillhandahåller engångskontrollsumma crc32c, inkrementell fortsättning crc32c_append samt återanvändbar tillståndsmaskin Crc32cHasher.

## Användningsexempel

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Beräkna standardtestvektor en gång
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Segmentbaserad fortsättning ger samma resultat som strömbaserad hashare
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
