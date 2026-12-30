# phonetic_code

Pirtûkxaneyeke klasîk a algorîtmayên kodkirina dengî ya `no_std` bêyî tu girêdayîbûnên derve; qaîde û rêza derxistinê bi PostgreSQL `contrib/fuzzystrmatch` re bi temamî li hev tên, û Soundex, Metaphone-a yekkodî, Double Metaphone û koda dengî ya şeşhincî ya Daitch-Mokotoff dihewîne.

- [Taybetmendî](#taybetmendî)
- [Mînakên bikaranînê](#mînakên-bikaranînê)
- [Ravekirina navgînên API-yê](#ravekirina-navgînên-api-yê)

## Taybetmendî

- Bêyî tu girêdayîbûnên derve û bêyî tu koda `unsafe`; tenê `core` û `alloc` pêwîst in
- `soundex` koda çar-byteyan vedigere; dema tu tîpên ASCII tune bin, çar byteyên sifir vedigere û tevgera wê bi PostgreSQL re yek e
- `soundex_difference` hejmara cihên bi heman bitan di navbera du kodên Soundex de hesab dike (`0..=4`)
- `metaphone` sînorê 255 byteyan ê têketin û derketinê bi tundî kontrol dike û bi rêya `PhoneticErr` xeletiyê vedigere
- `double_metaphone` karakterên UTF-8 ên `Ç`/`ç` û `Ñ`/`ñ` şîfre dike û pevçûnên byteyên pêşîn ên ne-Latînî radibe; koda sereke ya çar-byteyan û, heke hebe, koda alternatîf a cuda vedigere
- `daitch_mokotoff` li gorî qaîdeyên dabeşkirina li gorî byteyên pêşîn parçeyan çêdike û hemû kodên dengî yên şeşhincî li gorî rêza gerêdar a dara PostgreSQL derdixe

## Mînakên bikaranînê

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Koda Soundex-a çar-byteyan û nêzîkatiya bi heman bitan hesab bike.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Metaphone-a yekkodî hesab bike û sînorên 255 byteyan û derketina ne-sifir kontrol bike.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Koda sereke ya Double Metaphone, koda alternatîf a heke hebe û bandora standardkirina UTF-8 hesab bike.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Hemû kodên dengî yên şeşhincî yên Daitch-Mokotoff li gorî rêza PostgreSQL derxe.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Ravekirina navgînên API-yê

- `soundex(input: &str) -> [u8; 4]` koda Soundex-a çar-byteyan çêdike (dema tu tîpên ASCII tune bin, `[0; 4]` vedigere)
- `soundex_difference(left: &str, right: &str) -> u8` hejmara cihên wekhev di navbera du kodên Soundex de hesab dike (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>` Metaphone-a yekkodî çêdike û têketin û derketinê bi 255 byteyan sînordar dike
- `double_metaphone(input: &str) -> (String, Option<String>)` koda sereke ya çar-byteyan û, heke hebe, koda alternatîf a cuda çêdike
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: Li gorî rêza PostgreSQL, hemû kodên dengî yên şeş-cihî yên Daitch-Mokotoff çê bike
- `PhoneticErr`: Enumerasyona xeletiyan e ku `InputTooLong`, `OutputTooLong` û `ZeroOutputLen` dihewîne û `Display` û `core::error::Error` pêk tîne
