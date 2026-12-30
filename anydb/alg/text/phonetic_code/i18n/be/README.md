# phonetic_code

Бібліятэка класічных алгарытмаў фанетычнага кадавання без знешніх залежнасцяў і з `no_std`, цалкам узгодненая па правілах і парадку выхаду з PostgreSQL `contrib/fuzzystrmatch`; уключае Soundex, аднакалёвую Metaphone, Double Metaphone і шасцізнакныя фанетычныя коды Daitch-Mokotoff.

- [Асаблівасці](#асаблівасці)
- [Прыклады выкарыстання](#прыклады-выкарыстання)
- [Апісанне інтэрфейсаў](#апісанне-інтэрфейсаў)

## Асаблівасці

- Без знешніх залежнасцяў, без кода `unsafe`; патрэбныя толькі `core` і `alloc`
- `soundex` вяртае чатырыбайтавы код; калі ўвод не ўтрымлівае літар ASCII, вяртаюцца чатыры нулявыя байты, паводзіны супадаюць з PostgreSQL
- `soundex_difference` падлічвае колькасць пазіцый, у якіх два коды Soundex супадаюць па бітах (`0..=4`)
- `metaphone` строга працуе з абмежаваннем у 255 байтаў для даўжыні ўводу і выхаду і вяртае памылку праз `PhoneticErr`
- `double_metaphone` дэкодуе `Ç`/`ç` і `Ñ`/`ñ` як UTF-8-симвалы і ліквідуе сутыкненні не-лацінскіх першых байтаў, вяртае чатырыбайтавы асноўны код і апцыянальны адрозны запасны код
- `daitch_mokotoff` раскраяе ўвод паводле правілаў групоўкі па першым байце і выводзіць усе шасцізнакныя фанетычныя коды ў парадку абыходу дрэва PostgreSQL

## Прыклады выкарыстання

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Вылічыць чатырыбайтавы код Soundex і ступень супадзення па бітах.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Вылічыць аднакалёвую Metaphone і праверыць абмежаванні ў 255 байтаў і ненулявы выхад.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Вылічыць асноўны код Double Metaphone, апцыянальны запасны код і эфект UTF-8-нармалізацыі.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Вывесці шасцізнакныя фанетычныя коды Daitch-Mokotoff у парадку PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Апісанне інтэрфейсаў

- `soundex(input: &str) -> [u8; 4]`: стварае чатырыбайтавы код Soundex (калі ўвод не ўтрымлівае літар ASCII, вяртае `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`: вылічвае колькасць пазіцый, у якіх два коды Soundex супадаюць (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: стварае аднакалёвую Metaphone з абмежаваннем даўжыні ўводу і выхаду 255 байтамі
- `double_metaphone(input: &str) -> (String, Option<String>)`: стварае чатырыбайтавы асноўны код і апцыянальны адрозны запасны код
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: стварае ўсе шасцізнакныя фанетычныя коды Daitch-Mokotoff у парадку PostgreSQL
- `PhoneticErr`: пералік памылак, які ўключае `InputTooLong`, `OutputTooLong` і `ZeroOutputLen`; рэалізуе `Display` і `core::error::Error`
