# myers_dist

`no_std`-সমর্থিত Myers বিট-প্যারালেল এডিটিং ডিস্ট্যান্স ও Ukkonen স্ট্রাইপড ওয়েটেড Levenshtein ডিস্ট্যান্স লাইব্রেরি, [fearless_simd](https://crates.io/crates/fearless_simd)-ভিত্তিক শেয়ার্ড প্রিফিক্স ও সফিক্স স্ট্রিপ বuilt-in।

একক খরচ দৃশ্যে Myers বিট-প্যারালেল পথ ব্যবহার করা হয়, গণ-ঋণাত্মক কাস্টম ওয়েট ও থ্রেশহোল্ড কুট-অফ দৃশ্যে Ukkonen অসমমিত স্ট্রাইপড ডাইনামিক প্রোগ্রামিং-এ, সেম্যান্টিক PostgreSQL `levenshtein` ও `levenshtein_less_equal`-এর সাথে সামঞ্জস্যপূর্ণ।

## পারফরম্যান্স মূল্যায়ন

মূল্যায়ন পরিবেশ Apple M2 Max, `bench` কনফিগ ফাইল (ফুল লিংক সক্রিয় অবস্থায় অপটিমাইজড) ব্যবহার করে প্রকৃত পরিমাপ, সকল পথের ভ্যালিডেশন ফিঙ্গারপ্রিন্ট সামঞ্জস্যপূর্ণ।

- ASCII দৈর্ঘ্য 16: Myers 63.12 ns, স্কেলার ডাইনামিক প্রোগ্রামিং 250.68 ns (3.97 গুণ গতিবৃদ্ধি)
- ASCII দৈর্ঘ্য 64: Myers 277.41 ns, স্কেলার ডাইনামিক প্রোগ্রামিং 3581.13 ns (12.91 গুণ গতিবৃদ্ধি)
- ASCII দৈর্ঘ্য 128: Myers 857.79 ns, স্কেলার ডাইনামিক প্রোগ্রামিং 18604.90 ns (21.69 গুণ গতিবৃদ্ধি)
- ASCII দৈর্ঘ্য 255: Myers 2176.60 ns, স্কেলার ডাইনামিক প্রোগ্রামিং 69448.55 ns (31.91 গুণ গতিবৃদ্ধি)
- Unicode দৈর্ঘ্য 16: ক্যারেক্টার স্লাইস 80.02 ns, স্ট্রিং 122.71 ns, স্কেলার ডাইনামিক প্রোগ্রামিং 337.07 ns (4.21 গুণ গতিবৃদ্ধি)
- Unicode দৈর্ঘ্য 64: ক্যারেক্টার স্লাইস 369.12 ns, স্ট্রিং 650.58 ns, স্কেলার ডাইনামিক প্রোগ্রামিং 4393.22 ns (11.90 গুণ গতিবৃদ্ধি)
- Unicode দৈর্ঘ্য 128: ক্যারেক্টার স্লাইস 1620.96 ns, স্ট্রিং 1163.87 ns, স্কেলার ডাইনামিক প্রোগ্রামিং 18795.30 ns (11.60 গুণ গতিবৃদ্ধি)
- Unicode দৈর্ঘ্য 255: ক্যারেক্টার স্লাইস 3309.11 ns, স্ট্রিং 4949.59 ns, স্কেলার ডাইনামিক প্রোগ্রামিং 72872.69 ns (22.02 গুণ গতিবৃদ্ধি)
- শেয়ার্ড প্রিফিক্স 256 বাইট (পজিশন 240-এ অমিল): ভেক্টর পথ 6.69 ns, স্কেলার পথ 95.93 ns (14.33 গুণ গতিবৃদ্ধি)

## বৈশিষ্ট্য

- শেয়ার্ড প্রিফিক্স ও শেয়ার্ড সফিক্স প্রথমে SIMD-এ স্ট্রিপ করা হয়, UTF-8 স্ট্রিং ক্যারেক্টার বাউন্ডারিতে কনভার্জ হয়ে কোর কম্পিউটেশন লেংথ কমানো হয়
- একক খরচে Myers বিট-প্যারালেল অ্যালগরিদম: ছোট ইনপুট সিঙ্গেল-ওয়ার্ড পথে, মাঝারি ইনপুট স্ট্যাক-পরবেহা বহু-ওয়ার্ড ব্লকে, অতিদীর্ঘ ইনপুটে `alloc` সক্রিয় অবস্থায় হিট অ্যাপ্রোতে ফলবাক
- যেকোনো গণ-ঋণাত্মক ইনসার্শন/ডিলিশন/সাবস্টিটিউশন ওয়েট ও থ্রেশহোল্ড কুট-অফ সমর্থিত, প্রকৃত ডায়াগোনাল অফসেটে ব্যান্ডউইথ সীমা, শূন্য খরচ ও অসমমিত ওয়েট সঠিকভাবে হ্যান্ডল করা হয়
- শুদ্ধ সেফ Rust ইমপ্লিমেন্টেশন, শূন্য `unsafe`, `alloc` নিষ্ক্রিয় অবস্থাতেও স্ট্যাক ক্যাপাসিটির মধ্যে অ্যালোকেশন-বিরতি চলতে পারে

## ব্যবহার ডেমো

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // একক খরচ বাইট এডিটিং ডিস্ট্যান্স (Myers বিট-প্যারালেল)।
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD শেয়ার্ড প্রিফিক্স ও শেয়ার্ড সফিক্স লেংথ।
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 স্ট্রিং Unicode এডিটিং ডিস্ট্যান্স।
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // PostgreSQL সেম্যান্টিকের সাথে মিল রেখে ওয়েটেড Levenshtein ডিস্ট্যান্স।
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // ঋণাত্মক ওয়েট প্রত্যাখ্যাত।
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## ইন্টারফেস বিবরণ

- `Cost`: গণ-ঋণাত্মক অপারেশন ওয়েট স্ট্রাকচার, `ins`, `del`, `sub` ফিল্ড ও `UNIT`, `new`, `try_new`, `is_unit` সমন্বিত
- `Error`: এরর এনাম, `NegativeCost`, `InputTooLong`, `Overflow`-এর অন্তর্ভুক্ত, `Display` ও `core::error::Error` ইমপ্লিমেন্টেড
- `edit_bytes`: একক খরচ বাইট স্লাইস এডিটিং ডিস্ট্যান্স (`alloc` ফিচার সক্রিয় করা প্রয়োজন)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: এরর রিটার্নযোগ্য একক খরচ এডিটিং ডিস্ট্যান্স, অ্যালোকেশন-বিরতি `no_std` কল সমর্থিত
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: যেকোনো গণ-ঋণাত্মক ওয়েটে সঠিক ওয়েটেড এডিটিং ডিস্ট্যান্স
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: থ্রেশহোল্ড কুট-অফসহ ওয়েটেড এডিটিং ডিস্ট্যান্স, `min(distance, max_d + 1)` রিটার্ন করে
- `common_prefix_len`, `common_suffix_len`: ভেক্টর ইনস্ট্রাকশনের ভিত্তিতে সর্বোচ্চ শেয়ার্ড বাইট প্রিফিক্স ও সফিক্স লেংথ গণনা
