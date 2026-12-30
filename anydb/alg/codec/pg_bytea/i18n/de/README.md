# Textuelle Kodierung und Dekodierung von Binärfeldern

Liest den hexadezimalen Text und den veralteten Escape-Text von Binärfeldern in PostgreSQL. Bei normalem Input wird der ursprüngliche Slice direkt geliehen, bei Escape-Input wird der Puffer des Aufrufers wiederverwendet. Beim Senden von Binärprotokollwerten können die ursprünglichen Bytes direkt übergeben werden.

## Verwendung

```rust
use pg_bytea::{decode, encode};

fn main() {
  let mut scratch = Vec::new();
  let text = encode(&[0, 92, 255]);
  assert_eq!(text, r"\x005cff");
  assert_eq!(decode(text.as_bytes(), &mut scratch).unwrap(), [0, 92, 255]);
  assert_eq!(decode(br"cat\000", &mut scratch).unwrap(), b"cat\0");
}
```

`write` fügt dem vorhandenen Puffer kleingeschriebenen hexadezimalen Text mit dem Präfix `\x` hinzu. `encode` gibt einen neuen String zurück. Ohne Präfix stehen `write_hex` oder `encode_hex` zur Verfügung. Um einen vorhandenen String ohne Präfix zu erweitern, dient `append_hex`.

`decode` akzeptiert die Präfixe `\x` oder `\X` und verlangt, dass jedes Byte durch zwei aufeinanderfolgende hexadezimale Ziffern dargestellt wird; Leerzeichen werden nicht übersprungen. Ohne Präfix steht ein doppelter Backslash für einen einzelnen Backslash, und dreistellige Oktal-Escapes sind nur im Bereich von `\000` bis `\377` zulässig. Bei Fehlern wird der Pufferinhalt geleert, die Kapazität jedoch beibehalten.

Für ein eigenständiges Halten des Ergebnisses wird `decode_owned` verwendet. Zur separaten Verarbeitung hexadezimaler Zahlen ohne Präfix dient `decode_hex`. Bei Arrays und importierten Dateien können äußere Escapes bereits verarbeitet sein; der Aufrufer sollte daher zunächst die Kodierungsebene des Feldes bestimmen.

Beim Ausgeben von hexadezimalem Text ohne Präfix in eine Datei oder an das Terminal kodiert `write_hex_to` schrittweise im Stack und schreibt maximal 512 Bytes pro Durchlauf; bei Schreibfehlern wird sofort zurückgegeben. Wenn bei der Analyse nur ein- oder zweistellige hexadezimale Ziffern als Escapes erlaubt sind, wird `hex_digit` zum Lesen einzelner Zeichen verwendet; Groß- und Kleinschreibung sind beide zulässig.
