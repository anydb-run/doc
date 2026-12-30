# burr_map

A Bumped Ribbon Retrieval (BuRR) implementation for static read-only key-value maps, supporting arbitrary bit-width value storage (1 to 64 bits), space overhead close to the information-theoretic lower bound, zero-copy views with no alignment requirements, and banded GF(2) vectorized dot-product queries based on `fearless_simd`.

${ ./bench.md }

## Features

- Pure `no_std` + `alloc` implementation with no `unsafe` code
- Uses a multi-level banded linear system and per-bucket bump threshold, with tail items falling into an ordered exact fallback region, ensuring successful construction for unique key sets
- Written values are automatically masked to the bit width; querying a missing key returns an arbitrary value of the same bit width
- Strictly versioned serialization format; decoding fully validates magic number, version, bit width, layout, padding bits, and trailing redundancy, and supports zero-copy borrowing from arbitrarily aligned byte slices
- Provides branchless SIMD dot products and four-way interleaved batch queries for common byte-aligned bit widths (8, 16, 32, 64 bits), and falls back to compile-time baseline vector levels in `no_std` environments

## Usage Example

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Build a static read-only map with 8-bit value width
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // After serialization, query directly through a zero-copy borrowed view
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## API Description

### BurrMap

- `from_pairs`: Builds a map from pre-hashed `(hash, val)` pairs, rejecting duplicate hashes and out-of-range bit widths
- `from_key_vals`: Builds a map after hashing byte keys with `ihash::hash64`
- `get_hash` / `get_key`: Single-key lookup
- `get_batch`: Batch hash lookup that writes to the common prefix of the input and output slices
- `len` / `is_empty` / `bits`: Return the number of keys, whether the map is empty, and the value bit width
- `bytes` / `overhead_ratio`: Return the total serialized byte count and the extra space ratio relative to the ideal lower bound
- `to_bytes` / `from_bytes`: Encode and decode the strictly validated binary format
- `as_ref`: Borrow as the zero-copy view `BurrMapRef`

### BurrMapRef

- `from_bytes`: Validate and borrow a byte slice with zero heap allocation and no alignment requirements
- `get_hash` / `get_key` / `get_batch`: Query interface consistent with `BurrMap`
- `len` / `is_empty` / `bits`: Return the number of keys, whether the map is empty, and the value bit width

### Error

- `DuplicateKey`: The input contains duplicate key hashes
- `InvalidBits`: The value bit width is outside the `1..=64` range
- `InvalidFormat`: Invalid magic number, version, reserved flags, padding bits, or trailing bytes
- `Truncated`: The input buffer ends prematurely
- `InvalidLayout`: The header, level parameters, or fallback region constraints are violated

## Related Dependencies

- [ihash](https://crates.io/crates/ihash): Deterministic, high-speed 64-bit non-cryptographic hash
- [fearless_simd](https://crates.io/crates/fearless_simd): Cross-platform SIMD abstraction with zero `unsafe`

## Status

This crate is archived as a standalone experimental package and removed from the active integration and layering review scope of the main repository. No mainline wiring is planned.

Its static read-only dictionary capability overlaps the existing hash index and static filters of the main repository, so the crate is kept only for standalone release and benchmark comparison.
