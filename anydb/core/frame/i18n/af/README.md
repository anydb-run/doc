# anydb_frame

Adaptiewe kompressierame bied LZ4-kodering met CRC32-integriteitsverifikasie vir rekords, bladsye en oorstroomlêers.

Kort en onkomprimeerbare data word onveranderd gestoor; ’n raam word slegs bygevoeg wanneer kompressie werklik voordeel inhou. Die raamkop teken die oorspronklike lengte en IEEE CRC-32 aan. By ontpakking word die magiese getal, weergawe, lengte en kontrolesom eenvormig geverifieer, wat afkapping en beskadiging kan opspoor. Die versteklimiet vir die gedecomprimeerde resultaat is 64 MiB.

## Gebruik

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Verpak");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Ontpak") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Komprimeerbare data sal ’n raam byvoeg"),
}
```

Hoëfrekwensie-oproepe kan dieselfde buffer hergebruik:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Verpak");
```

## Koppelvlak

- `Frame::pack_adaptive`: Kort en onkomprimeerbare data word onveranderd terugbesorg; oorspronklike data wat met ’n raammagiese getal begin, word altyd van ’n raam voorsien, sodat die twee vorme onderskei kan word.
- `Frame::pack_adaptive_into`: Skryf na die aanroeper se buffer en hergebruik die kompressiebuffer met ’n aparte `scratch`; wanneer dieselfde grootte herhaaldelik gekomprimeer word, word dit nie weer skoongemaak nie.
- `Frame::unpack`: Invoer sonder ’n raam word direk geleen; invoer met ’n raam word gedecomprimeer en die eie byte word terugbesorg.
