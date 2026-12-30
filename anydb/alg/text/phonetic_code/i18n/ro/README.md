# phonetic_code

O bibliotecă clasică de algoritmi de codificare fonetică `no_std`, fără dependențe externe, aliniată complet cu regulile și ordinea de ieșire din `contrib/fuzzystrmatch` al lui PostgreSQL, incluzând Soundex, Metaphone cu o singură cheie, Double Metaphone și codul fonetic Daitch-Mokotoff cu șase caractere.

- [Caracteristici](#caracteristici)
- [Exemple de utilizare](#exemple-de-utilizare)
- [Descrierea interfețelor](#descrierea-interfețelor)

## Caracteristici

- Fără dependențe externe, fără cod `unsafe`, necesită doar `core` și `alloc`
- `soundex` returnează o codificare de patru octeți; în absența literelor ASCII, returnează patru octeți de zero, comportamentul fiind identic cu cel din PostgreSQL
- `soundex_difference` numără pozițiile identice pe biți între două codificări Soundex (`0..=4`)
- `metaphone` verifică strict limita de 255 de octeți pentru lungimea intrării și ieșirii, returnând eroarea prin `PhoneticErr`
- `double_metaphone` decodifică `Ç`/`ç` și `Ñ`/`ñ` ca caractere UTF-8 și elimină coliziunile de prim octet non-latin, returnând o cheie principală de patru octeți și o cheie alternativă opțională, diferită
- `daitch_mokotoff` taie secvențele pe baza regulilor de grupare pe prim octet și returnează toate codurile fonetice cu șase caractere în ordinea de parcurgere a arborelui din PostgreSQL

## Exemple de utilizare

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Calculează codificarea Soundex de patru octeți și similaritatea pe biți.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Calculează Metaphone cu o singură cheie și verifică limitele de 255 de octeți și ieșire non-zero.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Calculează cheia principală Double Metaphone, cheia alternativă opțională și efectul normalizării UTF-8.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Returnează cele șase coduri fonetice Daitch-Mokotoff în ordinea din PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Descrierea interfețelor

- `soundex(input: &str) -> [u8; 4]`: generează o codificare Soundex de patru octeți (în absența literelor ASCII, returnează `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`: calculează numărul de poziții identice între două codificări Soundex (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: generează Metaphone cu o singură cheie, cu intrare și ieșire limitate la 255 de octeți
- `double_metaphone(input: &str) -> (String, Option<String>)`: generează o cheie principală de patru octeți și o cheie alternativă opțională, diferită
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: generează toate codurile fonetice Daitch-Mokotoff cu șase caractere, în ordinea din PostgreSQL
- `PhoneticErr`: enumerare de erori, incluzând `InputTooLong`, `OutputTooLong` și `ZeroOutputLen`, implementând `Display` și `core::error::Error`
