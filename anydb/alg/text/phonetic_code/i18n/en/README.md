# phonetic_code

Zero-dependency `no_std` library for classical phonetic encoding algorithms, fully aligned with PostgreSQL `contrib/fuzzystrmatch` in rules and output ordering; includes Soundex, single-code Metaphone, Double Metaphone, and Daitch-Mokotoff six-digit phonetic codes.

- [Features](#features)
- [Usage Examples](#usage-examples)
- [API Reference](#api-reference)

## Features

- Zero external dependencies, zero `unsafe` code; requires only `core` and `alloc`
- `soundex` returns a 4-byte encoding; returns four zero bytes when no ASCII letters are present, consistent with PostgreSQL behavior
- `soundex_difference` counts the number of matching positions between two Soundex encodings (`0..=4`)
- `metaphone` strictly enforces the 255-byte limit on input and output lengths, returning errors via `PhoneticErr`
- `double_metaphone` decodes `Ç`/`ç` and `Ñ`/`ñ` as UTF-8 characters and eliminates non-Latin first-byte collisions, returning a 4-byte primary code and an optional distinct alternate code
- `daitch_mokotoff` slices based on first-byte bucketing rules and outputs all six-digit phonetic codes in PostgreSQL tree-traversal order

## Usage Examples

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Compute the 4-byte Soundex encoding and positional similarity.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Compute the single-code Metaphone, enforcing the 255-byte and non-zero output limits.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Compute the Double Metaphone primary code, optional alternate code, and UTF-8 normalization effects.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Output all six-digit Daitch-Mokotoff phonetic codes in PostgreSQL order.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## API Reference

- `soundex(input: &str) -> [u8; 4]`: Generates a 4-byte Soundex encoding (returns `[0; 4]` when no ASCII letters are present)
- `soundex_difference(left: &str, right: &str) -> u8`: Computes the number of matching positions between two Soundex encodings (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: Generates a single-code Metaphone, limiting input and output to 255 bytes
- `double_metaphone(input: &str) -> (String, Option<String>)`: Generates a 4-byte primary code and an optional distinct alternate code
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: Generates all six-digit Daitch-Mokotoff phonetic codes in PostgreSQL order
- `PhoneticErr`: Error enum with `InputTooLong`, `OutputTooLong`, and `ZeroOutputLen` variants; implements `Display` and `core::error::Error`
