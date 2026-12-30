# vacuum_filter

Dynamic Vacuum Filter supporting high-load writes, queries, and deletions, targeting `no_std` and portable vectorization scenarios.

Based on Wang & Zhou (VLDB)'s Alternate Range addressing and symmetric involutive mapping, supporting high slot utilization while maintaining locality. When an eviction chain exceeds the limit, all replacements are rolled back in reverse order and `Error::Full` is returned, ensuring that written keys are not lost.

Provides `Vf8` and `Vf16` with different fingerprint widths, both with built-in zero-`unsafe` vector bucket matching kernels; under `no_std`, automatically uses the target platform's baseline backend.

${ ./bench.md }

## Usage

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Delete a key; other already-written keys remain reachable.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Batch queries reuse precomputed hashes and use interleaved vector matching.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 reduces the false positive rate; its API remains symmetric with Vf8.
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## API

`Vf8` and `Vf16` expose a symmetric set of methods:

- `with_capacity(item_n)`: allocates the bucket array according to the target capacity and automatically handles empty capacity and very small capacity edge cases.
- `insert_hash(hash)` / `insert_key(key)`: inserts a precomputed hash or raw key; when the eviction limit is exceeded, fully rolls back and returns `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: matches fingerprint slots in the primary and alternate buckets in parallel.
- `contains_batch(hash_li, out)`: batch queries over the common prefix of the input and output slices.
- `delete_hash(hash)` / `delete_key(key)`: removes one matching fingerprint copy and returns whether deletion succeeded.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: reads the current state and fingerprint storage overhead.
- `clear()`: clears all slots and retains allocated memory.

## Error Types

- `Error::Full`: the eviction limit has been reached and insertion cannot continue; full rollback has been completed.
- `Error::CapacityOverflow`: the capacity calculation exceeds the addressable memory range.

## Features and Dependencies

The `std` feature is enabled by default to enable runtime vector instruction dispatch; when default features are disabled, it depends only on `alloc`.

- [ihash](https://crates.io/crates/ihash): raw key hash computation.
- [fearless_simd](https://crates.io/crates/fearless_simd): safe portable vector matching.

## Status

This crate is archived as a standalone experimental package and removed from the active integration and layering review scope of the main repository. No mainline wiring is planned.

The main repository has no filter consumer that deletes keys. The dynamic filtering capability overlaps the existing static `xor_filter` and the cache indexes, so the crate is kept only for standalone release and benchmark comparison.
