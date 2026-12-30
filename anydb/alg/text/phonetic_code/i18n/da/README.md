# phonetic_code

Et klassisk stemmekodningsalgoritmebibliotek i `no_std` uden eksterne afhængigheder, fuldt aligneret med PostgreSQL `contrib/fuzzystrmatch` med hensyn til regler og outputrækkefølge; omfatter Soundex, enkelt Metaphone, Double Metaphone og Daitch-Mokotoff-seksstjernede stemmekoder

- [Funktioner](#funktioner)
- [Brugseksempler](#brugseksempler)
- [Grænsefladebeskrivelse](#grænsefladebeskrivelse)

## Funktioner

- Ingen eksterne afhængigheder, ingen `unsafe`-kode; kræver kun `core` og `alloc`
- `soundex` returnerer en firebytes kodning; uden ASCII-bogstaver returneres fire nulbytter, adfærd som PostgreSQL
- `soundex_difference` tæller antallet af bitpositioner, hvor to Soundex-kodninger er identiske (`0..=4`)
- `metaphone` validerer strengt, at input og output overholder grænsen på 255 bytes; fejl returneres via `PhoneticErr`
- `double_metaphone` afkoder `Ç`/`ç` og `Ñ`/`ñ` som UTF-8-tegn og eliminerer kollisioner mellem ikke-latinske førstebytter; returnerer en firebytes hovedkode og en valgfri alternativ kode
- `daitch_mokotoff` opdeles efter førstebytternes bucket-regler og returnerer alle seks stemmekoder i PostgresQLs trætrækrækkefølge

## Brugseksempler

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Beregn firebytes Soundex-kodning og bitvis lighed.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Beregn enkelt Metaphone og valider 255-bytes-grænsen samt ikke-nul-output-begrænsningen.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Beregn Double Metaphone-hovedkode, valgfri alternativ kode og UTF-8-normaliseringseffekt.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Returner alle seks Daitch-Mokotoff-stemmekoder i PostgresQL-rækkefølge.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Grænsefladebeskrivelse

- `soundex(input: &str) -> [u8; 4]`: Genererer en firebytes Soundex-kodning (uden ASCII-bogstaver returneres `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`: Beregner antallet af identiske positioner mellem to Soundex-kodninger (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: Genererer enkelt Metaphone med input og output begrænset til 255 bytes
- `double_metaphone(input: &str) -> (String, Option<String>)`: Genererer en firebytes hovedkode og en valgfri alternativ kode
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: Genererer alle seks Daitch-Mokotoff-stemmekoder i PostgresQL-rækkefølge
- `PhoneticErr`: Fejl-enum, der omfatter `InputTooLong`, `OutputTooLong` og `ZeroOutputLen`, og implementerer `Display` samt `core::error::Error`
