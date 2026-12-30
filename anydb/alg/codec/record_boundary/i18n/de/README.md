# Scannen von Datensatzgrenzen über Blockgrenzen hinweg

Ort vollständige Datensätze in einem willkürlich aufgeteilten Byte-Stream. Der Scanner behält den Zustand für Feldanfänge, Anführungszeichen und Escapes bei, speichert keine Eingabedaten und weist keinen Speicher zu. Geeignet für das blockweise Lesen von getrenntem Text oder die zeilenweise Übertragung kodierter Datensätze.

## Verwendung

```rust
use record_boundary::Scanner;

fn main() {
  let mut scan = Scanner::csv(b',', b'"', b'"');
  assert_eq!(scan.feed(b"1,\"two\n"), None);
  assert_eq!(scan.feed(b"lines\"\nnext"), Some(7));
  let mut row = scan.split(b"a,b\r\nc,d");
  assert_eq!(row.next(), Some(&b"a,b\r\n"[..]));
  assert_eq!(row.next(), Some(&b"c,d"[..]));
}
```

`Scanner::csv` empfängt nacheinander das Trennzeichen, die Anführungszeichen und das Escape-Zeichen. Nur Anführungszeichen am Feldanfang aktivieren die Anführungszeichenbehandlung. Sind Anführungszeichen und Escape-Zeichen identisch, stehen zwei aufeinanderfolgende Anführungszeichen für ein wörtliches Anführungszeichen. Dies wird auch dann korrekt erkannt, wenn die beiden Bytes zu unterschiedlichen Datenblöcken gehören. `Scanner::text` überspringt ein Byte nach einem Escape-Zeichen.

`feed` empfängt nur den noch nicht gescannten Teil. Die zurückgegebene Länge wird vom Startpunkt des aktuellen Slice berechnet und schließt den abschließenden Zeilenumbruch ein. Beim Erreichen einer Grenze wird der Zustand automatisch zurückgesetzt; der verbleibende Slice kann weitergegeben werden. `None` bedeutet, dass der aktuelle Block aufgebraucht ist; der Zustand bleibt erhalten, um den nächsten Block zu verarbeiten. Rufen Sie `reset` auf, um den aktuellen Datensatz abzubrechen.

`split` entlehnt Datensätze direkt aus dem vollständigen Puffer und behält den Zeilenabschluss sowie den letzten Abschnitt ohne Zeilenumbruch bei. Es teilt lediglich die Grenzen auf. Ob am Ende der Eingabe unvollständige Anführungszeichen akzeptiert werden und wie Feldfehler gemeldet werden, entscheidet der übergeordnete Parser.
