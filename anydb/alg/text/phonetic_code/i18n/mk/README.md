# phonetic_code

Библиотека за класични алгоритми за фонетско кодирање без надворешни зависимости и со `no_std`, чија правила и редослед на излезот целосно се усогласени со PostgreSQL `contrib/fuzzystrmatch`, вклучувајќи Soundex, еднокоден Metaphone, Double Metaphone и шестоцифрени фонетски кодови на Daitch-Mokotoff.

- [Карактеристики](#特性)
- [Примери за употреба](#使用示例)
- [Опис на интерфејсот](#接口说明)

## Карактеристики

- Без надворешни зависимости, без `unsafe` код, потребни се само `core` и `alloc`
- `soundex` враќа четирибајтен код; кога нема ASCII букви, враќа четири нулти бајти, со однесување усогласено со PostgreSQL
- `soundex_difference` го пресметува бројот на битовски еднакви позиции меѓу два Soundex кода (`0..=4`)
- `metaphone` строго ја проверува горната граница од 255 бајти за должината на влезот и излезот и враќа грешка преку `PhoneticErr`
- `double_metaphone` ги декодира `Ç`/`ç` и `Ñ`/`ñ` според UTF-8 знаци и ги отстранува судирите на не-латински први бајти, враќајќи четирибајтен главен код и опционален различен алтернативен код
- `daitch_mokotoff` ги пресекува податоците според правилата за групирање по првиот бајт и ги изведува сите шестоцифрени фонетски кодови според редоследот на обиколување на дрвото во PostgreSQL

## Примери за употреба

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Пресметајте четирибајтен Soundex код и битовска сличност.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Пресметајте еднокоден Metaphone и проверете ги ограничувањата од 255 бајти и ненултиот излез.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Пресметајте го главниот код на Double Metaphone, опционалниот алтернативен код и ефектот на UTF-8 нормализација.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Вратете ги шестоцифрените фонетски кодови на Daitch-Mokotoff според редоследот на PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Опис на интерфејсот

- `soundex(input: &str) -> [u8; 4]`: генерира четирибајтен Soundex код (враќа `[0; 4]` кога нема ASCII букви)
- `soundex_difference(left: &str, right: &str) -> u8`: пресметува го бројот на еднакви позиции меѓу два Soundex кода (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: генерира еднокоден Metaphone, со ограничување влезот и излезот да не надминат 255 бајти
- `double_metaphone(input: &str) -> (String, Option<String>)`: генерира четирибајтен главен код и опционален различен алтернативен код
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: генерира ги сите шестоцифрени Daitch-Mokotoff фонетски кодови според редоследот на PostgreSQL
- `PhoneticErr`: енам за грешки, вклучувајќи `InputTooLong`, `OutputTooLong` и `ZeroOutputLen`, имплементира `Display` и `core::error::Error`
