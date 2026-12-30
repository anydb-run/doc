# phonetic_code

Knižnica klasických algoritmov na fonetické kódovanie bez externých závislostí a s podporou `no_std`, ktorej pravidlá aj poradie výstupov sú úplne v súlade s PostgreSQL `contrib/fuzzystrmatch`. Zahŕňa Soundex, jednoznačný Metaphone, Double Metaphone a šesťmiestny fonetický kód Daitch-Mokotoff.

- [Vlastnosti](#vlastnosti)
- [Príklady použitia](#príklady-použitia)
- [Popis rozhrania](#popis-rozhrania)

## Vlastnosti

- Žiadne externé závislosti ani kód `unsafe`, vyžaduje iba `core` a `alloc`
- `soundex` vracia štvorbytové kódovanie; pri absencii písmen ASCII vracia štyri nulové bajty, pričom sa správa rovnako ako PostgreSQL
- `soundex_difference` počíta počet zhodných pozícií medzi dvoma kódmi Soundex (`0..=4`)
- `metaphone` prísne overuje, že dĺžka vstupu aj výstupu neprekračuje limit 255 bajtov, a v prípade prekročenia vracia chybu typu `PhoneticErr`
- `double_metaphone` dekoduje znaky `Ç`/`ç` a `Ñ`/`ñ` podľa UTF-8 a odstraňuje kolízie prvých bajtov nelatinských znakov; vracia štvorbytový hlavný kód a voliteľne odlišný alternatívny kód
- `daitch_mokotoff` rozdeľuje vstup podľa pravidiel triedenia podľa prvých bajtov a vracia všetky šesťmiestne fonetické kódy v poradí určenom prehľadávaním stromu v PostgreSQL

## Príklady použitia

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Vypočíta štvorbytové kódovanie Soundex a pozičnú podobnosť.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Vypočíta jednoznačný Metaphone a overí limity 255 bajtov a nenulového výstupu.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Vypočíta hlavný kód Double Metaphone, voliteľný alternatívny kód a výsledok normalizácie UTF-8.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Vráti šesťmiestne fonetické kódy Daitch-Mokotoff v poradí PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Popis rozhrania

- `soundex(input: &str) -> [u8; 4]`: vygeneruje štvorbytové kódovanie Soundex (pri absencii písmen ASCII vráti `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`: vypočíta počet zhodných pozícií medzi dvoma kódmi Soundex (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: vygeneruje jednoznačný Metaphone s tým, že vstup ani výstup nesmú prekročiť 255 bajtov
- `double_metaphone(input: &str) -> (String, Option<String>)`: vygeneruje štvorbytový hlavný kód a voliteľne odlišný alternatívny kód
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: vygeneruje všetky šesťmiestne fonetické kódy Daitch-Mokotoff v poradí PostgreSQL
- `PhoneticErr`: výčet chýb obsahujúci `InputTooLong`, `OutputTooLong` a `ZeroOutputLen`, implementujúci `Display` a `core::error::Error`
