# phonetic_code

Сыртқы тәуелділіктері жоқ `no_std` классикалық дыбыстық кодтау алгоритмдері кітапханасы; ережелері мен шығарылым реті PostgreSQL `contrib/fuzzystrmatch` модуліне толық сәйкес келеді, Soundex, бірегей Metaphone, Double Metaphone және Daitch-Mokotoff алты таңбалы дыбыстық кодтарын қамтиды.

- [Ерекшеліктер](#Ерекшеліктер)
- [Қолдану мысалдары](#Қолдану мысалдары)
- [Интерфейстер сипаттамасы](#Интерфейстер сипаттамасы)

## Ерекшеліктер

- Сыртқы тәуелділіктері де, `unsafe` коды да жоқ; тек `core` мен `alloc` қажет
- `soundex` төрт байтты код қайтарады; ASCII әріптері болмаған жағдайда төрт нөл байт қайтарады, мінез-құлқы PostgreSQL-мен сәйкес
- `soundex_difference` екі Soundex кодының биттік тұрғыдан сәйкес келетін позициялар санын есептейді (`0..=4`)
- `metaphone` кіріс пен шығыс ұзындығының 255 байттық шегін қатаң тексереді және қателерді `PhoneticErr` арқылы қайтарады
- `double_metaphone` UTF-8 таңбалары бойынша `Ç`/`ç` және `Ñ`/`ñ` таңбаларын декодтап, латын емес бастапқы байттардың қақтығысуларын жою арқылы төрт байтты негізгі кодты және опциялық басқа балама кодты қайтарады
- `daitch_mokotoff` бастапқы байттар бойынша топтау ережелеріне сәйкес тізбекті бөліп, PostgreSQL-дің ағашты өту ретімен алты таңбалы дыбыстық кодтардың барлығын шығарады

## Қолдану мысалдары

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Төрт байтты Soundex кодын және биттік ұқсастық дәрежесін есептеу.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Бірегей Metaphone кодын есептеу және 255 байттық шек пен нөл емес шығыс талаптарын тексеру.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Double Metaphone негізгі кодын, опциялық балама кодын және UTF-8 нормализациясының әсерін есептеу.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // PostgreSQL ретімен алты таңбалы Daitch-Mokotoff дыбыстық кодтарын шығару.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Интерфейстер сипаттамасы

- `soundex(input: &str) -> [u8; 4]`：төрт байтты Soundex кодын жасайды (ASCII әріптері болмағанда `[0; 4]` қайтарады)
- `soundex_difference(left: &str, right: &str) -> u8`：екі Soundex кодының сәйкес келетін позициялар санын есептейді (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`：бірегей Metaphone кодын жасайды; кіріс пен шығыс көлемі 255 байттан аспауы керек
- `double_metaphone(input: &str) -> (String, Option<String>)`：төрт байтты негізгі кодты және опциялық басқа балама кодты жасайды
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`：PostgreSQL ретімен алты Daitch-Mokotoff дыбыстық кодтарды жасайды
- `PhoneticErr`：қателер enum-ы; `InputTooLong`, `OutputTooLong` және `ZeroOutputLen` нұсқаларын қамтиды, `Display` пен `core::error::Error` іске асырады
