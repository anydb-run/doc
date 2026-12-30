# phonetic_code

Biblioteca clásica de codificación fonética `no_std` sen dependencias externas, totalmente compatible en regras e orde de saída con PostgreSQL `contrib/fuzzystrmatch`, que inclúe Soundex, Metaphone dunha soa clave, Double Metaphone e o código fonético de seis caracteres de Daitch-Mokotoff.

- [Características](#características)
- [Exemplos de uso](#exemplos-de-uso)
- [Descrición da interface](#descrición-da-interface)

## Características

- Sen dependencias externas nin código `unsafe`; só require `core` e `alloc`
- `soundex` devolve unha codificación de catro bytes; se non hai letras ASCII, devolve catro bytes con valor cero, co mesmo comportamento que PostgreSQL
- `soundex_difference` conta as posicións coincidentes entre dúas codificacións Soundex (`0..=4`)
- `metaphone` comprueba estritamente o límite de 255 bytes tanto na entrada como na saída e devolve un erro mediante `PhoneticErr`
- `double_metaphone` decodifica `Ç`/`ç` e `Ñ`/`ñ` segundo UTF-8 e elimina as colisións de bytes iniciais non latinos; devolve unha clave principal de catro bytes e, opcionalmente, outras claves alternativas
- `daitch_mokotoff` divide a entrada en segmentos segundo as regras de agrupación polo primeiro byte e devolve todos os códigos fonéticos de seis caracteres na orde de percorrido en árbore de PostgreSQL

## Exemplos de uso

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Calcula a codificación Soundex de catro bytes e a semellanza por bits.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Calcula Metaphone dunha soa clave e comprueba o límite de 255 bytes e a saída non nula.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Calcula a clave principal de Double Metaphone, as claves alternativas opcionais e o efecto da normalización UTF-8.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Devolve os seis códigos fonéticos de Daitch-Mokotoff na orde de PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Descrición da interface

- `soundex(input: &str) -> [u8; 4]`：xera unha codificación Soundex de catro bytes (se non hai letras ASCII, devolve `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`：calcula o número de posicións coincidentes entre dúas codificacións Soundex (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`：xera Metaphone dunha soa clave, limitando a entrada e a saída a un máximo de 255 bytes
- `double_metaphone(input: &str) -> (String, Option<String>)`：xera unha clave principal de catro bytes e, opcionalmente, outras claves alternativas
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`：xera todos os códigos fonéticos de seis caracteres de Daitch-Mokotoff na orde de PostgreSQL
- `PhoneticErr`：enumeración de erros que inclúe `InputTooLong`, `OutputTooLong` e `ZeroOutputLen`, e que implementa `Display` e `core::error::Error`
