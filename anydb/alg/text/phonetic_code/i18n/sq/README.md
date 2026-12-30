# phonetic_code

Libër i algoritmeve të kodimit fonetik klasik `no_std` pa varësi të jashtme, me rregulla dhe renditje dalëse plotësisht të përputhura me `contrib/fuzzystrmatch` të PostgreSQL-së, duke përfshirë Soundex, Metaphone me një kod, Double Metaphone dhe kodet fonetike gjashtëshifrore Daitch-Mokotoff.

- [Veçoritë](#veçoritë)
- [Shembuj përdorimi](#shembuj-përdorimi)
- [Përshkrimi i ndërfaqes](#përshkrimi-i-interfaqes)

## Veçoritë

- Pa varësi të jashtme dhe pa kod `unsafe`, nevojiten vetëm `core` dhe `alloc`
- `soundex` kthen një kodim katërbaits; kur nuk ka shkronja ASCII, kthen katër baits zero, me sjellje në përputhje me PostgreSQL-n
- `soundex_difference` numëron pozicionet identike në bit mes dy kodimeve Soundex (`0..=4`)
- `metaphone` kontrollon rreptësisht kufirin prej 255 baits për gjatësinë e hyrjes dhe daljes, duke kthyer gabim përmes `PhoneticErr`
- `double_metaphone` dekodon `Ç`/`ç` dhe `Ñ`/`ñ` sipas shenjave UTF-8 dhe eliminon përplasjet e baits fillestare jolatine, duke kthyer një kod kryesor katërbaits dhe një kod alternativ opsional të ndryshëm
- `daitch_mokotoff` ndan hyrjen sipas rregullit të grupeve të baits fillestare dhe i jep të gjithë kodet fonetike gjashtëshifrore sipas rendit të traversimit të pemës të PostgreSQL-së

## Shembuj përdorimi

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Llogarit kodimin Soundex katërbaits dhe ngjashmërinë në nivel biti.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Llogarit Metaphone me një kod dhe kontrollon kufizimet prej 255 baits dhe daljen jzero.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Llogarit kodin kryesor të Double Metaphone, kodin alternativ opsional dhe efektin e normalizimit UTF-8.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Jep të gjithë kodet fonetike gjashtëshifrore Daitch-Mokotoff sipas rendit të PostgreSQL-së.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Përshkrimi i ndërfaqes

- `soundex(input: &str) -> [u8; 4]`: gjeneron një kodim Soundex katërbaits (kur nuk ka shkronja ASCII, kthen `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`: numëron pozicionet e njëjta mes dy kodimeve Soundex (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: gjeneron Metaphone me një kod, me kufizim 255 baits për hyrjen dhe daljen
- `double_metaphone(input: &str) -> (String, Option<String>)`: gjeneron një kod kryesor katërbaits dhe një kod alternativ opsional të ndryshëm
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: gjeneron të gjithë kodet fonetike gjashtëshifrore Daitch-Mokotoff sipas rendit të PostgreSQL-së
- `PhoneticErr`: enumerim gabimesh që përfshin `InputTooLong`, `OutputTooLong` dhe `ZeroOutputLen`, duke implementuar `Display` dhe `core::error::Error`
