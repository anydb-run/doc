# ordkey

Isang order-preserving bijective tuple key encoding library na nakatuon sa storage engine, index layer, at object metadata; sumusuporta sa `no_std` at pure safe Rust, at gumagamit ng [fearless_simd](https://crates.io/crates/fearless_simd) upang pabilisan ang zero-byte scanning at bitwise negation.

Nakakatugon sa pagiging injective, prefix-free, at mahigpit na order-preserving isomorphism; anumang pinagsamang tuple ay maaaring ma-unique at naaabalik na ma-decode, nang walang heuristic na separator o truncation guessing.

## Mga feature

- Fixed-width na numerical total-order mapping: sumasaklaw sa mga unsigned integer, sign-bit-flipped signed integer, IEEE-754 total-order floating-point, at boolean; sinusuportahan din ang strict descending variant na may bitwise negation
- Variable-length na zero-escape encoding: sa ascending, ang `0x00` ay ini-escape bilang `0x00 0xFF` at tinatapos ng `0x00 0x00`; para sa karaniwang input na walang zero byte, 2 byte lang ang karagdagang overhead; sa descending, ito ang eksaktong bitwise complement nito
- Eksaktong prefix upper bound: kinakalkula ng `prefix_end` at `bytes_prefix_bounds` ang pinakamaliit na mutually exclusive upper bound; ang input na puro `0xFF` ay tahasang nagbabalik ng `None` upang maiwasan ang silent wraparound
- Mahigpit na normative decoding: tinatanggihan ng `KeyCursor` at ng byte decoder ang truncation, ilegal na escape, ilegal na boolean, at mga trailing dirty byte
- Walang `unsafe` sa implementasyon; maaaring patakbuhin sa `no_std` na may `alloc` na environment

## Halimbawa ng paggamit

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // I-encode ang isang composite object version tuple: (domain tag, bucket number, object key, descending timestamp).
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

  // Kalkulahin ang eksaktong half-open prefix interval upang suportahan ang separator-folding skip scan.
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

## Paglalarawan ng interface

- `KeyEncoder`: isang chainable na tuple encoder na sumusuporta sa ascending at descending variants para sa mga basic type, pati ang pagsulat ng terminating byte string at non-terminating prefix
- `KeySink`: isang abstraction para sa output ng encoder; ang default na implementasyon ay `Vec<u8>`
- `KeyCursor`: isang zero-copy sequential decoder; mahigpit na tinitiyak ng `finish` na walang natitirang byte sa dulo
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: mga standalone na encode/decode function para sa mga byte field
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: mga function para sa eksaktong half-open prefix upper bound, in-place increment, direct successor, at interval computation
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: mga zero-allocation encode/decode function para sa fixed-length stack array
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: mga auxiliary function para sa vectorized byte scanning at bitwise negation
- `Error`: isang enumeration para sa mga error sa encoding at decoding, nagpapatupad ng `Display` at `core::error::Error`
