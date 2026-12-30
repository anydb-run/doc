# Binäre Kodierung und Dekodierung von Dezimalzahlen

Konvertierung zwischen dem binären Zahlenformat von PostgreSQL und Dezimalkoeffizienten. Es werden nur die Inhalte der Felder gelesen und geschrieben; die Längenpräfixe werden vom Aufrufer behandelt. Häufig verwendete ganzzahlige Koeffizienten werden direkt im Stack gruppiert, bei der Dekodierung wird die Eingabe ausgeliehen, und eine Dezimalzeichenfolge wird erst erstellt, wenn der Wert den Bereich ganzer Zahlen überschreitet.

Dieses Paket verarbeitet `NUMERIC`. Datum, Uhrzeit und Intervalle werden von [pg_temporal_wire](../../../pg_temporal_wire) im selben Arbeitsbereich behandelt. Konvertierungen von Datenbanktypen sowie die Zuordnung von Protokollfehlern verbleiben in `db/pg/proto`.

## Verwendung

```rust
use pg_numeric_wire::Numeric;

fn main() {
  let mut buf = Vec::new();
  Numeric::write_i128(&mut buf, -12345, 2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(-12345, 2));
  buf.clear();
  Numeric::write_coefficient(&mut buf, "123", -2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(12300, 0));
}
```

Der Koeffizient wird mit zehn hoch dem negativen Skalenexponenten multipliziert, um den tatsächlichen Wert zu erhalten. `write_i128` akzeptiert eine nichtnegative Skala, während `write_coefficient` eine Dezimalzahlzeichenfolge mit optionalem Vorzeichen akzeptiert und auch negative Skalen unterstützt. `Special::write` schreibt Nicht-Zahlen oder positives bzw. negatives Unendlich. Das Schreiben erfolgt an den vorhandenen Puffer angehängt; bei ungültigen Parametern bleibt der ursprüngliche Inhalt erhalten.

`Numeric::decode` validiert den gesamten Datenbereich und gibt den ganzzahligen Koeffizienten und die Skala, einen exakten Dezimaltext oder einen Spezialwert zurück. Die angezeigte Skala beträgt höchstens 16383, das Gewicht ist eine vorzeichenbehaftete Kurzintegerzahl und die Anzahl der Gruppen eine vorzeichenlose Kurzintegerzahl. Überflüssige Bytes, ungültige Gruppen sowie von Null verschiedene Ziffern, die die angezeigte Genauigkeit überschreiten, führen zu einem Fehler.
