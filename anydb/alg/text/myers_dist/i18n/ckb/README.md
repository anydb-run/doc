# myers_dist

پشتگیری `no_std` بۆ کتێبی دووری دوانەوەی پارالەلی دوول (Myers) و دووری Levenshtein ین پێداکۆترکراوی بەنددار (Ukkonen)، لەگەڵ سڕینەوەی ئێستا و کۆتای هاوبەش بناسایی [fearless_simd](https://crates.io/crates/fearless_simd).

لە دۆخی یەکەنەرخ، ڕێڕەوی پارالەلی دوولی Myers بەکاردێت؛ لە دۆخی پێداکۆترە نە-سەرۆکی و کەرتکردنی سنوور، ڕەوتی داینامیکی بەندداری نە-هەماهەنگی Ukkonen بەکاردێت؛ مەعنا لەگەڵ `levenshtein` و `levenshtein_less_equal` ە PostgreSQL ەکە یەکسانە.

## ڕاپرسی نایابە

ژینگەی ڕاپرسی Apple M2 Max ە، بە ڕەوانەی `bench` (ئەندازەکردن کاتی لینکی تەواو) بە ڕاستەقینە تاقیکراوەتەوە، نیشانەی ڕادەستیکردنی هەموو ڕێڕەوەکان یەکسانە.

- درێژی ASCII 16: Myers 63.12 ns، پلاندەداینامیکی سکالاری 250.68 ns (خێرکردن 3.97 دوو)
- درێژی ASCII 64: Myers 277.41 ns، پلاندەداینامیکی سکالاری 3581.13 ns (خێرکردن 12.91 دوو)
- درێژی ASCII 128: Myers 857.79 ns، پلاندەداینامیکی سکالاری 18604.90 ns (خێرکردن 21.69 دوو)
- درێژی ASCII 255: Myers 2176.60 ns، پلاندەداینامیکی سکالاری 69448.55 ns (خێرکردن 31.91 دوو)
- درێژی Unicode 16: شەپۆلی کاراکتەر 80.02 ns، زنجیرە 122.71 ns، پلاندەداینامیکی سکالاری 337.07 ns (خێرکردن 4.21 دوو)
- درێژی Unicode 64: شەپۆلی کاراکتەر 369.12 ns، زنجیرە 650.58 ns، پلاندەداینامیکی سکالاری 4393.22 ns (خێرکردن 11.90 دوو)
- درێژی Unicode 128: شەپۆلی کاراکتەر 1620.96 ns، زنجیرە 1163.87 ns، پلاندەداینامیکی سکالاری 18795.30 ns (خێرکردن 11.60 دوو)
- درێژی Unicode 255: شەپۆلی کاراکتەر 3309.11 ns، زنجیرە 4949.59 ns، پلاندەداینامیکی سکالاری 72872.69 ns (خێرکردن 22.02 دوو)
- ئێستای هاوبەش 256 بەیت (لە شوێنی 240 نا-هاوکۆک): ڕێڕەوی ڤێکتۆری 6.69 ns، ڕێڕەوی سکالاری 95.93 ns (خێرکردن 14.33 دوو)

## تایبەتمەندی

- ئێستا و کۆتای هاوبەش سەرەتا بە SIMD سڕدەوە، زنجیرەی UTF-8 بە مەرجەندی کاراکتەر کۆدەکرێتەوە، درێژی ڕادەستیکردنی ناوکی کەم دەکاتەوە
- بۆ یەکەنەرخ، ئالگۆریزمی پارالەلی دوولی Myers بەکاردێت: چوونەژوورەوەی کورت ڕێڕەوی یەک-وانە، ناوەند بلۆکی چەند-وانە لەسەر ستێک، زۆر درێژ کاتی چالاککردنی `alloc` دەگەڕێتەوە بۆ جێگیرکردنی هەپ
- پشتگیری هەر پێداکۆترە نە-سەرۆکی بۆ هەڵنان، سڕینەوە و گۆڕینەوە و کەرتکردنی سنوور، بە مەرجەندی جیابوونەوەی دایاگۆناڵ سنووری بەندی ڕادەستیکردن، ڕادەستیکردنی ڕاستی پێداکۆترەی نە-هەماهەنگ و نە-نرخ
- جێگیرکردنی Rust ی تەواو سەلامەت، بەبێ `unsafe`، کاتی ناچالاککردنی `alloc` هێشتا لە قەبارەی ستێکدا بەبێ جێگیرکردن بەردەوام دەکات

## پیشاندانی بەکارهێنان

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // دووری دوانەوەی بەیتی یەکەنەرخ (Myers ین پارالەلی دوول).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // درێژی ئێستا و کۆتای هاوبەشی SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // دووری دوانەوەی Unicode بۆ زنجیرەی UTF-8.
  let d_uni = try_edit_str("ئێستا_تاقیکردنەوە_چینی_ئەبەج_کۆتا", "ئێستا_تاقیکردنەوە_چینی_ئەدجەو_کۆتا").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // دووری Levenshtein ین پێداکۆترکراو بە مەعنا PostgreSQL ە هاوکۆک.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // ڕەتکردنەوەی پێداکۆترە سەرۆکی.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## ڕوونکردنەوەی ئەپی

- `Cost`: پێکهاتەی پێداکۆترە نە-سەرۆکیی کارەکە، لەخۆدەگرێت `ins`، `del`، `sub` وەک خانە و `UNIT`، `new`، `try_new`، `is_unit`
- `Error`: ڕیزبەندی هەڵە، دایکاتەوە `NegativeCost`، `InputTooLong`، `Overflow`، جێگیرکردنی `Display` و `core::error::Error`
- `edit_bytes`: دووری دوانەوەی بەیتی یەکەنەرخ (پێویستە تایبەتمەندی `alloc` چالاک بێت)
- `try_edit_bytes`، `try_edit_chars`، `try_edit_str`: دووری دوانەوەی یەکەنەرخ کە دەتوانێت هەڵە گەڕێنێتەوە، پشتگیری گەڕانەوەی `no_std` بەبێ جێگیرکردن
- `try_distance_bytes`، `try_distance_chars`، `try_distance_str`: دووری دوانەوەی پێداکۆترکراوی ڕاستەقینە لەژێر هەر پێداکۆترە نە-سەرۆکییەکەدا
- `try_distance_bytes_less_equal`، `try_distance_chars_less_equal`، `try_distance_str_less_equal`: دووری دوانەوەی پێداکۆترکراو بە کەرتکردنی سنوور، دەرکەوتن `min(distance, max_d + 1)`
- `common_prefix_len`، `common_suffix_len`: ڕادەستیکردنی درێژترین ئێستا و کۆتای بەیتی هاوبەش بناسایی ڕاگرینە ڤێکتۆرییەکان
