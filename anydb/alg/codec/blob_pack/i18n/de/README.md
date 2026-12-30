# blob_pack

Immutable-Packed-Volume-Bibliothek für Objektspeicher- und Key-Value-Log-Szenarien mit massenhaft kleinen Dateien, in reinem sicheren Rust implementiert und `no_std`-fähig. Kombiniert [ptr_mph](https://crates.io/crates/ptr_mph) und [eliasfano](https://crates.io/crates/eliasfano) zu einem kompakten Trailing-Index und gewährleistet über den doppelten CRC32C die Integrität und Falsch-Positiv-Freiheit einzelner Range-Reads.

Fügt Tausende kleiner Dateien entlang von Ausrichtungsgrenzen zu schreibgeschützten Packed Volumes zusammen, eliminiert den massiven Inode-Overhead des darunterliegenden Dateisystems und stellt einen rein zustandslosen Compaction-Picker zur Platzverbreiterungs-Verwertung bereit.

## Features

- Ausgerichtete Append-Write: `PackBuilder` unterstützt Potenzen-Ausrichtung von 64 Byte bis 64 KiB und kapselt pro Eintrag Sequenznummer, Länge und CRC32C-Prüfkopf
- Kompakter Trailing-Index: Wiederverwendung des Minimal-Perfect-Hashing von [ptr_mph](https://crates.io/crates/ptr_mph) und der monotonen Offset-Kodierung von [eliasfano](https://crates.io/crates/eliasfano), ergänzt durch 48-Byte-`PackTrailer` mit doppeltem slicing-by-8-CRC32C
- Falsch-Positiv-freie Einzel-Range-Reads: `PackIndexRef::locate` und die vektorisierte Batch-Schnittstelle `locate_batch` liefern in konstanter Zeit Kandidaten-Intervalle für den Range-Read; `decode_needle_record` validiert Sequenznummer, Länge und CRC32C strikt – nicht vorhandene Keys erzeugen keine Falsch-Positiven
- Zero-Copy-Vollvolumen-Ansicht: `PackView` bietet das Nach-Nummer-Lesen und einen sequentiellen Verifizierungs-Iterator
- Deterministische Reclaim-Planung: `CompactionPicker` wählt Volumes innerhalb eines IO-Budgets nach steigender Überlebensrate, fallenden wiederherstellbaren Bytes und steigender Volume-Nummer
- Zero-`unsafe`-Implementierung, unterstützt `no_std` plus `alloc`

## Nutzungsdemo

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Kleine Objekte mit 64-Byte-Ausrichtung packen.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // In-Memory-Zero-Copy-Vollvolumen-Ansicht abfragen.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Remote-Single-Range-Read anhand von Trailer und Index simulieren.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Packed Volumes zur Reclaim-Verdichtung deterministisch auswählen.
  let stat_li = [
    PackStat {
      pack_id: 1,
      total_bytes: 1000,
      live_bytes: 900,
    },
    PackStat {
      pack_id: 2,
      total_bytes: 1000,
      live_bytes: 200,
    },
    PackStat {
      pack_id: 3,
      total_bytes: 1000,
      live_bytes: 400,
    },
  ];
  let pick_li = CompactionPicker::pick(
    &stat_li,
    CompactionPolicy {
      min_live_ratio_bps: 5_000,
      min_reclaim_bytes: 500,
      max_batch_bytes: 2_000,
    },
  );
  assert_eq!(pick_li, vec![2, 3]);
  println!("pack_bytes={} entries={} pick_li={pick_li:?}", raw.len(), view.index().len());
}
```

## Schnittstellenreferenz

- `PackBuilder`: Hängt kleine Objekte an und erzeugt eine unveränderliche Bytesequenz mit Body, Trailing-Index und Trailer
- `PackTrailer`: Ein- und Au decodierung eines festen 48-Byte-Trailers, Validierung von Magiezahl, Version, Reservierungsbits, Ausrichtung und CRC32C
- `PackIndexRef`: Zero-Copy-Ansicht, die nur Trailer und Trailing-Index per Verweis nutzt; stellt `locate` und `span_at_phys` bereit
- `PackView` und `PackIter`: Zero-Copy-Ansicht eines vollständigen Packed Volumes und sequentieller Verifizierungs-Iterator
- `decode_needle_record`: Validiert die aus einem einzelnen Remote-Range-Read zurückgegebenen Sequenznummer, Länge und CRC32C
- `CompactionPicker`, `CompactionPolicy` und `PackStat`: Zustandsloser Reclaim-Volumen-Picker
- `Error`: Fehler-Enum für Build-, Parse- und Validierungsfehler; implementiert `Display` und `core::error::Error`
