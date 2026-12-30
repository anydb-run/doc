# crc32c_simd

Librerang Castagnoli checksum na may hardware acceleration, sumusuporta sa streaming na zero-allocation incremental computation at sa maligtas na table-driven fallback sa mga target na walang standard library.

## Pangunahing Katangian

- Mabilis na hardware instruction path: Sa aarch64, gumagamit ng three-way parallel CRC instructions at compile-time shift table folding; sa x86_64, gumagamit ng three-way SSE4.2 instructions na may runtime feature detection para sa automatic dispatch.
- Maligtas na compile-time fallback: Sa mga target na hindi sumusuporta sa hardware acceleration o naka-disable ang std feature, awtomatikong nagsasalo sa compile-time na eight-way slice-by-N table lookup implementation.
- Zero-allocation streaming interface: Mayroong single-pass verification na crc32c, incremental continuation na crc32c_append, at reusable state machine na Crc32cHasher.

## Demo ng Paggamit

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Single-pass computation ng standard test vectors
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Ang segmented continuation at ang streaming hasher ay magkaparehong resulta
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
