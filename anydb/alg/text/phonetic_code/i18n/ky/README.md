# phonetic_code

Сырткы көз карандылыктары жок `no_std` классикалык фонетикалык коддоо алгоритмдеринин китепканасы; эрежелери жана чыгаруу тартиби PostgreSQL `contrib/fuzzystrmatch` менен толук шайкеш келет, Soundex, бир коддуу Metaphone, Double Metaphone жана Daitch-Mokotoffтун алты цифралуу фонетикалык кодун камтыйт.

- [Өзгөчөлүктөр](#өзгөчөлүктөр)
- [Колдонуу мисалдары](#колдонуу-мисалдары)
- [Интерфейстердин түшүндүрмөсү](#интерфейстердин-түшүндүрмөсү)

## Өзгөчөлүктөр

- Сырткы көз карандылыктары жана `unsafe` коду жок, болгону `core` менен `alloc` талап кылынат
- `soundex` төрт байттуу кодду кайтарат; ASCII тамгалары жок болсо төрт нөл байтты кайтарат, жүрүм-туруму PostgreSQL менен шайкеш
- `soundex_difference` эки Soundex кодунун биттик деңгээлде дал келген позицияларынын санын эсептейт (`0..=4`)
- `metaphone` киргизүүнүн жана чыгаруунун узундугу 255 байт чектен ашпайтыныын катуу текшерип, ката болсо `PhoneticErr` аркылуу кайтарат
- `double_metaphone` UTF-8 белгилери боюнча `Ç`/`ç` жана `Ñ`/`ñ` белгилерин чечмелеп, латынча эмес башкы байттардын кагылышуусун жоёт; төрт байттуу негизги кодду жана опциялуу башка альтернативдүү кодду кайтарат
- `daitch_mokotoff` башкы байттар боюнча топторго бөлүү эрежесине таянып массивти бөлүп чыгарат жана PostgreSQLдин даракты кыдыруу тартиби боюнча алты цифралуу фонетикалык коддун баарын чыгарат

## Колдонуу мисалдары

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Төрт байттуу Soundex кодун жана биттик окшоштукту эсептөө.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Бир коддуу Metaphoneду эсептеп, 255 байттык жана нөлдөн айырмалуу чыгаруу чектөөлөрүн текшерүү.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Double Metaphoneдун негизги кодун, опциялуу альтернативдүү кодун жана UTF
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // PostgreSQL тартиби боюнча алты белгилүү Daitch-Mokotoff фонетикалык коддорун чыгаруу.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Интерфейске түшүндүрмө

- `soundex(input: &str) -> [u8; 4]`: төрт байттуу Soundex кодун түзөт (ASCII тамгалары жок болсо, `[0; 4]` кайтарат)
- `soundex_difference(left: &str, right: &str) -> u8`: эки Soundex кодунун окшош позицияларынын санын эсептейт (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: киргизүү жана чыгаруу көлөмү 255 байттан ашпагандай чектелген жалпы Metaphone кодун түзөт
- `double_metaphone(input: &str) -> (String, Option<String>)`: төрт байттуу негизги кодду жана тандоого берилген башка альтернативдүү кодду түзөт
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: PostgreSQL тартиби боюнча алты белгилүү Daitch-Mokotoff фонетикалык коддорунун бардык вариантын түзөт
- `PhoneticErr`: ката enum, `InputTooLong`, `OutputTooLong` жана `ZeroOutputLen` варианттарын камтыйт, `Display` жана `core::error::Error` интерфейстерин ишке ашырат
