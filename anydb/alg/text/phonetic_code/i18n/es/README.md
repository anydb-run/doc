# phonetic_code

Librería de algoritmos de codificación fonética clásica `no_std` sin dependencias externas, con reglas y orden de salida totalmente alineados con `contrib/fuzzystrmatch` de PostgreSQL, que incluye Soundex, Metaphone de un solo código, Double Metaphone y códigos fonéticos de seis dígitos Daitch-Mokotoff.

- [Características](#características)
- [Ejemplos de uso](#ejemplos-de-uso)
- [Descripción de la interfaz](#descripcion-de-la-interfaz)

## Características

- Sin dependencias externas, sin código `unsafe`; solo se requieren `core` y `alloc`
- `soundex` devuelve una codificación de cuatro bytes; cuando no hay letras ASCII, devuelve cuatro bytes cero, con un comportamiento idéntico al de PostgreSQL
- `soundex_difference` cuenta el número de posiciones idénticas entre dos codificaciones Soundex (`0..=4`)
- `metaphone` verifica estrictamente el límite de 255 bytes para la longitud de entrada y salida, y devuelve errores mediante `PhoneticErr`
- `double_metaphone` decodifica los caracteres UTF-8 `Ç`/`ç` y `Ñ`/`ñ` y elimina colisiones de primer byte no latino, devolviendo el código principal de cuatro bytes y un código alternativo opcionalmente diferente
- `daitch_mokotoff` realiza particiones basadas en reglas de clasificación por primer byte y emite todos los códigos fonéticos de seis dígitos en el orden de recorrido del árbol de PostgreSQL

## Ejemplos de uso

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Calcula la codificación Soundex de cuatro bytes y la similitud por posición.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Calcula el Metaphone de un solo código y verifica las restricciones de 255 bytes y salida no nula.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Calcula el código principal de Double Metaphone, el código alternativo opcional y el efecto de normalización UTF-8.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Emite los códigos fonéticos Daitch-Mokotoff de seis dígitos en el orden de PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Descripción de la interfaz

- `soundex(input: &str) -> [u8; 4]`: genera una codificación Soundex de cuatro bytes (devuelve `[0; 4]` si no hay letras ASCII)
- `soundex_difference(left: &str, right: &str) -> u8`: calcula el número de posiciones idénticas entre dos codificaciones Soundex (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: genera un Metaphone de un solo código, con entrada y salida limitadas a 255 bytes
- `double_metaphone(input: &str) -> (String, Option<String>)`: genera un código principal de cuatro bytes y un código alternativo opcionalmente diferente
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: genera todos los códigos fonéticos Daitch-Mokotoff de seis dígitos en el orden de PostgreSQL
- `PhoneticErr`: enum de errores que incluye `InputTooLong`, `OutputTooLong` y `ZeroOutputLen`; implementa `Display` y `core::error::Error`
