# vacuum_filter

ਡਾਇਨਾਮਿਕ Vacuum Filter, ਜੋ ਉੱਚ-ਲੋਡ ਲਿਖਾਈ, ਕੁਆਰੀ ਅਤੇ ਮਿਟਾਈ ਦਾ ਸਮਰਥਨ ਕਰਦਾ ਹੈ, `no_std` ਅਤੇ ਪੋਰਟੇਬਲ ਵੈਕਟਰਾਈਜ਼ੇਸ਼ਨ ਡੋਮੇਨਾਂ ਲਈ।

Wang & Zhou (VLDB) ਦੇ Alternate Range ਐਡਰੈਸਿੰਗ ਅਤੇ ਸਿਮੈਟ੍ਰਿਕ ਇਨਵੋਲਿਊਸ਼ਨ ਮੈਪਿੰਗ 'ਤੇ ਅਧਾਰਤ, ਜੋ ਲੋਕਲਿਟੀ ਬਰਕਰਾਰ ਰੱਖਦੇ ਹੋਏ ਉੱਚ ਸਲਾਟ ਆਵਾਜ਼ਾਈ ਦਾ ਸਮਰਥਨ ਕਰਦਾ ਹੈ। ਜਦੋਂ ਈਵਿਕਸ਼ਨ ਚੇਨ ਸੀਮਾ ਤੋਂ ਪਾਰ ਜਾਂਦੀ ਹੈ, ਤਾਂ ਸਾਰੇ ਰਿਪਲੇਸਮੈਂਟਾਂ ਨੂੰ ਉਲਟ ਕ੍ਰਮ ਵਿੱਚ ਰੋਲ ਬੈਕ ਕੀਤਾ ਜਾਂਦਾ ਹੈ ਅਤੇ `Error::Full` ਫਿਰਤਾਇੰਦਾ ਹੈ, ਜਿਸ ਨਾਲ ਲਿਖੇ ਗਏ ਕੀ ਗੁਆਚ ਨਹੀਂ ਜਾਂਦੇ।

`Vf8` ਅਤੇ `Vf16` ਵੱਖਰੇ ਫਿੰਗਰਪ੍ਰਿੰਟ ਵਿੱਥ ਪ੍ਰਦਾਨ ਕਰਦੇ ਹਨ, ਦੋਵੇਂ ਵਿੱਚ ਜ਼ੀਰੋ `unsafe` ਵੈਕਟਰ ਬਕੈਟ ਮੈਚਿੰਗ ਕਰਨਲ ਬਿਲਟ-ਇਨ ਹੁੰਦੇ ਹਨ; `no_std` ਐਨਵਾਇਰਨਮੈਂਟ ਵਿੱਚ ਟਾਰਗਟ ਪਲੈਟਫਾਰਮ ਬੇਸਲਾਈਨ ਬੈਕਐਂਡ ਆਟੋਮੈਟਿਕ ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ।

${ ./bench.md }

## ਵਰਤੋਂ

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // ਇੱਕ ਕੀ ਮਿਟਾਉਂਦਾ ਹੈ, ਬਾਕੀ ਲਿਖੇ ਗਏ ਕੀ ਪਹੁੰਚਯੋਗ ਰਹਿੰਦੇ ਹਨ।
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // ਬੈਚ ਕੁਆਰੀ ਪ੍ਰੀ-ਹੈਸ਼ ਮੁੱਲ ਦੁਬਾਰਾ ਵਰਤਦੀ ਹੈ ਅਤੇ ਇੰਟਰਲੀਵਿਡ ਵੈਕਟਰ ਮੈਚਿੰਗ ਦਾ ਉਪਯੋਗ ਕਰਦੀ ਹੈ।
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 ਫਲਸ਼-ਪਾਜ਼ਿਵ ਦਰ ਘਟਾਉਂਦਾ ਹੈ, ਇੰਟਰਫੇਸ Vf8 ਨਾਲ ਸਿਮੈਟ੍ਰਿਕ ਰਹਿੰਦਾ ਹੈ।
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

## ਇੰਟਰਫੇਸ

`Vf8` ਅਤੇ `Vf16` ਸਿਮੈਟ੍ਰਿਕ ਮੈਥਡ ਸੈੱਟ ਦਿੰਦੇ ਹਨ:

- `with_capacity(item_n)`: ਟਾਰਗਟ ਕੈਪੈਸਿਟੀ ਅਨੁਸਾਰ ਬਕੈਟ ਐਰੇ ਵਿਭਾਜਿਤ ਕਰਦਾ ਹੈ, ਖਾਲੀ ਕੈਪੈਸਿਟੀ ਅਤੇ ਬਹੁਤ ਛੋਟੀ ਕੈਪੈਸਿਟੀ ਦੀਆਂ ਸੀਮਾਵਾਂ ਆਟੋਮੈਟਿਕ ਤੌਰ 'ਤੇ ਸੰਭਾਲਦਾ ਹੈ।
- `insert_hash(hash)` / `insert_key(key)`: ਪ੍ਰੀ-ਹੈਸ਼ ਮੁੱਲ ਜਾਂ ਮੂਲ ਕੀ ਲਿਖਦਾ ਹੈ; ਈਵਿਕਸ਼ਨ ਸੀਮਾ ਪਾਰ ਹੋਣ 'ਤੇ ਪੂਰਾ ਰੋਲ ਬੈਕ ਕਰਕੇ `Error::Full` ਫਿਰਤਾਇੰਦਾ ਹੈ।
- `contains_hash(hash)` / `contains_key(key)`: ਮੇਨ ਬਕੈਟ ਅਤੇ ਬੈਕਅੱਪ ਬਕੈਟ ਦੇ ਫਿੰਗਰਪ੍ਰਿੰਟ ਸਲਾਟਾਂ ਦਾ ਸਮਾਨਤਰ ਮੈਚਿੰਗ ਕਰਦਾ ਹੈ।
- `contains_batch(hash_li, out)`: ਇਨਪੁਟ ਅਤੇ ਆਉਟਪੁਟ ਸਲਾਈਸਾਂ ਦੇ ਸਾਂਝੇ ਪ੍ਰੀਫਿਕਸ ਅਨੁਸਾਰ ਬੈਚ ਕੁਆਰੀ ਕਰਦਾ ਹੈ।
- `delete_hash(hash)` / `delete_key(key)`: ਇੱਕ ਮੈਚਿੰਗ ਫਿੰਗਰਪ੍ਰਿੰਟ ਕਾਪੀ ਨਿਕਾਲਦਾ ਹੈ, ਮਿਟਾਈ ਸਫਲ ਰਹੀ ਜਾਂ ਨਹੀਂ ਇਹ ਸੂਚਿਤ ਕਰਦਾ ਹੈ।
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: ਵਰਤਮਾਨ ਸਥਿਤੀ ਅਤੇ ਫਿੰਗਰਪ੍ਰਿੰਟ ਸਟੋਰੇਜ਼ ਓਵਰਹੈਡ ਪੜ੍ਹਦਾ ਹੈ।
- `clear()`: ਸਾਰੇ ਸਲਾਟ ਖਾਲੀ ਕਰਦਾ ਹੈ ਅਤੇ ਵਿਭਾਜਿਤ ਮੈਮੋਰੀ ਨੂੰ ਬਰਕਰਾਰ ਰੱਖਦਾ ਹੈ।

## ਗਲਤੀ ਕਿਸਮਾਂ

- `Error::Full`: ਈਵਿਕਸ਼ਨ ਸੀਮਾ ਤੱਕ ਪਹੁੰਚਣ ਨਾਲ ਅੱਗੇ ਇੰਸਰਟ ਨਹੀਂ ਕੀਤਾ ਜਾ ਸਕਦਾ, ਸਾਰਾ ਰੋਲ ਬੈਕ ਪੂਰਾ ਕੀਤਾ ਜਾ ਚੁੱਕਿਆ ਹੈ।
- `Error::CapacityOverflow`: ਕੈਪੈਸਿਟੀ ਕੈਲਕੂਲੇਸ਼ਨ ਐਡਰਸਯੋਬਲ ਮੈਮੋਰੀ ਦੀ ਸੀਮਾ ਤੋਂ ਬਾਹਰ ਗਈ ਹੈ।

## ਖਾਸੀਅਤਾਂ ਅਤੇ ਨਿਰਭਰਤਾਵਾਂ

ਮੂਲ ਰੂਪ ਵਿੱਚ `std` ਖਾਸੀਅਤ ਚਾਲੂ ਹੈ ਜਿਸ ਨਾਲ ਰਨਟਾਈਮ ਵੈਕਟਰ ਇੰਸਟ੍ਰਕਸ਼ਨ ਡਿਸਪੈਚ ਸ਼ੁਰੂ ਹੁੰਦਾ ਹੈ; ਮੂਲ ਖਾਸੀਅਤ ਬੰਦ ਕਰਨ 'ਤੇ ਸਿਰਫ਼ `alloc` 'ਤੇ ਨਿਰਭਰ ਹੁੰਦਾ ਹੈ।

- [ihash](https://crates.io/crates/ihash): ਮੂਲ ਕੀ ਹੈਸ਼ਿੰਗ ਕੈਲਕੂਲੇਸ਼ਨ।
- [fearless_simd](https://crates.io/crates/fearless_simd): ਸੁਰੱਖਿਅਤ ਪੋਰਟੇਬਲ ਵੈਕਟਰ ਮੈਚਿੰਗ।
