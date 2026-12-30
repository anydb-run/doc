# phonetic_code

Isang klasikong library ng phonetic encoding algorithm na `no_std` na walang external dependency, kung saan ang mga tuntunin at pagkakasunod-sunod ng output ay ganap na nakapag-andar sa PostgreSQL `contrib/fuzzystrmatch`, kasama ang Soundex, single-code Metaphone, Double Metaphone, at anim na digit na Daitch-Mokotoff phonetic code.

- [Mga Tampok](#mga-tampok)
- [Mga Halimbawa ng Paggamit](#mga-halimbawa-ng-paggamit)
- [Paliwanag sa Interface](#paliwanag-sa-interface)

## Mga Tampok

- Walang external dependency, walang `unsafe` na code; `core` at `alloc` lamang ang kailangan.
- Ibinabalik ng `soundex` ang apat-byte na code; kapag walang ASCII na letra, ibinabalik nito ang apat na zero byte, na ang ugali ay tumutugma sa PostgreSQL.
- Binubulagan ng `soundex_difference` ang bilang ng mga magkaparehong bit sa pagitan ng dalawang Soundex code (`0..=4`).
- Mahigpit na sinusuri ng `metaphone` ang 255-byte na limitasyon sa haba ng input at output, at ibinabalik ang error sa pamamagitan ng `PhoneticErr`.
- Idedecode ng `double_metaphone` ang `Ç`/`ç` at `Ñ`/`ñ` ayon sa UTF-8 character, tinatanggal ang non-Latin na unang byte collision, at ibinabalik ang apat-byte na pangunahing code at isang opsyonal na magkakaibang alternatibong code.
- Ginagamit ng `daitch_mokotoff` ang first-byte bucketing rule para mag-slice, at inilalabas ang lahat ng anim na digit na phonetic code ayon sa tree traversal order ng PostgreSQL.

## Mga Halimbawa ng Paggamit

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Kalkulahin ang apat-byte na Soundex code at ang per-bit na pagkakatulad.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Kalkulahin ang single-code Metaphone, at suriin ang 255-byte at non-zero output na mga limitasyon.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Kalkulahin ang pangunahing code ng Double Metaphone, ang opsyonal na alternatibong code, at ang epekto ng UTF-8 normalization.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Ilabas ang anim na digit na Daitch-Mokotoff phonetic code ayon sa pagkakasunod-sunod ng PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Paliwanag sa Interface

- `soundex(input: &str) -> [u8; 4]`: Bumubuo ng apat-byte na Soundex code (ibinabalik ang `[0; 4]` kapag walang ASCII na letra).
- `soundex_difference(left: &str, right: &str) -> u8`: Kinakalkula ang bilang ng mga magkaparehong posisyon sa pagitan ng dalawang Soundex code (`0..=4`).
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: Bumubuo ng single-code Metaphone, na may limitasyon na hindi lalampas sa 255 byte ang input at output.
- `double_metaphone(input: &str) -> (String, Option<String>)`: Bumubuo ng apat-byte na pangunahing code at isang opsyonal na magkakaibang alternatibong code.
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: Bumubuo ng lahat ng anim na digit na Daitch-Mokotoff phonetic code ayon sa pagkakasunod-sunod ng PostgreSQL.
- `PhoneticErr`: Error enum na kinakabibilangan ng `InputTooLong`, `OutputTooLong`, at `ZeroOutputLen`, at nagpapatupad ng `Display` at `core::error::Error`.
