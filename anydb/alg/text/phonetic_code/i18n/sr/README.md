# phonetic_code

Библиотека класичних алгоритама за фонетско кодирање без спољних зависности и са `no_std`, чија су правила и редослед излаза у потпуности усклађени са PostgreSQL `contrib/fuzzystrmatch`, а обухвата Soundex, Metaphone са једним кодом, Double Metaphone и шестоцифрени Daitch-Mokotoff фонетски код.

- [Карактеристике](#карактеристике)
- [Примери употребе](#примери_употребе)
- [Опис интерфејса](#опис_интерфејса)

## Карактеристике

- Без спољних зависности и без `unsafe` кода, захтева само `core` и `alloc`
- `soundex` враћа четворобајтни код; када нема ASCII слова, враћа четири нулте бајтове, у складу са понашањем PostgreSQL-а
- `soundex_difference` броји број битовски подударних позиција између два Soundex кода (`0..=4`)
- `metaphone` строго проверава да улаз и излаз не прелазе лимит од 255 бајтова и враћа грешку преко `PhoneticErr`
- `double_metaphone` декодира `Ç`/`ç` и `Ñ`/`ñ` као UTF-8 знакове и уклања сударе првих бајтова који нису латинични, враћајући четворобајтни главни код и опционално различите алтернативне кодове
- `daitch_mokotoff` врши сегментацију на основу правила разврставања по првом бајту и враћа свих шест Daitch-Mokotoff фонетских кодова у редоследу обиласка стабла PostgreSQL-а

## Примери употребе

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Израчунава четворобајтни Soundex код и степен битовске сличности.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Израчунава Metaphone са једним кодом и проверава ограничења од 255 бајтова и ненулти излаз.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Израчунава главни код Double Metaphone-а, опционалне алтернативне кодове и ефекат UTF-8 нормализације.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Враћа шест Daitch-Mokotoff фонетских кодова у PostgreSQL редоследу.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Опис интерфејса

- `soundex(input: &str) -> [u8; 4]`: генерише четворобајтни Soundex код (враћа `[0; 4]` када нема ASCII слова)
- `soundex_difference(left: &str, right: &str) -> u8`: израчунава број подударних позиција између два Soundex кода (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: генерише Metaphone са једним кодом, уз ограничење да улаз и излаз не прелазе 255 бајтова
- `double_metaphone(input: &str) -> (String, Option<String>)`: генерише четворобајтни главни код и опционално различите алтернативне кодове
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: генерише свих шест Daitch-Mokotoff фонетских кодова у PostgreSQL редоследу
- `PhoneticErr`: енумерација грешака која обухвата `InputTooLong`, `OutputTooLong` и `ZeroOutputLen`, а реализује `Display` и `core::error::Error`
