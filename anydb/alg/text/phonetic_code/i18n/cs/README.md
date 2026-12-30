# phonetic_code

Klasická knihovna algoritmů pro fonetické kódování `no_std` bez externích závislostí, jejíž pravidla i pořadí výstupů se plně shodují s PostgreSQL `contrib/fuzzystrmatch`. Obsahuje Soundex, Metaphone s jediným kódem, Double Metaphone a šestifigurové fonetické kódy Daitch-Mokotoff.

- [Vlastnosti](#vlastnosti)
- [Příklady použití](#příklady-použití)
- [Popis rozhraní](#popis-rozhraní)

## Vlastnosti

- Žádné externí závislosti, žádný kód `unsafe`, vyžaduje pouze `core` a `alloc`
- `soundex` vrací čtyřbytový kód; pokud vstup neobsahuje žádná písmena ASCII, vrací čtyři nulové bajty, což odpovídá chování PostgreSQL
- `soundex_difference` počítá počet shodných pozic mezi dvěma kódy Soundex (`0..=4`)
- `metaphone` přísně ověřuje, že délka vstupu i výstupu nepřesáhne 255 bajtů, a v případě porušení vrací chybu prostřednictvím `PhoneticErr`
- `double_metaphone` dekoduje znaky `Ç`/`ç` a `Ñ`/`ñ` podle UTF-8 a odstraňuje kolize prvních bajtů nelatinských znaků; vrací čtyřbytový hlavní kód a případně různé alternativní kódy
- `daitch_mokotoff` rozděluje vstup do kategorií podle pravidel prvního bajtu a vrací všech šest fonetických kódů v pořadí odpovídajícím procházení stromu v PostgreSQL

## Příklady použití

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Vypočítejte čtyřbytový kód Soundex a bitovou podobnost.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Vypočítejte Metaphone s jediným kódem a ověřte omezení 255 bajtů i povinný nenulový výstup.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Vypočítejte hlavní kód Double Metaphone, případný alternativní kód a výsledek normalizace UTF-8.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Vypište všech šest fonetických kódů Daitch-Mokotoff v pořadí PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Popis rozhraní

- `soundex(input: &str) -> [u8; 4]`: vygeneruje čtyřbytový kód Soundex; pokud vstup neobsahuje žádná písmena ASCII, vrátí `[0; 4]`
- `soundex_difference(left: &str, right: &str) -> u8`: spočítá počet shodných pozic mezi dvěma kódy Soundex (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: vygeneruje Metaphone s jediným kódem, přičemž vstup i výstup nesmějí překročit 255 bajtů
- `double_metaphone(input: &str) -> (String, Option<String>)`: vygeneruje čtyřbytový hlavní kód a případně různé alternativní kódy
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: vygeneruje všech šest fonetických kódů Daitch-Mokotoff v pořadí PostgreSQL
- `PhoneticErr`: výčet chyb obsahující `InputTooLong`, `OutputTooLong` a `ZeroOutputLen`; implementuje `Display` i `core::error::Error`
