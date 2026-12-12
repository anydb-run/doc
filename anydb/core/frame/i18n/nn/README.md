# anydb_frame

Adaptiv komprimeringsrammar gir LZ4-koding med CRC32-integritetskontroll for postar, sider og overskrivingfil.

Korte og ikkje-komprimerbare belastningar blir lagde uendra, og ein ramme blir berre lagt til når komprimeringa faktisk gir ein fordel. Rammehovudet registrerer opphavleg lengd og IEEE CRC-32, og ved udpakking blir magittal, versjon, lengd og kontrollsum kontrollera på same måte, slik at avkorting og skadar kan oppdagast. Standard øvre grense for dekoda resultat er 64 MiB.

## Bruk

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pakking");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("udpakking") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Komprimerbar belastning får ei ramme"),
}
```

Ved hyppige kall kan den same bufferten brukast på nytt:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pakking");
```

## Grensesnitt

- `Frame::pack_adaptive`: Kort og ikkje-komprimerbare belastningar blir returnert uendra; opphavleg belastning som byrjar med ramme-magittalet får alltid ei ramme, slik at dei to formene kan skiljast.
- `Frame::pack_adaptive_into`: Skriv til bufferten til kallaren, og gjenbruk komprimeringsbufferten med ein eigen `scratch`; når same storleik blir komprimert fleire gonger, blir han ikkje nullstilt på nytt.
- `Frame::unpack`: Inndata utan ramme blir lånt direkte; inndata med ramme blir dekoda og returnerar sine eigne bytear.
