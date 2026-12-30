# phonetic_code

Библиотека классических алгоритмов фонетического кодирования для `no_std` без внешних зависимостей, полностью согласованная по правилам и порядку вывода с `contrib/fuzzystrmatch` в PostgreSQL. Включает Soundex, однокодовую Metaphone, Double Metaphone и шестизначный код Daitch-Mokotoff.

- [Особенности](#особенности)
- [Примеры использования](#примеры-использования)
- [Описание интерфейса](#описание-интерфейса)

## Особенности

- Ноль внешних зависимостей и нулевой `unsafe`-код; требуются только `core` и `alloc`
- `soundex` возвращает четырёхбайтовое кодирование; при отсутствии ASCII-букв возвращаются четыре нулевых байта, что соответствует поведению PostgreSQL
- `soundex_difference` подсчитывает количество совпадающих по битам позиций между двумя кодировками Soundex (`0..=4`)
- `metaphone` строго проверяет ограничение в 255 байт для входных данных и вывода и возвращает ошибку через `PhoneticErr`
- `double_metaphone` декодирует `Ç`/`ç` и `Ñ`/`ñ` как UTF-8-символы и устраняет коллизии начальных байтов, не являющихся латинскими, возвращая четырёхбайтовый основной код и необязательный отличающийся альтернативный код
- `daitch_mokotoff` разбивает строку на сегменты по правилу группировки по начальному байту и выводит все шестизначные фонетические коды в порядке обхода дерева, как в PostgreSQL

## Примеры использования

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Вычисление четырёхбайтового кодирования Soundex и степени совпадения по битам.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Вычисление однокодовой Metaphone с проверкой ограничений в 255 байт и ненулевого вывода.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Вычисление основного и необязательного альтернативного кодов Double Metaphone, а также эффекта нормализации UTF-8.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Вывод шестизначных фонетических кодов Daitch-Mokotoff в порядке PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Описание интерфейса

- `soundex(input: &str) -> [u8; 4]`: генерирует четырёхбайтовое кодирование Soundex (при отсутствии ASCII-букв возвращает `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`: подсчитывает количество совпадающих позиций между двумя кодировками Soundex (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: генерирует однокодовую Metaphone с ограничением входных данных и вывода 255 байтами
- `double_metaphone(input: &str) -> (String, Option<String>)`: генерирует четырёхбайтовый основной код и необязательный отличающийся альтернативный код
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: генерирует все шестизначные фонетические коды Daitch-Mokotoff в порядке PostgreSQL
- `PhoneticErr`: перечисление ошибок, включающее `InputTooLong`, `OutputTooLong` и `ZeroOutputLen`; реализует `Display` и `core::error::Error`
