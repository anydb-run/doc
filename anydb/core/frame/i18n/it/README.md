# anydb_frame

Frame di compressione adattiva: forniscono codifica LZ4 con verifica di integrità CRC32 per record, pagine e file di overflow.

I carichi brevi e non comprimibili vengono conservati invariati; i frame vengono aggiunti solo quando la compressione offre un vantaggio concreto. L'intestazione del frame registra la lunghezza originale e il CRC-32 IEEE; durante lo unpacking vengono verificati in modo unificato il magic number, la versione, la lunghezza e la checksum, consentendo di individuare troncamenti e corruzioni. Il limite predefinito per il risultato della decompressione è 64 MiB.

## Utilizzo

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("compattamento");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("estrazione") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("i carichi comprimibili ricevono un frame"),
}
```

Per chiamate ad alta frequenza è possibile riutilizzare lo stesso buffer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("compattamento");
```

## Interfaccia

- `Frame::pack_adaptive`: restituisce invariati i carichi brevi e non comprimibili; a tutti i carichi originali che iniziano con il magic number del frame viene aggiunto un frame, garantendo la distinguibilità tra le due forme.
- `Frame::pack_adaptive_into`: scrive nel buffer del chiamante e riutilizza il buffer di compressione tramite un `scratch` separato; alla ripetuta compressione della stessa dimensione, il buffer non viene più azzerato.
- `Frame::unpack`: per gli input senza frame restituisce un borrow diretto; per gli input con frame, dopo la decompressione restituisce i byte di proprietà.
