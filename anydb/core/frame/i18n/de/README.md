# anydb_frame

Adaptive Frame-Komprimierung, die für Aufzeichnungen, Seiten und Overflow-Dateien eine LZ4-Kodierung mit CRC32-Integritätsprüfung bereitstellt.

Kurze und nicht komprimierbare Nutzlasten werden unverändert gespeichert; ein Frame wird nur hinzugefügt, wenn die Komprimierung tatsächlich einen Vorteil bringt. Der Frame-Kopf speichert die ursprüngliche Länge und IEEE CRC-32. Beim Entpacken werden Magic Number, Version, Länge und Prüfsumme einheitlich geprüft, um abgeschnittene oder beschädigte Daten zu erkennen. Die standardmäßige Obergrenze für das Dekompressionsergebnis beträgt 64 MiB.

## Verwendung

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Verpacken");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Entpacken") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Komprimierbare Nutzlasten fügen einen Frame hinzu"),
}
```

Bei häufigen Aufrufen kann derselbe Puffer wiederverwendet werden:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Verpacken");
```

## Schnittstellen

- `Frame::pack_adaptive`: Kurze und nicht komprimierbare Nutzlasten werden unverändert zurückgegeben; bei Roh-Nutzlasten, die mit einer Frame-Magic-Number beginnen, wird stets ein Frame hinzugefügt, um die beiden Formate unterscheidbar zu halten.
- `Frame::pack_adaptive_into`: Schreibt in den vom Aufrufer bereitgestellten Puffer und verwendet einen separaten `scratch`-Puffer zur Wiederverwendung des Komprimierungspuffers; bei wiederholter Komprimierung derselben Größe wird der Puffer nicht erneut zurückgesetzt.
- `Frame::unpack`: Eingaben ohne Frame werden direkt als Borrowed-Objekt zurückgegeben; Eingaben mit Frame werden nach der Dekompression als eigener Byte-Block zurückgegeben.
