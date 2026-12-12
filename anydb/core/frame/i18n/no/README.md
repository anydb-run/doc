# anydb_frame

Adaptiv komprimeringsramme som gir LZ4-koding med CRC32-integritetskontroll for poster, sider og overflow-filer.

Korte og ukomprimerbare laster lagres uendret; en ramme legges bare til når komprimeringen faktisk gir en gevinst. Rammehodet registrerer den opprinnelige lengden og IEEE CRC-32. Ved udpakking kontrolleres magisk tall, versjon, lengde og kontrollsum sammen, slik at avkortning og skade kan oppdages. Standardøvre grense for dekomprimert resultat er 64 MiB.

## Bruk

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pakking");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("udpakking") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("komprimerbare laster får en ramme"),
}
```

Ved hyppige anrop kan den samme bufferten gjenbrukes:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pakking");
```

## Grensesnitt

- `Frame::pack_adaptive`: Korte og ukomprimerbare laster returneres uendret; rå laster som begynner med ramme-magisk tall får alltid en ramme, slik at de to formene kan skilles.
- `Frame::pack_adaptive_into`: Skriver til kallerens buffert og gjenbruker komprimeringsbufferten med en separat `scratch`; ved gjentatt komprimering av samme størrelse nullstilles den ikke på nytt.
- `Frame::unpack`: Uinnpakket inndata lånes direkte; inndata med ramme dekomprimeres og returneres som egne bytes.
