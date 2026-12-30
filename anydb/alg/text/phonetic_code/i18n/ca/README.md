# phonetic_code

Biblioteca clàssica d'algoritmes de codificació fonètica `no_std` sense dependències externes, amb les regles i l'ordre de sortida totalment alineats amb `contrib/fuzzystrmatch` de PostgreSQL, que inclou Soundex, Metaphone d'un sol codi, Double Metaphone i el codi fonètic de sis caràcters de Daitch-Mokotoff.

- [Característiques](#característiques)
- [Exemples d'ús](#exemples-d'ús)
- [Descripció de les interfícies](#descripció-de-les-interfícies)

## Característiques

- Cap dependència externa ni codi `unsafe`; només requereix `core` i `alloc`
- `soundex` retorna una codificació de quatre bytes; si no hi ha cap lletra ASCII, retorna quatre bytes zero, amb un comportament idèntic al de PostgreSQL
- `soundex_difference` compta quantes posicions coincideixen entre dues codificacions Soundex (`0..=4`)
- `metaphone` comprova estrictament que tant l'entrada com la sortida no superin el límit de 255 bytes i retorna un error mitjançant `PhoneticErr`
- `double_metaphone` descodifica `Ç`/`ç` i `Ñ`/`ñ` segons UTF-8 i elimina les col·lisions de bytes inicials no llatins; retorna una clau principal de quatre bytes i, opcionalment, una clau alternativa diferent
- `daitch_mokotoff` segmenta l'entrada segons les regles de classificació per byte inicial i retorna tots els codis fonètics de sis caràcters seguint l'ordre de recorregut de l'arbre de PostgreSQL

## Exemples d'ús

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Calcula la codificació Soundex de quatre bytes i la similitud bit a bit.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Calcula Metaphone d'un sol codi i comprova els límits de 255 bytes i de sortida no nul·la.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Calcula la clau principal de Double Metaphone, una clau alternativa opcional i l'efecte de la normalització UTF-8.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Retorna els sis codis fonètics de Daitch-Mokotoff seguint l'ordre de PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Descripció de les interfícies

- `soundex(input: &str) -> [u8; 4]`: genera una codificació Soundex de quatre bytes (si no hi ha cap lletra ASCII, retorna `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`: calcula quantes posicions coincideixen entre dues codificacions Soundex (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: genera Metaphone d'un sol codi, amb un límit de 255 bytes tant per a l'entrada com per a la sortida
- `double_metaphone(input: &str) -> (String, Option<String>)`: genera una clau principal de quatre bytes i, opcionalment, una clau alternativa diferent
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: genera tots els codis fonètics de sis caràcters de Daitch-Mokotoff seguint l'ordre de PostgreSQL
- `PhoneticErr`: enumeració d'errors que inclou `InputTooLong`, `OutputTooLong` i `ZeroOutputLen`, i implementa `Display` i `core::error::Error`
