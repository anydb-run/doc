# anydb_frame

Adaptaj komprem-kadroj, provantaj LZ4-kodon kun CRC32-integreca kontrolado por registroj, paĝoj kaj superverŝaj dosieroj.

Mallongajn kaj nekomprimeblajn ŝarĝojn oni konservas senŝanĝe; kadron oni aldonas nur kiam komprimado vere profitigas. La kadrokapo registras la originalan longon kaj IEEE CRC-32; dum elpakado oni kontrolas la magian nombron, version, longon kaj kontrolsumon, tiel detektante troigon kaj damaĝon. La defaŭlta supra limo de la malkomprimata rezulto estas 64 MiB.

## Uzo

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Pakado");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Elpakado") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Komprimebla ŝarĝo ricevos kadron"),
}
```

Por oftaj alvokoj oni povas reuzi la saman buferon:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Pakado");
```

## Interfaco

- `Frame::pack_adaptive`: mallongajn kaj nekomprimeblajn ŝarĝojn ĝi redonas senŝanĝe; originalaj ŝarĝoj komenciĝantaj per la kadromagia numero ĉiam ricevas kadron, por ke la du formoj restu distingebloj.
- `Frame::pack_adaptive_into`: ĝi skribas en la buferon de la alvokanto kaj reuzas la komprimbuferon per aparta `scratch`; kiam oni plurfoje komprimas datenojn de la sama grandeco, la bufero ne plu estas nuligata.
- `Frame::unpack`: senkadroan enigaĵon ĝi rekte pruntedonas; se enigaĵo havas kadron, ĝi malkomprimas ĝin kaj redonas proprajn bajtojn.
