# ordkey

បណ្ណាល័យ encoding គ្រាប់ tuple ដែលមាន bijection រក្សាលំដាប់ សម្រាប់ storage engine, index layer និង object metadata គាំទ្រ `no_std` និង pure safe Rust ដោយជួយ [fearless_simd](https://crates.io/crates/fearless_simd) ដើម្បីបង្កើនល្បឿន zero-byte scan និង bit-level inversion។

ឆ្លើយតបតម្រូវការ injectivity, prefix-freeness និង strict order-preserving isomorphism ការភ្ជាប់ tuple ណាមួយក៏អាច decode ត្រឡើងវិញបានយ៉ាងតែមួយម៉ូដ មិនមាន heuristic separator ឬ truncation guessing ទេ។

## លក្ខណៈ

- ការ mapping total order សម្រាប់ fixed-width numeric: គៀបគណតម្លៃ unsigned integer, signed integer ដែលមាន sign-bit flip, IEEE-754 total-order floating-point និង boolean ហើយគាំទ្រ strict descending variant ដែលមាន bit-level inversion ផងដែរ
- ការ encoding zero-escape សម្រាប់ variable-length byte: ការ ascending ប្តូរ `0x00` ជា `0x00 0xFF` និងបិទដោយ `0x00 0x00` ការ input ធម្មតាដែលមិនមាន zero-byte គ្រាន់តែបន្ថែម overhead 2 bytes ការ descending ជា two's complement bit-level របស់វា
- ព្រំដែនខាងលើ prefix ច្បាស់លាស់: `prefix_end` និង `bytes_prefix_bounds` គណនា exclusive upper bound តូចបំផុត ការ input `0xFF` សរាវត្រឡប់ `None` ដោយច្បាស់ ដើម្បីកុំឱ្យមាន silent wraparound
- ការ decoding តាម standard យ៉ាងតឹងរ៉ឹង: `KeyCursor` និង byte decoder បដិសេធត្រា truncation, illegal escape, illegal boolean value និង trailing dirty bytes
- ការ implement ដែលមិនមាន `unsafe` មួយទាំង អាចដំណើរការក្នុង environment `no_std` បូក `alloc`

## ការបង្ហាញការប្រើប្រាស់

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // បញ្ចូបញ្ចើង tuple កំណែអវត្ថុសមាសភាគ: (ម៉ាកដែន, លេខឫស, កូអវត្ថុ, timestamp ថយចុះ)។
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

  // គណនា half-open prefix interval ច្បាស់លាស់ ដើម្បីគាំទ្រ separator-folding skip-scan។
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

## ការពិពណ៌នា interface

- `KeyEncoder`: ការ encoder tuple ដែលមាន chain គាំទ្រ ascending និង descending variant របស់ basic types, terminated byte string និង unfinished prefix write
- `KeySink`: ការ abstract របស់ encoder output, implementation លើកដំបូង `Vec<u8>`
- `KeyCursor`: ការ sequential decoder ដែលមិន copy, `finish` ពិនិត្យយ៉ាងតឹងរ៉ឹងថាគ្មាន trailing residual bytes
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: ការ encode/decode សម្រាប់ byte field ដាច់ដោយឡែក
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: ការ compute half-open prefix upper bound ច្បាស់លាស់, in-place increment, direct successor និង interval calculation
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: ការ encode/decode សម្រាប់ fixed-length stack array ដែលមិន allocate
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: ការ vectorized byte scan និង bit-level inversion helper functions
- `Error`: ការ error enum សម្រាប់ encoding និង decoding, implement `Display` និង `core::error::Error`
