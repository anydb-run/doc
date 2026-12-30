# myers_dist

`no_std` ကို ထောက်ပံ့သော Myers bit-parallel edit distance နှင့် Ukkonen banded weighted Levenshtein distance library ဖြစ်ပြီး၊ [fearless_simd](https://crates.io/crates/fearless_simd) ပေါ်အခြေခံသော shared prefix/suffix stripping ကို အတွင်းပို

ယူနစ်တန်ဖိုးအခြေအနေတွင် Myers ဘစ်-ပြိုင်လမ်းကြောင်းကို အသုံးပြုပြီး၊ အနုတ်မဟုတ်သော ကိုယ်ပိုင်သတ်မှတ်ထားသည့် အလေးချိန်နှင့် အဆုံးအဖြတ်တန်ဖိုးအခြေအနေတွင် Ukkonen အချိုးမညီသော strip ဒိုင်းနမစ်ပရိုဂရမ်မင်းကို အသုံးပြုသည်။ အဓိပ္ပာယ်သည် PostgreSQL `levenshtein` နှင့် `levenshtein_less_equal` တို့နှင့် ကိုက်ညီသည်။

## စွမ်းဆောင်ရည်တိုင်းတာမှု

တိုင်းတာမှုပတ်ဝန်းကျင်သည် Apple M2 Max ဖြစ်ပြီး `bench` ကိန်းရွယ်ဖိုင် (လင့်ခ်အပြည့်အစုံဖွင့်ထားသည့်အခါ အကောင်းဆုံးဖြစ်အောင်ပြုလုပ်ထား) ဖြင့် တိုက်ရိုက်တိုင်းတာခဲ့ကာ လမ်းကြောင်းအားလုံး၏ fingerprint များ ကိုက်ညီကြောင်း အတည်ပြုထားသည်။

- ASCII အလျား 16: Myers 63.12 ns၊ scalar ဒိုင်းနမစ်ပရိုဂရမ်မင်း 250.68 ns (3.97 ဆ လျင်မြန်)
- ASCII အလျား 64: Myers 277.41 ns၊ scalar ဒိုင်းနမစ်ပရိုဂရမ်မင်း 3581.13 ns (12.91 ဆ လျင်မြန်)
- ASCII အလျား 128: Myers 857.79 ns၊ scalar ဒိုင်းနမစ်ပရိုဂရမ်မင်း 18604.90 ns (21.69 ဆ လျင်မြန်)
- ASCII အလျား 255: Myers 2176.60 ns၊ scalar ဒိုင်းနမစ်ပရိုဂရမ်မင်း 69448.55 ns (31.91 ဆ လျင်မြန်)
- Unicode အလျား 16: ခရိုင်းအစိတ်အပိုင်းခွဲ 80.02 ns၊ စာတန်း 122.71 ns၊ scalar ဒိုင်းနမစ်ပရိုဂရမ်မင်း 337.07 ns (4.21 ဆ လျင်မြန်)
- Unicode အလျား 64: ခရိုင်းအစိတ်အပိုင်းခွဲ 369.12 ns၊ စာတန်း 650.58 ns၊ scalar ဒိုင်းနမစ်ပရိုဂရမ်မင်း 4393.22 ns (11.90 ဆ လျင်မြန်)
- Unicode အလျား 128: ခရိုင်းအစိတ်အပိုင်းခွဲ 1620.96 ns၊ စာတန်း 1163.87 ns၊ scalar ဒိုင်းနမစ်ပရိုဂရမ်မင်း 18795.30 ns (11.60 ဆ လျင်မြန်)
- Unicode အလျား 255: ခရိုင်းအစိတ်အပိုင်းခွဲ 3309.11 ns၊ စာတန်း 4949.59 ns၊ scalar ဒိုင်းနမစ်ပရိုဂရမ်မင်း 72872.69 ns (22.02 ဆ လျင်မြန်)
- မျှဝေထားသော ရှေ့ပိုင်း 256 ဘိုက် (အနေအထား 240 တွင် မကိုက်ညီ): vector လမ်းကြောင်း 6.69 ns၊ scalar လမ်းကြောင်း 95.93 ns (14.33 ဆ လျင်မြန်)

## လုပ်ဆောင်ချက်များ

- မျှဝေထားသော ရှေ့ပိုင်းနှင့် နောက်ပိုင်းတို့ကို SIMD ဖြင့် ဦးစွာခွဲထုတ်ပြီး UTF-8 စာတန်းများကို ခရိုင်းအကန့်အသတ်အတိုင်း စုစည်းကာ core တွက်ချက်မှုအလျားကို လျှော့ချသည်
- ယူနစ်တန်ဖိုးတွင် Myers ဘစ်-ပြိုင်အယ်လ်ဂိုရီသမ်ကို အသုံးပြုသည်: အတိုအင်ပုတ်များအတွက် single-word လမ်းကြောင်း၊ အလယ်အလတ်အင်ပုတ်များအတွက် stack ပေါ်ရှိ multi-word block လမ်းကြောင်း၊ အလွန်ရှည်လျားသော အင်ပုတ်များအတွက် `alloc` ဖွင့်ထားပါက heap allocation သို့ ပြန်ဆုတ်သည်
- အနုတ်မဟုတ်သော insert၊ delete နှင့် replace အလေးချိန်များအပြင် threshold truncation ကို ထောက်ပံ့ပြီး၊ တကယ့် diagonal offset အရ bandwidth ကို ကန့်သတ်ကာ zero-cost နှင့် asymmetric weight များကို မှန်ကန်စွာ ကိုင်တွယ်သည်
- လုံခြုံသော Rust အကောင်အထည်ဖော်မှုဖြစ်ပြီး `unsafe` သုံးစွဲမှုမရှိ၊ `alloc` ကို ပိတ်ထားသည့်အခါတွင်ပင် stack capacity အတွင်း allocation မရှိဘဲ လည်ပတ်နိုင်သည်

## အသုံးပြုပုံပြသချက်

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // ယူနစ်တန်ဖိုး byte edit distance (Myers ဘစ်-ပြိုင်)။
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD မျှဝေထားသော ရှေ့ပိုင်းနှင့် နောက်ပိုင်းအလျား။
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 စာတန်း Unicode edit distance။
  let d_uni = try_edit_str("တရုတ်စမ်းသပ်ရှေ့ပိုင်း_ဂျာ-ယီ-ဘိန်_နောက်ပိုင်း", "တရုတ်စမ်းသပ်ရှေ့ပိုင်း_ဂျာ-တင်း-ဘိန်-ယူ_နောက်ပိုင်း").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // PostgreSQL အဓိပ္ပာယ်နှင့် ကိုက်ညီသော weighted Levenshtein distance။
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // အနုတ်အလေးချိန်များကို ငြင်းပယ်သည်။
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## interface ရှင်းလင်းချက်

- `Cost`: အနုတ်မဟုတ်သော operation weight struct ဖြစ်ပြီး `ins`၊ `del`၊ `sub` fields နှင့် `UNIT`၊ `new`၊ `try_new`၊ `is_unit` တို့ ပါဝင်သည်
- `Error`: error enum ဖြစ်ပြီး `NegativeCost`၊ `InputTooLong`၊ `Overflow` တို့ ပါဝင်ကာ `Display` နှင့် `core::error::Error` ကို အကောင်အထည်ဖော်ထားသည်
- `edit_bytes`: ယူနစ်တန်ဖိုး byte slice edit distance (alloc feature ဖွင့်ရန်လိုသည်)
- `try_edit_bytes`၊ `try_edit_chars`၊ `try_edit_str`: error ပြန်ပေးနိုင်သော ယူနစ်တန်ဖိုး edit distance များဖြစ်ပြီး allocation မရှိသော `no_std` ခေါ်ဆိုမှုများကို ထောက်ပံ့သည်
- `try_distance_bytes`၊ `try_distance_chars`၊ `try_distance_str`: မည်သည့်အနုတ်မဟုတ်သော weight များအောက်တွင်မဆို တိကျသော weighted edit distance များ
- `try_distance_bytes_less_equal`၊ `try_distance_chars_less_equal`၊ `try_distance_str_less_equal`: threshold truncation ပါဝင်သော weighted edit distance များဖြစ်ပြီး `min(distance, max_d + 1)` ကို ပြန်ပေးသည်
- `common_prefix_len`၊ `common_suffix_len`: vector instruction များဖြင့် တွက်ချက်သော အရှည်ဆုံးမျှဝေထားသော byte prefix နှင့် suffix အလျားများ
