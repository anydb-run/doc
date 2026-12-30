# phonetic_code

Klasikinė `no_std` balso kodavimo algoritmų biblioteka be išorinių priklausomybių, visiškai suderinama su PostgreSQL `contrib/fuzzystrmatch` pagal taisykles ir išvesties tvarką; apima Soundex, vienkodį Metaphone, Double Metaphone ir šešiženklį Daitch-Mokotoff balso kodą.

- [Savybės](#savybės)
- [Naudojimo pavyzdžiai](#naudojimo-pavyzdžiai)
- [Sąsajos aprašymas](#sąsajos-aprašymas)

## Savybės

- Jokių išorinių priklausomybių ir jokio `unsafe` kodo, reikalingi tik `core` ir `alloc`
- `soundex` grąžina keturių baitų kodą; jei nėra ASCII raidžių, grąžina keturis nulinius baitus – elgiasi taip pat kaip PostgreSQL
- `soundex_difference` suskaičiuoja Soundex kodų sutampančių pozicijų skaičių (`0..=4`)
- `metaphone` griežtai tikrina, kad įvesties ir išvesties ilgis neviršytų 255 baitų, ir grąžina klaidą per `PhoneticErr`
- `double_metaphone` dekoduoja UTF-8 simbolius `Ç`/`ç` ir `Ñ`/`ñ`, pašalina nelenkiškųjų pradžios baitų susidūrimus ir grąžina keturių baitų pagrindinį kodą bei neprivalomą alternatyvų kodą
- `daitch_mokotoff` suskaido įvestį pagal pradžios baito grupavimo taisykles ir PostgreSQL medžio apėjimo tvarka išveda visus šešis balso kodus

## Naudojimo pavyzdžiai

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Apskaičiuokite keturių baitų Soundex kodą ir bitų panašumo laipsnį.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Apskaičiuokite vienkodį Metaphone ir patikrinkite 255 baitų bei nulinės išvesties apribojimus.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Apskaičiuokite Double Metaphone pagrindinį kodą, neprivalomą alternatyvų kodą ir UTF-8 normalizavimo rezultatą.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // PostgreSQL tvarka išveskite šešis Daitch-Mokotoff balso kodus.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Sąsajos aprašymas

- `soundex(input: &str) -> [u8; 4]`: sugeneruoja keturių baitų Soundex kodą; jei nėra ASCII raidžių, grąžina `[0; 4]`
- `soundex_difference(left: &str, right: &str) -> u8`: apskaičiuoja Soundex kodų sutampančių pozicijų skaičių (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: sugeneruoja vienkodį Metaphone, apribodamas įvestį ir išvestį 255 baitais
- `double_metaphone(input: &str) -> (String, Option<String>)`: sugeneruoja keturių baitų pagrindinį kodą ir neprivalomą alternatyvų kodą
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: PostgreSQL tvarka sugeneruoja visus šešis Daitch-Mokotoff balso kodus
- `PhoneticErr`: klaidų enumeracija, apimanti `InputTooLong`, `OutputTooLong` ir `ZeroOutputLen`; implementuoja `Display` ir `core::error::Error`
