# phonetic_code

Kanpo-erantzunik gabeko `no_std` ahots-kodetze algoritmiko klasikoetako liburutegia; arauak eta irteeraren ordena PostgreSQL `contrib/fuzzystrmatch`-ekin guztiz bateragarriak dira, eta Soundex, Metaphone bakarra, Double Metaphone eta Daitch-Mokotoff-eko sei ahots-kodeak barne hartzen ditu.

- [Ezaugarriak](#Ezaugarriak)
- [Erabilera-adibideak](#Erabilera-adibideak)
- [Interfazearen deskribapena](#Interfazearen deskribapena)

## Ezaugarriak

- Kanpo-erantzunik eta `unsafe` kodeik gabe; `core` eta `alloc` baino ez dira behar.
- `soundex`-ek lau baitatako kodea itzultzen du; ASCII letra ez dagoenean, lau baitata zero itzultzen ditu, PostgreSQL-rekin bat etorriz.
- `soundex_difference`-ek bi Soundex kodeen bit-bita berdin duten posizioen kopurua kalkulatzen du (`0..=4`).
- `metaphone`-k sarreraren eta irteeraren 255 baitatako muga zorrotz egiaztatzen du, eta `PhoneticErr` bidez errorea itzultzen du.
- `double_metaphone`-k `Ç`/`ç` eta `Ñ`/`ñ` UTF-8 karaktere gisa deskodetzen ditu, eta lehen baitata latindarrezkoen arteko talkak kentzen ditu; lau baitatako kode nagusia eta aukeran beste kode alternatibo bat itzultzen ditu.
- `daitch_mokotoff`-ek lehen baitataren arabera sortutako multzoetan zatitzen du sarrera, eta PostgreSQL-ren zuhaitz-bisitaldiaren ordenan sei ahots-kode guztiak itzultzen ditu.

## Erabilera-adibideak

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Kalkulatu lau baitatako Soundex kodea eta bit-bita antzekotasuna.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Kalkulatu Metaphone bakarra, eta egiaztatu 255 baitatako eta zeroez bestelako irteerako mugak.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Kalkulatu Double Metaphone kode nagusia, aukeran beste kode alternatibo bat, eta UTF-8 normalizazioaren emaitza.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Itzuli Daitch-Mokotoff-eko sei ahots-kodeak PostgreSQL-ren ordenan.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Interfazearen deskribapena

- `soundex(input: &str) -> [u8; 4]`: lau baitatako Soundex kodea sortzen du (ASCII letra ez dagoenean `[0; 4]` itzultzen du).
- `soundex_difference(left: &str, right: &str) -> u8`: bi Soundex kodeen posizio berdinak zenbatzen ditu (`0..=4`).
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: Metaphone bakarra sortzen du, sarrera eta irteera 255 baitatatik gorak ez izanik.
- `double_metaphone(input: &str) -> (String, Option<String>)`: lau baitatako kode nagusia eta aukeran beste kode alternatibo bat sortzen ditu.
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: Daitch-Mokotoff-eko sei ahots-kode guztiak PostgreSQL-ren ordenan sortzen ditu.
- `PhoneticErr`: erroreen enumerazioa; `InputTooLong`, `OutputTooLong` eta `ZeroOutputLen` barne hartzen ditu, eta `Display` eta `core::error::Error` inplementatzen ditu.
