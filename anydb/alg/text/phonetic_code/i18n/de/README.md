# phonetic_code

Eine klassische phonetische Kodierungsbibliothek für `no_std` ohne externe Abhängigkeiten, deren Regeln und Ausgabereihenfolge vollständig mit PostgreSQL `contrib/fuzzystrmatch` übereinstimmen. Sie umfasst Soundex, Metaphone (einfach), Double Metaphone sowie den sechsstelligen Daitch-Mokotoff-Phonemcode.

- [Funktionen](#Funktionen)
- [Beispiele zur Verwendung](#Beispiele-zur-Verwendung)
- [Schnittstellendokumentation](#Schnittstellendokumentation)

## Funktionen

- Keine externen Abhängigkeiten, kein `unsafe`-Code; erforderlich sind lediglich `core` und `alloc`
- `soundex` gibt einen vier Byte umfassenden Code zurück; bei Fehlen von ASCII-Buchstaben werden vier Null-Bytes zurückgegeben, was dem Verhalten von PostgreSQL entspricht
- `soundex_difference` zählt die bitweisen Übereinstimmungen zwischen zwei Soundex-Codes (`0..=4`)
- `metaphone` prüft streng die Obergrenze von 255 Bytes für Eingabe und Ausgabe und gibt bei Überschreitung einen Fehler über `PhoneticErr` zurück
- `double_metaphone` dekodiert `Ç`/`ç` und `Ñ`/`ñ` als UTF-8-Zeichen, beseitigt Kollisionen bei nicht-lateinischen ersten Bytes und gibt einen vier Byte umfassenden Hauptcode sowie optional einen abweichenden Alternativcode zurück
- `daitch_mokotoff` segmentiert die Eingabe anhand von Regeln zur Aufteilung nach dem ersten Byte und gibt alle sechs phonetischen Codes in der von PostgreSQL verwendeten Baumtraversierungsreihenfolge aus

## Beispiele zur Verwendung

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Berechnet einen vier Byte umfassenden Soundex-Code sowie die bitweise Ähnlichkeit.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Berechnet Metaphone (einfach) und prüft die Beschränkungen für 255 Bytes sowie eine von Null abweichende Ausgabelänge.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Berechnet den Hauptcode von Double Metaphone, einen optionalen abweichenden Alternativcode sowie den Effekt der UTF-8-Normalisierung.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Gibt die sechs Daitch-Mokotoff-Phonemcodes in der PostgreSQL-Reihenfolge aus.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Schnittstellendokumentation

- `soundex(input: &str) -> [u8; 4]`: Erzeugt einen vier Byte umfassenden Soundex-Code; bei Fehlen von ASCII-Buchstaben wird `[0; 4]` zurückgegeben
- `soundex_difference(left: &str, right: &str) -> u8`: Zählt die übereinstimmenden Positionen zwischen zwei Soundex-Codes (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: Erzeugt Metaphone (einfach) unter der Bedingung, dass Eingabe und Ausgabe 255 Bytes nicht überschreiten
- `double_metaphone(input: &str) -> (String, Option<String>)`: Erzeugt einen vier Byte umfassenden Hauptcode sowie optional einen abweichenden Alternativcode
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: Erzeugt alle sechs Daitch-Mokotoff-Phonemcodes in der PostgreSQL-Reihenfolge
- `PhoneticErr`: Eine Fehleraufzählung, die `InputTooLong`, `OutputTooLong` und `ZeroOutputLen` umfasst und `Display` sowie `core::error::Error` implementiert
