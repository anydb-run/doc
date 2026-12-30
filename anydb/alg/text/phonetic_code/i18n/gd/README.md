# phonetic_code

Leabharlann algorithmean còdachaidh gutha chlasaigeach `no_std` gun eisimeileachdan taobh a-muigh, a tha gu tur co-sheirmichte a thaobh riaghailtean agus òrdugh nan toraidhean ri `contrib/fuzzystrmatch` ann am PostgreSQL, agus a' gabhail a-steach Soundex, Metaphone aon-chòd, Double Metaphone agus còdan gutha sia-shoidhneach Daitch-Mokotoff.

- [Feartan](#feartan)
- [Eisimpleirean cleachdaidh](#eisimpleirean-cleachdaidh)
- [Mìneachadh nan eadar-aghaidhean](#mìneachadh-nan-eadar-aghaidhean)

## Feartan

- Gun eisimeileachdan taobh a-muigh, gun chòd `unsafe`, dìreach `core` agus `alloc` a dhìth
- Tha `soundex` a' tilleadh còd ceithir-bhaidse; nuair nach eil litrichean ASCII ann, tilleadh ceithir bhaidsean neoni, le giùlan co-ionann ri PostgreSQL
- Tha `soundex_difference` a' tomhas àireamh nan suimean far a bheil dà chòd Soundex co-ionann (`0..=4`)
- Tha `metaphone` a' dearbhadh gu teann crìoch 255 bhaidse air fad an t-susbaint agus an toradh, agus a' tilleadh mearachd tro `PhoneticErr`
- Tha `double_metaphone` a' de-chòdachadh `Ç`/`ç` agus `Ñ`/`ñ` mar charactaran UTF-8 agus a' cur às do bhualaidhean nam bhaidsean toiseach neo-Laidinn, agus a' tilleadh prìomh chòd ceithir-bhaidseach còmhla ri còd roghnach eadar-dhealaichte
- Tha `daitch_mokotoff` a' roinneadh a rèir riaghailtean buidseachaidh a' bhaidse tùsail agus a' toirt a-mach na còdan gutha sia-shoidhneach uile ann an òrdugh turais-craoibhe PostgreSQL

## Eisimpleirean cleachdaidh

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Tomhais còd Soundex ceithir-bhaidseach agus coltachd shuidh-ri-shuidhe.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Tomhais Metaphone aon-chòd, agus dearbh gun tèid crìochan 255 bhaidse agus toradh neo-neoni a chumail.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Tomhais prìomh chòd Double Metaphone, còd roghnach eadar-dhealaichte, agus buaidh àbhaisteachaidh UTF-8.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Toir a-mach còdan gutha sia-shoidhneach Daitch-Mokotoff ann an òrdugh PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Mìneachadh nan eadar-aghaidhean

- `soundex(input: &str) -> [u8; 4]`: Cruthaich còd Soundex ceithir-bhaidseach (tillear `[0; 4]` nuair nach eil litrichean ASCII ann)
- `soundex_difference(left: &str, right: &str) -> u8`: Tomhais àireamh nan suimean far a bheil dà chòd Soundex co-ionann (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: Cruthaich Metaphone aon-chòd, le crìoch 255 bhaidse air an t-susbaint agus air an toradh
- `double_metaphone(input: &str) -> (String, Option<String>)`: Cruthaich prìomh chòd ceithir-bhaidseach còmhla ri còd roghnach eadar-dhealaichte
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: Cruthaich na còdan gutha sia-shoidhneach Daitch-Mokotoff uile ann an òrdugh PostgreSQL
- `PhoneticErr`: Enum mearachd a tha a' gabhail a-steach `InputTooLong`, `OutputTooLong` agus `ZeroOutputLen`, agus a tha a' coileanadh `Display` agus `core::error::Error`
