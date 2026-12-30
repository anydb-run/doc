# blob_pack

বহুসংখ্যক ক্ষুদ্ৰ ফাইলৰ ৰাজবস্তু সংৰক্ষণ আৰু কি-ভ্যালু লগৰ বাবে অবিচল পেকেড ভলুম লাইব্ৰেৰী, সম্পূৰ্ণ নিৰাপদ Rust বাস্তৱায়ন আৰু `no_std` সমৰ্থন। [ptr_mph](https://crates.io/crates/ptr_mph) আৰু [eliasfano](https://crates.io/crates/eliasfano) একত্ৰিত কৰি সংকীৰ্ণ টেল-প্লেচ ইণ্ডেক্স নিৰ্মাণ, দ্বৈত CRC32C ৰ জৰিয়তে একক ঔদ্দীপক পঢ়াৰ অখণ্ডতা আৰু শূন্য ভু-ধনাত্মক নিশ্চিত কৰা হয়।

সহস্ৰাংশ ক্ষুদ্ৰ ফাইলক সমন্বয় সীমা অনুসৰি পঢ়া-নপৰিৱৰ্তনীয় পেকেড ভলুমত একত্ৰিত কৰি তলৰ ফাইল-সিস্টেমৰ প্ৰচুৰ inode খৰচ অপসংকাৰণ কৰা, আৰু সম্পূৰ্ণ ৰাজহীন স্থান-প্ৰসাৰণ পুনৰুদ্ধাৰ ভলুম বাছনি পৰিকল্পনাকৰ্তা প্ৰদান কৰা।

## বৈশিষ্ট্য

- সমন্বয় যোগ-লিখা: `PackBuilder` 64 বাইটৰ পৰা 64 KiB শক্তি-সমন্বয় সমৰ্থন কৰে, প্ৰতিটো এণ্ট্ৰিৰ বাবে সংখ্যা, দৈৰ্ঘ্য আৰু CRC32C পৰীক্ষা-মূলক ত্বৰণ
- সংকীৰ্ণ টেল-প্লেচ ইণ্ডেক্স: [ptr_mph](https://crates.io/crates/ptr_mph)ৰ ক্ষুদ্রতম নিখুঁত হাছ আৰু [eliasfano](https://crates.io/crates/eliasfano)ৰ একানুৱাহত অৱস্থান এনক'ডিং পুনৰ্ব্যৱহাৰ, 48 বাইট `PackTrailer` দ্বৈত slicing-by-8 CRC32C পৰীক্ষা-মূলক
- একক ঔদ্দীপক পঢ়াত শূন্য ভু-ধনাত্মক: `PackIndexRef::locate` আৰু ভেক্টৰাইজড ব্যাচ ইণ্টাৰফেছ `locate_batch` সৰ্বজনীন সময়ত প্ৰাধিকাৰিক ঔদ্দীপক পঢ়াৰ মাজৰ অঞ্চল প্ৰদান কৰে, `decode_needle_record` সংখ্যা, দৈৰ্ঘ্য আৰু CRC32C ক কঠোৰভাৱে পৰীক্ষা-মূলক কৰে, থকা নাই কি-বোৰে ভু-ধনাত্মক নাপঠায়
- শূন্য-কাপি সম্পূৰ্ণ ভলুম দৃশ্য: `PackView` সংখ্যা অনুসৰি পঢ়া আৰু ক্ৰমগত পৰীক্ষা-মূলক এৰাৰেটৰ প্ৰদান কৰে
- নিৰ্ধাৰিত পুনৰুদ্ধাৰ পৰিকল্পনা: `CompactionPicker` জীৱন-দৰ বৃদ্ধি ক্ৰম, পুনৰুদ্ধাৰযোগ্য বাইট হ্ৰাস ক্ৰম আৰু ভলুম নম্বৰ বৃদ্ধি ক্ৰমত IO বাজেট ভিতৰত ভলুম বাছনি কৰে
- শূন্য `unsafe` বাস্তৱায়ন, `no_std` আৰু `alloc` সমৰ্থন

## ব্যৱহাৰ প্ৰদৰ্শন

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 বাইট সমন্বয়ত ক্ষুদ্ৰ ৰাজবস্তু পেকেড কৰা।
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // স্মৃতিত শূন্য-কাপি সম্পূৰ্ণ ভলুম দৃশ্যৰ জৰিয়তে পৰীক্ষা-মূলক।
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // টেল ব্লক আৰু ইণ্ডেক্সৰ ভিত্তিত দূৰৰ একক ঔদ্দীপক পঢ়াৰ প্ৰতিমূৰ্তি।
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // পুনৰুদ্ধাৰৰ বাবে পৰিকল্পিত পেকেড ভলুম নিৰ্ধাৰিতভাৱে বাছনি।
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

## ইণ্টাৰফেছ বিৱৰণ

- `PackBuilder`: ক্ষুদ্ৰ ৰাজবস্তু যোগ কৰি মূল ধৰন, টেল-প্লেচ ইণ্ডেক্স আৰু টেল ব্লক সমেত অবিচল বাইট ক্ৰম নিৰ্মাণ
- `PackTrailer`: 48 বাইট নিৰ্ধাৰিত টেল ব্লক এনক'ড-ডিক'ড, মাৰ্জ সংখ্যা, সংস্কৰণ, সংৰক্ষিত অংক, সমন্বয় আৰু CRC32C পৰীক্ষা-মূলক
- `PackIndexRef`: কেৱল টেল ব্লক আৰু টেল-প্লেচ ইণ্ডেক্সৰ শূন্য-কাপি দৃশ্য, `locate` আৰু `span_at_phys` প্ৰদান কৰে
- `PackView` আৰু `PackIter`: সম্পূৰ্ণ পেকেড ভলুমৰ শূন্য-কাপি দৃশ্য আৰু ক্ৰমগত পৰীক্ষা-মূলক এৰাৰেটৰ
- `decode_needle_record`: একক দূৰৰ ঔদ্দীপক পঢ়াৰ ফৰকাৰ সংখ্যা, দৈৰ্ঘ্য আৰু CRC32C পৰীক্ষা-মূলক
- `CompactionPicker`, `CompactionPolicy` আৰু `PackStat`: ৰাজহীন পুনৰুদ্ধাৰ ভলুম বাছনি পৰিকল্পনাকৰ্তা
- `Error`: নিৰ্মাণ, বিশ্লেষণ আৰু পৰীক্ষা-মূলক ত্ৰুটি এনাম, `Display` আৰু `core::error::Error` বাস্তৱায়ন
