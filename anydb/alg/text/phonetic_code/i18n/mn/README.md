# phonetic_code

Гадаад хамааралгүй `no_std` хэлбэрийн сонгодоо дууны кодчлолын алгоритмын сан бөгөөд дүрэм болон гаралтын дарааллаар PostgreSQL-ийн `contrib/fuzzystrmatch`-тай бүрэн нийцдэг; Soundex, нэг кодын Metaphone, Double Metaphone болон Daitch-Mokotoff-ийн зурхан байтын дууны кодыг агуулна.

- [Онцлог](#онцлог)
- [Хэрэглээний жишээ](#хэрэглээний-жишээ)
- [Интерфейсийн тайлбар](#интерфейсийн-тайлбар)

## Онцлог

- Гадаад хамааралгүй, `unsafe` кодгүй, зөвхөн `core` болон `alloc` шаардлагатай
- `soundex` нь дөрвөн байтын код буцаана; ASCII үсэг байхгүй бол дөрвөн тэг байт буцааж, үйлдэл нь PostgreSQL-тэй адил
- `soundex_difference` нь хоёр Soundex кодын битээр ижил байрлалын тоог тооцоолно (`0..=4`)
- `metaphone` нь оролт болон гаралтын уртын 255 байтын дээд хязгаарыг хатуу шалгаж, алдааг `PhoneticErr`-ээр буцаана
- `double_metaphone` нь UTF-8 тэмдэгтээр `Ç`/`ç` болон `Ñ`/`ñ`-ийг декодлан, латин бус эхний байтын мөргөлдөөнийг арилгаж, дөрвөн байтын үндсэн код болон сонгох боломжтой өөр хувилбарын кодыг буцаана
- `daitch_mokotoff` нь эхний байтаар бүлэглэх дүрмээр хэсэж, PostgreSQL-ийн мод аяллын дарааллаар бүх зурхан байтын дууны кодыг гаргана

## Хэрэглээний жишээ

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Дөрвөн байтын Soundex код болон битээр ижил төстөй байдлыг тооцоолно.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Нэг кодын Metaphone-ийг тооцоолж, 255 байт болон тэг бус гаралтын хязгаарыг шалгана.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Double Metaphone-ийн үндсэн код, сонгох боломжтой хувилбарын код болон UTF-8 стандартчилалтын үр нөлөөг тооцоолно.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // PostgreSQL-ийн дарааллаар зурхан байтын Daitch-Mokotoff дууны кодыг гаргана.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Интерфейсийн тайлбар

- `soundex(input: &str) -> [u8; 4]`：Дөрвөн байтын Soundex кодчилол үүсгэнэ (ASCII үсэг байхгүй үед `[0; 4]` буцаана)
- `soundex_difference(left: &str, right: &str) -> u8`：Хоёр Soundex кодчилолын ижил байрлалын тоог тооцоолно (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`：Нэг кодтой Metaphone үүсгэнэ, оролт болон гаралтыг 255 байтаас хэтрэхгүй байхаар хязгаарлана
- `double_metaphone(input: &str) -> (String, Option<String>)`：Дөрвөн байтын үндсэн код болон сонголтоор өөр нөөц кодыг үүсгэнэ
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`：PostgreSQL-ийн дарааллаар зургаан оронтой бүх Daitch-Mokotoff дууны кодыг үүсгэнэ
- `PhoneticErr`：Алдааны enum бөгөөд `InputTooLong`, `OutputTooLong`, `ZeroOutputLen`-ийг агуулж, `Display` болон `core::error::Error`-ийг хэрэгжүүлнэ
