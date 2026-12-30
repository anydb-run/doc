# ordkey

Storage engine, index layer နှင့် object metadata အတွက် order-preserving bijective tuple key encoding library ဖြစ်ပြီး `no_std` နှင့် purely safe Rust ကို support လုပ်ကာ [fearless_simd](https://crates.io/crates/fearless_simd) ကို အသုံးပြု၍ zero-byte scanning နှင့် bit-level inversion ကို speed up လုပ်သည်။

Injectivity, prefix-freeness နှင့် strict order-preserving isomorphism ကို satisfy လုပ်ကာ၊ arbitrary tuple concatenation မှတစ်ဆင့် uniquely invertible decoding ပြုလုပ်နိုင်ပြီး heuristic delimiter သို့မဟုတ် truncation guessing မပါဝင်ပါ။

## Features

- Fixed-width numeric total-order mapping: unsigned integers, sign-bit-flipped signed integers, IEEE-754 total-order floating-point နှင့် boolean values ကို cover လုပ်ပြီး၊ bit-inversion strict descending variant ကိုလည်း support လုပ်သည်
- Variable-length byte zero-escape encoding: ascending မှာ `0x00` ကို `0x00 0xFF` အဖြစ် escape လုပ်ပြီး `0x00 0x00` ဖြင့် terminate လုပ်ကာ၊ normal zero-byte-free input မှာ byte 2 မျှသာ overhead တိုးပြီး၊ descending မှာ precise bit-wise complement ဖြစ်သည်
- Precise prefix upper bound: `prefix_end` နှင့် `bytes_prefix_bounds` သည် minimal mutually-exclusive upper bound ကို compute လုပ်ကာ၊ full `0xFF` input မှာ explicitly `None` ပြန်လှည့်ပေးပြီး silent wraparound ကို prevent လုပ်သည်
- Strict canonical decoding: `KeyCursor` နှင့် byte decoder သည် truncated input, invalid escape, invalid boolean value နှင့် trailing dirty bytes ကို reject လုပ်သည်
- Zero `unsafe` implementation ဖြစ်ပြီး `no_std` plus `alloc` environment မှာ run လုပ်နိုင်သည်

## Usage example

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Composite object version tuple ကို encode လုပ်ခြင်း: (domain tag, bucket ID, object key, descending timestamp).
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

  // Precise half-open prefix interval ကို calculate လုပ်ခြင်း၊ delimiter-collapsed jump scan ကို support လုပ်သည်။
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

## API reference

- `KeyEncoder`: chainable tuple encoder၊ primitive types အတွက် ascending နှင့် descending variants၊ terminated byte string နှင့် un-terminated prefix writing ကို support လုပ်သည်
- `KeySink`: encoder output abstraction၊ default implementation မှာ `Vec<u8>` ဖြစ်သည်
- `KeyCursor`: zero-copy sequential decoder၊ `finish` သည် trailing residual bytes မရှိဟု strictly validate လုပ်သည်
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: သီးခြား byte field encode/decode functions
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: precise half-open prefix upper bound, in-place increment, direct successor နှင့် range computation functions
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: fixed-length stack array အတွက် zero-allocation encode/decode functions
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: vectorized byte scanning နှင့် bit-inversion helper functions
- `Error`: encode/decode error enum၊ `Display` နှင့် `core::error::Error` ကို implement လုပ်သည်
