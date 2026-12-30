# phonetic_code

Et klassisk talekodingsbibliotek for `no_std` uten eksterne avhengigheter, der reglene og utdaterekkefølgen er fullt kompatible med PostgreSQLs `contrib/fuzzystrmatch`. Omfatter Soundex, enkeltmetaphone, dobbeltmetaphone og Daitch-Mokotoffs seks-sifrede talekoder.

- [Funksjoner](#Funksjoner)
- [Bruksempeler](#Bruksempeler)
- [Grensesnittsdokumentasjon](#Grensesnittsdokumentasjon)

## Funksjoner

- Ingen eksterne avhengigheter, ingen `unsafe`-kode; krever bare `core` og `alloc`
- `soundex` returnerer en firebyttes kode; ved fravær av ASCII-bokstaver returneres fire nullbytes, i samsvar med PostgreSQL
- `soundex_difference` teller antall bitvis identiske posisjoner mellom to Soundex-koder (`0..=4`)
- `metaphone` validerer strengt at både inndata og utdata ikke overskrider grensen på 255 bytes, og returnerer feil via `PhoneticErr`
- `double_metaphone` avkoder `Ç`/`ç` og `Ñ`/`ñ` som UTF-8-tegn og eliminerer kollisjoner mellom ikke-latinske førstebyte, og returnerer en firebytthovedkode og en valgfri alternativ kode
- `daitch_mokotoff` deler inndata basert på grupperingsregler for førstebyte og returnerer alle seks-sifrede talekoder i PostgreSQLs tretraverseringsrekkefølge

## Bruksempeler

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Beregn en firebyttes Soundex-kode og bitvis likhet.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Beregn enkeltmetaphone og valider grensene på 255 bytes og ikke-null utdata.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Beregn hovedkoden og den valgfrie alternative koden for dobbeltmetaphone, samt effekten av UTF-8-normalisering.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Returner de seks-sifrede Daitch-Mokotoff-talekodene i PostgreSQLs rekkefølge.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Grensesnittsdokumentasjon

- `soundex(input: &str) -> [u8; 4]`: Genererer en firebyttes Soundex-kode (ved fravær av ASCII-bokstaver returneres `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`: Beregner antall identiske posisjoner mellom to Soundex-koder (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: Genererer enkeltmetaphone, med begrensning på at inndata og utdata ikke overskrider 255 bytes
- `double_metaphone(input: &str) -> (String, Option<String>)`: Genererer en firebytthovedkode og en valgfri alternativ kode
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: Genererer alle seks
- `PhoneticErr`: Feilenummerering som inkluderer `InputTooLong`, `OutputTooLong` og `ZeroOutputLen`, og som implementerer `Display` og `core::error::Error`
