# crc32c_simd

A hardware-accelerated Castagnoli checksum library, supporting streaming zero-allocation incremental computation and a safe table-driven fallback in no-std environments.

## Core Features

- Hardware-instruction fast path: On aarch64, uses three-way parallel CRC instructions with compile-time shift-table folding; on x86_64, uses three-way SSE4.2 instructions combined with runtime feature detection for automatic dispatch.
- Compile-time safe fallback: On targets without hardware acceleration support or with the std feature disabled, automatically falls back to an eight-way slice-based table-lookup implementation generated at compile time.
- Zero-allocation streaming interface: Provides single-pass crc32c checksum, incremental crc32c_append, and a reusable Crc32cHasher state machine.

## Usage Example

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Single-pass computation of the standard test vector
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Segmented incremental computation yields the same result as the streaming hasher
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
