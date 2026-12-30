# crc32c_simd

Bibliotekë verifikimi Castagnoli me nxitim të harduerit, me mbështetje për llogaritje inkrementale rrjedhëse pa ndarje dhe përmbetje të sigurt me tabela në mjedje pa bibliotekë standarde.

## Veçoritë kryesore

- Shteg i shpejtë me instruksione hardueri: Në aarch64 përdoren instruksione paralele CRC me tre shtegje dhe kombinim tabelash zhvendatjeje në kohën e kompilimit; në x86_64 përdoren instruksione paralele SSE4.2 me tre shtegje, të bashkuara me detektim të karakteristikeve në kohën e ekzekutimit për dërgesë automatike.
- Përmbetje e sigurt në kohën e kompilimit: Në synimet që nuk mbështesin nxitimin me harduer ose kanë veçorën std të çaktivuar, kryhet përmbetje automatike te implementimi me kërkim tabela me tetë shtegje, i gjeneruar në kohën e kompilimit.
- Ndërfaqe rrjedhëse pa ndarje: ofron verifikim të një veti crc32c, vazhdim inkremental crc32c_append dhe mašinë gjendjeshme të ripërdorshme Crc32cHasher.

## Shembull përdorimi

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Llogaritje e një veti me vektorë standardë të testit
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Rezultatet e vazhdimit fragmentor dhe të hashuesit rrjedhës përputhen
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
