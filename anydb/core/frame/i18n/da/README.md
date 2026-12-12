# anydb_frame

Adaptiv komprimeringsframes, der leverer LZ4-kodning med CRC32-integritetskontrol til optegnelser, sider og overflow-filer.

Korte og ukomprimerbare belastninger gemmes uændrede, og der tilføjes kun et frame, når komprimering faktisk giver en gevinst. Frame-headeren registrerer den oprindelige længde og IEEE CRC-32. Ved udpakning kontrolleres magisk nummer, version, længde og kontrolsum ensartet, så afkortning og beskadigelse kan opdages. Standardgrænsen for det dekomprimerede resultat er 64 MiB.

## Brug

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Pakning");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Udpakning") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Komprimerbare belastninger tilføjer et frame"),
}
```

Ved hyppige kald kan den samme buffer genbruges:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Pakning");
```

## Grænseflader

- `Frame::pack_adaptive`: Korte og ukomprimerbare belastninger returneres uændrede; oprindelige belastninger, der begynder med et framemagisk nummer, får altid et frame tilføjet, så de to former kan skelnes fra hinanden.
- `Frame::pack_adaptive_into`: Skriver til kalders buffer og genbruger komprimeringsbufferen via en separat `scratch`; ved gentagen komprimering af samme størrelse nulstilles den ikke længere.
- `Frame::unpack`: Input uden frame lånes direkte, mens input med frame returneres som selvstændige bytes efter dekomprimering.
