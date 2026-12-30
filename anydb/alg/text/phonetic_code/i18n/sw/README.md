# phonetic_code

Maktaba ya algoriti za kale za uainishaji sauti wa `no_std` isiyo na utegemezi wowote wa nje; kanuni na mpangilio wa matokeo yamealinganishwa kikamilifu na `contrib/fuzzystrmatch` ya PostgreSQL, ikiwa na Soundex, Metaphone ya msimbo mmoja, Double Metaphone na msimbo wa sauti wa herufi sita wa Daitch-Mokotoff.

- [Vipengele](#vipengele)
- [Mifano ya Matumizi](#mifano-ya-matumizi)
- [Maelezo ya Kiolesura](#maelezo-ya-kiolesura)

## Vipengele

- Haina utegemezi wowote wa nje wala msimbo wowote wa `unsafe`; inahitaji tu `core` na `alloc`
- `soundex` inarudisha msimbo wa baiti nne; iwapo herufi za ASCII hazipo, inarudisha baiti nne sifuri, tabia inalingana na PostgreSQL
- `soundex_difference` huhesabu idadi ya nafasi zinazolingana kwa biti kati ya misimbo miwili ya Soundex (`0..=4`)
- `metaphone` inakagua kwa ukali kizuizi cha baiti 255 cha urefu wa ingizo na matokeo, na kurudisha hitilafu kupitia `PhoneticErr`
- `double_metaphone` inatafsiri `Ç`/`ç` na `Ñ`/`ñ` kulingana na herufi za UTF-8 na kuondoa migongano ya baiti ya kwanza zisizo za Kilatini, inarudisha msimbo mkuu wa baiti nne pamoja na msimbo mbadala tofauti wa hiari
- `daitch_mokotoff` hugawanya ingizo kwa kanuni ya vikundi vya baiti ya kwanza na kutoa misimbo yote ya sauti ya herufi sita kwa mpangilio wa kutembea mti wa PostgreSQL

## Mifano ya Matumizi

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Hesabu msimbo wa Soundex wa baiti nne na kufanana kwa biti.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Hesabu Metaphone ya msimbo mmoja, huku ukikagua vikwazo vya baiti 255 na matokeo yasiyo sifuri.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Hesabu msimbo mkuu wa Double Metaphone, msimbo mbadala wa hiari, na athari ya usanifu wa UTF-8.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Toa misimbo ya sauti ya Daitch-Mokotoff ya herufi sita kwa mpangilio wa PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Maelezo ya Kiolesura

- `soundex(input: &str) -> [u8; 4]`: Huzalisha msimbo wa Soundex wa baiti nne (ikikosa herufi za ASCII, hurudisha `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`: Huhesabu idadi ya nafasi zinazolingana kati ya misimbo miwili ya Soundex (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: Huzalisha Metaphone ya msimbo mmoja, huku ikizuia ingizo na matokeo kuzidi baiti 255
- `double_metaphone(input: &str) -> (String, Option<String>)`: Huzalisha msimbo mkuu wa baiti nne pamoja na msimbo mbadala tofauti wa hiari
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: Huzalisha misimbo yote ya sauti ya Daitch-Mokotoff ya herufi sita kwa mpangilio wa PostgreSQL
- `PhoneticErr`: Orodha ya hitilafu inayojumuisha `InputTooLong`, `OutputTooLong` na `ZeroOutputLen`; inatekeleza `Display` na `core::error::Error`
