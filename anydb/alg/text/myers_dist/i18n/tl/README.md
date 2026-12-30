# myers_dist

Library ng Myers bit-parallel edit distance at Ukkonen banded weighted Levenshtein distance na sumusuporta sa `no_std`, may built-in na shared prefix at suffix stripping batay sa [fearless_simd](https://crates.io/crates/fearless_simd).

Ang mga senaryong may unit cost ay gumagamit ng Myers bit-parallel path; ang mga senaryong may non-negative custom weights at threshold truncation ay gumagamit ng Ukkonen asymmetric banded dynamic programming, at ang semantics ay katumbas ng PostgreSQL `levenshtein` at `levenshtein_less_equal`.

## Performance Benchmark

Ang environment ng pagsusuri ay Apple M2 Max, ginamit ang `bench` na config profile (na-optimize kapag naka-enable ang full link optimization), at lahat ng path verification fingerprint ay magkakapareho.

- ASCII, haba 16: Myers 63.12 ns, scalar dynamic programming 250.68 ns (3.97x speedup)
- ASCII, haba 64: Myers 277.41 ns, scalar dynamic programming 3581.13 ns (12.91x speedup)
- ASCII, haba 128: Myers 857.79 ns, scalar dynamic programming 18604.90 ns (21.69x speedup)
- ASCII, haba 255: Myers 2176.60 ns, scalar dynamic programming 69448.55 ns (31.91x speedup)
- Unicode, haba 16: char slice 80.02 ns, string 122.71 ns, scalar dynamic programming 337.07 ns (4.21x speedup)
- Unicode, haba 64: char slice 369.12 ns, string 650.58 ns, scalar dynamic programming 4393.22 ns (11.90x speedup)
- Unicode, haba 128: char slice 1620.96 ns, string 1163.87 ns, scalar dynamic programming 18795.30 ns (11.60x speedup)
- Unicode, haba 255: char slice 3309.11 ns, string 4949.59 ns, scalar dynamic programming 72872.69 ns (22.02x speedup)
- Shared prefix 256 bytes (mismatch sa posisyon 240): vector path 6.69 ns, scalar path 95.93 ns (14.33x speedup)

## Mga Katangian

- Ang shared prefix at shared suffix ay unang in-alis gamit ang SIMD, ang UTF-8 na string ay naka-converge base sa character boundaries, pinababawas ang core computation length
- Ang unit cost ay gumagamit ng Myers bit-parallel algorithm: ang maikling input ay single-word path, ang medium input ay stack-based multi-word blocks, ang sobrang mahabang input ay bumabalik sa heap allocation kapag naka-enable ang `alloc`
- Sumusuporta sa kahit anong non-negative insert/delete/substitute weights at threshold truncation, binabago ang bandwidth base sa actual diagonal offset, tama ang pagpaproseso ng zero cost at asymmetric weights
- Pure safe Rust implementation, walang `unsafe`, kahit naka-disable ang `alloc` ay maaari pa ring gumana nang walang allocation sa loob ng stack capacity

## Mga Halimbawa ng Paggamit

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Unit cost byte edit distance (Myers bit-parallel).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD shared prefix at shared suffix length.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 string Unicode edit distance.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Weighted Levenshtein distance aligned with PostgreSQL semantics.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Manghahapis sa negative weights.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Mga Detalye ng Interface

- `Cost`: structure ng non-negative operation weights, naglalaman ng `ins`, `del`, `sub` fields at `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: error enum, kasama ang `NegativeCost`, `InputTooLong`, `Overflow`, nag-i-implement ng `Display` at `core::error::Error`
- `edit_bytes`: unit cost byte slice edit distance (kailangan ng `alloc` feature)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: unit cost edit distance na maaaring magbalik ng error, sumusuporta sa allocation-free `no_std` calls
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: exact weighted edit distance sa kahit anong non-negative weights
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: weighted edit distance na may threshold truncation, binibigay ang `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: pagkuha ng longest shared byte prefix at suffix length gamit ang vector instructions
