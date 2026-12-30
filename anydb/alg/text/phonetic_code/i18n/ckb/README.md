# phonetic_code

کتێبخانەیەکی کلاسیکی ئەلگۆریتمی کۆدکردنی دەنگی `no_std` بێ وابەستەییەکی دەرەکی، یاساکان و ڕیزبەندیی دەرچوون بە تەواوی لەگەڵ `contrib/fuzzystrmatch`ـی PostgreSQL هاوتاین؛ Soundex، Metaphoneی تاکەکۆد، Double Metaphone و کۆدی شەش-ڕەقەمی دەنگیی Daitch-Mokotoff لەخۆدەگرێت.

- [تایبەتمەندییەکان](#تایبەتمەندییەکان)
- [نموونەی بەکارهێنان](#نموونەی-بەکارهێنان)
- [ڕوونکردنەوەی ڕووکارەکان](#ڕوونکردنەوەی-ڕووکارەکان)

## تایبەتمەندییەکان

- بێ وابەستەییەکی دەرەکی، بێ کۆدی `unsafe`، تەنها `core` و `alloc` پێویستن
- `soundex` کۆدی چوار-بایتی دەگەڕێنێتەوە؛ کاتێک هیچ پیتی ASCII تێدا نییە، چوار بایتی سفر دەگەڕێنێتەوە، هەڵسوکەوتەکەی وەک PostgreSQLـە
- `soundex_difference` ژمارەی شوێنەکانی هاوێنی دوو کۆدی Soundex بە شێوەی بیت هەژمار دەکات (`0..=4`)
- `metaphone` سنووری 255 بایتی بۆ درێژیی هاتوو و دەرچوو بە توندی پشکنین دەکات، هەڵەکە بە `PhoneticErr` دەگەڕێنێتەوە
- `double_metaphone` بە UTF-8 کاراکتەرەکانی `Ç`/`ç` و `Ñ`/`ñ` دەکۆدبێتەوە و کۆڵلاژدی بایتی سەرەتایی نەلاتینی هەڵدەکات، کۆدی سەرەکیی چوار-بایتی و هەندێک کۆدی جێگرەوەی جیاواز دەگەڕێنێتەوە
- `daitch_mokotoff` بە یاسای دابەشکردن بە بایتی سەرەتایی پارچەکان دەشکێنێت و بە ڕیزبەندیی گەڕان بە دار PostgreSQL هەموو کۆدە شەش-ڕەقەمیەکانی دەنگی دەردەخات

## نموونەی بەکارهێنان

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // کۆدی چوار-بایتیی Soundex و هاوتایییە بە بیت هەژمار بکە.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Metaphoneی تاکەکۆد هەژمار بکە و سنووری 255 بایت و دەرچوونی ناسفر پشکنین بکە.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // کۆدی سەرەکیی Double Metaphone، کۆدی جێگرەوەی هەڵبژێردراو و کاریگەریی ڕێکخستنی UTF-8 هەژمار بکە.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("سڵاو"), (String::new(), None));

  // بە ڕیزبەندیی PostgreSQL کۆدە شەش-ڕەقەمیەکانی دەنگیی Daitch-Mokotoff دەردەخە.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## ڕوونکردنەوەی ڕووکارەکان

- `soundex(input: &str) -> [u8; 4]` کۆدی چوار-بایتیی Soundex دروست دەکات (کاتێک هیچ پیتی ASCII تێدا نییە، `[0; 4]` دەگەڕێنێتەوە)
- `soundex_difference(left: &str, right: &str) -> u8` ژمارەی شوێنەکانی هاوێنی دوو کۆدی Soundex هەژمار دەکات (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>` Metaphoneی تاکەکۆد دروست دەکات، هاتوو و دەرچوو نابێت لە 255 بایت زیاتر بن
- `double_metaphone(input: &str) -> (String, Option<String>)` کۆدی سەرەکیی چوار-بایتی و هەندێک کۆدی جێگرەوەی جیاواز دروست دەکات
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>` بە ڕیزبەندیی PostgreSQL هەموو کۆدە شەش-ڕەقەمیەکانی دەنگیی Daitch-Mokotoff دروست دەکات
- `PhoneticErr` هەڵبژاردەی هەڵەیە کە `InputTooLong`، `OutputTooLong` و `ZeroOutputLen` لەخۆدەگرێت و `Display` و `core::error::Error` جێبەجێ دەکات
