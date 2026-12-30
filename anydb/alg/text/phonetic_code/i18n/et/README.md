# phonetic_code

`no_std` klassikaline häälikukodeerimisalgoritmi teek ilma väliste sõltuvusteta, mille reeglid ja väljundi järjestus vastavad täielikult PostgreSQL'i `contrib/fuzzystrmatch`-ile; sisaldab Soundexi, ühe koodiga Metaphone'i, Double Metaphone'i ja Daitch-Mokotoffi kuuekohalisi häälikukoodi

- [Omadused](#omadused)
- [Kasutusnäited](#kasutusnäited)
- [Liidesed](#liidesed)

## Omadused

- Ilma väliste sõltuvusteta, null `unsafe`-koodi; vajalikud on ainult `core` ja `alloc`
- `soundex` tagastab nelja baidi pikkusega koodi; ASCII tähtede puudumisel tagastab neli nullbaidi, käitumine on PostgreSQL'iga kooskõlas
- `soundex_difference` loendab kahe Soundex-koodi bititi ühtivate positsioonide arvu (`0..=4`)
- `metaphone` kontrollib rangelt sisendi ja väljundi 255-baidist pikkuspiiri ning tagastab vea `PhoneticErr` kaudu
- `double_metaphone` dekodeerib UTF-8 märgid `Ç`/`ç` ja `Ñ`/`ñ` ning kõrvaldab mitte-laadina algavate baitide kokkupõrked, tagastades nelja baidi pikkusega põhikoodi ja valikulise erineva alternatiivkoodi
- `daitch_mokotoff` lõikab andmed esimese baidi järgi rühmitatud vahemikeks ja väljastab PostgreSQL'i puu läbimise järjekorras kõik kuuekohalised häälikukoodid

## Kasutusnäited

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Arvuta nelja baidi pikkune Soundex-kood ja bititi sarnasus.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Arvuta ühe koodiga Metaphone ning kontrolli 255-baidist piiri ja nullist erineva väljundi nõuet.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Arvuta Double Metaphone'i põhikood, valikuline alternatiivkood ja UTF-8 normaliseerimise tulemus.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Väljasta kuuekohalised Daitch-Mokotoffi häälikukoodid PostgreSQL'i järjekorras.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Liidesed

- `soundex(input: &str) -> [u8; 4]`: genereerib nelja baidi pikkusega Soundex-koodi (ASCII tähtede puudumisel tagastab `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`: arvutab kahe Soundex-koodi samade positsioonide arvu (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: genereerib ühe koodiga Metaphone'i, piirates sisendi ja väljundi 255 baidini
- `double_metaphone(input: &str) -> (String, Option<String>)`: genereerib nelja baidi pikkusega põhikoodi ja valikulise erineva alternatiivkoodi
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: genereerib PostgreSQL'i järjekorras kõik kuuekohalised Daitch-Mokotoffi häälikukoodid
- `PhoneticErr`: veaenumeraator, mis sisaldab `InputTooLong`, `OutputTooLong` ja `ZeroOutputLen` ning rakendab `Display` ja `core::error::Error`
