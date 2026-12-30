# blob_pack

ବହୁଳ ସଂଖ୍ୟକ ଛୋଟ ଫାଇଲ୍ ଅବଜେକ୍ଟ ଷ୍ଟୋରେଜ୍ ଓ କି-ଭାଲ୍ୟୁ ଲଗ୍ ପାଇଁ ଅପରିବର୍ତ୍ତନୀୟ ପ୍ୟାକ୍ ଭଲ୍ୟୁମ୍ ଲାଇବ୍ରେରୀ, ଶୁଦ୍ଧ ସୁରକ୍ଷିତ Rust ରେ ପ୍ରସ୍ତୁତ ଏବଂ `no_std` କୁ ସମର୍ଥନ କରେ। [ptr_mph](https://crates.io/crates/ptr_mph) ଓ [eliasfano](https://crates.io/crates/eliasfano) କୁ ମିଶାଇ ସଂକୁଚିତ ଟ୍ରେଲର୍-ସ୍ଥିତ ଇଣ୍ଡେକ୍ସ ତିଆରି କରେ, ଦ୍ୱି CRC32C ମାଧ୍ୟମରେ ଗୋଟିଏ ରେଞ୍ଜ ପଠନର ସମ୍ପୂର୍ଣ୍ଣତା ଓ ଶୂନ ମିଥ୍ୟା-ପଜିଟିଭ୍ ନିଶ୍ଚିତ କରେ।

ହଜାର ହଜାର ଛୋଟ ଫାଇଲ୍‌କୁ ଆଲାଇନ୍ ବାଉଣ୍ଡାରୀ ଅନୁସାରେ ଏକତ୍ର କରି କେବଳ-ପଠନୀୟ ପ୍ୟାକ୍ ଭଲ୍ୟୁମ୍ ତିଆରି କରେ, ଅନ୍ତର୍ନିହିତ ଫାଇଲ୍ ସିଷ୍ଟମର ବିପୁଳ inode ଖର୍ଚ୍ଚ ଦୂର କରେ, ଏବଂ ଶୁଦ୍ଧ ଅବସ୍ଥା-ମୁକ୍ତ ସ୍ଥାନ ଏମ୍ପ୍ଲିଫିକେସନ୍ ପୁନରୁଦ୍ଧାର ଭଲ୍ୟୁମ୍ ଚୟନ ପ୍ଲାନର୍ ପ୍ରଦାନ କରେ।

## ବୈଶିଷ୍ଟ୍ୟ

- ଆଲାଇନ୍ ଆପେଣ୍ଡ୍ ଲେଖନ: `PackBuilder` 64 ବାଇଟ୍ ରୁ 64 KiB ପର୍ଯ୍ୟନ୍ତ ଶକ୍ତି-ଆଲାଇନ୍ ସମର୍ଥନ କରେ, ପ୍ରତ୍ୟେକ ଏଣ୍ଟ୍ରିରେ ନମ୍ବର, ଲମ୍ବ ଓ CRC32C ପରୀକ୍ଷା ହେଡର୍ ପ୍ୟାକ୍ କରେ
- ସଂକୁଚିତ ଟ୍ରେଲର୍-ସ୍ଥିତ ଇଣ୍ଡେକ୍ସ: [ptr_mph](https://crates.io/crates/ptr_mph) ନ୍ୟୂନତମ ପରଫେକ୍ଟ ହ୍ୟାସ୍ ଏବଂ [eliasfano](https://crates.io/crates/eliasfano) ମନୋଟୋନିକ୍ ଅଫସେଟ୍ ଏନକୋଡିଂ ପୁନଃବ୍ୟବହାର କରେ, 48 ବାଇଟ୍ `PackTrailer` ସହିତ ଦ୍ୱି slicing-by-8 CRC32C ଯାଞ୍ଚ
- ଏକକ ରେଞ୍ଜ ପଠନ ଶୂନ୍ୟ ଭୁଲ ପଜିଟିଭ୍: `PackIndexRef::locate` ଏବଂ ଭେକ୍ଟରୀକୃତ ବ୍ୟାଚ୍ ଇଣ୍ଟରଫେସ୍ `locate_batch` ସ୍ଥିର ସମୟରେ ପ୍ରାର୍ଥୀ ରେଞ୍ଜ ପଠନ ବ୍ୟବଧାନ ଦିଏ, `decode_needle_record` ନମ୍ବର, ଲମ୍ବ ଏବଂ CRC32C କଠୋର ଭାବେ ଯାଞ୍ଚ କରେ, ଅବସ୍ଥିତ ନଥିବା କି ମିଥ୍ୟା ପଜିଟିଭ୍ ଫେରାଏ ନାହିଁ
- ଶୂନ୍ୟ କପି ସମ୍ପୂର୍ଣ୍ଣ ଭଲ୍ୟୁମ୍ ଦୃଶ୍ୟ: `PackView` ନମ୍ବର ଅନୁସାରେ ପଠନ ଏବଂ କ୍ରମିକ ଯାଞ୍ଚ ଇଟେରେଟର ପ୍ରଦାନ କରେ
- ନିର୍ଦ୍ଦିଷ୍ଟ ପୁନରୁଦ୍ଧାର ଯୋଜନା: `CompactionPicker` ଜୀବିତ ହାର ଊର୍ଦ୍ଧ୍ୱକ୍ରମ, ପୁନରୁଦ୍ଧାରଯୋଗ୍ୟ ବାଇଟ୍ ଅବରୋହଣ କ୍ରମ ଏବଂ ଭଲ୍ୟୁମ୍ ନମ୍ବର ଊର୍ଦ୍ଧ୍ୱକ୍ରମ ଅନୁସାରେ IO ବଜେଟ୍ ଭିତରେ ଭଲ୍ୟୁମ୍ ବାଛେ
- ଶୂନ୍ୟ `unsafe` କାର୍ଯ୍ୟାନ୍ୱୟନ, `no_std` ଏବଂ `alloc` ସମର୍ଥନ କରେ

## ବ୍ୟବହାର ପ୍ରଦର୍ଶନ

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 ବାଇଟ୍ ସହିତ ସମାନ୍ତର କରି ଛୋଟ ଅବଜେକ୍ଟ ପ୍ୟାକ୍ କରନ୍ତୁ।
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // ମେମୋରୀ ଶୂନ-କପି ସମ୍ପୂର୍ଣ୍ଣ ଭଲ୍ୟୁମ୍ ଦୃଶ୍ୟ ପ୍ରଶ୍ନ।
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // ଟ୍ରେଲର୍ ଓ ଇଣ୍ଡେକ୍ସ ଆଧାରରେ ଦୂର ଏକକ ରେଞ୍ଜ ପଠନକୁ ଅନୁକରଣ କରେ।
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // ପୁନଃଚକ୍ରଣ ପାଇଁ ନିର୍ଦ୍ଧାରିତ ଭାବରେ ପ୍ୟାକ୍ ଭଲ୍ୟୁମ୍ ବାଛେ।
  let stat_li = [
    PackStat {
      pack_id: 1,
      total_bytes: 1000,
      live_bytes: 900,
    },
    PackStat {
      pack_id: 2,
      total_bytes: 1000,
      live_bytes: 200,
    },
    PackStat {
      pack_id: 3,
      total_bytes: 1000,
      live_bytes: 400,
    },
  ];
  let pick_li = CompactionPicker::pick(
    &stat_li,
    CompactionPolicy {
      min_live_ratio_bps: 5_000,
      min_reclaim_bytes: 500,
      max_batch_bytes: 2_000,
    },
  );
  assert_eq!(pick_li, vec![2, 3]);
  println!("pack_bytes={} entries={} pick_li={pick_li:?}", raw.len(), view.index().len());
}
```

## ଇଣ୍ଟରଫେସ୍ ବିବରଣୀ

- `PackBuilder`: ଛୋଟ ବସ୍ତୁ ଯୋଡ଼େ ଏବଂ ବଡି, ଟ୍ରେଲିଂ ଇଣ୍ଡେକ୍ସ ଓ ଟ୍ରେଲର୍ ଧାରଣ କରିଥିବା ଅପରିବର୍ତ୍ତନୀୟ ବାଇଟ୍ କ୍ରମ ସୃଷ୍ଟି କରେ
- `PackTrailer`: 48 ବାଇଟ୍ ସ୍ଥିର ଟ୍ରେଲର୍ ଏନକୋଡ୍/ଡିକୋଡ୍, ମ୍ୟାଜିକ୍ ନମ୍ବର, ସଂସ୍କରଣ, ରିଜର୍ଭଡ୍ ବିଟ୍, ଆଲାଇନମେଣ୍ଟ ଓ CRC32C ଯାଞ୍ଚ କରେ
- `PackIndexRef`: କେବଳ ଟ୍ରେଲର୍ ଓ ଟ୍ରେଲିଂ ଇଣ୍ଡେକ୍ସ ଉଧାର କରୁଥିବା ଶୂନ-କପି ଦୃଶ୍ୟ, `locate` ଓ `span_at_phys` ପ୍ରଦାନ କରେ
- `PackView` ଓ `PackIter`: ସମ୍ପୂର୍ଣ୍ଣ ପ୍ୟାକ୍ ଭଲ୍ୟୁମ୍‌ର ଶୂନ-କପି ଦୃଶ୍ୟ ଓ କ୍ରମିକ ଯାଞ୍ଚ ଇଟେରେଟର
- `decode_needle_record`: ଗୋଟିଏ ଦୂର ରେଞ୍ଜ ପଠନରୁ ଫେରିଥିବା ଆଇଡି, ଲମ୍ବ ଓ CRC32C ଯାଞ୍ଚ କରେ
- `CompactionPicker`, `CompactionPolicy` ଓ `PackStat`: ଷ୍ଟେଟଲେସ୍ ପୁନଃଚକ୍ରଣ ଭଲ୍ୟୁମ୍ ଚୟନ ପ୍ଲାନର୍
- `Error`: ବିଲ୍ଡ, ପାର୍ସ ଓ ଯାଞ୍ଚ ତ୍ରୁଟି ଇନମ୍, `Display` ଓ `core::error::Error` ଲାଗୁ କରେ
