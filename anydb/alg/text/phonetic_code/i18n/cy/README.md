# phonetic_code

Llyfrgell algorithmau clasurol amgodio sain `no_std` heb ddibyniaethau allanol, sy'n cyd-fynd yn llwyr â rheolau a threfn allbwn `contrib/fuzzystrmatch` PostgreSQL, gan gynnwys Soundex, Metaphone unigol, Double Metaphone a chod sain chwe digid Daitch-Mokotoff.

- [Nodweddion](#nodweddion)
- [Enghreifftiau o ddefnydd](#enghreifftiau-o-ddefnydd)
- [Disgrifiad o'r rhyngwyneb](#disgrifiad-o'r-rhyngwyneb)

## Nodweddion

- Dim dibyniaethau allanol, dim cod `unsafe`; angymerir dim ond `core` a `alloc`
- Mae `soundex` yn dychwelyd cod pedair bait; pan nad oes llythrennau ASCII, mae'n dychwelyd pedair bait sero, yn unol â PostgreSQL
- Mae `soundex_difference` yn cyfrif nifer y safleoedd sy'n cyfateb rhwng dau god Soundex (`0..=4`)
- Mae `metaphone` yn gwirio'n daclus y terfyn 255 bait ar hyd fewnbwn ac allbwn, ac yn dychwelyd gwall drwy `PhoneticErr`
- Mae `double_metaphone` yn dadgodio `Ç`/`ç` a `Ñ`/`ñ` fel nodiadau UTF-8 ac yn dileu gwrthdrawiadau baid cyntaf an-Lladin, gan ddychwelyd prif god pedair bait a chodau amgen dewisol sy'n wahanol
- Mae `daitch_mokotoff` yn rhannu'n ôl rheolau clwstrio baid cyntaf ac yn cynhyrchu'r holl godau sain chwe digid yn nhrefn crwydro coeden PostgreSQL

## Enghreifftiau o ddefnydd

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Cyfrif cod Soundex pedair bait a'r debygrwydd safonol.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Cyfrif Metaphone unigol, a gwirio'r terfyn 255 bait a'r gofyniad allbwn an-sero.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Cyfrif prif god Double Metaphone, cod amgen dewisol, a'r effaith normalio UTF-8.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Cynhyrchu chwe chod sain Daitch-Mokotoff yn nhrefn PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Disgrifiad o'r rhyngwyneb

- `soundex(input: &str) -> [u8; 4]`：cynhyrchu cod Soundex pedair bait (pan nad oes llythrennau ASCII, dychwelyd `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`：cyfrif nifer y safleoedd cyfatebol rhwng dau god Soundex (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`：cynhyrchu Metaphone unigol, gyda threigladau ar fewnbwn ac allbwn heb fod yn fwy na 255 bait
- `double_metaphone(input: &str) -> (String, Option<String>)`：cynhyrchu prif god pedair bait a chodau amgen dewisol sy'n wahanol
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`：cynhyrchu'r holl godau sain chwe digid Daitch-Mokotoff yn nhrefn PostgreSQL
- `PhoneticErr`：enwm gwallau sy'n cynnwys `InputTooLong`, `OutputTooLong` a `ZeroOutputLen`, ac sy'n gweithredu `Display` a `core::error::Error`
