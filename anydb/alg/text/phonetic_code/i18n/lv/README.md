# phonetic_code

`no_std` klasiskās fonētiskās kodēšanas algoritmu bibliotēka bez ārējām atkarībām; tās noteikumi un izvades secība pilnībā atbilst PostgreSQL `contrib/fuzzystrmatch`, ietverot Soundex, viena koda Metaphone, Double Metaphone un Daitch-Mokotoff sešciparu fonētiskos kodus.

- [Iespējas](#iespējas)
- [Lietošanas piemēri](#lietošanas_piemēri)
- [Saskarnes apraksts](#saskarnes_apraksts)

## Iespējas

- Bez ārējām atkarībām, bez `unsafe` koda; nepieciešami tikai `core` un `alloc`
- `soundex` atgriež četru baitu kodu; ja nav ASCII burtu, atgriež četrus nullbaitus — darbība atbilst PostgreSQL
- `soundex_difference` nosaka divu Soundex kodu identisko pozīciju skaitu (`0..=4`)
- `metaphone` stingri pārbauda ievades un izvades garuma 255 baitu ierobežojumu, atgriežot kļūdu ar `PhoneticErr`
- `double_metaphone` dekodē UTF-8 simbolus `Ç`/`ç` un `Ñ`/`ñ` un novērš neslāvu pirmo baitu sadursmes, atgriežot četru baitu galveno kodu un, iespējams, atšķirīgu alternatīvo kodu
- `daitch_mokotoff` sadala ievadi pēc pirmā baita kategorijām un PostgreSQL koka apmeklēšanas secībā izvada visus sešciparu fonētiskos kodus

## Lietošanas piemēri

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Aprēķina četru baitu Soundex kodu un identisko pozīciju skaitu.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Aprēķina viena koda Metaphone un pārbauda 255 baitu ierobežojumu un nenulles izvades garumu.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Aprēķina Double Metaphone galveno kodu, iespējamo alternatīvo kodu un UTF-8 normalizācijas ietekmi.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // PostgreSQL secībā izvada visus sešciparu Daitch-Mokotoff fonētiskos kodus.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Saskarnes apraksts

- `soundex(input: &str) -> [u8; 4]`: ģenerē četru baitu Soundex kodu (ja nav ASCII burtu, atgriež `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`: nosaka divu Soundex kodu identisko pozīciju skaitu (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: ģenerē viena koda Metaphone, ierobežojot ievadi un izvadi līdz 255 baitiem
- `double_metaphone(input: &str) -> (String, Option<String>)`: ģenerē četru baitu galveno kodu un, iespējams, atšķirīgu alternatīvo kodu
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: PostgreSQL secībā ģenerē visus sešciparu Daitch-Mokotoff fonētiskos kodus
- `PhoneticErr`: kļūdu uzskaitījums, kas ietver `InputTooLong`, `OutputTooLong` un `ZeroOutputLen`; īsteno `Display` un `core::error::Error`
