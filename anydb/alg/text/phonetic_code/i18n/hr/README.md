# phonetic_code

Knjižnica klasičnih algoritama za fonetsko kodiranje, u `no_std` stilu i bez vanjskih ovisnosti. Prava i redoslijed izlaza u potpunosti usklađeni s PostgreSQL `contrib/fuzzystrmatch`; uključuje Soundex, jednokodni Metaphone, Double Metaphone te šestocifrene Daitch-Mokotoff fonetske kodove.

- [Značajke](#značajke)
- [Primjeri korištenja](#primjeri-korištenja)
- [Opis sučelja](#opis-sučelja)

## Značajke

- Bez vanjskih ovisnosti, bez `unsafe` koda; potrebni su samo `core` i `alloc`
- `soundex` vraća četiribajtni kod; u odsutnosti ASCII slova vraća četiri nul-bajta, ponašanje identično kao u PostgreSQLu
- `soundex_difference` broji broj identičnih pozicija između dva Soundex koda (`0..=4`)
- `metaphone` strogo provjerava gornju granicu od 255 bajtova za
- `double_metaphone` dekodira po UTF-8 karakterima `Ç`/`ç` i `Ñ`/`ñ` te uklanja sudare ne-latiničkih prvih bajtova, vraća četvorobajtani primarni kod i opcionalni drugačiji sekundarni kod
- `daitch_mokotoff` reže na temelju pravila grupiranja prvog bajta te izlaže sve šesterobajtne fonetičke kodove u poretku obilaska stabla PostgreSQL

## Primjer korištenja

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Izračunavanje četvorobajtnog Soundex koda i po-bitne sličnosti.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Izračunavanje jednokodnog Metaphone te provjera ograničenja od 255 bajtova i zahtjeva neniškog izlaza.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Izračunavanje primarnog koda Double Metaphonea, opcionalnog sekundarnog koda te učinka UTF-8 normalizacije.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Izlaz šesterobajtne Daitch-Mokotoff fonetičke kodove u PostgreSQL poretku.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Opis sučelja

- `soundex(input: &str) -> [u8; 4]`: Generira četvorobajtani Soundex kod (vraća `[0; 4]` ako nema ASCII slova)
- `soundex_difference(left: &str, right: &str) -> u8`: Izračunava broj istih pozicija između dva Soundex koda (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: Generira jednokodni Metaphone, s ograničenjem da ulaz i izlaz ne premaše 255 bajtova
- `double_metaphone(input: &str) -> (String, Option<String>)`: Generira četvorobajtani primarni kod i opcionalni drugačiji sekundarni kod
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: Generira sve šesterobajtne Daitch-Mokotoff fonetičke kodove u PostgreSQL poretku
- `PhoneticErr`: Enum grešaka, uključuje `InputTooLong`, `OutputTooLong` i `ZeroOutputLen`, implementira `Display` i `core::error::Error`
