# Übereinstimmung mit Byte-Wildcards

Stellt beliebige Bytefolgen direkt überein, einschließlich Null-Bytes und ungültiger UTF-8-Sequenzen, ohne Zeichendekodierung. Geeignet für Schlüssel-Filter, Host-Regeln und `LIKE`-Prüfungen in SQL. Die Übereinstimmung deckt die gesamte Eingabe ab und alloziert während des gesamten Vorgangs keinen Speicher.

## Byte-Wildcards

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` unterscheidet zwischen Groß- und Kleinschreibung. `*` stimmt beliebigen Längen zu, `?` stimmt einem einzelnen Byte zu. `[a-z]` und `[z-a]` bezeichnen denselben Bereich; ein führendes `^` negiert die Zeichenmenge. Ein Backslash maskiert das nachfolgende Byte; ein nicht geschlossenes eckiges Klammerpaar wird als Literal interpretiert.

## SQL-LIKE

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % stimmt beliebig vielen Zeichen zu, _ stimmt einem Zeichen statt einem Byte zu.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Es werden nur Groß- und Kleinschreibung lateinischer Buchstaben zusammengefasst.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' wandelt das unmittelbar folgende Prozentzeichen in ein Literal um.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Das Muster darf nicht mit einem Maskierungszeichen enden.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: Unterscheidet zwischen Groß- und Kleinschreibung und verwendet standardmäßig einen Backslash als Maskierungszeichen.
- `like_match_ci`: Unterscheidet nicht zwischen Groß- und Kleinschreibung lateinischer Buchstaben und verwendet standardmäßig einen Backslash als Maskierungszeichen.
- `like_match_with`: Ermöglicht ein benutzerdefiniertes Maskierungszeichen. Übergeben Sie `None`, um die Maskierung zu deaktivieren, oder `Fold::Ascii`, um lateinische Buchstaben zusammenzufassen.

`_` zählt nach Unicode-Codepunkten: Ein chinesisches Zeichen oder ein Emoji belegt jeweils ein `_`. Die Maskierungsprüfung erfolgt vor der Wildcard-Prüfung, sodass `ESCAPE '%'` ein echtes Prozentzeichen finden kann. Für eine vollständige Unicode-Zusammenfassung von Groß- und Kleinschreibung wandeln Sie zunächst beide Seiten in Kleinschreibung um und verwenden anschließend `like_match`.

## Kompromisse

`LIKE` behält nur die Rückverfolgungsposition des letzten `%` bei; das Zurückgehen erfolgt ausschließlich vorwärts. Bei einem festen Muster wächst der Zeitaufwand linear mit der Textlänge und überschreitet im schlimmsten Fall nicht das Produkt aus Textlänge und Musterlänge. Führende Literale werden in einem einzigen Slice-Vergleich geprüft; auf `%` folgende, groß-/kleinschreibungsempfindliche zusammenhängende Literale werden in einer einzigen Zeichensuche lokalisiert.

Auch Byte-Wildcards speichern nur die Position der letzten Wildcard variabler Länge, doch beim Zurückgehen können Musternachläufe wiederholt verglichen werden, was bei langen Mustern und wiederholten Eingaben den Zeitaufwand erhöht.

Beide Verfahren eignen sich für kurze Muster und kurze Texte. Wenn dasselbe Muster wiederholt auf sehr langen Texten angewendet werden soll, sollten stattdessen invertierte Indizes oder vorkompilierte reguläre Ausdrücke verwendet werden.
