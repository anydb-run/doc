# Schätzung der Häufigkeit in einem Stream

`freq_sketch` schätzt die Auftretenshäufigkeit von Byte-Schlüsseln mit festem Speicherplatz. Die ursprünglichen Schlüssel müssen nicht gespeichert werden; es unterstützt das einmalige Schreiben einer Wiederholungszahl sowie die Zusammenführung verschiedener Partitionen unter derselben Konfiguration.

## Verwendung

Beispiel: Zählt die Auftretenshäufigkeit desselben Produkts in zwei Partitionen.

```rust
use freq_sketch::Sketch;

fn main() {
  let mut left = Sketch::<2048, 4>::default();
  left.add(b"apple", 7);
  let mut right = Sketch::default();
  right.add(b"apple", 3);
  left.merge(&right);
  assert_eq!(left.total(), 10);
  assert_eq!(left.estimate(b"apple"), 10);
}
```

## Parameterauswahl

- `Sketch<W, D>` besteht aus D Zeilen mit jeweils W vorzeichenlosen Zählern und belegt 4 × W × D Byte Zählraum. Die Zeilenbreite muss eine Zweierpotenz größer als 1 sein, die Zeilenanzahl muss positiv sein. Die Summe aller Zeilenindizes darf höchstens 64 Bit beanspruchen; die Größe wird zur Kompilierzeit überprüft.
- `add` und `estimate` berechnen für den Schlüssel nur einen Hashwert. Jede Zeile verwendet nicht überlappende Bitbereiche zur Slotauswahl; bei der Abfrage wird der kleinste Zählerwert aller Zeilen genommen. Hashkollisionen können das Ergebnis nach oben verschieben. Bei fester Zeilenanzahl verringert eine größere Zeilenbreite in der Regel die Kollisionen.
- `add_hash` und `estimate_hash` verwenden einen bereits vorhandenen gleichmäßigen Hashwert. Fortlaufend nummerierte Werte können nicht direkt als Hashwert verwendet werden. Alle Partitionen, Abfragen und Aktualisierungen müssen dieselbe Kodierung, denselben Hashalgorithmus und denselben Seed verwenden.
- `merge` addiert die Werte nach Slots; die Gewichte desselben Schlüssels in den Partitionen werden zusammengezählt. Mehrfaches Zusammenführen führt zu Doppelzählung. Sobald ein Slot `u32::MAX` erreicht, hört er auf zu wachsen; Häufigkeiten darüber hinaus können unterschätzt werden. `total` summiert das Gesamtgewicht unabhängig; sobald `u64::MAX` erreicht ist, hört es auf zu wachsen.

Aktualisierungen und Abfragen greifen jeweils auf D Slots zu; beim Zusammenführen wird die gesamte Zählertabelle durchlaufen.

## Speichern und Wiederherstellen

`write` hängt am Byte-Puffer das Gesamtgewicht, die Zählerbreite und die Gruppenzählung an. Für jeweils acht Slots zeigt ein Byte die Nicht-Null-Positionen an; es werden ausschließlich Nicht-Null-Werte geschrieben. Die gesamte Tabelle wird je nach Maximalwert mit ein bis vier Bytes im Little-Endian-Format kodiert.

`read` liest eine vollständige Momentaufnahme ein und validiert Länge sowie das Gewicht jeder Zeile. Nach Sättigung der Zähler kann die Zeilensumme geringer sein als das Gesamtgewicht. Der Aufrufer ist verantwortlich dafür, die Grenzen der Momentaufnahme festzuhalten und Zeilenanzahl, Zeilenbreite, Schlüsselkodierung und Hashalgorithmus konsistent zu lassen. Nach der Wiederherstellung können Aktualisierungen und Zusammenführungen fortgesetzt werden.
