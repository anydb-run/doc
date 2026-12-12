# anydb_frame

Adaptiivne kompressioonikaader pakub salvestistele, lehtedele ja ülevoolufailidele LZ4-kodeeringut koos CRC32 terviklikkuse kontrolliga.

Lühikesed ja komprimeerimatud koormused salvestatakse muutumatul kujul ning kaader lisatakse ainult siis, kui kompressioon toob tõeliselt kasu. Kaadripääl salvestatakse algne pikkus ja IEEE CRC-32; dekodeerimise ajal kontrollitakse ühtselt maagilist numbrit, versiooni, pikkust ja kontrollsummat, et tuvastada katkestused ja kahjustused. Dekompressiooni tulemuse vaikimisi ülempiir on 64 MiB.

## Kasutamine

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Pakkimine");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Lahapakkimine") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Komprimeeritav koormus lisab kaadri"),
}
```

Sagedaste kõnede korral saab sama puhvrit taaskasutada:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Pakkimine");
```

## Liidesed

- `Frame::pack_adaptive`: lühikesed ja komprimeerimatud koormused tagastatakse muutumatul kujul; kaadrimaagilisest numbrist algavale algsele koormusele lisatakse alati kaader, et tagada nende kahe vormi eristatavus.
- `Frame::pack_adaptive_into`: kirjutab kõneleja puhvrisse ja taaskasutab kompressioonipuhvrit eraldi `scratch`-objektiga; sama suurusega andmete korduval komprimeerimisel ei lähtestata puhvrit enam uuesti.
- `Frame::unpack`: kaadrita sisend laenutatakse otse, kaadriga sisend dekompressitakse ja tagastatakse seejärel iseseisva baitide hulga kujul.
