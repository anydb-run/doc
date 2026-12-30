# tier_codec

A layered compression codec library for single-core storage engines. Selects no compression, LZ4, or Zstd based on input characteristics and the storage layer.

## Core Features

- `LocalTierCodec` can only be used on the thread that created it. On its first borrow, `with_local_tier_codec` creates an aligned codec on the heap; subsequent borrows on the same thread reuse it, and it is freed when the thread exits. A nested borrow returns `CodecBusy`. Decoding raw frames does not require initializing a codec.
- Magic-number and high-entropy quick screening: Automatically detects already-compressed magic numbers such as JPEG, PNG, WebP, MP4, HEIC, GZIP, and ZSTD and bypasses them directly; for large inputs, samples and applies FearlessSIMD distribution statistics, and supports passing through inherited_high_entropy to avoid redundant probing.
- Gains and safety guards: Automatically falls back to Raw when the compression ratio is below ~3.125% or the input is too small; strictly validates decompression limits and decode windows to prevent decompression bombs.

## Usage Demo

```rust
use tier_codec::{LocalTierCodec, TierProfile};

fn main() {
  let mut codec = LocalTierCodec::new().unwrap();
  let input = b"example-structured-object-payload-for-tier-codec-".repeat(16);
  let enc = codec.encode(&input, TierProfile::Hot, false).unwrap();
  let dec = codec
    .decode_ref(enc.codec, &enc.payload, enc.raw_len, None)
    .unwrap();
  assert_eq!(dec, input);
}
```
