# crc32c_simd

Pirtûkxaneya kontrola Castagnoli ya bi lezkirina hardwareyê, piştgirîya hesabkirina zêdeker a herikbar û bê veqetandina bîranînê û vegerandina ewle ya bingeha tabloyê di hawîrdorên bê pirtûkxaneya standard de.

## Taybetmendiyên bingehîn

- Rêya bilez a fermanên hardwareyê: li ser aarch64, fermanên CRC yên sê-şaxî yên paralel û komkirina tabloya veguhastinê ya di dema berhevkirinê de bi kar tîne; li ser x86_64, fermanên SSE4.2 yên sê-şaxî bi tespîtkirina taybetmendiyên di dema pêkanînê re dike yek û belavkirina xweber pêk tîne.
- Vegerandina ewle ya di dema berhevkirinê de: li ser armancên ku lezkirina hardwareyê piştgirî nakin an taybetmendiya std neçalak kiriye, bi xweber vedigere pêkanîna tablo-avêtinê ya heşt-parça (slice-8) ya di dema berhevkirinê de hatiye çêkirin.
- Navgîna herikbar a bê veqetandin: crc32c ji bo kontrola yekcarî, crc32c_append ji bo domandina hesabkirinê bi awayê zêdeker û Crc32cHasher, ku makîneyeke rewşê ya ji nû ve bikaranînbar e, pêşkêş dike.

## Nimûneya bikaranînê

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Hesabkirina yekcarî ya vektora standard a ceribandinê
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Encamên domandina parçe-parçe û hashera herikbar bi hev re yek in
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
