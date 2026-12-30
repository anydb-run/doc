# myers_dist

`no_std` ਦਾ ਸਮਰਥਨ ਕਰਨ ਵਾਲੀ Myers ਬਿਟ-ਸਮਾਂਤਰ ਸੰਪਾਦਨ-ਦੂਰੀ ਅਤੇ Ukkonen ਪੱਟ-ਆਧਾਰਿਤ ਭਾਰਿਤ Levenshtein ਦੂਰੀ ਲਾਇਬ੍ਰੇਰੀ, [fearless_simd](https://crates.io/crates/fearless_simd) ਉੱਤੇ ਆਧਾਰਿਤ ਸਾਂਝੇ ਉਪਸਰਗ-ਪ੍ਰਤਿਸਰਗ ਹਟਾਉਣ ਦੀ ਸਹੂਲਤ ਅੰਦਰੂਨੀ ਤੌਰ 'ਤੇ ਸ਼ਾਮਲ ਹੈ।

ਇਕਾਈ-ਲਾਗਤ ਸਥਿਤੀਆਂ ਵਿੱਚ Myers ਬਿਟ-ਸਮਾਂਤਰ ਪਥ ਅਪਣਾਇਆ ਜਾਂਦਾ ਹੈ, ਗੈਰ-ਨਕਾਰਾਤਮਕ ਕਸਟਮ ਭਾਰ ਅਤੇ ਥ੍ਰੈਸ਼ਹੋਲਡ ਕਟਆਫ਼ ਵਾਲੀਆਂ ਸਥਿਤੀਆਂ ਵਿੱਚ Ukkonen ਅਸਮਮਿਤ ਪੱਟ-ਆਧਾਰਿਤ ਡਾਇਨਾਮਿਕ ਪ੍ਰੋਗਰਾਮਿੰਗ ਅਪਣਾਇਆ ਜਾਂਦਾ ਹੈ; ਅਰਥ PostgreSQL ਦੇ `levenshtein` ਅਤੇ `levenshtein_less_equal` ਨਾਲ ਮੇਲ ਖਾਂਦੇ ਹਨ।

## ਪ੍ਰਦਰਸ਼ਨ ਮੁਲਾਂਕਣ

ਮੁਲਾਂਕਣ ਵਾਤਾਵਰਣ Apple M2 Max ਹੈ, `bench` ਪ੍ਰੋਫਾਈਲ (ਪੂਰੀ ਲਿੰਕਿੰਗ ਨਾਲ ਆਪਟੀਮਾਈਜ਼ੇਸ਼ਨ) ਵਰਤ ਕੇ ਅਸਲ ਮਾਪ ਕੀਤੇ ਗਏ, ਸਾਰੇ ਪਥਾਂ ਦੀਆਂ ਜਾਂਚ ਫਿੰਗਰਪ੍ਰਿੰਟ ਇੱਕੋ ਜਿਹੀਆਂ ਹਨ।

- ASCII ਲੰਬਾਈ 16: Myers 63.12 ns, ਸਕੇਲਰ ਡਾਇਨਾਮਿਕ ਪ੍ਰੋਗਰਾਮਿੰਗ 250.68 ns (3.97 ਗੁਣਾ ਤੇਜ਼)
- ASCII ਲੰਬਾਈ 64: Myers 277.41 ns, ਸਕੇਲਰ ਡਾਇਨਾਮਿਕ ਪ੍ਰੋਗਰਾਮਿੰਗ 3581.13 ns (12.91 ਗੁਣਾ ਤੇਜ਼)
- ASCII ਲੰਬਾਈ 128: Myers 857.79 ns, ਸਕੇਲਰ ਡਾਇਨਾਮਿਕ ਪ੍ਰੋਗਰਾਮਿੰਗ 18604.90 ns (21.69 ਗੁਣਾ ਤੇਜ਼)
- ASCII ਲੰਬਾਈ 255: Myers 2176.60 ns, ਸਕੇਲਰ ਡਾਇਨਾਮਿਕ ਪ੍ਰੋਗਰਾਮਿੰਗ 69448.55 ns (31.91 ਗੁਣਾ ਤੇਜ਼)
- Unicode ਲੰਬਾਈ 16: ਕੈਰੈਕਟਰ ਸਲਾਈਸ 80.02 ns, ਸਟ੍ਰਿੰਗ 122.71 ns, ਸਕੇਲਰ ਡਾਇਨਾਮਿਕ ਪ੍ਰੋਗਰਾਮਿੰਗ 337.07 ns (4.21 ਗੁਣਾ ਤੇਜ਼)
- Unicode ਲੰਬਾਈ 64: ਕੈਰੈਕਟਰ ਸਲਾਈਸ 369.12 ns, ਸਟ੍ਰਿੰਗ 650.58 ns, ਸਕੇਲਰ ਡਾਇਨਾਮਿਕ ਪ੍ਰੋਗਰਾਮਿੰਗ 4393.22 ns (11.90 ਗੁਣਾ ਤੇਜ਼)
- Unicode ਲੰਬਾਈ 128: ਕੈਰੈਕਟਰ ਸਲਾਈਸ 1620.96 ns, ਸਟ੍ਰਿੰਗ 1163.87 ns, ਸਕੇਲਰ ਡਾਇਨਾਮਿਕ ਪ੍ਰੋਗਰਾਮਿੰਗ 18795.30 ns (11.60 ਗੁਣਾ ਤੇਜ਼)
- Unicode ਲੰਬਾਈ 255: ਕੈਰੈਕਟਰ ਸਲਾਈਸ 3309.11 ns, ਸਟ੍ਰਿੰਗ 4949.59 ns, ਸਕੇਲਰ ਡਾਇਨਾਮਿਕ ਪ੍ਰੋਗਰਾਮਿੰਗ 72872.69 ns (22.02 ਗੁਣਾ ਤੇਜ਼)
- ਸਾਂਝਾ ਉਪਸਰਗ 256 ਬਾਈਟ (ਸਥਾਨ 240 'ਤੇ ਅਸੰਗਤੀ): ਵੈਕਟਰ ਪਥ 6.69 ns, ਸਕੇਲਰ ਪਥ 95.93 ns (14.33 ਗੁਣਾ ਤੇਜ਼)

## ਵਿਸ਼ੇਸ਼ਤਾਵਾਂ

- ਸਾਂਝੇ ਉਪਸਰਗ ਅਤੇ ਸਾਂਝੇ ਪ੍ਰਤਿਸਰਗ ਪਹਿਲਾਂ SIMD ਰਾਹੀਂ ਹਟਾਏ ਜਾਂਦੇ ਹਨ, UTF-8 ਸਟ੍ਰਿੰਗਾਂ ਕੈਰੈਕਟਰ ਸੀਮਾਵਾਂ 'ਤੇ ਸੰਗਤ ਕੀਤੀਆਂ ਜਾਂਦੀਆਂ ਹਨ, ਜਿਸ ਨਾਲ ਮੁੱਖ ਗਣਨਾ ਦੀ ਲੰਬਾਈ ਘਟਦੀ ਹੈ
- ਇਕਾਈ-ਲਾਗਤ ਲਈ Myers ਬਿਟ-ਸਮਾਂਤਰ ਐਲਗੋਰਿਦਮ ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ: ਛੋਟੇ ਇਨਪੁੱਟ ਲਈ ਇੱਕ-ਵਰਡ ਪਥ, ਮੱਧਮ ਇਨਪੁੱਟ ਲਈ ਸਟੈਕ ਉੱਤੇ ਬਹੁ-ਵਰਡ ਬਲਾਕ, ਬਹੁਤ ਲੰਬੇ ਇਨਪੁੱਟ ਲਈ `alloc` ਚਾਲੂ ਹੋਣ 'ਤੇ ਹੀਪ ਐਲੋਕੇਸ਼ਨ 'ਤੇ ਵਾਪਸੀ
- ਕਿਸੇ ਵੀ ਗੈਰ-ਨਕਾਰਾਤਮਕ ਇਨਸਰਸ਼ਨ, ਡਿਲੀਸ਼ਨ ਅਤੇ ਸਬਸਟੀਟਿਊਸ਼ਨ ਭਾਰਾਂ ਅਤੇ ਥ੍ਰੈਸ਼ਹੋਲਡ ਕਟਆਫ਼ ਨੂੰ ਸਮਰਥਨ ਦਿੰਦਾ ਹੈ; ਅਸਲ ਡਾਇਗਨਲ ਆਫਸੈੱਟ ਅਨੁਸਾਰ ਬੈਂਡਵਿਡਥ ਨੂੰ ਸੀਮਿਤ ਕਰਦਾ ਹੈ ਅਤੇ ਸਿਫ਼ਰ-ਲਾਗਤ ਤੇ ਅਸਮਮਿਤ ਭਾਰਾਂ ਨੂੰ ਸਹੀ ਢੰਗ ਨਾਲ ਸੰਭਾਲਦਾ ਹੈ
- ਪੂਰੀ ਤਰ੍ਹਾਂ ਸੁਰੱਖਿਅਤ Rust ਕਾਰਜਾਨਵਿਏਂਟ, ਬਿਨਾਂ ਕਿਸੇ `unsafe` ਦੇ; `alloc` ਨੂੰ ਅਕਾਰਜ ਕਰਨ 'ਤੇ ਵੀ ਸਟੈਕ ਸਮਰੱਥਾ ਦੇ ਅੰਦਰ ਬਿਨਾਂ ਐਲੋਕੇਸ਼ਨ ਚੱਲ ਸਕਦਾ ਹੈ

## ਵਰਤੋਂ ਦੀ ਨਮੂਨਾ-ਦਰਸ਼ਨਾ

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // ਇਕਾਈ-ਲਾਗਤ ਬਾਈਟ ਸੰਪਾਦਨ-ਦੂਰੀ (Myers ਬਿਟ-ਸਮਾਂਤਰ)।
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD ਦੁਆਰਾ ਸਾਂਝੇ ਉਪਸਰਗ ਅਤੇ ਸਾਂਝੇ ਪ੍ਰਤਿਸਰਗ ਦੀ ਲੰਬਾਈ।
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 ਸਟ੍ਰਿੰਗ ਦੀ Unicode ਸੰਪਾਦਨ-ਦੂਰੀ।
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // PostgreSQL ਦੇ ਅਰਥਾਂ ਨਾਲ ਮੇਲ ਖਾਂਦੀ ਭਾਰਿਤ Levenshtein ਦੂਰੀ।
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // ਨਕਾਰਾਤਮਕ ਭਾਰਾਂ ਨੂੰ ਅਸਵੀਕਾਰ ਕਰਦਾ ਹੈ।
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## ਇੰਟਰਫੇਸ ਵਿਵਰਣ

- `Cost`: ਗੈਰ-ਨਕਾਰਾਤਮਕ ਓਪਰੇਸ਼ਨ ਭਾਰਾਂ ਵਾਲੀ ਸਟ੍ਰਕਚਰ, ਜਿਸ ਵਿੱਚ `ins`, `del`, `sub` ਫੀਲਡ ਅਤੇ `UNIT`, `new`, `try_new`, `is_unit` ਸ਼ਾਮਲ ਹਨ
- `Error`: ਤਰੁੱਟੀ ਐਨਿਊਮ, ਜਿਸ ਵਿੱਚ `NegativeCost`, `InputTooLong`, `Overflow` ਸ਼ਾਮਲ ਹਨ ਅਤੇ ਜੋ `Display` ਤੇ `core::error::Error` ਨੂੰ ਲਾਗੂ ਕਰਦਾ ਹੈ
- `edit_bytes`: ਇਕਾਈ-ਲਾਗਤ ਬਾਈਟ ਸਲਾਈਸ ਸੰਪਾਦਨ-ਦੂਰੀ (`alloc` ਵਿਸ਼ੇਸ਼ਤਾ ਚਾਲੂ ਕਰਨੀ ਲਾਜ਼ਮੀ ਹੈ)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: ਤਰੁੱਟੀ ਵਾਪਸ ਕਰ ਸਕਣ ਵਾਲੀਆਂ ਇਕਾਈ-ਲਾਗਤ ਸੰਪਾਦਨ-ਦੂਰੀਆਂ, ਜੋ ਬਿਨਾਂ ਐਲੋਕੇਸ਼ਨ ਵਾਲੇ `no_std` ਕਾਲਾਂ ਨੂੰ ਸਮਰਥਨ ਦਿੰਦੀਆਂ ਹਨ
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: ਕਿਸੇ ਵੀ ਗੈਰ-ਨਕਾਰਾਤਮਕ ਭਾਰ ਹੇਠ ਸਟੀਕ ਭਾਰਿਤ ਸੰਪਾਦਨ-ਦੂਰੀਆਂ
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: ਥ੍ਰੈਸ਼ਹੋਲਡ ਕਟਆਫ਼ ਵਾਲੀਆਂ ਭਾਰਿਤ ਸੰਪਾਦਨ-ਦੂਰੀਆਂ, ਜੋ `min(distance, max_d + 1)` ਵਾਪਸ ਕਰਦੀਆਂ ਹਨ
- `common_prefix_len`, `common_suffix_len`: ਵੈਕਟਰ ਨਿਰਦੇਸ਼ਾਂ ਦੇ ਆਧਾਰ 'ਤੇ ਸਭ ਤੋਂ ਲੰਬੇ ਸਾਂਝੇ ਬਾਈਟ ਉਪਸਰਗ ਅਤੇ ਪ੍ਰਤਿਸਰਗ ਦੀ ਲੰਬਾਈ ਦੀ ਗਣਨਾ ਕਰਦੇ ਹਨ
