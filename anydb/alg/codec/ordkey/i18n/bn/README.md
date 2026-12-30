# ordkey

স্টোরেজ ইঞ্জিন, ইনডেক্স স্তর ও অবজেক্ট মেটাডেটারের জন্য ক্রম-সংরক্ষণকারী বাইজেক্টিভ টাপল-কী এনকোডিং লাইব্রেরি, `no_std` ও নিরপেক্ষ Rust-এর সমর্থন করে, [fearless_simd](https://crates.io/crates/fearless_simd)-এর সাহায্যে জিরো-বাইট স্ক্যান ও বিট-উইজ ইনভার্সন ত্বরান্বিত করে।

একৈক্য, প্রিফিক্স-মুক্ততা ও কঠোর ক্রম-সংরক্ষণকারী সমরূপতা নিশ্চিত করে; যেকোনো টাপল সংযোগ অনন্যভাবে ও ব্যুৎক্রমণযোগ্যভাবে ডিকোড করা যায়, কোনো হিউরিস্টিক ডিলিমিটার বা ট্রাঙ্কেশন-ভিত্তিক অনুমান নেই।

## বৈশিষ্ট্য

- স্থির-প্রস্থের সংখ্যাগত সম্পূর্ণ-ক্রম ম্যাপিং: অসাইনড পূর্ণসংখ্যা, সাইন-বিট উল্টানো সাইনযুক্ত পূর্ণসংখ্যা, IEEE-754 সম্পূর্ণ-ক্রমের ফ্লোটিং-পয়েন্ট ও বুলিয়ানকে সম্বলিত; বিট-উইজ ইনভার্সনের কঠোর অবরোহী রূপও সমর্থন করে
- পরিবর্তনশীল-দৈর্ঘ্যের বাইটে জিরো-এস্কেপ এনকোডিং: আরোহী ক্রমে `0x00`-কে `0x00 0xFF`-এ এস্কেপ করে এবং `0x00 0x00` দিয়ে সমাপ্ত করে; শূন্য-বাইটবিহীন সাধারণ ইনপুটে মাত্র 2 বাইট অতিরিক্ত খরচ হয়, অবরোহী ক্রমে এটি এর নির্ভুল বিট-উইজ পরিপূরক
- নির্ভুল প্রিফিক্স উপরি-সীমা: `prefix_end` ও `bytes_prefix_bounds` ন্যূনতম পারস্পরিক-বহিষ্কারী উপরি-সীমা গণনা করে; সম্পূর্ণ `0xFF` ইনপুটে স্পষ্টভাবে `None` ফেরত দেয়, যাতে নীরব র্যাপঅ্যারাউন্ড না হয়
- কঠোর মানসম্মত ডিকোডিং: `KeyCursor` ও বাইট ডিকোডার ট্রাঙ্কেশন, অবৈধ এস্কেপ, অবৈধ বুলিয়ান মান ও শেষের অযথা বাইট প্রত্যাখ্যান করে
- শূন্য `unsafe` বাস্তবায়ন, `no_std` ও `alloc` পরিবেশে চালা যায়

## ব্যবহারের প্রদর্শন

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // কম্পোজিট অবজেক্ট ভার্সন টুপল এনকোড করা: (ডোমেইন ট্যাগ, ব킷 নম্বর, অবজেক্ট কী, নামানুক্রমিক টাইমস্ট্যাম্প)।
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

  // নির্ভুল অর্ধ-খোলা প্রিফিক্স ব্যবধান গণনা করে, বিভাজক ফল্ডিং স্কিপ-স্ক্যান সমর্থন করে।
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

## ইন্টারফেস বিবরণ

- `KeyEncoder`: চেইনযোগ্য টুপল এনকোডার, বেসিক টাইপের বর্ধমান ও হ্রাসমান ভ্যারিয়েন্ট, সমাপ্ত বাইটস্ট্রিং ও অসমাপ্ত প্রিফিক্স লেখা সমর্থন করে
- `KeySink`: এনকোডার আউটপুটের অ্যাবস্ট্র্যাকশন, ডিফল্ট বাস্তবায়ন `Vec<u8>`
- `KeyCursor`: জিরো-কপি ক্রমিক ডিকোডার, `finish` শেষে অবশিষ্ট বাইট নেই কিনা কঠোরভাবে যাচাই করে
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: স্বতন্ত্র বাইট ফিল্ডের এনকোড-ডিকোড ফাংশন
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: নির্ভুল অর্ধ-খোলা প্রিফিক্সের উপরিসীমা, ইন-প্লেস ইনক্রিমেন্ট, সরাসরি পরবর্তী ও ব্যবধান গণনার ফাংশন
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: স্থির-দৈর্ঘ্য স্ট্যাক অ্যারের জিরো-অ্যালোকেশন এনকোড-ডিকোড ফাংশন
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: ভেক্টরাইজড বাইট স্ক্যানিং ও বিট-উইজ ইনভার্ট সহায়ক ফাংশন
- `Error`: এনকোডিং ও ডিকোডিং ত্রুটির এনাম, `Display` ও `core::error::Error` বাস্তবায়ন করে
