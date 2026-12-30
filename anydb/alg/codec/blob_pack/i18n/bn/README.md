# blob_pack

বিপুল পরিমাণ সূক্ষ্ম ফাইল অবজেক্ট স্টোরেজ এবং কী-ভ্যালু লগের জন্য অপরিবর্তনীয় প্যাকড ভলিউম লাইব্রেরি; সম্পূর্ণ নিরাপদ Rust বাস্তবায়ন, `no_std` সমর্থিত। [ptr_mph](https://crates.io/crates/ptr_mph) এবং [eliasfano](https://crates.io/crates/eliasfano) সমন্বয়ে সংক্ষিপ্ত ট্রেইলিং ইনডেক্স নির্মাণ; দ্বৈত CRC32C-এর মাধ্যমে একক রেঞ্জ পড়ার অখণ্ডতা ও শূন্য ভুয়া-সনাক্তক নিশ্চিত করা হয়।

হাজার হাজার সূক্ষ্ম ফাইলকে এলাইনমেন্ট সীমা অনুসারে পঠনমাত্র প্যাকড ভলিউমে একত্র করা হয়, যা অধঃস্তরের ফাইল সিস্টেমের বিপুল inode খরচ দূর করে এবং সম্পূর্ণ অবস্থাহীন স্থান-বর্ধন ও পুনরুদ্ধারের জন্য ভলিউম-নির্বাচন পরিকল্পনাকারী প্রদান করে।

## বৈশিষ্ট্য

- এলাইনমেন্ট-ভিত্তিক সংযোজন লেখন: `PackBuilder` 64 বাইট থেকে 64 KiB পর্যন্ত দ্বিঘাত-শক্তি এলাইনমেন্ট সমর্থন করে, প্রতিটি প্রবেশের জন্য ক্রমসংখ্যা, দৈর্ঘ্য এবং CRC32C যাচাই-মূলক শিরোনাম আবদ্ধ করে।
- সংক্ষিপ্ত ট্রেইলিং ইনডেক্স: [ptr_mph](https://crates.io/crates/ptr_mph)-এর সর্বনিম্ন পরিপূর্ণ হ্যাশ এবং [eliasfano](https://crates.io/crates/eliasfano)-এর একমুখী অফসেট এনকোডিং পুনঃব্যবহার করা হয়, সঙ্গে 48-বাইট `PackTrailer`-এর দ্বৈত slicing-by-8 CRC32C যাচাই রয়েছে।
- একক রেঞ্জ পড়ায় শূন্য ভুয়া-সনাক্তক: `PackIndexRef::locate` এবং ভেক্টর-ভিত্তিক ব্যাচ ইন্টারফেস `locate_batch` স্থির সময়ে প্রার্থী রেঞ্জ পড়ার পরিসর নির্দেশ করে; `decode_needle_record` ক্রমসংখ্যা, দৈর্ঘ্য এবং CRC32C কঠোরভাবে যাচাই করে, অস্তিত্বহীন কী-এর ক্ষেত্রে কোনো ভুয়া-ধনাত্মক ফল ফেরে না।
- শূন্য-কপি সম্পূর্ণ-ভলিউম দৃশ্য: `PackView` ক্রমসংখ্যা অনুসারে পড়া এবং ক্রমিক যাচাই-ইটারেটর প্রদান করে।
- নির্ধারিত উদ্ধার পরিকল্পনা: `CompactionPicker` IO বাজেটের মধ্যে বেঁচে থাকার হার অনুসারে উত্থানক্রমে, উদ্ধারযোগ্য বাইট অনুসারে অধঃক্রমে এবং ভলিউম-সংখ্যা অনুসারে উত্থানক্রমে ভলিউম নির্বাচন করে।
- শূন্য `unsafe` বাস্তবায়ন, `no_std` এবং `alloc` সমর্থিত।

## ব্যবহার-প্রদর্শন

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 বাইট এলাইনমেন্টে সূক্ষ্ম অবজেক্ট প্যাক করা।
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // স্মৃতিতে শূন্য-কপি সম্পূর্ণ-ভলিউম দৃশ্য অনুসন্ধান।
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // ট্রেইলার এবং ইনডেক্সের ভিত্তিতে দূরবর্তী একক রেঞ্জ পড়া-সিমুলেশন।
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // উদ্ধার-সংকোচনের জন্য প্যাকড ভলিউম নির্ধারিতভাবে নির্বাচন।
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

## ইন্টারফেস নির্দেশিকা

- `PackBuilder`: সূক্ষ্ম অবজেক্ট সংযোজন এবং মূল বিষয়বস্তু, ট্রেইলিং ইনডেক্স ও ট্রেইলার সমৃদ্ধ অপরিবর্তনীয় বাইট-ক্রম উৎপাদন।
- `PackTrailer`: 48-বাইট নির্দিষ্ট ট্রেইলার এনকোড/ডিকোড, ম্যাজিক সংখ্যা, সংস্করণ, সংরক্ষিত-স্থান, এলাইনমেন্ট এবং CRC32C যাচাই।
- `PackIndexRef`: কেবল ট্রেইলার এবং ট্রেইলিং ইনডেক্সের দেন্ড শূন্য-কপি দৃশ্য, `locate` এবং `span_at_phys` প্রদান করে।
- `PackView` এবং `PackIter`: সম্পূর্ণ প্যাকড ভলিউমের শূন্য-কপি দৃশ্য এবং ক্রমিক যাচাই-ইটারেটর।
- `decode_needle_record`: দূরবর্তী একক রেঞ্জ পড়া-এর ফেরত ক্রমসংখ্যা, দৈর্ঘ্য এবং CRC32C যাচাই।
- `CompactionPicker`, `CompactionPolicy` এবং `PackStat`: অবস্থাহীন উদ্ধার-ভলিউম-নির্বাচন পরিকল্পনাকারী।
- `Error`: নির্মাণ, বিশ্লেষণ এবং যাচাই ত্রুটি-সংজ্ঞাপক, `Display` এবং `core::error::Error` বাস্তবায়িত।
