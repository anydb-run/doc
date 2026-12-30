# myers_dist

`no_std` کو سپورٹ کرنے والی Myers بِٹ-پیرلل ایڈیٹنگ ڈسٹنس اور Ukkonen بینڈڈ ویٹڈ Levenshtein ڈسٹنس لائبریری، جس میں [fearless_simd](https://crates.io/crates/fearless_simd) پر مبنی مشترکہ پیشرو/لاحقہ سٹرپنگ انضمام ہے۔

یکساں لاگت کے مواقع پر Myers بِٹ-پیرلل راستہ استعمال ہوتا ہے، جبکہ غیر منفی حسبِ ضرورت وزن اور حدِ قطع کے مواقع پر Ukkonen غیر متناظر بینڈڈ ڈائنامک پروگرامنگ راستہ اختیار کیا جاتا ہے؛ معنویت PostgreSQL کے `levenshtein` اور `levenshtein_less_equal` کے مطابق ہے۔

## کارکردگی کا جائزہ

جائزے کا ماحول Apple M2 Max ہے؛ `bench` کنفیگریشن فائل (مکمل لنکنگ فعال ہونے پر آپٹیمائزیشن کے ساتھ) سے حقیقی پیمائش کی گئی ہے اور تمام راستوں کی تصدیقی فنگر پرنٹس مطابقت رکھتے ہیں۔

- ASCII لمبائی 16: Myers 63.12 ns، اسکیلر ڈائنامک پروگرامنگ 250.68 ns (3.97 گنا تیزی)
- ASCII لمبائی 64: Myers 277.41 ns، اسکیلر ڈائنامک پروگرامنگ 3581.13 ns (12.91 گنا تیزی)
- ASCII لمبائی 128: Myers 857.79 ns، اسکیلر ڈائنامک پروگرامنگ 18604.90 ns (21.69 گنا تیزی)
- ASCII لمبائی 255: Myers 2176.60 ns، اسکیلر ڈائنامک پروگرامنگ 69448.55 ns (31.91 گنا تیزی)
- Unicode لمبائی 16: کریکٹر سلائس 80.02 ns، اسٹرنگ 122.71 ns، اسکیلر ڈائنامک پروگرامنگ 337.07 ns (4.21 گنا تیزی)
- Unicode لمبائی 64: کریکٹر سلائس 369.12 ns، اسٹرنگ 650.58 ns، اسکیلر ڈائنامک پروگرامنگ 4393.22 ns (11.90 گنا تیزی)
- Unicode لمبائی 128: کریکٹر سلائس 1620.96 ns، اسٹرنگ 1163.87 ns، اسکیلر ڈائنامک پروگرامنگ 18795.30 ns (11.60 گنا تیزی)
- Unicode لمبائی 255: کریکٹر سلائس 3309.11 ns، اسٹرنگ 4949.59 ns، اسکیلر ڈائنامک پروگرامنگ 72872.69 ns (22.02 گنا تیزی)
- مشترکہ پیشرو 256 بائٹس (موقع 240 پر عدمِ مطابقت): ویکٹر راستہ 6.69 ns، اسکیلر راستہ 95.93 ns (14.33 گنا تیزی)

## خصوصیات

- مشترکہ پیشرو اور لاحقے پہلے SIMD کے ذریعے سٹرپ کیے جاتے ہیں، اور UTF-8 اسٹرنگز کو کریکٹر حدود تک ہم آہنگ کرکے مرکزی حسابی لمبائی کم کی جاتی ہے
- یکساں لاگت کے لیے Myers بِٹ-پیرلل الگورتھم استعمال ہوتا ہے: مختصر ان پٹ پر سنگل-ورڈ راستہ، درمیانی ان پٹ پر اسٹیک پر ملٹی-ورڈ بلاکس، اور انتہائی طویل ان پٹ پر `alloc` فعال ہونے پر ہیپ اِلوکیشن پر واپسی
- کسی بھی غیر منفی درجِ داخل، حذف اور تبدیلی کے وزن اور حدِ قطع کو سپورٹ کرتا ہے؛ حقیقی قطری انحراف کے مطابق بینڈویڈتھ کو محدود کرتا ہے، اور صفر لاگت و غیر متناظر وزنوں کو درست طریقے سے سنبھالتا ہے
- خالص محفوظ Rust نفاذ، صفر `unsafe`؛ `alloc` غیر فعال ہونے پر بھی اسٹیک کی گنجائش کے اندر بغیر اِلوکیشن کے چل سکتا ہے

## استعمال کی نمائندگی

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // یکساں لاگت بائٹ ایڈیٹنگ ڈسٹنس (Myers بِٹ-پیرلل)۔
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD مشترکہ پیشرو و لاحقے کی لمبائی۔
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 اسٹرنگ کی Unicode ایڈیٹنگ ڈسٹنس۔
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // PostgreSQL معنویت سے ہم آہنگ ویٹڈ Levenshtein ڈسٹنس۔
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // منفی وزن مسترد۔
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## انٹرفیس کی وضاحت

- `Cost`: غیر منفی آپریشن وزنوں کا اسٹرکچر، جس میں `ins`، `del`، `sub` فیلڈز اور `UNIT`، `new`، `try_new`، `is_unit` شامل ہیں
- `Error`: ایرر ایونم، جس میں `NegativeCost`، `InputTooLong`، `Overflow` شامل ہیں؛ `Display` اور `core::error::Error` کو نافذ کرتا ہے
- `edit_bytes`: یکساں لاگت بائٹ سلائس ایڈیٹنگ ڈسٹنس (`alloc` خاصیت فعال کرنا ضروری ہے)
- `try_edit_bytes`، `try_edit_chars`، `try_edit_str`: ایرر لوٹانے والے یکساں لاگت ایڈیٹنگ ڈسٹنس؛ بغیر اِلوکیشن `no_std` کالز کو سپورٹ کرتے ہیں
- `try_distance_bytes`، `try_distance_chars`، `try_distance_str`: کسی بھی غیر منفی وزن کے تحت دقیق ویٹڈ ایڈیٹنگ ڈسٹنس
- `try_distance_bytes_less_equal`، `try_distance_chars_less_equal`، `try_distance_str_less_equal`: حدِ قطع کے ساتھ ویٹڈ ایڈیٹنگ ڈسٹنس، جو `min(distance, max_d + 1)` لوٹاتا ہے
- `common_prefix_len`، `common_suffix_len`: ویکٹر انسٹرکشنز کی بنیاد پر طویل ترین مشترکہ بائٹ پیشرو و لاحقے کی لمبائی کا حساب
