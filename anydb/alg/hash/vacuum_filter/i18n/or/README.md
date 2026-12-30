# vacuum_filter

ଡାଇନାମିକ୍ Vacuum Filter, ଉଚ୍ଚ ଲୋଡ୍‌ରେ ଲେଖା, କ୍ୱେରୀ ଓ ଡିଲିଟ୍‌କୁ ସମର୍ଥନ କରେ ଏବଂ `no_std` ଓ ପୋର୍ଟେବଲ୍ ଭେକ୍ଟରାଇଜେସନ୍ ପରିଦୃଶ୍ୟ ପାଇଁ ଉଦ୍ଦିଷ୍ଟ।

Wang & Zhou (VLDB)ଙ୍କ Alternate Range ଆଡ୍ରେସିଂ ଓ ସମମିତ ଇନ୍ଭୋଲ୍ୟୁଟିଭ୍ ମ୍ୟାପିଂ ଉପରେ ଆଧାରିତ, ଲୋକାଲିଟି ବଜାୟ ରଖିବା ସହ ଉଚ୍ଚ ସ୍ଲଟ୍ ବ୍ୟବହାରକୁ ସମର୍ଥନ କରେ। ଡ୍ରାଫ୍-ଚେନ୍ ସୀମା ଟପିଗଲେ ସମସ୍ତ ପ୍ରତିସ୍ଥାପନକୁ ବିପରୀତ କ୍ରମରେ ରୋଲ୍‌ବ୍ୟାକ୍ କରି `Error::Full` ଫେରାଯାଏ, ଯାହା ଲେଖା ହୋଇସାରିଥିବା କୀଗୁଡ଼ିକ ନଷ୍ଟ ନହେବା ସୁନିଶ୍ଚିତ କରେ।

`Vf8` ଓ `Vf16` ଭିନ୍ନ ଫିଙ୍ଗରପ୍ରିଣ୍ଟ୍ ଓସାର ପ୍ରଦାନ କରେ, ଉଭୟରେ କୌଣସି `unsafe` ବିନା ଭେକ୍ଟର-ବକେଟ୍ ମ୍ୟାଚିଂ କର୍ଣ୍ଣେଲ୍ ଅନ୍ତର୍ନିହିତ ଅଛି; `no_std` ପରିବେଶରେ ଏହା ସ୍ୱୟଂଚାଳିତ ଭାବେ ଲକ୍ଷ୍ୟ ପ୍ଲାଟଫର୍ମର ବେସ୍‌ଲାଇନ୍ ବ୍ୟାକଏଣ୍ଡ ବ୍ୟବହାର କରେ।

${ ./bench.md }

## ବ୍ୟବହାର

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // ଗୋଟିଏ କୀ ଡିଲିଟ୍ କରନ୍ତୁ, ଅନ୍ୟ ଲେଖା ହୋଇଥିବା କୀଗୁଡ଼ିକ ଅଭିଗମ୍ୟ ରହିବେ।
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // ବ୍ୟାଚ୍ କ୍ୱେରୀରେ ପୂର୍ବ-ହ୍ୟାଶ୍ ମୂଲ୍ୟ ପୁନଃବ୍ୟବହାର କରାଯାଏ ଏବଂ ଇଣ୍ଟରଲିସିଡ୍ ଭେକ୍ଟର ମ୍ୟାଚିଂ ବ୍ୟବହୃତ ହୁଏ।
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 ମିଥ୍ୟା-ପଜିଟିଭ୍ ହାରକୁ କମାଏ ଏବଂ ଏହାର ଇଣ୍ଟରଫେସ୍ Vf8 ସହ ସମମିତ ରହେ।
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

## ଇଣ୍ଟରଫେସ୍

`Vf8` ଓ `Vf16` ସମମିତ ମେଥଡ୍ ସେଟ୍ ପ୍ରଦାନ କରନ୍ତି:

- `with_capacity(item_n)`: ଲକ୍ଷ୍ୟ କ୍ଷମତା ଅନୁସାରେ ବକେଟ୍ ଆରେ ବଣ୍ଟନ କରେ ଏବଂ ଶୂନ୍ୟ କ୍ଷମତା ଓ ଅତି କମ୍ କ୍ଷମତାର ସୀମାଗୁଡ଼ିକୁ ସ୍ୱୟଂଚାଳିତ ଭାବେ ସମ୍ଭାଳେ।
- `insert_hash(hash)` / `insert_key(key)`: ପୂର୍ବ-ହ୍ୟାଶ୍ ମୂଲ୍ୟ କିମ୍ବା ମୂଳ କୀ ଲେଖେ; ଡ୍ରାଫ୍ ସୀମା ଟପିଗଲେ ସମ୍ପୂର୍ଣ୍ଣ ରୋଲ୍‌ବ୍ୟାକ୍ କରି `Error::Full` ଫେରାଏ।
- `contains_hash(hash)` / `contains_key(key)`: ମୁଖ୍ୟ ଓ ସଂରକ୍ଷିତ ବକେଟ୍‌ର ଫିଙ୍ଗରପ୍ରିଣ୍ଟ୍ ସ୍ଲଟ୍‌ଗୁଡ଼ିକୁ ସମାନ୍ତରାଳ ଭାବେ ମ୍ୟାଚ୍ କରେ।
- `contains_batch(hash_li, out)`: ଇନ୍‌ପୁଟ୍ ଓ ଆଉଟ୍‌ପୁଟ୍ ସ୍ଲାଇସ୍‌ର ସାଧାରଣ ପ୍ରିଫିକ୍ସ ଆଧାରରେ ବ୍ୟାଚ୍ କ୍ୱେରୀ କରେ।
- `delete_hash(hash)` / `delete_key(key)`: ମେଳ ଖାଉଥିବା ଫିଙ୍ଗରପ୍ରିଣ୍ଟ୍‌ର ଗୋଟିଏ କପି ହଟାଏ ଏବଂ ଡିଲିଟ୍ ସଫଳତାର ସ୍ଥିତି ଫେରାଏ।
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: ବର୍ତ୍ତମାନର ସ୍ଥିତି ଓ ଫିଙ୍ଗରପ୍ରିଣ୍ଟ୍ ସଂରକ୍ଷଣ ଖର୍ଚ୍ଚ ପଢ଼େ।
- `clear()`: ସମସ୍ତ ସ୍ଲଟ୍ ଖାଲି କରେ, କିନ୍ତୁ ପୂର୍ବରୁ ବଣ୍ଟିତ ମେମୋରିକୁ ରଖେ।

## ତ୍ରୁଟି ପ୍ରକାର

- `Error::Full`: ଡ୍ରାଫ୍ ସୀମା ପହଞ୍ଚିଯିବାରୁ ଆଗକୁ ଇନ୍‌ସର୍ଟ୍ କରିହୁଏ ନାହିଁ; ସମସ୍ତ ପରିବର୍ତ୍ତନ ପୂର୍ଣ୍ଣ ରୋଲ୍‌ବ୍ୟାକ୍ ହୋଇସାରିଛି।
- `Error::CapacityOverflow`: କ୍ଷମତା ଗଣନା ଉପଲବ୍ଧ ଆଡ୍ରେସ୍‌ଯୋଗ୍ୟ ମେମୋରି ସୀମାକୁ ଟପିଯାଇଛି।

## ବୈଶିଷ୍ଟ୍ୟ ଓ ନିର୍ଭରତା

ଡିଫଲ୍ଟ ଭାବେ `std` ବୈଶିଷ୍ଟ୍ୟ ସକ୍ରିୟ ରହେ, ଯାହା ରନ୍‌ଟାଇମ୍‌ରେ ଭେକ୍ଟର ନିର୍ଦ୍ଦେଶ ବଣ୍ଟନକୁ ସକ୍ଷମ କରେ; ଡିଫଲ୍ଟ ବୈଶିଷ୍ଟ୍ୟ ବନ୍ଦ କଲେ କେବଳ `alloc` ଉପରେ ନିର୍ଭର କରେ।

- [ihash](https://crates.io/crates/ihash): ମୂଳ କୀର ହ୍ୟାଶ୍ ଗଣନା।
- [fearless_simd](https://crates.io/crates/fearless_simd): ସୁରକ୍ଷିତ ଓ ପୋର୍ଟେବଲ୍ ଭେକ୍ଟର ମ୍ୟାଚିଂ।
