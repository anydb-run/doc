# phonetic_code

Biblioteka klasycznych algorytmów kodowania fonetycznego `no_std` bez zewnętrznych zależności; reguły i kolejność wyjścia w pełni zgodne z PostgreSQL `contrib/fuzzystrmatch`, zawierająca Soundex, pojedynczy Metaphone, Double Metaphone oraz sześciocyfrowe kody Daitch-Mokotoff.

- [Cechy](#cechy)
- [Przykłady użycia](#przykłady-użycia)
- [Opis interfejsu](#opis-interfejsu)

## Cechy

- Bez zewnętrznych zależności, bez kodu `unsafe`, wymagane tylko `core` i `alloc`
- `soundex` zwraca czterobajtowy kod; brak liter ASCII zwraca cztery bajty zerowe, zachowanie zgodne z PostgreSQL
- `soundex_difference` liczy identyczne pozycje w dwóch kodach Soundex (`0..=4`)
- `metaphone` rygorystycznie sprawdza górny limit 255 bajtów dla wejścia i wyjścia, zwracając błąd przez `PhoneticErr`
- `double_metaphone` dekoduje `Ç`/`ç` oraz `Ñ`/`ñ` wg znaków UTF-8 i eliminuje kolizje pierwszych bajtów niełacińskich, zwracając czterobajtowy kod główny i opcjonalny kod alternatywny
- `daitch_mokotoff` tnie wg reguł grupowania pierwszego bajtu i wypisuje wszystkie sześciocyfrowe kody fonetyczne w kolejności przechodzenia po drzewie PostgreSQL

## Przykłady użycia

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Oblicza czterobajtowy kod Soundex i podobieństwo pozycyjne.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Oblicza pojedynczy Metaphone i sprawdza limit 255 bajtów oraz wymaganie niezerowej długości wyjścia.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Oblicza kod główny Double Metaphone, opcjonalny kod alternatywny oraz efekt normalizacji UTF-8.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Wypisuje sześciocyfrowe kody Daitch-Mokotoff w kolejności PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Opis interfejsu

- `soundex(input: &str) -> [u8; 4]`: generuje czterobajtowy kod Soundex (brak liter ASCII zwraca `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`: liczy identyczne pozycje w dwóch kodach Soundex (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: generuje pojedynczy Metaphone, ograniczając wejście i wyjście do 255 bajtów
- `double_metaphone(input: &str) -> (String, Option<String>)`: generuje czterobajtowy kod główny i opcjonalny kod alternatywny
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: generuje wszystkie sześciocyfrowe kody Daitch-Mokotoff w kolejności PostgreSQL
- `PhoneticErr`: wyliczenie błędów zawierające `InputTooLong`, `OutputTooLong` i `ZeroOutputLen`, implementuje `Display` i `core::error::Error`
