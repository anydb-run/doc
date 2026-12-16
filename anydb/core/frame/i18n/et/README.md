# anydb_frame

Adaptiivsed kompressiooniraamid, mis pakuvad LZ4-kodeeringut koos CRC32 terviklikkusekontrollidega rekordite, lehekülgede ja ülekannefailide jaoks.

Lühikesed ja komprimeerimatud kasuload salvestatakse muutumatuna; raam lisatakse ainult siis, kui kompressioon annab tegelikult kasu. Raami päises salvestatakse algne pikkus ja IEEE CRC-32. Pakkide lahutamisel kontrollitakse maagilist numbrit, versiooni, pikkust ja kontrollsummat, avastades kärpimist ja riket. Vaikimisi maksimaalne dekompressitud väljundi suurus on 64 MiB.

## Kasutamine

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

Sagedaste kõnede korral kasutage sama puhvrit uuesti:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Liides

- `Frame::pack_adaptive`: Lühikesed ja komprimeerimatud kasuload tagastatakse muutumatuna; toorkasuload, mis algavad raami maagilise numbriga, raamitakse alati, tagades, et neid kahte vormi saab eristada.
- `Frame::pack_adaptive_into`: Kirjutab kõneleja puhvrisse ja kasutab kompressioonipuhvrit uuesti eraldi `scratch` puhvri kaudu; sama suurusega andmete korduval kompressimisel ei nullita puhvrit enam.
- `Frame::unpack`: Raamimata sisu laenutatakse otse; raamitud sisu dekompressitakse ja tagastatakse omandatud baitidena.
