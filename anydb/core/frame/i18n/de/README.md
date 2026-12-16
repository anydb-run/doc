# anydb_frame

Adaptive Komprimierungsframes, die LZ4-Kodierung mit CRC32-Integritätsprüfungen für Datensätze, Seiten und Spill-Dateien bereitstellen.

Kurze und nicht komprimierbare Nutzdaten werden unverändert gespeichert; ein Frame wird nur dann hinzugefügt, wenn die Komprimierung tatsächlich einen Vorteil bringt. Der Frame-Header dokumentiert die ursprüngliche Länge sowie die IEEE CRC-32. Beim Entpacken werden die Magic Number, Version, Länge und Prüfsumme vollständig überprüft, wodurch Verkürzungen und Beschädigungen erkannt werden. Die standardmäßige Obergrenze für die dekomprimierte Ausgabe beträgt 64 MiB.

## Verwendung

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pack");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("unpack") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("compressible payloads are framed"),
}
```

Für Aufrufe mit hoher Frequenz denselben Puffer wiederverwenden:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Schnittstelle

- `Frame::pack_adaptive`: Kurze und nicht komprimierbare Nutzdaten werden unverändert zurückgegeben; rohe Nutzdaten, die mit der Frame-Magic-Number beginnen, werden stets in einen Frame verpackt, um sicherzustellen, dass die beiden Formen unterscheidbar sind.
- `Frame::pack_adaptive_into`: Schreibt in den Puffer des Aufrufers und verwendet den Kompressionspuffer über einen separaten `scratch`-Puffer wiederverwendend; bei wiederholter Komprimierung gleicher Größe wird der Puffer nicht mehr auf null gesetzt.
- `Frame::unpack`: Nicht gerahmte Eingaben werden direkt als Borrowed zurückgegeben; gerahmte Eingaben werden dekomprimiert und als Owned-Bytes zurückgegeben.
