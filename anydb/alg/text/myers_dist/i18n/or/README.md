# myers_dist

`no_std` ସମର୍ଥନ କରୁଥିବା Myers ବିଟ୍-ସମାନ୍ତରାଳ ସମ୍ପାଦନା ଦୂରତା ଏବଂ Ukkonen ଶ୍ରେଣୀଭାରିତ Levenshtein ଦୂରତା ଲାଇବ୍ରେରି, ଯାହାରେ [fearless_simd](https://crates.io/crates/fearless_simd) ପ୍ରକାର ସାଧାରଣ ପୂର୍ବ-ସମ୍ପୂର୍ଣ୍ଣ ପ୍ରତ୍ୟୟ ଅପସାରଣ ଅନ୍ତର୍ନିହିତ।

ଏକକ-କୁମ୍ବ ପରିଦ୍ଦଶ୍ୟରେ Myers ବିଟ୍-ସମାନ୍ତରାଳ ପଥ ଅନୁସରିତ ହୁଏ, ଅଣ-ରୁଣାତ୍ମକ କଷ୍ଟମ୍ ଭାର ଓ ସୀମା-ଛେଦନ ପରିଦ୍ଦଶ୍ୟରେ Ukkonen ଅସମମିତ ଶ୍ରେଣୀ-ଡାଇନାମିକ୍ ପ୍ରୋଗ୍ରାମିଂ ଅନୁସରିତ ହୁଏ, ସେମାଣ୍ଟିକ୍ସ PostgreSQL `levenshtein` ଓ `levenshtein_less_equal` ସହିତ ସମାନ।

## କାର୍ଯ୍ୟଦକ୍ଷତା ମୂଲ୍ୟାୟନ

ମୂଲ୍ୟାୟନ ପରିବେଶ Apple M2 Max, `bench` କନଫିଗ୍-ଫାଇଲ୍ (ସମ୍ପୂର୍ଣ୍ଣ ଲିଙ୍କ୍ ସକ୍ରିୟ କରିବା ପରେ ଅପ୍ଟିମାଇଜ୍) ବ୍ୟବହାର କରି ବାସ୍ତବ ମପ କରାଯାଇଛି, ସମସ୍ତ ପଥର ପ୍ରମାଣ-ଫିଂଗରପ୍ରିଣ୍ଟ ଏକ।

- ASCII ଦୈର୍ଘ୍ୟ 16: Myers 63.12 ns, ସ୍କାଲାର୍ ଡାଇନାମିକ୍ ପ୍ରୋଗ୍ରାମିଂ 250.68 ns (3.97 ଗୁଣ ଦ୍ରୁତୀକରଣ)
- ASCII ଦୈର୍ଘ୍ୟ 64: Myers 277.41 ns, ସ୍କାଲାର୍ ଡାଇନାମିକ୍ ପ୍ରୋଗ୍ରାମିଂ 3581.13 ns (12.91 ଗୁଣ ଦ୍ରୁତୀକରଣ)
- ASCII ଦୈର୍ଘ୍ୟ 128: Myers 857.79 ns, ସ୍କାଲାର୍ ଡାଇନାମିକ୍ ପ୍ରୋଗ୍ରାମିଂ 18604.90 ns (21.69 ଗୁଣ ଦ୍ରୁତୀକରଣ)
- ASCII ଦୈର୍ଘ୍ୟ 255: Myers 2176.60 ns, ସ୍କାଲାର୍ ଡାଇନାମିକ୍ ପ୍ରୋଗ୍ରାମିଂ 69448.55 ns (31.91 ଗୁଣ ଦ୍ରୁତୀକରଣ)
- Unicode ଦୈର୍ଘ୍ୟ 16: ଅକ୍ଷର-ସ୍ଲାଇସ୍ 80.02 ns, ଷ୍ଟ୍ରିଂ 122.71 ns, ସ୍କାଲାର୍ ଡାଇନାମିକ୍ ପ୍ରୋଗ୍ରାମିଂ 337.07 ns (4.21 ଗୁଣ ଦ୍ରୁତୀକରଣ)
- Unicode ଦୈର୍ଘ୍ୟ 64: ଅକ୍ଷର-ସ୍ଲାଇସ୍ 369.12 ns, ଷ୍ଟ୍ରିଂ 650.58 ns, ସ୍କାଲାର୍ ଡାଇନାମିକ୍ ପ୍ରୋଗ୍ରାମିଂ 4393.22 ns (11.90 ଗୁଣ ଦ୍ରୁତୀକରଣ)
- Unicode ଦୈର୍ଘ୍ୟ 128: ଅକ୍ଷର-ସ୍ଲାଇସ୍ 1620.96 ns, ଷ୍ଟ୍ରିଂ 1163.87 ns, ସ୍କାଲାର୍ ଡାଇନାମିକ୍ ପ୍ରୋଗ୍ରାମିଂ 18795.30 ns (11.60 ଗୁଣ ଦ୍ରୁତୀକରଣ)
- Unicode ଦୈର୍ଘ୍ୟ 255: ଅକ୍ଷର-ସ୍ଲାଇସ୍ 3309.11 ns, ଷ୍ଟ୍ରିଂ 4949.59 ns, ସ୍କାଲାର୍ ଡାଇନାମିକ୍ ପ୍ରୋଗ୍ରାମିଂ 72872.69 ns (22.02 ଗୁଣ ଦ୍ରୁତୀକରଣ)
- ସାଧାରଣ ପୂର୍ବପ୍ରତ୍ୟୟ 256 ବାଇଟ୍ (ସ୍ଥାନ 240 ରେ ଅସମମିତ): ଭେକ୍ଟର ପଥ 6.69 ns, ସ୍କାଲାର୍ ପଥ 95.93 ns (14.33 ଗୁଣ ଦ୍ରୁତୀକରଣ)

## ବୈଶିଷ୍ଟ୍ୟ

- ସାଧାରଣ ପୂର୍ବପ୍ରତ୍ୟୟ ଓ ସାଧାରଣ ପରପ୍ରତ୍ୟୟ ପ୍ରଥମେ SIMD ଦ୍ୱାରା ଅପସାରିତ ହୁଏ, UTF-8 ଷ୍ଟ୍ରିଂ ଅକ୍ଷର ସୀମା ଅନୁସାରେ ସମାପ୍ତ ହୁଏ, ମୂଳ ଗଣନାର ଦୈର୍ଘ୍ୟ ହ୍ରାସ କରେ
- ଏକକ-କୁମ୍ବରେ Myers ବିଟ୍-ସମାନ୍ତରାଳ ଆଲଗୋରିଦମ୍ ବ୍ୟବହୃତ: ଛୋଟ ଇନ୍ପୁଟ୍ ଗୋଟିଏ-ଶବ୍ଦ ପଥ, ମଧ୍ୟମ ଇନ୍ପୁଟ୍ ଷ୍ଟାକ୍-ଆଧାରିତ ବହୁ-ଶବ୍ଦ ବ୍ଲକ୍, ଅତ୍ୟଧିକ ଦୈର୍ଘ୍ୟର ଇନ୍ପୁଟ୍ `alloc` ସକ୍ରିୟ ଥିଲେ ହିପ୍-ଆଲୋକେସନକୁ ଫେରିଯାଏ
- ଯେକୌଣସି ଅଣ-ରୁଣାତ୍ମକ ସେତ୍ତା-ମିଲଣ୍ନ-ପ୍ରତିସ୍ଥାପନ ଭାର ଓ ସୀମା-ଛେଦନ ସମର୍ଥନ, ପ୍ରକୃତ କର୍ଣ୍ଣ-ଅବସ୍ଥାନ ଅନୁସାରେ ବ୍ୟାଣ୍ଡୱିଡ୍ଥ ସୀମିତ, ଶୂନ୍ୟ-କୁମ୍ବ ଓ ଅସମମିତ ଭାର ସଠିକ୍ ଭାବେ ପରିଚାଳିତ
- ସମ୍ପୂର୍ଣ୍ଣ ସୁରକ୍ଷିତ Rust କାର୍ଯ୍ୟକ୍ରମ, କୌଣସି `unsafe` ନାହିଁ, `alloc` ନିଷ୍କ୍ରିୟ ହୋଇ ମଧ୍ୟ ଷ୍ଟାକ୍ ଶକ୍ତି ସୀମା ମଧ୍ୟରେ ବିନା ଆଲୋକେସନରେ ଚାଲିପାରେ

## ବ୍ୟବହାର ଦର୍ଶନ

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // ଏକକ-କୁମ୍ବ ବାଇଟ୍ ସମ୍ପାଦନା ଦୂରତା (Myers ବିଟ୍-ସମାନ୍ତରାଳ)।
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD ସାଧାରଣ ପୂର୍ବପ୍ରତ୍ୟୟ ଓ ସାଧାରଣ ପରପ୍ରତ୍ୟୟ ଦୈର୍ଘ୍ୟ।
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 ଷ୍ଟ୍ରିଂ Unicode ସମ୍ପାଦନା ଦୂରତା।
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // PostgreSQL ସେମାଣ୍ଟିକ୍ସ ସହିତ ସମନ୍ୱୟ ଭାରିତ Levenshtein ଦୂରତା।
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // ଋଣାତ୍ମକ ଭାରକୁ ଅସ୍ୱୀକୃତି କରେ।
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## ଇଣ୍ଟରଫେସ୍ ବ୍ୟାଖ୍ୟା

- `Cost`: ଅଣ-ରୁଣାତ୍ମକ କାର୍ଯ୍ୟ-ଭାର ଢାଞ୍ଚା, `ins`, `del`, `sub` ଫିଲ୍ଡ ଓ `UNIT`, `new`, `try_new`, `is_unit` ଅନ୍ତର୍ଭୁକ୍ତ
- `Error`: ତ୍ରୁଟି ଏନମ୍, `NegativeCost`, `InputTooLong`, `Overflow` ଅନ୍ତର୍ଭୁକ୍ତ, `Display` ଓ `core::error::Error` କାର୍ଯ୍ୟକ୍ରିୟା କରେ
- `edit_bytes`: ଏକକ-କୁମ୍ବ ବାଇଟ୍-ସ୍ଲାଇସ୍ ସମ୍ପାଦନା ଦୂରତା (`alloc` ବୈଶିଷ୍ଟ୍ୟ ସକ୍ରିୟ କରିବା ଆବଶ୍ୟକ)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: ତ୍ରୁଟି ପ୍ରତ୍ୟାବର୍ତ୍ତନ କରିପାରିବାର ଏକକ-କୁମ୍ବ ସମ୍ପାଦନା ଦୂରତା, ବିନା ଆଲୋକେସନ `no_std` କଲ୍ ସମର୍ଥନ କରେ
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: ଯେକୌଣସି ଅଣ-ରୁଣାତ୍ମକ ଭାରରେ ସଠିକ୍ ଭାରିତ ସମ୍ପାଦନା ଦୂରତା
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: ସୀମା-ଛେଦନ ସହିତ ଭାରିତ ସମ୍ପାଦନା ଦୂରତା, `min(distance, max_d + 1)` ପ୍ରତ୍ୟାବର୍ତ୍ତନ କରେ
- `common_prefix_len`, `common_suffix_len`: ଭେକ୍ଟର ନିର୍ଦ୍ଦେଶ ଆଧାରିତ ସର୍ବାଧିକ ସାଧାରଣ ବାଇଟ୍ ପୂର୍ବପ୍ରତ୍ୟୟ ଓ ପରପ୍ରତ୍ୟୟ ଦୈର୍ଘ୍ୟ ଗଣନା
