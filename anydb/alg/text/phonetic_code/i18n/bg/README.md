# phonetic_code

Библиотека за класически алгоритми за фонетично кодиране с `no_std` и нулеви външни зависимости, с пълно съответствие на правилата и реда на изхода с PostgreSQL `contrib/fuzzystrmatch`. Включва Soundex, еднокодов Metaphone, Double Metaphone и шестцифрен код Daitch-Mokotoff.

- [Функционалности](#функционалности)
- [Примери за използване](#примери-за-използване)
- [Описания на интерфейса](#описания-на-интерфейса)

## Функционалности

- Нулеви външни зависимости, нулев `unsafe` код, изисква се само `core` и `alloc`
- `soundex` връща четирибайтов код; при липса на ASCII букви връща четири нулев байта, поведението е същото като в PostgreSQL
- `soundex_difference` преброява съвпадащите по-бит позиции между два Soundex кода (`0..=4`)
- `metaphone` строго валидира лимита от 255 байта за дължината на входа и изхода, връща грешка чрез `PhoneticErr`
- `double_metaphone` декодира `Ç`/`ç` и `Ñ`/`ñ` като UTF-8 символи и елиминира сблъсъци на първи байт за не-латиници, връща четирибайтов основен код и опционална различна алтернатива
- `daitch_mokotoff` нарязва по правило за групиране по първи байт и изчислява всички шестцифрови фонетични кодове по реда на обхождане на дървото в PostgreSQL

## Примери за използване

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Изчисляване на четирибайтов Soundex код и по-битово сходство.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Изчисляване на еднокодов Metaphone, с валидация на лимита от 255 байта и ограниченията за ненулев изход.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Изчисляване на основен код, опционална алтернатива и ефект на UTF-8 нормализация за Double Metaphone.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Изход на всички шестцифрови Daitch-Mokotoff фонетични кодове по реда на PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Описания на интерфейса

- `soundex(input: &str) -> [u8; 4]`: Генерира четирибайтов Soundex код (връща `[0; 4]` при липса на ASCII букви)
- `soundex_difference(left: &str, right: &str) -> u8`: Брой на съвпадащите позиции между два Soundex кода (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: Генерира еднокодов Metaphone, ограничавайки вход и изход до 255 байта
- `double_metaphone(input: &str) -> (String, Option<String>)`: Генерира четирибайтов основен код и опционална различна алтернатива
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: Генерира всички шестцифрови Daitch-Mokotoff фонетични кодове по реда на PostgreSQL
- `PhoneticErr`: Енамация за грешки, съдържаща `InputTooLong`, `OutputTooLong` и `ZeroOutputLen`, имплементира `Display` и `core::error::Error`
