# phonetic_code

Тышкы бәйләнешләрсез `no_std` классик тавыш кодлау алгоритмнары китапханәсе; кагыйдәләр һәм чыгару тәртибе PostgreSQL `contrib/fuzzystrmatch` белән тулысынча туры килә, Soundex, бер кодылы Metaphone, Double Metaphone һәм Daitch-Mokotoff алты тавыш кодын үз эченә ала.

- [Үзенчәлекләр](#Үзенчәлекләр)
- [Куллану мисаллары](#Куллану мисаллары)
- [Интерфейс аңлатмасы](#Интерфейс аңлатмасы)

## Үзенчәлекләр

- Тышкы бәйләнешләр дә, `unsafe` коды да юк; `core` һәм `alloc` гына кирәк
- `soundex` дүрт байтлы код кайтара; ASCII хәрефләре булмаганда дүрт нуль байт кайтара, эшләү PostgreSQL белән бер үк
- `soundex_difference` ике Soundex кодының ничә бит урыны бер үк икәнен саный (`0..=4`)
- `metaphone` кереш һәм чыгару озынлыгының 255 байт чиген катгый тикшерә, хата очрагында `PhoneticErr` кайтара
- `double_metaphone` UTF-8 символлары буенча `Ç`/`ç` һәм `Ñ`/`ñ` символларын декодлый, латин булмаган беренче байтларның бәрелешүләрен бетерә һәм дүрт байтлы төп код белән ихтимал аерым альтернатив код кайтара
- `daitch_mokotoff` беренче байт буенча төркемләү кагыйдәсенә нигезләнеп киҫмәләр ясый һәм PostgreSQL агачында йөрү тәртибе буенча барлык алты тавыш кодын чыгара

## Куллану мисаллары

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Дүрт байтлы Soundex кодын һәм битләре буенча охшашлык дәрәҗәсен исәпләү.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Бер кодылы Metaphone исәпләү, шулай ук 255 байт чиген һәм нульдән аерым чыгару таләбен тикшерү.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Double Metaphone төп кодын, ихтимал альтернатив кодын һәм UTF-8 нормалаштыру нәтиҗәсен исәпләү.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // PostgreSQL тәртибе буенча алты Daitch-Mokotoff тавыш кодын чыгару.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Интерфейс аңлатмасы

- `soundex(input: &str) -> [u8; 4]`: дүрт байтлы Soundex кодын булдыра (ASCII хәрефләре булмаганда `[0; 4]` кайтара)
- `soundex_difference(left: &str, right: &str) -> u8`: ике Soundex кодының бер үк урындагы битләр санын исәпли (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: бер кодылы Metaphone булдыра, кереш һәм чыгару күләмен 255 байт белән чикли
- `double_metaphone(input: &str) -> (String, Option<String>)`: дүрт байтлы төп код белән ихтимал аерым альтернатив код булдыра
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: PostgreSQL тәртибе буенча барлык алты Daitch-Mokotoff тавыш кодын булдыра
- `PhoneticErr`: хата перечислениесе; `InputTooLong`, `OutputTooLong` һәм `ZeroOutputLen` вариантларын үз эченә ала, `Display` һәм `core::error::Error` интерфейсларын гамәлгә ашыра
