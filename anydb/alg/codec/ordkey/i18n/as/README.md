# ordkey

স্ট'ৰেজ ইঞ্জিন, ইন্ডেক্স লেয়াৰ আৰু অবজেক্ট মেটাডাটাৰ বাবে পৰিচালনা-সংৰক্ষী বিজেক্ট'ব টিউপল কী এনক'ডিং লাইব্ৰেৰী, `no_std` আৰু পুৰিতি সেফ Rust সাপ'ৰ্ট কৰে, [fearless_simd](https://crates.io/crates/fearless_simd) ৰ সহায়ত জেৰো-বাইট স্ক্যান আৰু বিট-লেভেল ইনভাৰ্চন ত্ৰতকৰি।

একৈকত্ব, প্ৰিফিক্সবিহীনতা আৰু কঠোৰ পৰিচালনা-সংৰক্ষী সমস্থিতি পূৰণ কৰে, যিকোনো টিউপল সংযোগ একমাত্ৰকৈ প্ৰতিউলটনযোগ্য ডিক'ড কৰিব পাৰি, হিউৰিষ্টিক পৃথকীকাৰক বা কাটি-দিয়া অনুমান নাই।

## বৈশিষ্ট্য

- স্থিৰ-প্ৰস্থ সংখ্যাৰ পূৰ্ণ-ক্ৰম চিত্ৰণ: অসংজ্ঞা পূৰ্ণসংখ্যা, চিহ্ন-বিট উল্টো সজ্ঞা পূৰ্ণসংখ্যা, IEEE-754 পূৰ্ণ-ক্ৰম ভাসমান আৰু বুলিয়ান মূল, বিট-লেভেল ইনভাৰ্চনৰ কঠোৰ অৱৰোহী ভেৰিয়েণ্টো সাপ'ৰ্ট কৰে
- চল-দৈৰ্ঘ্য বাইট শূন্য-এস্কেপ এনক'ডিং: অৰ্হেৰোহী ক্ৰমে `0x00` ক `0x00 0xFF` ত ৰূপান্তৰ কৰি `0x00 0x00` ত সমাপ্ত কৰা হয়, সাধাৰণ শূন্য-বাইটবিহীন ইনপুটত মাত্ৰ 2 বাইটৰ অতিৰিক্ত খৰচ, অৱৰোহী ক্ৰম ইয়াৰ প্ৰকৃত বিট-লেভেল পূৰক
- প্ৰকৃত প্ৰিফিক্স ঊৰ্ধসীমা: `prefix_end` আৰু `bytes_prefix_bounds` সৰ্বনিম্ন পৰস্পৰ-বিরোধী ঊৰ্ধসীমা গণনা কৰে, সম্পূৰ্ণ `0xFF` ইনপুট স্পষ্টভাৱে `None` সত্যাপিত কৰে, নিঃশব্দ ব্ৰ'ল আৰোপ পৰিহাৰ কৰে
- কঠোৰ নীতি-মত ডিক'ডিং: `KeyCursor` আৰু বাইট ডিক'ডাৰে কাটি-দিয়া, অবৈধ এস্কেপ, অবৈধ বুলিয়ান মূল আৰু শেষৰ দূষিত বাইট অস্বীকাৰ কৰে
- শূন্য `unsafe` বাস্তৱায়ন, `no_std` + `alloc` পৰিৱেশত চলাব পাৰি

## ব্যৱহাৰ প্ৰদৰ্শন

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // জটিল অবজেক্টৰ সংস্কৰণ টিউপল এনক'ড কৰা: (ডোমেইন টেগ, বাক্ট নং, অবজেক্ট কী, অৱৰোহী টাইমষ্টেম)।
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

  // প্ৰকৃত অৰ্ধ-উমীৰ প্ৰিফিক্স অঞ্চল গণনা কৰা, পৃথকীকাৰক ভাঁজ-প্ৰতি স্ক্যানৰ বাবে।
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

## ইণ্টাৰফেচ বৰ্ণনা

- `KeyEncoder`: চেইন-টেড টিউপল এনক'ডাৰ, মূল ধৰণৰ অৰ্হেৰোহী আৰু অৱৰোহী ভেৰিয়েণ্ট, সমাপ্ত বাইট শ্ৰেণী আৰু অসমাপ্ত প্ৰিফিক্স লিখন সাপ'ৰ্ট কৰে
- `KeySink`: এনক'ডাৰৰ আউটপুট আবষ্ট্ৰেকচন, প্ৰাকৃতিক বাস্তৱায়ন `Vec<u8>`
- `KeyCursor`: শূন্য-কপি ক্ৰমিক ডিক'ডাৰ, `finish` কঠোৰভাৱে শেষৰ বাধা-বাইটৰ অনুপস্থিতি পৰীক্ষা কৰে
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: স্বতন্ত্ৰ বাইট ক্ষেত্ৰ এনক'ড/ডিক'ড ফলন
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: প্ৰকৃত অৰ্ধ-উমীৰ প্ৰিফিক্স ঊৰ্ধসীমা, স্থানীয় বৃদ্ধি, প্ৰত্যক্ষ পৰৱৰ্তী আৰু অঞ্চল গণনা ফলন
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: স্থিৰ-দৈৰ্ঘ্য ষ্টেক অৰে শূন্য-এল'কেচন এনক'ড/ডিক'ড ফলন
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: ভেক্টৰাইজড বাইট স্ক্যান আৰু বিট-লেভেল ইনভাৰ্চন সহায়ক ফলন
- `Error`: এনক'ড/ডিক'ড ত্ৰুটি এনাম, `Display` আৰু `core::error::Error` বাস্তৱায়ন কৰে
