# fsst_str

Komprimierbibliothek für kurze Zeichenketten auf Basis des FSST-Algorithmus mit statischer Symboltabelle; unterstützt die unabhängige Dekompression einzelner Einträge sowie den Einsatz in Umgebungen ohne Standardbibliothek.

Geeignet für kurzformige Texte mit hoher Wiederholungsrate, z. B. URLs, Pfadangaben, Mandantenschlüssel und Logfelder.

Mit [fearless_simd](https://crates.io/crates/fearless_simd) wird das Scannen von Escape-Bytes realisiert; bei Datenblöcken ohne Escape-Sequenzen wird ein verzweigungsfreier Symbol-Kopierpfad durchlaufen.

${ ./bench.md }

## Merkmale

- Zufallszugriff auf die Dekompression einzelner kurzer Zeichenketten, ohne den gesamten Datenblock entpacken zu müssen
- Mehrstufiges iteratives Training der statischen Symboltabelle, Auswahl häufiger kurzer Zeichenketten nach Einsparpotenzial
- Deterministische kompakte Serialisierung der Symboltabelle mit strikter Formatprüfung; beschädigte Eingaben liefern einen Fehler, ohne einen Absturz auszulösen
- Die Escape-Erkennung nutzt portables, sicheres SIMD; die Laufzeit-Erkennung der Befehlssatzarchitektur ist standardmäßig aktiviert. Nach Deaktivierung der Standard-Features ist die Bibliothek in Umgebungen ohne Standardbibliothek einsetzbar.
- Kein unsicherer Code, keine zusätzlichen Laufzeitabhängigkeiten

## Verwendungsdemo

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // Statische Symboltabelle aus Stichproben trainieren
  let compressor = Compressor::train(&sample_li);
  // Symboltabelle serialisieren und Deserialisierung strikt prüfen
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Ausgabe-Puffer für Kompression und Dekompression wiederverwenden
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## Schnittstellendokumentation

### Compressor

- `train`: Nimmt einen Stichproben-Slice entgegen, führt mehrstufiges iteratives Training durch und instanziert den Kompressor
- `compress`: Leert den Ausgabe-Puffer und schreibt den komprimierten Byte-Stream, um zyklische Wiederverwendung zu ermöglichen
- `compress_vec`: Komprimiert und gibt ein neu alloziertes Byte-Array zurück
- `decompressor`: Erzeugt einen unabhängigen Dekompressor, der dieselbe Symboltabelle teilt
- `symbol_count`: Gibt die Anzahl der in der aktuellen Symboltabelle erfassten Symbole zurück

### Decompressor

- `to_bytes`: Exportiert die Symboltabelle als deterministische Byte-Sequenz
- `from_bytes`: Lädt die Symboltabelle nach Überprüfung von Magiezahl, Version, Länge und Lastgrenzen
- `decompress`: Leert den Ausgabe-Puffer und führt eine einzelne unabhängige Dekompression aus
- `decompress_vec`: Dekomprimiert und gibt ein neu alloziertes Byte-Array zurück
- `symbol_count`: Gibt die Anzahl der in der aktuellen Symboltabelle erfassten Symbole zurück

### Error

- `InvalidFormat`: Magiezahl, Version oder Byte-Layout am Ende ungültig
- `Truncated`: Tabellen-Metadaten, Tabellen-Inhalt oder Escape-Byte-Stream ist unvollständig
- `InvalidSymbolCode`: Der komprimierte Stream verweist auf eine Kodierung außerhalb des Gültigkeitsbereichs der aktuellen Symboltabelle
- `InvalidTable`: Die serialisierte Symboltabelle deklariert eine ungültige Symbollänge
