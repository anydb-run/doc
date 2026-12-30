# myers_dist

`no_std` সমৰ্থনকাৰী Myers বিট-সমান্তৰাল সম্পাদন-দূৰত্ব আৰু Ukkonen বেণ্ড-ভিত্তিক ওজনযুক্ত Levenshtein দূৰত্ব লাইব্ৰেৰী, [fearless_simd](https://crates.io/crates/fearless_simd)-ৰ ওপৰত নিৰ্মিত উমৈহতীয়া উপসৰ্গ-প্ৰত্যয় অপসাৰণ অন্তৰ্নিহিত।

একক-খৰচৰ ক্ষেত্ৰত Myers বিট-সমান্তৰাল পথ, অঋণাত্মক কাষ্টম ওজন আৰু থ্ৰেছহোল্ড-কাটঅফৰ ক্ষেত্ৰত Ukkonen-ৰ অসমমিত বেণ্ড ডাইনামিক প্ৰগ্ৰেমিং পথ; অৰ্থবিজ্ঞান PostgreSQL-ৰ `levenshtein` আৰু `levenshtein_less_equal`-ৰ সৈতে সামঞ্জস্যপূৰ্ণ।

## কাৰ্যক্ষমতা মূল্যায়ন

মূল্যায়ন পৰিৱেশ Apple M2 Max; `bench` কনফিগাৰেচন ব্যৱহাৰ কৰি (সম্পূৰ্ণ লিংকিং সক্ৰিয় কৰা অৱস্থাত অপ্টিমাইজড) বাস্তৱ পৰীক্ষা কৰা হৈছে, সকলো পথৰ ভাৰিফিকেচন ফিঙ্গাৰপ্ৰিণ্ট একে।

- ASCII দৈৰ্ঘ্য 16: Myers 63.12 ns, স্কেলাৰ ডাইনামিক প্ৰগ্ৰেমিং 250.68 ns (3.97 গুণ ত্বৰান্বিত)
- ASCII দৈৰ্ঘ্য 64: Myers 277.41 ns, স্কেলাৰ ডাইনামিক প্ৰগ্ৰেমিং 3581.13 ns (12.91 গুণ ত্বৰান্বিত)
- ASCII দৈৰ্ঘ্য 128: Myers 857.79 ns, স্কেলাৰ ডাইনামিক প্ৰগ্ৰেমিং 18604.90 ns (21.69 গুণ ত্বৰান্বিত)
- ASCII দৈৰ্ঘ্য 255: Myers 2176.60 ns, স্কেলাৰ ডাইনামিক প্ৰগ্ৰেমিং 69448.55 ns (31.91 গুণ ত্বৰান্বিত)
- Unicode দৈৰ্ঘ্য 16: অক্ষৰ-চ্লাইচ 80.02 ns, ষ্ট্ৰিং 122.71 ns, স্কেলাৰ ডাইনামিক প্ৰগ্ৰেমিং 337.07 ns (4.21 গুণ ত্বৰান্বিত)
- Unicode দৈৰ্ঘ্য 64: অক্ষৰ-চ্লাইচ 369.12 ns, ষ্ট্ৰিং 650.58 ns, স্কেলাৰ ডাইনামিক প্ৰগ্ৰেমিং 4393.22 ns (11.90 গুণ ত্বৰান্বিত)
- Unicode দৈৰ্ঘ্য 128: অক্ষৰ-চ্লাইচ 1620.96 ns, ষ্ট্ৰিং 1163.87 ns, স্কেলাৰ ডাইনামিক প্ৰগ্ৰেমিং 18795.30 ns (11.60 গুণ ত্বৰান্বিত)
- Unicode দৈৰ্ঘ্য 255: অক্ষৰ-চ্লাইচ 3309.11 ns, ষ্ট্ৰিং 4949.59 ns, স্কেলাৰ ডাইনামিক প্ৰগ্ৰেমিং 72872.69 ns (22.02 গুণ ত্বৰান্বিত)
- উমৈহতীয়া উপসৰ্গ 256 বাইট (স্থান 240-ত অমিল): ভেক্টৰ পথ 6.69 ns, স্কেলাৰ পথ 95.93 ns (14.33 গুণ ত্বৰান্বিত)

## বৈশিষ্ট্য

- উমৈহতীয়া উপসৰ্গ আৰু প্ৰত্যয় প্ৰথমে SIMD-ৰে অপসাৰণ কৰা হয়; UTF-8 ষ্ট্ৰিংসমূহ অক্ষৰ-সীমা অনুসৰি সংকুচিত কৰি মূল গণনাৰ দৈৰ্ঘ্য হ্ৰাস কৰা হয়
- একক-খৰচৰ ক্ষেত্ৰত Myers বিট-সমান্তৰাল এলগৰিদম ব্যৱহাৰ কৰা হয়: চুটি ইনপুটৰ বাবে একক-শব্দ পথ, মধ্যমীয়া ইনপুটৰ বাবে ষ্টেক-ভিত্তিক বহু-শব্দ ব্লক, অতি দীঘল ইনপুটৰ বাবে `alloc` সক্ৰিয় থাকিলে হিপ এলোকেচনলৈ ফেইলবেক
- যিকোনো অঋণাত্মক ইনছাৰ্শন, ডিলিচন আৰু প্ৰতিস্থাপন ওজন তথা থ্ৰেছহোল্ড-কাটঅফ সমৰ্থন কৰে; প্ৰকৃত ডায়েগনেল অফছেট অনুসৰি বেণ্ড-উইডথ সীমাবদ্ধ কৰে, শূন্য-খৰচ আৰু অসমমিত ওজন সঠিকভাৱে প্ৰক্ৰিয়াকৰণ কৰে
- সম্পূৰ্ণ সুৰক্ষিত Rust কাৰ্যান্বয়ন, `unsafe` ব্যৱহাৰ নাই; `alloc` নিষ্ক্ৰিয় কৰিলেও ষ্টেকৰ ধাৰণক্ষমতাৰ ভিতৰত বিনা-এলোকেচনে চলিব পাৰে

## ব্যৱহাৰৰ উদাহৰণ

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // একক-খৰচৰ বাইট সম্পাদন-দূৰত্ব (Myers বিট-সমান্তৰাল)।
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD-ৰে উমৈহতীয়া উপসৰ্গ আৰু প্ৰত্যয়ৰ দৈৰ্ঘ্য।
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 ষ্ট্ৰিংৰ Unicode সম্পাদন-দূৰত্ব।
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // PostgreSQL-ৰ অৰ্থবিজ্ঞানৰ সৈতে সামঞ্জস্যপূৰ্ণ ওজনযুক্ত Levenshtein দূৰত্ব।
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // ঋণাত্মক ওজন নাকচ কৰে।
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## ইণ্টাৰফেচ বিৱৰণ

- `Cost`: অঋণাত্মক অপাৰেচন ওজনৰ ষ্ট্ৰাকচাৰ; `ins`, `del`, `sub` ফিল্ড তথা `UNIT`, `new`, `try_new`, `is_unit` অন্তৰ্ভুক্ত
- `Error`: ত্ৰুটিৰ এনামেৰেট; `NegativeCost`, `InputTooLong`, `Overflow` অন্তৰ্ভুক্ত, `Display` তথা `core::error::Error` বাস্তৱায়িত
- `edit_bytes`: একক-খৰচৰ বাইট-চ্লাইচ সম্পাদন-দূৰত্ব (`alloc` বৈশিষ্ট্য সক্ৰিয় কৰাৰ প্ৰয়োজন)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: ত্ৰুটি ঘূৰাই দিব পৰা একক-খৰচৰ সম্পাদন-দূৰত্ব, বিনা-এলোকেচনৰ `no_std` কল সমৰ্থন কৰে
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: যিকোনো অঋণাত্মক ওজনৰ অধীনত নিৰ্ভুল ওজনযুক্ত সম্পাদন-দূৰত্ব
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: থ্ৰেছহোল্ড-কাটঅফযুক্ত ওজনযুক্ত সম্পাদন-দূৰত্ব, `min(distance, max_d + 1)` ঘূৰাই দিয়ে
- `common_prefix_len`, `common_suffix_len`: ভেক্টৰ নিৰ্দেশৰ ভিত্তিত সৰ্বাধিক উমৈহতীয়া বাইট উপসৰ্গ আৰু প্ৰত্যয়ৰ দৈৰ্ঘ্য গণনা কৰে
