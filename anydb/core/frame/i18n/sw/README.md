# anydb_frame

Frame za ukomboaji zenye mabadiliko, zinazotoa uwekaji wa LZ4 pamoja na ukaguzi wa uthabiti wa CRC32 kwa rekodi, kurasa, na faili za spill.

Payloads fupi na zisizoweza kukombolewa huhifadhiwa kama zilivyo; frame huongezwa tu ukomboaji unapotoa faida halisi. Kichwa cha frame hurekodi urefu wa awali na IEEE CRC-32. Wakati wa kufungua, namba ya magic, toleo, urefu, na checksum zote huhakikiwa, ikigundua ukataji na uharibifu. Kikomo cha chaguo-msingi cha matokeo yaliyofunguliwa ni 64 MiB.

## Matumizi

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

Kwa maitiko ya mara nyingi, tumia tena buffer ileile:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Kiolesura

- `Frame::pack_adaptive`: Payloads fupi na zisizoweza kukombolewa hurudishwa kama zilivyo; payloads za raw zinazoanza na namba ya magic ya frame huwekwa daima kwenye frame, ili kuhakikisha kuwa umbo hilo mbili linaweza kutofautishwa.
- `Frame::pack_adaptive_into`: Huandika ndani ya buffer ya mchamichaji na kutumia tena buffer ya ukomboaji kupitia `scratch` tofauti; inapokombolea mara nyingi ukubwa uleule, haiwezi tena sifuri buffer hiyo.
- `Frame::unpack`: Input isiyo na frame hutumiwa moja kwa moja; input yenye frame hufunguliwa na kurudishwa kama bytes zilizomilikiwa.
