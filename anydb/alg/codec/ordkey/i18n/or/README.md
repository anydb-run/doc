# ordkey

ଷ୍ଟୋରେଜ୍ ଇଞ୍ଜିନ୍, ଇଣ୍ଡେକ୍ସ ସ୍ତର ଓ ଅବଜେକ୍ଟ ମେଟାଡାଟା ପାଇଁ କ୍ରମ-ସଂରକ୍ଷୀ ବିକେକ୍ଟୋରିକ୍ ଟୁପୁଲ୍ କୀ ଏନ୍‌କୋଡିଂ ଲାଇବ୍ରେରୀ, `no_std` ଓ ପୂର୍ଣ୍ଣ ସୁରକ୍ଷିତ Rust କୁ ସମର୍ଥନ କରେ, ଏବଂ [fearless_simd](https://crates.io/crates/fearless_simd) ମାଧ୍ୟମରେ ଶୂନ୍ୟ-ବାଇଟ୍ ସ୍କାନ୍ ଓ ବିଟ୍-ବାଇ-ବିଟ୍ ନେଗେସନ୍ କୁ ତ୍ୱରାନ୍ୱିତ କରେ।

ଏକେକତା, ପ୍ରିଫିକ୍ସ-ମୁକ୍ତତା ଓ କଠୋର କ୍ରମ-ସଂରକ୍ଷୀ ସମଞ୍ଚୟତା ପୂରଣ କରେ; ଯେକୌଣସି ଟୁପୁଲ୍ ସଂଯୋଜନକୁ ଅନନ୍ୟ ଓ ବ୍ୟୁତ୍କ୍ରମଣୀୟ ଭାବରେ ଡିକୋଡ୍ କରାଯାଇପାରେ, ଏଥିରେ କୌଣସି ହ୍ୟୁରିଷ୍ଟିକ୍ ସେପାରେଟର୍ କିମ୍ବା ଟ୍ରଙ୍କେସନ୍ ଅନୁମାନ ନାହିଁ।

## ବୈଶିଷ୍ଟ୍ୟ

- ସ୍ଥିର-ପ୍ରସ୍ଥ ସଂଖ୍ୟାତ୍ମକ ସମ୍ପୂର୍ଣ୍ଣ-କ୍ରମ ମ୍ୟାପିଂ: ଅସଙ୍କେତିତ ପୂର୍ଣ୍ଣସଂଖ୍ୟା, ସାଇନ୍-ବିଟ୍ ଫ୍ଲିପ୍-ସହ ସଙ୍କେତିତ ପୂର୍ଣ୍ଣସଂଖ୍ୟା, IEEE-754 ସମ୍ପୂର୍ଣ
- ପରିବର୍ତ୍ତନ-ଦୈର୍ଘ୍ୟ ବାଇଟ୍ ଶୂନ୍ୟ-ଏସ୍କେପ୍ ଏନକୋଡିଂ: ଆରୋହୀ କ୍ରମରେ `0x00` କୁ `0x00 0xFF` ରେ ଏସ୍କେପ୍ କରାଯାଏ ଏବଂ `0x00 0x00` ଦ୍ୱାରା ଶେଷ କରାଯାଏ; ସାଧାରଣ ଶୂନ୍ୟ-ବାଇଟ୍-ବିହୀନ ଇନପୁଟ୍‌ରେ କେବଳ 2 ବାଇଟ୍ ଅତିରିକ୍ତ ଖର୍ଚ୍ଚ ହୁଏ, ଅବରୋହୀ କ୍ରମରେ ଏହାର ସଠିକ୍ ବିଟ୍-ଦ୍ୱାରା-ପୂରକ ମୂଲ୍ୟ ଅଟେ
- ସଠିକ୍ ପ୍ରିଫିକ୍ସ ଉପରି ସୀମା: `prefix_end` ଏବଂ `bytes_prefix_bounds` ସର୍ବନିମ୍ନ ପରସ୍ପର-ବିମୁକ୍ତ ଉପରି ସୀମା ଗଣନା କରନ୍ତି; ସମ୍ପୂର୍ଣ୍ଣ `0xFF` ଇନପୁଟ୍ ପାଇଁ ସ୍ପଷ୍ଟ ଭାବରେ `None` ପରିଣତ କରେ, ନିସ୍ତୃତ୍ତ ରିୱ୍ରାପ୍‌କୁ ରୋକେ
- କଠୋର ନିୟମିତ ଡିକୋଡିଂ: `KeyCursor` ଏବଂ ବାଇଟ୍ ଡିକୋଡର ଟ୍ରଙ୍କେଟେସନ, ଅବୈଧ ଏସ୍କେପ୍, ଅବୈଧ ବୁଲିଆନ୍ ମୂଲ୍ୟ ଏବଂ ଶେଷରେ ଅଶୁଦ୍ଧ ବାଇଟ୍‌କୁ ପ୍ରତ୍ୟାକ୍ଷ କରେ
- ଶୂନ୍ୟ `unsafe` କାର୍ଯ୍ୟକୃତି, `no_std` ଓ `alloc` ପରିବେଶରେ ଚାଲାଇ ପାରିବ

## ବ୍ୟବହାର ପ୍ରଦର୍ଶନ

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // ଜଟିଳ ଅବଜେକ୍ଟ ଭର୍ସନ୍ ଟୁପଲ୍‌କୁ ଏନକୋଡ୍ କରନ୍ତୁ: (ଡୋମେନ୍ ଟ୍ୟାଗ୍, ବକେଟ୍ ନମ୍ବର, ଅବଜେକ୍ଟ କି, ଅବରୋହୀ ଟାଇମଷ୍ଟାମ୍ପ)।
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

  // ସଠିକ୍ ଅର୍ଦ୍ଧ-କ୍ଷୋଳିତ ପ୍ରିଫିକ୍ସ ଅନ୍ତରାଳ ଗଣନା କରନ୍ତୁ, ଯାହା ବିଭାଜକ ଫୋଲ୍ଡିଂ ସ୍କିପ୍-ସ୍କାନ୍‌କୁ ସମର୍ଥନ କରେ।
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

## ଇଣ୍ଟରଫେସ୍ ବିବରଣୀ

- `KeyEncoder`: ଚେନ୍-ଭିତ୍ତିକ ଟୁପଲ୍ ଏନକୋଡର; ମୂଳ ପ୍ରକାରର ଆରୋହୀ ଓ ଅବରୋହୀ ଭେରିଏଣ୍ଟ୍, ଶେଷ-ବାଇଟ୍ ଷ୍ଟ୍ରିଂ ଏବଂ ଅଶେଷ ପ୍ରିଫିକ୍ସ ଲେଖନକୁ ସମର୍ଥନ କରେ
- `KeySink`: ଏନକୋଡର ଆଉଟପୁଟ୍ ଅବସ୍ତର; ଡିଫଲ୍ଟ କାର୍ଯ୍ୟକୃତି `Vec<u8>`
- `KeyCursor`: ଶୂନ୍ୟ-କପି କ୍ରମିକ ଡିକୋଡର; `finish` ଶେଷରେ କୌଣସି ବାକି ବାଇଟ୍ ନାହିଁ ବୋଲି କଠୋର ଭାବରେ ଯାଞ୍ଚ କରେ
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: ସ୍ୱାଧୀନ ବାଇଟ୍ ଫିଲ୍ଡ ଏନକୋଡିଂ ଓ ଡିକୋଡିଂ ଫଙ୍କସନ
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: ସଠିକ୍ ଅର୍ଦ୍ଧ-କ୍ଷୋଳିତ ପ୍ରିଫିକ୍ସ ଉପରି ସୀମା, ସ୍ଥାନୀୟ ବୃଦ୍ଧି, ସିଧାସଳ୍ପ ଉତ୍ତରୀ ଏବଂ ଅନ୍ତରାଳ ଗଣନା ଫଙ୍କସନ
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: ନିର୍ଦ୍ଦିଷ୍ଟ-ଦୈର୍ଘ୍ୟ ସ୍ଟାକ୍ ଆରେ ପାଇଁ ଶୂନ୍ୟ-ଆଲୋକେସନ ଏନକୋଡିଂ ଓ ଡିକୋଡିଂ ଫଙ୍କସନ
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: ଭେକ୍ଟରାଇଜଡ୍ ବାଇଟ୍ ସ୍କାନିଂ ଏବଂ ବିଟ୍-ସ୍ତରୀୟ ଉଲ୍ଟା ସହାୟକ ଫଙ୍କସନ
- `Error`: ଏନକୋଡିଂ ଓ ଡିକୋଡିଂ ତ୍ରୁଟି ଏନେମ୍‌ରେସନ; `Display` ଏବଂ `core::error::Error` କାର୍ଯ୍ୟକୃତି କରେ
