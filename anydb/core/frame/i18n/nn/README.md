# anydb_frame

Adaptive komprimeringsrammar som gjev LZ4-koding med CRC32-integritetskontrollar for postar, sider og spillfiler.

Korte nyttelaster og ikkje-komprimerbare nyttelaster blir lagrade uendra; ei ramme blir lagt til berre når komprimering faktisk gjev ein fordel. Rammehovudet registrerer den opphavlege lengda og IEEE CRC-32. Ved opnpakking blir magitaltala, versjon, lengd og kontrollsum alle verifiserte, noko som oppdagar avkorting og skade. Standardmaksimum for dekompimert utdata er 64 MiB.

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

Ved høgfrekvente kall, gjenbruk den same bufferten:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Grensesnitt

- `Frame::pack_adaptive`: Korte nyttelaster og ikkje-komprimerbare nyttelaster blir returnerte uendra; rå nyttelaster som byrjar med magitaltalen i ramma blir alltid lagde i ei ramme, slik at dei to formene kan skiljast frå kvarandre.
- `Frame::pack_adaptive_into`: Skriv inn i bufferten til kallar og gjenbruker komprimeringsbufferten via ein separat `scratch`; ved gjentaten komprimering av same storleik nullsting han ikkje bufferten på nytt.
- `Frame::unpack`: Inndata utan ramme blir lånt direkte; inndata med ramme blir dekompimert og returnert som eigde bytear.
