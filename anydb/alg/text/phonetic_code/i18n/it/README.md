# phonetic_code

Libreria di algoritmi di codifica fonetica classica `no_std` senza dipendenze esterne, completamente allineata alle regole e all'ordine di output di PostgreSQL `contrib/fuzzystrmatch`, con Soundex, Metaphone a codice singolo, Double Metaphone e codici fonici a sei cifre Daitch-Mokotoff.

- [Caratteristiche](#caratteristiche)
- [Esempi di utilizzo](#esempi-di-utilizzo)
- [Descrizione dell'interfaccia](#descrizione-dellinterfaccia)

## Caratteristiche

- Zero dipendenze esterne, zero codice `unsafe`, richiede solo `core` e `alloc`.
- `soundex` restituisce una codifica a quattro byte; in assenza di lettere ASCII restituisce quattro byte nulli, comportamento coerente con PostgreSQL.
- `soundex_difference` conta il numero di posizioni identiche tra due codici Soundex (`0..=4`).
- `metaphone` valida rigorosamente il limite di 255 byte per input e output, restituendo errori tramite `PhoneticErr`.
- `double_metaphone` decodifica `Ç`/`ç` e `Ñ`/`ñ` come caratteri UTF-8 ed elimina le collisioni dei byte iniziali non latini, restituendo il codice primario a quattro byte e un eventuale codice alternativo diverso.
- `daitch_mokotoff` esegue il slicing basato sulla regola di bucketing del primo byte e restituisce tutti i codici fonici a sei cifre nell'ordine di traversamento dell'albero PostgreSQL.

## Esempi di utilizzo

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Calcola la codifica Soundex a quattro byte e la similarità posizione per posizione.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Calcola il Metaphone a codice singolo e valida i limiti di 255 byte e output non nullo.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Calcola il codice primario Double Metaphone, il codice alternativo opzionale e l'effetto della normalizzazione UTF-8.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Restituisce i codici fonici Daitch-Mokotoff a sei cifre nell'ordine PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Descrizione dell'interfaccia

- `soundex(input: &str) -> [u8; 4]`: genera la codifica Soundex a quattro byte (in assenza di lettere ASCII restituisce `[0; 4]`).
- `soundex_difference(left: &str, right: &str) -> u8`: calcola il numero di posizioni identiche tra due codici Soundex (`0..=4`).
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: genera il Metaphone a codice singolo, limitando input e output a 255 byte.
- `double_metaphone(input: &str) -> (String, Option<String>)`: genera il codice primario a quattro byte e un eventuale codice alternativo diverso.
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: genera tutti i codici fonici Daitch-Mokotoff a sei cifre nell'ordine PostgreSQL.
- `PhoneticErr`: enum di errore che include `InputTooLong`, `OutputTooLong` e `ZeroOutputLen`, implementa `Display` e `core::error::Error`.
