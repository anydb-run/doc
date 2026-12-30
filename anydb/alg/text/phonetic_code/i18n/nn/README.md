# phonetic_code

Klassisk bibliotek for fonetisk koding utan eksterne avhengnader og med `no_std`, der reglane og utdatasekvensen er fullt ut samsvarende med PostgreSQL `contrib/fuzzystrmatch`. Det omfattar Soundex, enkelt-Metaphone, Double Metaphone og den seksstavs fonetiske koden til Daitch-Mokotoff.

- [Funksjonar](#funksjonar)
- [Bruksempel](#bruksempel)
- [Grensesnittspesifikasjon](#grensesnittspesifikasjon)

## Funksjonar

- Ingen eksterne avhengnader og ingen `unsafe`-kode; krev berre `core` og `alloc`
- `soundex` returnerer ein firebyte-kode; ved manglande ASCII-bokstavar returnerer han fire nullbyte, med same åtferd som PostgreSQL
- `soundex_difference` tel kor mange posisjonar som er like mellom to Soundex-kodar (`0..=4`)
- `metaphone` validerer strengt at både inndata og utdata ikkje overstig grensa på 255 byte, og returnerer feil via `PhoneticErr`
- `double_metaphone` dekodar `Ç`/`ç` og `Ñ`/`ñ` som UTF-8-teikn og fjernar kollisjonar mellom ikkje-latinske førstebitar. Han returnerer ein firebyte-hovudkode og ein valfri alternativ kode
- `daitch_mokotoff` deler inndata inn etter reglar for førstebit-gruppering og returnerer alle dei seks fonetiske kodane i den same rekkjefølgja som PostgreSQL

## Bruksempel

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Rekn ut ein firebyte Soundex-kode og kor mange posisjonar som er like.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Rekn ut enkelt-Metaphone og valider grensene på 255 byte og ikkje-null utdata.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Rekn ut hovudkoden og den valfrie alternative koden til Double Metaphone, og sjå korleis UTF-8-normalisering verkar.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Returner dei seks Daitch-Mokotoff-kodane i PostgreSQL-rekkjefølgje.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Grensesnittspesifikasjon

- `soundex(input: &str) -> [u8; 4]`: Lagar ein firebyte Soundex-kode; ved manglande ASCII-bokstavar returnerer han `[0; 4]`
- `soundex_difference(left: &str, right: &str) -> u8`: Tel kor mange posisjonar som er like mellom to Soundex-kodar (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: Lagar enkelt-Metaphone, med ein grense på 255 byte for både inndata og utdata
- `double_metaphone(input: &str) -> (String, Option<String>)`: Lagar ein firebyte-hovudkode og ein valfri alternativ kode
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: Lagar alle dei seks Daitch-Mokotoff-kodane i PostgreSQL-rekkjefølgje
- `PhoneticErr`: Ei feilenummerering som omfattar `InputTooLong`, `OutputTooLong` og `ZeroOutputLen`, og som implementerer `Display` og `core::error::Error`
