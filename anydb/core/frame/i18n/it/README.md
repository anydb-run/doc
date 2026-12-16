# anydb_frame

Frame di compressione adattiva, che forniscono codifica LZ4 con controlli di integrità CRC32 per record, pagine e file di spill.

I payload brevi e quelli non comprimibili vengono archiviati così come sono; un frame viene aggiunto solo quando la compressione produce effettivamente un vantaggio. L'intestazione del frame registra la lunghezza originale e il CRC-32 IEEE. Alla decompressione, vengono verificati il numero magico, la versione, la lunghezza e il checksum, rilevando troncamenti e corruzioni. Il massimo predefinito per l'output decompresso è 64 MiB.

## Utilizzo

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

Per chiamate ad alta frequenza, riutilizzare lo stesso buffer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Interfaccia

- `Frame::pack_adaptive`: I payload brevi e quelli non comprimibili vengono restituiti così come sono; i payload grezzi che iniziano con il numero magico del frame vengono sempre incapsulati in un frame, garantendo che le due forme possano essere distinte.
- `Frame::pack_adaptive_into`: Scrive nel buffer del chiamante e riutilizza il buffer di compressione tramite un `scratch` separato; quando si comprime ripetutamente alla stessa dimensione, non azzera più il buffer.
- `Frame::unpack`: L'input non incapsulato viene restituito direttamente tramite borrow; l'input incapsulato viene decompresso e restituito come byte con ownership.
