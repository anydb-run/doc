# phonetic_code

Leabharlann chlasaiceach ar algartaim códaithe gutha `no_std` gan aon spleáchas seachtrach, a chomhchruinníonn na rialacha agus ord an aschuir go hiomlán le `contrib/fuzzystrmatch` PostgreSQL, agus a chuimsíonn Soundex, Metaphone aonchóide, Double Metaphone agus códanna gutha sé dhigiti Daitch-Mokotoff.

- [Gnéithe](#Gnéithe)
- [Samplaí Úsáide](#Samplaí-Úsáide)
- [Sonraíocht an Chomhéadain](#Sonraíocht-an-Chomhéadain)

## Gnéithe

- Gan aon spleáchas seachtrach, gan aon chód `unsafe`, agus ní gá ach `core` agus `alloc`
- Tugann `soundex` cód ceithre bhaité ar ais; nuair nach bhfuil litreacha ASCII ann, tugann sé ceithre bhaité nialasacha ar ais, ag oibriú ar an mbealach céanna le PostgreSQL
- Ríomhann `soundex_difference` líon na suíomhanna ina bhfuil na beidí céanna i gcodanna Soundex (`0..=4`)
- Seiceálann `metaphone` go docht teorainn 255 bhaité ar fhad an ionchair agus an aschair, agus tugann sé earráid ar ais trí `PhoneticErr`
- Déanann `double_metaphone` `Ç`/`ç` agus `Ñ`/`ñ` a dhíchódú de réir carachtar UTF-8 agus cuireann sé deireadh le h-idirbhuailtí beid tosaigh neamh-Laidineacha; tugann sé cód príomha ceithre bhaité agus cód roghnach eile ar ais
- Roinneann `daitch_mokotoff` an t-ionchar de réir rialacha buicéadaithe na mbeid tosaigh agus tugann sé gach cód gutha sé dhigiti ar ais de réir ord turais crainn PostgreSQL

## Samplaí Úsáide

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Cód Soundex ceithre bhaité agus leithéid chomhchuibhseachta beidí a ríomh.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Metaphone aonchóide a ríomh agus teorainneacha 255 bhaité agus aschair neamh-nialasach a sheiceáil.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Príomhchód Double Metaphone, cód roghnach eile agus éifeacht normalaithe UTF-8 a ríomh.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Códanna gutha sé dhigiti Daitch-Mokotoff a chur amach de réir ord PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Sonraíocht an Chomhéadain

- `soundex(input: &str) -> [u8; 4]`: Cód Soundex ceithre bhaité a ghiniúint (tugtar `[0; 4]` ar ais nuair nach bhfuil litreacha ASCII ann)
- `soundex_difference(left: &str, right: &str) -> u8`: Líon na suíomhanna céanna i gcodanna Soundex a ríomh (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: Metaphone aonchóide a ghiniúint, ag cur teorainn 255 bhaité i bhfeidhm ar an ionchar agus ar an aschar
- `double_metaphone(input: &str) -> (String, Option<String>)`: Cód príomha ceithre bhaité agus cód roghnach eile a ghiniúint
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: Gach cód gutha sé dhigiti Daitch-Mokotoff a ghiniúint de réir ord PostgreSQL
- `PhoneticErr`: Eilimint earráide ina bhfuil `InputTooLong`, `OutputTooLong` agus `ZeroOutputLen`, a chomhlíonann `Display` agus `core::error::Error`
