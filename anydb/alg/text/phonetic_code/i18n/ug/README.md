# phonetic_code

ھېچقانداق سىرتقى باغلىنىشسىز `no_std` كلاسسىك ئاۋاز كودلاش ئالگورىزىمى كۇتۇپخانىسى؛ قائىدە ۋە چىقىش تەرتىپى PostgreSQL `contrib/fuzzystrmatch` بىلەن تولۇق ماسلاشتۇرۇلغان، Soundex، يەككە كود Metaphone، Double Metaphone ۋە Daitch-Mokotoff ئالتە ئاۋاز كودىنى ئۆز ئىچىگە ئالىدۇ.

- [ئالاھىدىلىكلەر](#ئالاھىدىلىكلەر)
- [ئىشلىتىش مىسالى](#ئىشلىتىش مىسالى)
- [ئارايۈز چۈشەندۈرۈشى](#ئارايۈز چۈشەندۈرۈشى)

## ئالاھىدىلىكلەر

- ھېچقانداق سىرتقى باغلىنىش، ھېچقانداق `unsafe` كودسىز، پەقەت `core` بىلەن `alloc` كۇتۇپخانىلىرىغا ئېھتىياجلىق
- `soundex` تۆت بايتلىق كود قايتۇرىدۇ؛ ASCII ھەرپى بولمىسا تۆت نۆل بايت قايتۇرىدۇ، ھەرىكىتى PostgreSQL بىلەن بىردەك
- `soundex_difference` ئىككى Soundex كودىنىڭ بىت بويىچە ئوخشاش ئورۇن سانىنى ھېسابلايدۇ (`0..=4`)
- `metaphone` كىرگۈزۈلمە ۋە چىقىش ئۇزۇنلۇقىنىڭ 255 بايتلىق يۇقىرى چەكلىمىسىنى قاتتىق تەكشۈرىدۇ، خاتالىقنى `PhoneticErr` ئارقىلىق قايتۇرىدۇ
- `double_metaphone` UTF-8 ھەرپ بويىچە `Ç`/`ç` ۋە `Ñ`/`ñ` نى دېكودلاپ، لاتىن بولمىغان بىرىنچى بايت توقۇنۇشىنى بۇزىدۇ؛ تۆت بايتلىق ئاساسىي كود ۋە تاللاشلىق پەرقلىق يەككە كود قايتۇرىدۇ
- `daitch_mokotoff` بىرىنچى بايت بويىچە گۇرۇپپىلاش قائىدىسىگە ئاساسەن پارچىلاپ، PostgreSQL نىڭ دەرەك يۈرۈش تەرتىپى بويىچە بارلىق ئالتە ئاۋاز كودىنى چىقىرىدۇ

## ئىشلىتىش مىسالى

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // تۆت بايتلىق Soundex كودى ۋە بىت بويىچە ئوخشاشلىق دەرىجىسىنى ھېسابلاش.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // يەككە كود Metaphone نى ھېسابلاپ، 255 بايت ۋە نۆل بول
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Double Metaphone نىڭ ئاساسىي كودى، تاللاشلىق زاپاس كود ۋە UTF-8 نورماللاشتۇرۇش ئۈنۈمىنى ھېسابلايدۇ.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("ھەيا"), (String::new(), None));

  // PostgreSQL تەرتىپى بويىچە ئالتە خانىلىق Daitch-Mokotoff ئاۋاز كودىنى چىقىرىدۇ.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## ئارايۈز چۈشەندۈرۈشى

- `soundex(input: &str) -> [u8; 4]`：تۆت بايتلىق Soundex كودىنى ھاسىل قىلىدۇ (ASCII ھەرپ بولمىسا `[0; 4]` قايتۇرىدۇ)
- `soundex_difference(left: &str, right: &str) -> u8`：ئىككى Soundex كودىنىڭ ئوخشاش ئورۇن سانىنى ھېسابلايدۇ (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`：بىر كودلۇق Metaphone نى ھاسىل قىلىدۇ، كىرگۈزۈش ۋە چىقىرىش 255 بايتتىن ئېشىپ كەتمەسلىكى كېرەك
- `double_metaphone(input: &str) -> (String, Option<String>)`：تۆت بايتلىق ئاساسىي كود ۋە تاللاشلىق ئوخشىمىغان زاپاس كودنى ھاسىل قىلىدۇ
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`：PostgreSQL تەرتىپى بويىچە بارلىق ئالتە خانىلىق Daitch-Mokotoff ئاۋاز كودىنى ھاسىل قىلىدۇ
- `PhoneticErr`：خاتالىق ئېنۇمېراتسىيەسى، `InputTooLong`، `OutputTooLong` ۋە `ZeroOutputLen` نى ئۆز ئىچىگە ئالىدۇ، `Display` ۋە `core::error::Error` نى ئەمەلگە ئاشۇرىدۇ
