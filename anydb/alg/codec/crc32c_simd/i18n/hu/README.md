# crc32c_simd

Hardveres gyorsítású Castagnoli ellenőrzési könyvtár, amely streamelt, nulla memóriaköltségű, növekményes számítást és no_std környezetben biztonságos, táblázatvezérelt fallbackot támogat.

## Főbb jellemzők

- Hardveres gyorsút: aarch64 alatt hárompárhuzamos CRC-instrukciókat és fordítási időbeli eltolási táblázat-hajtogatást alkalmaz, x86_64 alatt hárompárhuzamos SSE4.2-instrukciókat runtime-funkciófelismeréssel és automatikus útválasztással.
- Fordítási időbeli biztonságos fallback: hardveres gyorsítás hiányában vagy std funkciók letiltásakor a célplatformon automatikusan a fordítási időben generált, nyolcpárhuzamos, szeletek szerinti táblázat-kereső implementációra tér vissza.
- Nulla memóriaköltségű streamelt interfész: egyszeri ellenőrzéshez crc32c, növekményes folytatáshoz crc32c_append, valamint újrafelhasználható állapotgéppel Crc32cHasher.

## Használati példa

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Egyszeri számítás standard tesztvektorokkal
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // A szeletek szerinti folytatott számítás és a streamelt hashelő eredménye azonos
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
