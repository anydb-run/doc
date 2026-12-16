# anydb_frame

Aanpasbare saampersingsrame wat LZ4-kodering met CRC32-integriteitskontroles vir rekords, bladsye en oorstroomlêers verskaf.

Kort ladinge en onsaamperbare ladinge word ongewysig gestoor; 'n raam word slegs bygevoeg wanneer saampersing werklik 'n voordeel oplewer. Die raamkop registreer die oorspronklike lengte en IEEE CRC-32. By onpakking word die magiese getal, weergawe, lengte en kontrolesom almal geverifieer, wat inkorting en beskadiging opspoor. Die verstekmaksimum vir ontsaamperde uitvoer is 64 MiB.

## Gebruik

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

Vir hoë-frekwensie-aanroepe, hergebruik dieselfde buffer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Koppelvlak

- `Frame::pack_adaptive`: Kort ladinge en onsaamperbare ladinge word ongewysig teruggegee; rou ladinge wat met die raam se magiese getal begin, word altyd ingeraam, wat verseker dat die twee vorme onderskei kan word.
- `Frame::pack_adaptive_into`: Skryf na die aanroeper se buffer en hergebruik die saampersingsbuffer deur middel van 'n afsonderlike `scratch`; wanneer dieselfde grootte herhaaldelik saamgepers word, word die buffer nie meer na nul gereset nie.
- `Frame::unpack`: Oningeraamde invoer word direk geleen; ingeraamde invoer word ontsaamper en as eienaarskap van bytes teruggegee.
