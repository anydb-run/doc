# phonetic_code

Ett klassiskt ljudkodningsbibliotek för `no_std` utan externa beroenden, vars regler och utdataordning är helt anpassade efter Postgres `contrib/fuzzystrmatch`. Innefattar Soundex, enkel Metaphone, Double Metaphone samt Daitch-Mokotoffs sexsiffriga ljudkoder.

- [Funktioner](#funktioner)
- [Användningsexempel](#användningsexempel)
- [Gränssnittsbeskrivning](#gränssnittsbeskrivning)

## Funktioner

- Inga externa beroenden, ingen `unsafe`-kod; endast `core` och `alloc` krävs
- `soundex` returnerar en fyra bytes kodning; om inga ASCII-bokstäver finns returneras fyra nollbytes, i enlighet med Postgres beteende
- `soundex_difference` räknar antalet positioner där två Soundex-kodningar är identiska bit för bit (`0..=4`)
- `metaphone` validerar strikt att både indata och utdata inte överskrider gränsen på 255 bytes och returnerar ett fel via `PhoneticErr`
- `double_metaphone` avkodar `Ç`/`ç` och `Ñ`/`ñ` som UTF-8-tecken och eliminerar kollisioner mellan icke-latinska första bytes; returnerar en fyra bytes huvudkod samt en valfri annorlunda alternativ kod
- `daitch_mokotoff` delar upp indata enligt bucketingsregler för första byte och returnerar alla sexsiffriga ljudkoder i den ordning Postgres använder vid trädgenomgång

## Användningsexempel

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Beräkna en fyra bytes Soundex-kodning samt bitvis likhet.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Beräkna enkel Metaphone och validera begränsningarna på 255 bytes samt kravet på icke-noll utdata.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Beräkna Double Metaphones huvudkod, valfri alternativ kod samt effekten av UTF-8-normalisering.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Returnera de sexsiffriga Daitch-Mokotoff-ljudkoderna i Postgres ordning.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Gränssnittsbeskrivning

- `soundex(input: &str) -> [u8; 4]`: Genererar en fyra bytes Soundex-kodning (returnerar `[0; 4]` om inga ASCII-bokstäver finns)
- `soundex_difference(left: &str, right: &str) -> u8`: Beräknar antalet identiska positioner mellan två Soundex-kodningar (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: Genererar enkel Metaphone med begränsning att varken indata eller utdata får överstiga 255 bytes
- `double_metaphone(input: &str) -> (String, Option<String>)`: Genererar en fyra bytes huvudkod samt en valfri annorlunda alternativ kod
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: Genererar alla sexsiffriga Daitch-Mokotoff-ljudkoder i Postgres ordning
- `PhoneticErr`: En feluppräkning som innehåller `InputTooLong`, `OutputTooLong` och `ZeroOutputLen` och implementerar `Display` samt `core::error::Error`
