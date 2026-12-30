# ordkey

Ordnungserhaltende bijektive Tupel-Schlüssel-Kodierungsbibliothek für Storage-Engines, Indexebenen und Objekt-Metadaten, mit Unterstützung für `no_std` und reinen sicheren Rust; beschleunigt Null-Byte-Scans und bitweise Invertierung über [fearless_simd](https://crates.io/crates/fearless_simd).

Erfüllt Injektivität, Präfixfreiheit und strikte ordnungserhaltende Isomorphie; beliebig zusammengefügte Tupel lassen sich eindeutig und umkehrbar dekodieren, ohne heuristische Trennzeichen oder Abbruch-Schätzungen.

## Merkmale

- Vollständige Ordnungszuordnung für numerische Werte fester Breite: deckt unsignierte Ganzzahltypen, vorzeicheninvertierte signierte Ganzzahltypen, IEEE-754-Gleitkomma in Totalorder sowie Boolesche Werte ab; zusätzlich wird eine strikt absteigende Variante mit bitweiser Invertierung unterstützt
- Variable Byte-Kodierung ohne Escape: im aufsteigenden Modus wird `0x00` als `0x00 0xFF` escapet und mit `0x00 0x00` terminiert; Eingaben ohne Null-Byte erzeugen lediglich 2 zusätzliche Bytes, der absteigende Modus entspricht dem exakten bitweisen Komplement
- Präzise Präfix-Obergrenze: `prefix_end` und `bytes_prefix_bounds` berechnen die kleinste gegenseitig ausschließende Obergrenze; eine Eingabe, die ausschließlich aus `0xFF` besteht, liefert explizit `None` zurück und vermeidet stilles Überlaufen
- Strikte normgerechte Dekodierung: `KeyCursor` und der Byte-Dekoder lehnen gekürzte Daten, ungültige Escapes, ungültige Boolesche Werte sowie Restbytes am Ende ab
- Vollständig ohne `unsafe` implementiert, lauffähig in einer `no_std`-Umgebung mit `alloc`

## Anwendungsbeispiel

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Kodierung des Versions-Tupels für ein zusammengesetztes Objekt: (Domain-Tag, Bucket-Nummer, Objektschlüssel, absteigender Zeitstempel).
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // Berechnung eines präzisen halboffenen Präfixintervalls zur Unterstützung des überspringenden Scans mit gefalteten Trennzeichen.
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## Schnittstellenbeschreibung

- `KeyEncoder`: Kettbar gestalteter Tupel-Kodierer, der auf- und absteigende Varianten grundlegender Typen sowie das Schreiben endender Byte-Strings und nicht terminierter Präfixe unterstützt
- `KeySink`: Abstraktion für den Kodierer-Ausgang; Standardimplementierung als `Vec<u8>`
- `KeyCursor`: Zero-Copy-sequentieller Dekoder; `finish` prüft streng, dass keine Restbytes am Ende vorhanden sind
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: Unabhängige Funktionen zur Kodierung und Dekodierung von Byte-Feldern
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: Funktionen zur Berechnung präziser halboffener Präfix-Obergrenzen, zum inkrementellen Vor-Ort-Update, zum direkten Nachfolger sowie zur Intervallberechnung
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: Allokiierungsfreie Kodierungs- und Dekodierungsfunktionen für Arrays fester Länge auf dem Stack
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: Hilfsfunktionen für vektorisierte Byte-Scans und bitweise Invertierung
- `Error`: Fehleraufzählung für Kodierungs- und Dekodierungsfehler; implementiert `Display` und `core::error::Error`
