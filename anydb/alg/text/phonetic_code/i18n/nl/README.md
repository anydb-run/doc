# phonetic_code

Een `no_std`-bibliotheek voor klassieke fonetische coderingsalgoritmen zonder externe afhankelijkheden, volledig compatibel met de regels en uitvoervolgorde van PostgreSQL `contrib/fuzzystrmatch`, inclusief Soundex, enkelvoudige Metaphone, Double Metaphone en zesfellige Daitch-Mokotoff-fonetische codes.

- [Kenmerken](#kenmerken)
- [Gebruiksvoorbeelden](#gebruiksvoorbeelden)
- [Interfacedocumentatie](#interfacedocumentatie)

## Kenmerken

- Zonder externe afhankelijkheden en zonder `unsafe`-code; vereist enkel `core` en `alloc`
- `soundex` retourneert een code van vier bytes; bij afwezigheid van ASCII-letters worden vier nullen geretourneerd, identiek aan het gedrag van PostgreSQL
- `soundex_difference` telt het aantal overeenkomende posities tussen twee Soundex-codes (`0..=4`)
- `metaphone` controleert strikt de limiet van 255 bytes voor zowel invoer- als uitvoerlengte en retourneert fouten via `PhoneticErr`
- `double_metaphone` decodeert `Ç`/`ç` en `Ñ`/`ñ` op basis van UTF-8-karakters, elimineert conflicten door niet-Latijnse eerste bytes en retourneert een vierbytes lange hoofdcode plus een optionele, afwijkende alternatieve code
- `daitch_mokotoff` segmenteert de invoer op basis van de eerste-byte-bucketregel en retourneert alle zesfellige fonetische codes in de boomtraversievolgorde van PostgreSQL

## Gebruiksvoorbeelden

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Bereken een Soundex-code van vier bytes en de positieware gelijkenis.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Bereken een enkelvoudige Metaphone en controleer de limieten van 255 bytes en een niet-nul uitvoer.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Bereken de hoofdcode en optionele alternatieve code van Double Metaphone, inclusief het effect van UTF-8-normalisatie.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Retourneer de zesfellige Daitch-Mokotoff-codes in de PostgreSQL-volgorde.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Interfacedocumentatie

- `soundex(input: &str) -> [u8; 4]`: genereert een Soundex-code van vier bytes (retourneert `[0; 4]` bij afwezigheid van ASCII-letters)
- `soundex_difference(left: &str, right: &str) -> u8`: berekent het aantal overeenkomende posities tussen twee Soundex-codes (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: genereert een enkelvoudige Metaphone, waarbij invoer en uitvoer beperkt zijn tot 255 bytes
- `double_metaphone(input: &str) -> (String, Option<String>)`: genereert een vierbytes lange hoofdcode en een optionele, afwijkende alternatieve code
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: genereert alle zesfellige Daitch-Mokotoff-codes in de PostgreSQL-volgorde
- `PhoneticErr`: een foutenumeratie met `InputTooLong`, `OutputTooLong` en `ZeroOutputLen`, die `Display` en `core::error::Error` implementeert
