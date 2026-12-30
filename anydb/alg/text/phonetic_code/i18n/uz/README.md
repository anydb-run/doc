# phonetic_code

Tashqi bog‘liqliksiz `no_std` klassik fonetik kodlash algoritmlari kutubxonasi; qoidalari va chiqish tartibi PostgreSQL `contrib/fuzzystrmatch` bilan to‘liq mos keladi. Soundex, yagona Metaphone, Double Metaphone hamda Daitch-Mokotoffning olti xonali fonetik kodlarini o‘z ichiga oladi.

- [Xususiyatlar](#xususiyatlar)
- [Foydalanish misollari](#foydalanish-misollari)
- [Interfeys tavsifi](#interfeys-tavsifi)

## Xususiyatlar

- Tashqi bog‘liqliksiz, `unsafe` kodsiz; faqat `core` va `alloc` talab etiladi
- `soundex` to‘rt baytli kodni qaytaradi; ASCII harflari bo‘lmasa, to‘rtta nol baytli natijani qaytaradi, xatti-harakat PostgreSQL bilan bir xil
- `soundex_difference` ikkita Soundex kodining bitma-bit mos pozitsiyalari sonini hisoblaydi (`0..=4`)
- `metaphone` kirish va chiqish uzunligining 255 baytlik chegarasini qat'iy tekshiradi, xatoni `PhoneticErr` orqali qaytaradi
- `double_metaphone` UTF-8 belgilariga ko‘ra `Ç`/`ç` va `Ñ`/`ñ` ni dekodlaydi hamda lotin alifbosiga mansub bo‘lmagan bosh baytlarning to‘qnashuvini bartaraf etadi; to‘rt baytli asosiy kod va ixtiyoriy farqli muqobil kodni qaytaradi
- `daitch_mokotoff` bosh bayt bo‘yicha guruhlarga ajratish qoidasiga asoslanib kirishni bo‘laklaydi va PostgreSQL daraxt bo‘ylab ketish tartibiga ko‘ra barcha olti xonali fonetik kodlarni chiqaradi

## Foydalanish misollari

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // To‘rt baytli Soundex kodini va bitma-bit o‘xshashlik darajasini hisoblash.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Yagona Metaphone kodini hisoblash hamda 255 baytlik va noldan farqli chiqish chegaralarini tekshirish.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Double Metaphone asosiy kodini, ixtiyoriy muqobil kodini va UTF-8 normalizatsiya natijasini hisoblash.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // PostgreSQL tartibiga ko‘ra olti xonali Daitch-Mokotoff fonetik kodlarini chiqarish.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Interfeys tavsifi

- `soundex(input: &str) -> [u8; 4]`: to‘rt baytli Soundex kodini hosil qiladi (ASCII harflari bo‘lmasa, `[0; 4]` ni qaytaradi)
- `soundex_difference(left: &str, right: &str) -> u8`: ikkita Soundex kodining mos pozitsiyalari sonini hisoblaydi (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: yagona Metaphone kodini hosil qiladi; kirish va chiqish hajmi 255 baytdan oshmasligi kerak
- `double_metaphone(input: &str) -> (String, Option<String>)`: to‘rt baytli asosiy kod va ixtiyoriy farqli muqobil kodni hosil qiladi
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: PostgreSQL tartibiga ko‘ra barcha olti xonali Daitch-Mokotoff fonetik kodlarini hosil qiladi
- `PhoneticErr`: xatolar enumeratori; `InputTooLong`, `OutputTooLong` va `ZeroOutputLen` variantlarini o‘z ichiga oladi hamda `Display` va `core::error::Error` ni amalga oshiradi
