# phonetic_code

Класична бібліотека алгоритмів фонетичного кодування `no_std` без зовнішніх залежностей, повністю узгоджена за правилами та порядком виводу з PostgreSQL `contrib/fuzzystrmatch`; містить Soundex, одинарний Metaphone, подвійний Metaphone та шестизначний фонетичний код Daitch-Mokotoff.

- [Особливості](#особливості)
- [Приклади використання](#приклади_використання)
- [Опис інтерфейсів](#опис_інтерфейсів)

## Особливості

- Жодних зовнішніх залежностей і жодного коду `unsafe` — потрібні лише `core` та `alloc`
- `soundex` повертає чотирибайтове кодування; за відсутності літер ASCII повертає чотири нульові байти, що відповідає поведінці PostgreSQL
- `soundex_difference` обчислює кількість позицій, у яких два коди Soundex збігаються (`0..=4`)
- `metaphone` суворо перевіряє обмеження в 255 байтів для довжини вхідних даних і виводу, повертаючи помилку через `PhoneticErr`
- `double_metaphone` декодує `Ç`/`ç` і `Ñ`/`ñ` як символи UTF-8 та усуває зіткнення перших байтів нелатинських символів, повертаючи чотирибайтовий основний код і необов'язковий альтернативний код
- `daitch_mokotoff` розбиває дані за правилами групування за першим байтом і виводить усі шестизначні фонетичні коди в порядку обходу дерева PostgreSQL

## Приклади використання

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Обчислити чотирибайтове кодування Soundex і збіжність за позиціями.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Обчислити одинарний Metaphone та перевірити обмеження на 255 байтів і ненульовий вивід.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Обчислити основний код подвійного Metaphone, необов'язковий альтернативний код і результат нормалізації UTF-8.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Вивести шестизначні фонетичні коди Daitch-Mokotoff у порядку PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Опис інтерфейсів

- `soundex(input: &str) -> [u8; 4]`: генерує чотирибайтове кодування Soundex (за відсутності літер ASCII повертає `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`: обчислює кількість однакових позицій між двома кодами Soundex (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: генерує одинарний Metaphone з обмеженням довжини вхідних даних і виводу до 255 байтів
- `double_metaphone(input: &str) -> (String, Option<String>)`: генерує чотирибайтовий основний код і необов'язковий альтернативний код
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: генерує всі шестизначні фонетичні коди Daitch-Mokotoff у порядку PostgreSQL
- `PhoneticErr`: перелік помилок, що містить `InputTooLong`, `OutputTooLong` і `ZeroOutputLen`; реалізує `Display` та `core::error::Error`
