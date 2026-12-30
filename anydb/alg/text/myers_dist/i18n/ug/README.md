# myers_dist

`no_std` نى قوللايدىغان Myers بىت پاراللېل تۈزىتىش ماساۋاتى ۋە Ukkonen بەلۈك شەكىللىك ھەسسىلەنگەن Levenshtein ماساۋاتى كۈتۈپخانىسى، ئىچىدە [fearless_simd](https://crates.io/crates/fearless_simd) ئاساسىدىكى ئومۇملىق ئالدى ۋە كەينى ئۈزۈپ چىقىرىش بار.

بىرلىك ھەسسىس ئەھۋالىدا Myers بىت پاراللېل يولىدىن ئۆتىدۇ، مەنپىي ئەمەس ئۆزلەشتۈرۈلگەن ھەسسى ۋە تەك كېسىش ئەھۋالىدا Ukkonen سىمىترىك ئەمەس بەلۈك شەكىللىك دىنامىك پروگراممىلاشتۇردىن ئۆتىدۇ، مەنىسى PostgreSQL `levenshtein` ۋە `levenshtein_less_equal` بىلەن ماس كېلىدۇ.

## ئىقتىدار باھالاش

باھالاش مۇھىتى Apple M2 Max، `bench` تەڭشەش ھۆججىتى (پۈتۈن ئالماشتۇرۇش ئېچىلغاندا ئوپتىمىللاشتۇرۇلغان) بويىچە ھەقىقىي ئۆلچەش، ھەممە يول تەكشۈرۈش كۆكسىكى بىلەن ماس كېلىدۇ.

- ASCII ئۇزۇنلۇقى 16: Myers 63.12 ns، سكالار دىنامىك پروگراممىلاشتۇرۇش 250.68 ns (تېزلىنىش 3.97 ھەسسى)
- ASCII ئۇزۇنلۇقى 64: Myers 277.41 ns، سكالار دىنامىك پروگراممىلاشتۇرۇش 3581.13 ns (تېزلىنىش 12.91 ھەسسى)
- ASCII ئۇزۇنلۇقى 128: Myers 857.79 ns، سكالار دىنامىك پروگراممىلاشتۇرۇش 18604.90 ns (تېزلىنىش 21.69 ھەسسى)
- ASCII ئۇزۇنلۇقى 255: Myers 2176.60 ns، سكالار دىنامىك پروگراممىلاشتۇرۇش 69448.55 ns (تېزلىنىش 31.91 ھەسسى)
- Unicode ئۇزۇنلۇقى 16: ھەرپ بۆلەك 80.02 ns، قاتار 122.71 ns، سكالار دىنامىك پروگراممىلاشتۇرۇش 337.07 ns (تېزلىنىش 4.21 ھەسسى)
- Unicode ئۇزۇنلۇقى 64: ھەرپ بۆلەك 369.12 ns، قاتار 650.58 ns، سكالار دىنامىك پروگراممىلاشتۇرۇش 4393.22 ns (تېزلىنىش 11.90 ھەسسى)
- Unicode ئۇزۇنلۇقى 128: ھەرپ بۆلەك 1620.96 ns، قاتار 1163.87 ns، سكالار دىنامىك پروگراممىلاشتۇرۇش 18795.30 ns (تېزلىنىش 11.60 ھەسسى)
- Unicode ئۇزۇنلۇقى 255: ھەرپ بۆلەك 3309.11 ns، قاتار 4949.59 ns، سكالار دىنامىك پروگراممىلاشتۇرۇش 72872.69 ns (تېزلىنىش 22.02 ھەسسى)
- ئومۇملىق ئالدى 256 بايت (ئورۇن 240 دا تەڭشىمەسلىك): ۋېكتور يولى 6.69 ns، سكالار يول 95.93 ns (تېزلىنىش 14.33 ھەسسى)

## ئالاھىدىلىكلەر

- ئومۇملىق ئالدى ۋە كەينى ئالدى بىلەن SIMD ئارقىلىق ئۈزۈپ چىقىرىلىدۇ، UTF-8 قاتار ھەرپ چېگراسى بويىچە يىغىلىدۇ، يادرو ھېسابلاش ئۇزۇنلۇقى كېمىيىدۇ
- بىرلىك ھەسسىس Myers بىت پاراللېل ئالگورىزىمى قوللىنىلىدۇ: قىسقا كىرىم بىر بىرلىك يولىدىن، ئوتتۇرا كىرىم يوپۇق تۈپىدىكى كۆپ بىرلىك بۆلەكتىن، ئاسىل كىرىم `alloc` ئېچىلغاندا توپقان تەقسىملىنىشىگە قايتىلىدۇ
- ھەر قانداق مەنپىي ئەمەس قوشۇش-ئۆچۈرۈش-ئالماشتۇرۇش ھەسسىسى ۋە تەك كېسىشنى قوللايدۇ، ھەقىقىي دىياگونال ئۇرۇشۇشى بويىچە بەلۈك كەڭلىكىنى چەكلەيدۇ، نۆل ھەسسىس ۋە سىمىترىك ئەمەس ھەسسىسلەرنى توغرا بىر تەرەپ قىلىدۇ
- تازا بىخەتەر Rust ئىجرا قىلىشى، نۆل `unsafe`، `alloc` تاقىغاندا يەنىلا يوپۇق سىغىمى ئىچىدە تەقسىملىنىشسىز يۈرۈش مۇمكىن

## ئىشلىتىش كۆرسىتىشى

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // بىرلىك ھەسسىس بايت تۈزىتىش ماساۋاتى (Myers بىت پاراللېل).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD ئومۇملىق ئالدى ۋە كەينى ئۇزۇنلۇقى.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 قاتار Unicode تۈزىتىش ماساۋاتى.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // PostgreSQL مەنىسىگە ماسلاشقان ھەسسىلەنگەن Levenshtein ماساۋاتى.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // مەنپىي ھەسسىس رەت قىلىنىدۇ.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## ئارائۇز چۈشەندۈرىشى

- `Cost`: مەنپىي ئەمەس ئېمەل ھەسسى تۈزۈلمىسى، `ins`، `del`، `sub` مەيدانلىرى ۋە `UNIT`، `new`، `try_new`، `is_unit` ئۆز ئىچىگە ئالىدۇ
- `Error`: خاتالىق تىزىملىكى، `NegativeCost`، `InputTooLong`، `Overflow` نى قاپلايدۇ، `Display` ۋە `core::error::Error` ئىجرا قىلىدۇ
- `edit_bytes`: بىرلىك ھەسسىس بايت بۆلەك تۈزىتىش ماساۋاتى (`alloc` ئالاھىدىلىكىنى ئېچىش كېرەك)
- `try_edit_bytes`، `try_edit_chars`، `try_edit_str`: خاتالىق قايتۇرالايدىغان بىرلىك ھەسسىس تۈزىتىش ماساۋاتى، تەقسىملىنىشسىز `no_std` قىلىشنى قوللايدۇ
- `try_distance_bytes`، `try_distance_chars`، `try_distance_str`: ھەر قانداق مەنپىي ئەمەس ھەسسىس ئاستىدىكى دەل ھەسسىلەنگەن تۈزىتىش ماساۋاتى
- `try_distance_bytes_less_equal`، `try_distance_chars_less_equal`، `try_distance_str_less_equal`: تەك كېسىش بىلەن ھەسسىلەنگەن تۈزىتىش ماساۋاتى، `min(distance, max_d + 1)` قايتۇرىدۇ
- `common_prefix_len`، `common_suffix_len`: ۋېكتور بۇيرۇق ئاساسىدا ئەڭ ئۇزۇن ئومۇملىق بايت ئالدى ۋە كەينى ئۇزۇنلۇقىنى ھېسابلايدۇ
