# phonetic_code

`no_std`-ympäristöön tarkoitettu klassinen äänikoodausalgoritmeihin perustuva kirjasto ilman ulkoisia riippuvuuksia. Sen säännöt ja tulostusjärjestys vastaavat täysin PostgreSQLin `contrib/fuzzystrmatch`-moduulia ja se sisältää Soundexin, yksinkertaisen Metaphonen, Double Metaphonen sekä Daitch-Mokotoffin kuusitavuiset äänikoodit.

- [Ominaisuudet](#ominaisuudet)
- [Käyttöesimerkit](#käyttöesimerkit)
- [Rajapintaseloste](#rajapintaseloste)

## Ominaisuudet

- Ei ulkoisia riippuvuuksia eikä `unsafe`-koodia; tarvitaan vain `core` ja `alloc`
- `soundex` palauttaa neljän tavun koodin; jos syötteessä ei ole ASCII-kirjaimia, se palauttaa neljä nollatavua. Käyttäytyminen vastaa PostgreSQLin vastaavaa toimintoa
- `soundex_difference` laskee kahden Soundex-koodin bittikohtaisten yhtäläisyyksien lukumäärän (`0..=4`)
- `metaphone` tarkistaa tiukasti, etteivät syötteen ja tuloksen pituudet ylitä 255 tavun rajaa, ja palauttaa virheen `PhoneticErr`-tyypin kautta
- `double_metaphone` dekoodaa UTF-8-merkit `Ç`/`ç` ja `Ñ`/`ñ` sekä poistaa ei-latinolaisten merkkien ensimmäisten tavujen törmäykset. Palauttaa neljän tavun pääkoodin ja valinnaisen vaihtoehtoisen koodin
- `daitch_mokotoff` jakaa syötteen ensimmäisen tavun perusteella luokkiin ja tulostaa kaikki kuusi äänikoodia PostgreSQLin puun läpikäyntijärjestyksessä

## Käyttöesimerkit

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Laske neljän tavun Soundex-koodi ja bittikohtainen samankaltaisuusaste.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Laske yksinkertainen Metaphone ja tarkista, etteivät syöte ja tulos ylitä 255 tavun rajaa eikä tulos ole nollapituinen.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Laske Double Metaphonen pääkoodi, valinnainen vaihtoehtoinen koodi sekä UTF-8-normalisoinnin vaikutus.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Tulosta kuusi Daitch-Mokotoff-äänikoodia PostgreSQLin järjestyksessä.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Rajapintaseloste

- `soundex(input: &str) -> [u8; 4]`: luo neljän tavun Soundex-koodin (jos syötteessä ei ole ASCII-kirjaimia, palauttaa `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`: laskee kahden Soundex-koodin yhtäläisten paikkojen lukumäärän (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: luo yksinkertaisen Metaphonen rajoittaen sekä syötteen että tuloksen enintään 255 tavuun
- `double_metaphone(input: &str) -> (String, Option<String>)`: luo neljän tavun pääkoodin ja valinnaisen vaihtoehtoisen koodin
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: luo kaikki kuusi Daitch-Mokotoff-äänikoodia PostgreSQLin järjestyksessä
- `PhoneticErr`: virhe-enum, johon kuuluvat `InputTooLong`, `OutputTooLong` ja `ZeroOutputLen`. Toteuttaa `Display`-rajapinnan ja `core::error::Error`-rajapinnan
