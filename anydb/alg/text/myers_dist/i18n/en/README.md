# myers_dist

A `no_std`-compatible library for Myers bit-parallel edit distance and Ukkonen banded weighted Levenshtein distance, with built-in shared prefix/suffix stripping based on [fearless_simd](https://crates.io/crates/fearless_simd).

Unit-cost scenarios take the Myers bit-parallel path; non-negative custom weights and threshold-truncation scenarios take the Ukkonen asymmetric banded DP path, with semantics consistent with PostgreSQL `levenshtein` and `levenshtein_less_equal`.

## Performance Benchmarks

Tested on Apple M2 Max using the `bench` profile (full link-time optimization enabled); all paths produce consistent verification fingerprints.

- ASCII length 16: Myers 63.12 ns, scalar DP 250.68 ns (3.97x speedup)
- ASCII length 64: Myers 277.41 ns, scalar DP 3581.13 ns (12.91x speedup)
- ASCII length 128: Myers 857.79 ns, scalar DP 18604.90 ns (21.69x speedup)
- ASCII length 255: Myers 2176.60 ns, scalar DP 69448.55 ns (31.91x speedup)
- Unicode length 16: char slice 80.02 ns, string 122.71 ns, scalar DP 337.07 ns (4.21x speedup)
- Unicode length 64: char slice 369.12 ns, string 650.58 ns, scalar DP 4393.22 ns (11.90x speedup)
- Unicode length 128: char slice 1620.96 ns, string 1163.87 ns, scalar DP 18795.30 ns (11.60x speedup)
- Unicode length 255: char slice 3309.11 ns, string 4949.59 ns, scalar DP 72872.69 ns (22.02x speedup)
- Shared prefix 256 bytes (mismatch at position 240): vector path 6.69 ns, scalar path 95.93 ns (14.33x speedup)

## Features

- Shared prefixes and suffixes are stripped first via SIMD; UTF-8 strings converge on character boundaries, reducing the core computation length
- Unit cost uses Myers' bit-parallel algorithm: short inputs take the single-word path, medium inputs use stack-based multi-word blocks, and very long inputs fall back to heap allocation when `alloc` is enabled
- Supports arbitrary non-negative insertion, deletion, and substitution weights with threshold truncation, constrains bandwidth by actual diagonal offset, and correctly handles zero costs and asymmetric weights
- Pure safe Rust implementation, zero `unsafe`; when `alloc` is disabled, it can still run allocation-free within stack capacity

## Usage Demo

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Unit-cost byte edit distance (Myers bit-parallel).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD shared prefix and shared suffix lengths.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 string Unicode edit distance.
  let d_uni = try_edit_str("Chinese test prefix_ABC_suffix", "Chinese test prefix_ADCE_suffix").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Weighted Levenshtein distance aligned with PostgreSQL semantics.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Reject negative weights.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## API Reference

- `Cost`: non-negative operation-weight struct containing the `ins`, `del`, and `sub` fields and `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: error enum covering `NegativeCost`, `InputTooLong`, `Overflow`, implementing `Display` and `core::error::Error`
- `edit_bytes`: unit-cost byte-slice edit distance (requires the `alloc` feature)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: unit-cost edit distance that can return errors, supporting allocation-free `no_std` calls
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: exact weighted edit distance under arbitrary non-negative weights
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: weighted edit distance with threshold truncation, returning `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: compute the longest shared byte prefix and suffix lengths based on vector instructions
