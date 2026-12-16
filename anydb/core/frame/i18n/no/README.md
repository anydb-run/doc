# anydb_frame

Adaptive komprimeringsrammer som tilbyr LZ4-koding med CRC32-integritetskontroller for poster, sider og spillfiler.

Korte nyttelaster og ukomprimerbare nyttelaster lagres uendret; en ramme legges bare til når komprimering faktisk gir en fordel. Rammeoverskriften registrerer den opprinnelige lengden og IEEE CRC-32. Ved udpakking verifiseres magisk tall, versjon, lengde og kontrollsum, noe som oppdager avkortning og korrupt data. Standardmaksimum for udpakket utdata er 64 MiB.

## Bruk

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

Ved hyppige anrop gjenbrukes samme buffer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Grensesnitt

- `Frame::pack_adaptive`: Korte nyttelaster og ukomprimerbare nyttelaster returneres uendret; rå nyttelaster som begynner med ramme-magisk tall pakkes alltid inn i en ramme, slik at de to formene kan skilles.
- `Frame::pack_adaptive_into`: Skriver til kallerens buffer og gjenbruker komprimeringsbufferen via en separat `scratch`; ved gjentatt komprimering av samme størrelse nullstilles ikke bufferen lenger.
- `Frame::unpack`: Uinnrammet inndata lånes direkte; innrammet inndata dekompreses og returneres som eide byteer.
