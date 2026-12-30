# crc32c_simd

Aparatūras paātrināta Castagnoli pārbaudes summas bibliotēka, kas atbalsta strīmes nulles piešķīšanas inkrementālo aprēķinu un drošu tabulas vadītu rezerves risinājumu vidēs bez standarta bibliotēkas.

## Galvenās iespējas

- Aparatūras komandu ātrie ceļi: aarch64 izmanto trīsceļu paralēlas CRC komandas ar kompilācijas laika nobīdes tabulas salokīšanu, bet x86_64 izmanto trīsceļu SSE4.2 komandas, kombinējot ar darba laika funkcionalitātes noteikšanu un automātisko pārsūtīšanu.
- Kompilācijas laika droša rezerves darbība: mērķos bez aparatūras paātrinājuma vai ar atspējotu std funkcionalitāti automātiski pārslēdzas uz kompilācijas laika ģenerētu astoņceļu segmenta meklēšanas tabulas realizāciju.
- Nulles piešķīšanas strīmes saskarne: nodrošina vienkārtējo pārbaudi crc32c, inkrementālo turpināšanu crc32c_append un atkārtoti izmantojamu stāvokļa mašīnu Crc32cHasher.

## Lietošanas piemērs

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Standarta testa vektora vienkārtējais aprēķins
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Segmentētās turpināšanas un strīmes hašešanas rezultāti sakrīt
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
