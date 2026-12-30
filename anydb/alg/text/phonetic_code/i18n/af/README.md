# phonetic_code

'n Klassieke stemkodeer-algoritmebibliotheek met `no_std` en geen eksterne afhanklikhede nie; reëls en uitvoervolgorde stem volledig ooreen met PostgreSQL se `contrib/fuzzystrmatch` en sluit Soundex, enkel Metaphone, Double Metaphone en sesstemige Daitch-Mokotoff-kodes in.

- [Eienskappe](#eienskappe)
- [Gebruikvoorbeelde](#gebruikvoorbeelde)
- [Koppelvlakbeskrywing](#koppelvlakbeskrywing)

## Eienskappe

- Geen eksterne afhanklikhede, geen `unsafe`-kode nie; vereis slegs `core` en `alloc`
- `soundex` gee 'n vier-obytkode terug; as daar geen ASCII-letters is, word vier nulobyte teruggee, met dieselfde gedrag as PostgreSQL
- `soundex_difference` tel die aantal posisies waarin twee Soundex-kodes bitsgewys ooreenstem (`0..=4`)
- `metaphone` valideer streng die 255-obytlimiet vir invoer- en uitvoerlengte en gee 'n fout via `PhoneticErr` terug
- `double_metaphone` ontsluit `Ç`/`ç` en `Ñ`/`ñ` as UTF-8-karakters en skakel botsings tussen nie-Latynse beginobyte uit; gee 'n vier-obythoofkode en 'n opsionele verskillende alternatiewe kode terug
- `daitch_mokotoff` sny volgens beginobyt-bakreëls en gee al ses stemkodes in PostgreSQL se boomdeurloopvolgorde uit

## Gebruikvoorbeelde

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Bereken 'n vier-obytkode vir Soundex en die bitsgewyse ooreenstemming.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Bereken enkel Metaphone en valideer die 255-obytlimiet en die nie-nul-uitvoerlimiet.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Bereken Double Metaphone se hoofkode, opsionele alternatiewe kode en UTF-8-normaliseringsuitwerking.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Gee ses Daitch-Mokotoff-stemkodes in PostgreSQL se volgorde uit.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Koppelvlakbeskrywing

- `soundex(input: &str) -> [u8; 4]`: genereer 'n vier-obytkode vir Soundex (gee `[0; 4]` terug as daar geen ASCII-letters is nie)
- `soundex_difference(left: &str, right: &str) -> u8`: bereken die aantal ooreenstemmende posisies in twee Soundex-kodes (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: genereer enkel Metaphone, met 'n limiet van 255 okte vir invoer en uitvoer
- `double_metaphone(input: &str) -> (String, Option<String>)`: genereer 'n vier-obythoofkode en 'n opsionele verskillende alternatiewe kode
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: genereer al ses Daitch-Mokotoff-stemkodes in PostgreSQL se volgorde
- `PhoneticErr`: 'n fout-enum wat `InputTooLong`, `OutputTooLong` en `ZeroOutputLen` insluit; implementeer `Display` en `core::error::Error`
