# phonetic_code

Bibliothèque d'algorithmes classiques de codage phonétique en `no_std`, sans dépendance externe, dont les règles et l'ordre de sortie sont entièrement conformes à `contrib/fuzzystrmatch` de PostgreSQL, incluant Soundex, Metaphone (code unique), Double Metaphone et le code phonétique à six caractères de Daitch-Mokotoff.

- [Fonctionnalités](#fonctionnalités)
- [Exemples d'utilisation](#exemples-dutilisation)
- [Documentation des interfaces](#documentation-des-interfaces)

## Fonctionnalités

- Aucune dépendance externe ni code `unsafe` ; seules les crates `core` et `alloc` sont requises.
- `soundex` renvoie un codage de quatre octets ; en l'absence de lettres ASCII, il renvoie quatre octets nuls, conformément au comportement de PostgreSQL.
- `soundex_difference` compte le nombre de positions identiques entre deux codages Soundex (`0..=4`).
- `metaphone` vérifie strictement la limite de 255 octets pour l'entrée et la sortie, et renvoie une erreur via `PhoneticErr` en cas de dépassement.
- `double_metaphone` décode `Ç`/`ç` et `Ñ`/`ñ` selon UTF-8 et élimine les collisions entre octets initiaux non latins, puis renvoie un code principal de quatre octets ainsi qu'un code alternatif optionnel.
- `daitch_mokotoff` découpe les données selon les règles de partitionnement par premier octet et renvoie l'intégralité des codes phonétiques à six caractères dans l'ordre de parcours arborescent de PostgreSQL.

## Exemples d'utilisation

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Calcule le codage Soundex de quatre octets et la similitude bit à bit.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Calcule le Metaphone (code unique) et vérifie les limites de 255 octets et de sortie non nulle.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Calcule le code principal et le code alternatif optionnel de Double Metaphone, ainsi que l'effet de la normalisation UTF-8.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Renvoie les codes phonétiques Daitch-Mokotoff à six caractères dans l'ordre de PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Documentation des interfaces

- `soundex(input: &str) -> [u8; 4]` : génère un codage Soundex de quatre octets (renvoie `[0; 4]` en l'absence de lettres ASCII).
- `soundex_difference(left: &str, right: &str) -> u8` : calcule le nombre de positions identiques entre deux codages Soundex (`0..=4`).
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>` : génère le Metaphone (code unique), en limitant l'entrée et la sortie à 255 octets.
- `double_metaphone(input: &str) -> (String, Option<String>)` : génère un code principal de quatre octets ainsi qu'un code alternatif optionnel.
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>` : génère l'intégralité des codes phonétiques Daitch-Mokotoff à six caractères dans l'ordre de PostgreSQL.
- `PhoneticErr` : énumération d'erreurs comprenant `InputTooLong`, `OutputTooLong` et `ZeroOutputLen`, implémentant `Display` et `core::error::Error`.
