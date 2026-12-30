# phonetic_code

Klassísk talgreiningaralgoritmalista án ytri háðlegra, `no_std`, sem er að fullu samræmd PostgreSQL `contrib/fuzzystrmatch` hvað varðar reglur og úttaksrað, og inniheldur Soundex, einfaldan Metaphone, Double Metaphone og sex stafa Daitch-Mokotoff-talgreiningarkóða.

- [Eiginleikar](#eiginleikar)
- [Notkunardæmi](#notkunardæmi)
- [Viðmótslýsing](#viðmótslýsing)

## Eiginleikar

- Engin ytri háðleikur, engin `unsafe`-kóða; aðeins `core` og `alloc` þarf.
- `soundex` skilar fjögurra baita kóða; ef engir ASCII-bókstafir eru skila fjórum núllbaitum, í samræmi við hegðun PostgreSQL.
- `soundex_difference` telur hversu mörg stöður tvö Soundex-kóða eru eins bita fyrir bita (`0..=4`).
- `metaphone` sannreynir stranglega að inntaks- og úttakslengd séu innan hámarksmálsins 255 baita og skilar villu með `PhoneticErr`.
- `double_metaphone` afkóðar `Ç`/`ç` og `Ñ`/`ñ` sem UTF-8-tákn og leysir úr árekstrum fyrsta baita sem ekki eru latneskir; skilar fjögurra baita aðalkóða og valfrjálsan ólíkan varakóða.
- `daitch_mokotoff` skiptir inntakinu í hluta samkvæmt reglum um flokkun eftir fyrsta baita og skilar öllum sex stafa talgreiningarkóðunum í þeirri röð sem PostgreSQL notar við trjávafningu.

## Notkunardæmi

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Reikna fjögurra baita Soundex-kóða og bita-hliðstæðleika.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Reikna einfaldan Metaphone og sannreyna takmarkið 255 baita og að úttak sé ekki núll.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Reikna aðalkóða Double Metaphone, valfrjálsan varakóða og áhrif UTF-8-stöðlunar.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Skila öllum sex stafa Daitch-Mokotoff-talgreiningarkóðum í PostgreSQL-röð.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Viðmótslýsing

- `soundex(input: &str) -> [u8; 4]`: skapar fjögurra baita Soundex-kóða (skilar `[0; 4]` ef engir ASCII-bókstafir eru).
- `soundex_difference(left: &str, right: &str) -> u8`: telur hversu mörg stöður tvö Soundex-kóða eru eins (`0..=4`).
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: skapar einfaldan Metaphone og takmarkar inntak og úttak við 255 baita.
- `double_metaphone(input: &str) -> (String, Option<String>)`: skapar fjögurra baita aðalkóða og valfrjálsan ólíkan varakóða.
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: skapar alla sex stafa Daitch-Mokotoff-talgreiningarkóðana í PostgreSQL-röð.
- `PhoneticErr`: Villuupptal, sem inniheldur `InputTooLong`, `OutputTooLong` og `ZeroOutputLen`, og útfærir `Display` og `core::error::Error`
