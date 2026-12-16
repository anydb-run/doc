# anydb_frame

Adaptive komprimeringsrammer, der leverer LZ4-kodning med CRC32-integritetskontroller for poster, sider og spillfiler.

Korte nyttelaster og ukomprimerbare nyttelaster gemmes uændrede; en ramme tilføjes kun, når komprimering faktisk giver en fordel. Rammeoverskriften registrerer den oprindelige længde og IEEE CRC-32. Ved udpakning verificeres magital, version, længde og kontrolsum, hvilket opdager afkortning og beskadigelse. Standardmaksimum for udpakket output er 64 MiB.

## Brug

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

Til hyppige kald genbruges den samme buffer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Grænseflade

- `Frame::pack_adaptive`: Korte nyttelaster og ukomprimerbare nyttelaster returneres uændrede; rå nyttelaster, der begynder med ramme-magitallet, indrammes altid, så de to former kan skelnes fra hinanden.
- `Frame::pack_adaptive_into`: Skriver til kalders buffer og genbruger komprimeringsbufferen via en separat `scratch`; ved gentagen komprimering af samme størrelse nulstilles bufferen ikke længere.
- `Frame::unpack`: Uindrammet input lånes direkte; indrammet input dekomprimeres og returneres som ejede bytes.
