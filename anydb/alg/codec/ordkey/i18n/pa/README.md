# ordkey

ਸਟੋਰੇਜ ਇੰਜਣਾਂ, ਇੰਡੈਕਸ ਪਰਤ ਅਤੇ ਆਬਜੈਕਟ ਮੈਟਾਡਾਟਾ ਲਈ ਕ੍ਰਮ-ਰੱਖਿਅਕ ਦੋ-ਤਰਫ਼ਾ ਇਕ-ਇੱਕ ਟੁਪਲ ਕੀ ਐਨਕੋਡਿੰਗ ਲਾਇਬ੍ਰੇਰੀ, ਜੋ `no_std` ਅਤੇ ਸ਼ੁੱਧ ਸੁਰੱਖਿਅਤ Rust ਨੂੰ ਸਮਰਥਨ ਦਿੰਦੀ ਹੈ ਅਤੇ [fearless_simd](https://crates.io/crates/fearless_simd) ਰਾਹੀਂ ਜ਼ੀਰੋ-ਬਾਈਟ ਸਕੈਨਿੰਗ ਤੇ ਬਿਟਵਾਈਜ਼ ਨੈਗੇਸ਼ਨ ਨੂੰ ਤੇਜ਼ ਕਰਦੀ ਹੈ।

ਇਕ-ਇੱਕਤਾ, ਬਿਨਾਂ-ਪ੍ਰੀਫਿਕਸਤਾ ਅਤੇ ਸਖ਼ਤ ਕ੍ਰਮ-ਰੱਖਿਅਕ ਆਇਸੋਮੋਰਫ਼ਿਜ਼ਮ ਨੂੰ ਪੂਰਾ ਕਰਦੀ ਹੈ; ਕਿਸੇ ਵੀ ਟੁਪਲ ਦੇ ਜੋੜ ਨੂੰ ਵਿਲੱਖਣ ਤੌਰ 'ਤੇ ਉਲਟ ਡੀਕੋਡ ਕੀਤਾ ਜਾ ਸਕਦਾ ਹੈ, ਬਿਨਾਂ ਕਿਸੇ ਹਿਊਰਿਸਟਿਕ ਵੱਥਕ ਜਾਂ ਕਟੌਤੀ-ਆਧਾਰਿਤ ਅਨੁਮਾਨ ਦੇ।

## ਵਿਸ਼ੇਸ਼ਤਾਵਾਂ

- ਸਥਿਰ-ਚੌੜਾਈ ਵਾਲੇ ਸੰਖਿਆਤਮਕ ਮੁੱਲਾਂ ਦਾ ਪੂਰਾ ਕ੍ਰਮ-ਮੈਪਿੰਗ: ਬਿਨਾਂ-ਚਿੰਨ੍ਹ ਪੂਰਨ ਅੰਕਾਂ, ਸਾਈਨ-ਬਿੱਟ ਉਲਟਾਏ ਚਿੰਨ੍ਹ-ਯੁਕਤ ਪੂਰਨ ਅੰਕਾਂ, IEEE-754 ਪੂਰੇ ਕ੍ਰਮ ਵਾਲੇ ਫਲੋਟਿੰਗ-ਪੁਆਇੰਟ ਅਤੇ ਬੂਲੀਅਨ ਮੁੱਲਾਂ ਨੂੰ ਕਵਰ ਕਰਦਾ ਹੈ; ਨਾਲ ਹੀ ਬਿਟਵਾਈਜ਼ ਨੈਗੇਸ਼ਨ ਵਾਲੇ ਸਖ਼ਤ ਘਟਦੇ ਕ੍ਰਮ ਵਾਲੇ ਰੂਪਾਂਤਰਾਂ ਨੂੰ ਵੀ ਸਮਰਥਨ ਦਿੰਦਾ ਹੈ
- ਬਦਲਣਯੋਗ-ਲੰਬਾਈ ਵਾਲੇ ਬਾਈਟਾਂ ਦੀ ਜ਼ੀਰੋ-ਐਸਕੇਪ ਐਨਕੋਡਿੰਗ: ਚੜ੍ਹਦੇ ਕ੍ਰਮ ਵਿੱਚ `0x00` ਨੂੰ `0x00 0xFF` ਵਿੱਚ ਐਸਕੇਪ ਕਰਕੇ `0x00 0x00` ਨਾਲ ਸਮਾਪਤ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; ਬਿਨਾਂ ਜ਼ੀਰੋ-ਬਾਈਟ ਵਾਲੇ ਆਮ ਇਨਪੁੱਟ 'ਤੇ ਸਿਰਫ਼ 2 ਬਾਈਟ ਦਾ ਵਾਧਾ ਹੁੰਦਾ ਹੈ, ਜਦਕਿ ਘਟਦੇ ਕ੍ਰਮ ਵਿੱਚ ਇਹ ਇਸਦਾ ਸਟੀਕ ਬਿਟਵਾਈਜ਼ ਪੂਰਕ ਹੁੰਦਾ ਹੈ
- ਸਟੀਕ ਪ੍ਰੀਫਿਕਸ ਉੱਪਰੀ ਹੱਦ: `prefix_end` ਅਤੇ `bytes_prefix_bounds` ਨਿਊਨਤਮ ਪਰਸਪਰ-ਵਿਰੋਧੀ ਉੱਪਰੀ ਹੱਦਾਂ ਦੀ ਗਣਨਾ ਕਰਦੇ ਹਨ; ਸਾਰੇ `0xFF` ਵਾਲੇ ਇਨਪੁੱਟ ਲਈ ਸਪਸ਼ਟ ਤੌਰ 'ਤੇ `None` ਵਾਪਸ ਕਰਦੇ ਹਨ, ਤਾਂ ਜੋ ਚੁੱਪਚਾਪ ਰੈਪ-ਅਰਾਊਂਡ ਨਾ ਹੋਵੇ
- ਸਖ਼ਤ ਮਿਆਰੀ ਡੀਕੋਡਿੰਗ: `KeyCursor` ਅਤੇ ਬਾਈਟ ਡੀਕੋਡਰ ਕਟੌਤੀ, ਗ਼ੈਰ-ਕਾਨੂੰਨੀ ਐਸਕੇਪਾਂ, ਗ਼ੈਰ-ਕਾਨੂੰਨੀ ਬੂਲੀਅਨ ਮੁੱਲਾਂ ਅਤੇ ਅੰਤ ਵਿੱਚ ਬਚੇ ਬਾਈਟਾਂ ਨੂੰ ਨਕਾਰਦੇ ਹਨ
- ਜ਼ੀਰੋ `unsafe` ਕਾਰਜਾਨਵਿਯਨ, ਜੋ `no_std` ਨਾਲ `alloc` ਵਾਲੇ ਵਾਤਾਵਰਣ ਵਿੱਚ ਚੱਲ ਸਕਦਾ ਹੈ

## ਵਰਤੋਂ ਦਾ ਪ੍ਰਦਰਸ਼ਨ

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // ਜਟਿਲ ਆਬਜੈਕਟ ਵਰਜ਼ਨ ਟੁਪਲ ਨੂੰ ਐਨਕੋਡ ਕਰੋ: (ਡੋਮੇਨ ਲੇਬਲ, ਬੱਕੇਟ ਨੰਬਰ, ਆਬਜੈਕਟ ਕੀ, ਘਟਦੇ ਕ੍ਰਮ ਵਾਲਾ ਟਾਈਮਸਟੈਂਪ)।
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // ਸਟੀਕ ਅਰਧ-ਖੁੱਲ੍ਹਾ ਪ੍ਰੀਫਿਕਸ ਅੰਤਰਾਲ ਗਣਨਾ ਕਰੋ, ਜੋ ਵੱਥਕ-ਫੋਲਡਿੰਗ ਸਕਿਪ-ਸਕੈਨ ਨੂੰ ਸਮਰਥਨ ਦਿੰਦਾ ਹੈ।
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## ਇੰਟਰਫੇਸ ਵਿਵਰਣ

- `KeyEncoder`: ਲੜੀਬੱਧ ਟੁਪਲ ਐਨਕੋਡਰ, ਜੋ ਬੁਨਿਆਦੀ ਕਿਸਮਾਂ ਦੇ ਚੜ੍ਹਦੇ ਅਤੇ ਘਟਦੇ ਕ੍ਰਮ ਵਾਲੇ ਰੂਪਾਂਤਰਾਂ, ਸਮਾਪਤ ਬਾਈਟ-ਸਟ੍ਰਿੰਗਾਂ ਅਤੇ ਬਿਨਾਂ-ਸਮਾਪਤ ਪ੍ਰੀਫਿਕਸਾਂ ਦੀ ਲਿਖਾਈ ਨੂੰ ਸਮਰਥਨ ਦਿੰਦਾ ਹੈ
- `KeySink`: ਐਨਕੋਡਰ ਆਉਟਪੁੱਟ ਦਾ ਅਬਸਟਰੈਕਸ਼ਨ; ਡਿਫਾਲਟ ਕਾਰਜਾਨਵਿਯਨ `Vec<u8>` ਹੈ
- `KeyCursor`: ਜ਼ੀਰੋ-ਕਾਪੀ ਕ੍ਰਮਵਾਰ ਡੀਕੋਡਰ; `finish` ਅੰਤ ਵਿੱਚ ਕਿਸੇ ਵੀ ਬਚੇ ਬਾਈਟ ਦੀ ਸਖ਼ਤ ਜਾਂਚ ਕਰਦਾ ਹੈ
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: ਸੁਤੰਤਰ ਬਾਈਟ ਫੀਲਡ ਐਨਕੋਡਿੰਗ ਅਤੇ ਡੀਕੋਡਿੰਗ ਫੰਕਸ਼ਨ
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: ਸਟੀਕ ਅਰਧ-ਖੁੱਲ੍ਹੇ ਪ੍ਰੀਫਿਕਸ ਉੱਪਰੀ ਹੱਦ, ਥਾਂ 'ਤੇ ਵਧਾਉਣ, ਸਿੱਧੇ ਅਗਲੇ ਕੀ ਅਤੇ ਅੰਤਰਾਲ ਗਣਨਾ ਫੰਕਸ਼ਨ
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: ਸਥਿਰ-ਲੰਬਾਈ ਸਟੈਕ ਐਰੇ ਲਈ ਜ਼ੀਰੋ-ਐਲੋਕੇਸ਼ਨ ਐਨਕੋਡਿੰਗ ਅਤੇ ਡੀਕੋਡਿੰਗ ਫੰਕਸ਼ਨ
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: ਵੈਕਟਰੀਕ੍ਰਿਤ ਬਾਈਟ ਸਕੈਨਿੰਗ ਅਤੇ ਬਿਟਵਾਈਜ਼ ਨੈਗੇਸ਼ਨ ਲਈ ਸਹਾਇਕ ਫੰਕਸ਼ਨ
- `Error`: ਐਨਕੋਡਿੰਗ ਅਤੇ ਡੀਕੋਡਿੰਗ ਤਰੁੱਟੀਆਂ ਦਾ ਗਿਣਤੀ-ਕਿਸਮ; `Display` ਅਤੇ `core::error::Error` ਨੂੰ ਲਾਗੂ ਕਰਦਾ ਹੈ
