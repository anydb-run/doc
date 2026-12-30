# phonetic_code

Knjižnica klasičnih algoritmov za govorno kodiranje `no_std` brez zunanjih odvisnosti; pravila in zaporedje izhodov sta v celoti usklajena s PostgreSQL `contrib/fuzzystrmatch`. Vključuje Soundex, enojni Metaphone, Double Metaphone in šestmestni govorni kod Daitch-Mokotoff.

- [Značilnosti](#značilnosti)
- [Primer uporabe](#primer-uporabe)
- [Pojasnilo vmesnika](#pojasnilo-vmesnika)

## Značilnosti

- Brez zunanjih odvisnosti in brez kode `unsafe`; potrebni sta le `core` in `alloc`.
- `soundex` vrne štiribajtno kodo; če ni nobene črke ASCII, vrne štiri ničelne bajte – obnaša se enako kot PostgreSQL.
- `soundex_difference` izračuna število položajev, ki se ujemajo med dvema kodama Soundex (`0..=4`).
- `metaphone` strogo preveri zgornjo mejo 255 bajtov tako za vhod kot za izhod; napake vrne prek `PhoneticErr`.
- `double_metaphone` dekodira `Ç`/`ç` in `Ñ`/`ñ` kot znake UTF-8 ter odprava trke prvega bajta, ki ni latinski; vrne štiribajtno glavno kodo in neobvezno drugo alternativno kodo.
- `daitch_mokotoff` razdeli vhod v sklope na podlagi pravil prvega bajta in v zaporedju prehoda po drevesu, kakršnega uporablja PostgreSQL, izpiše vse šestmestne govorne kode.

## Primer uporabe

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Izračunaj štiribajtno kodo Soundex in podobnost po položajih.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Izračunaj enojni Metaphone ter preveri omejitev 255 bajtov in zahtevo po neničelnem izhodu.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Izračunaj glavno kodo Double Metaphone, neobvezno drugo alternativno kodo in učinek normalizacije UTF-8.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // V zaporedju, kakršnega uporablja PostgreSQL, izpiši šestmestne govorne kode Daitch-Mokotoff.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Pojasnilo vmesnika

- `soundex(input: &str) -> [u8; 4]`: ustvari štiribajtno kodo Soundex (če ni nobene črke ASCII, vrne `[0; 4]`).
- `soundex_difference(left: &str, right: &str) -> u8`: izračuna število enakih položajev med dvema kodama Soundex (`0..=4`).
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: ustvari enojni Metaphone, pri čemer sta vhod in izhod omejena na največ 255 bajtov.
- `double_metaphone(input: &str) -> (String, Option<String>)`: ustvari štiribajtno glavno kodo in neobvezno drugo alternativno kodo.
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: v zaporedju, kakršnega uporablja PostgreSQL, ustvari vse šestmestne govorne kode Daitch-Mokotoff.
- `PhoneticErr`: tip za napake, ki vsebuje `InputTooLong`, `OutputTooLong` in `ZeroOutputLen`; implementira `Display` in `core::error::Error`.
