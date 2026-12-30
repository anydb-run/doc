# phonetic_code

Klasika algoritma biblioteko por fonetika kodado sen eksteraj dependecoj kaj kun `no_std`, kies reguloj kaj eliga ordo plene kongruas kun PostgreSQL `contrib/fuzzystrmatch`, inkluzive de Soundex, unukoda Metaphone, Double Metaphone kaj la seskoda fonetika kodo de Daitch-Mokotoff.

- [Karakterizaĵoj](#karakterizaĵoj)
- [Ekzemploj de uzo](#ekzemploj-de-uzo)
- [Interfaca priskribo](#interfaca-priskribo)

## Karakterizaĵoj

- Sen eksteraj dependecoj kaj sen `unsafe`-kodo; bezonas nur `core` kaj `alloc`
- `soundex` redonas kvarbajan kodon; sen ASCII-literoj ĝi redonas kvar nulojn, kun konduto identa al tiu de PostgreSQL
- `soundex_difference` kalkulas la nombron da bitoj, en kiuj du Soundex-kodoj kongruas (`0..=4`)
- `metaphone` strikte kontrolas la supran limon de 255 bajtoj por eniga kaj eliga longo, kaj raportas eraron per `PhoneticErr`
- `double_metaphone` malkodas `Ç`/`ç` kaj `Ñ`/`ñ` laŭ UTF-8-signoj, forigas koliziojn de ne-latinaj unuaj bajtoj, kaj redonas kvarbajan ĉefan kodon kaj opcian alternativan kodon
- `daitch_mokotoff` dividas la enigaĵon laŭ reguloj de grupigo per la unua bajto kaj, laŭ la arbo-travira ordo de PostgreSQL, eligas ĉiujn seskodojn

## Ekzemploj de uzo

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Kalkulu kvarbajan Soundex-kodon kaj la bitan similecon.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Kalkulu unukodan Metaphone kaj kontrolu la limojn de 255 bajtoj kaj nenula eligo.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Kalkulu la ĉefan kodon de Double Metaphone, opcian alternativan kodon kaj la efikon de UTF-8-normaligo.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Eligu la seskodon Daitch-Mokotoff laŭ la ordo de PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Interfaca priskribo

- `soundex(input: &str) -> [u8; 4]`: generu kvarbajan Soundex-kodon (sen ASCII-literoj ĝi redonas `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`: kalkulu la nombron da kongruaj pozicioj inter du Soundex-kodoj (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: generu unukodan Metaphone, kun limo de 255 bajtoj por enigo kaj eligo
- `double_metaphone(input: &str) -> (String, Option<String>)`: generu kvarbajan ĉefan kodon kaj opcian alternativan kodon
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: generu ĉiujn seskodojn Daitch-Mokotoff laŭ la ordo de PostgreSQL
- `PhoneticErr`: erara enumo, kiu enhavas `InputTooLong`, `OutputTooLong` kaj `ZeroOutputLen`, kaj efektivigas `Display` kaj `core::error::Error`
