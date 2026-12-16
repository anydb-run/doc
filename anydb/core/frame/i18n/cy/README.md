# anydb_frame

Fframau cywasgu addasadwy, sy'n darparu codio LZ4 gyda phrofion cyfanrwydd CRC32 ar gyfer cofnodion, tudalennau a ffeiliau gwlani.

Caiff payloadau byr a phayloadau anghywasgadwy eu storio fel y maent; nid yw ffrâm yn cael ei ychwanegu ond pan fydd cywasgu'n rhoi budd go iawn. Mae pennawd y ffrâm yn cofnodi hyd gwreiddiol a CRC-32 IEEE. Wrth ddatgloi, gwirir y rhif hud, y fersiwn, yr hyd a'r swm gwiriad, gan ganfod torriad a difrod. Y rhagfyneg uchaf ar gyfer allbwn datgloi yw 64 MiB.

## Defnydd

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

Ar gyfer galwadau aml, aildefnyddiwch yr un byffer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Rhyngwyneb

- `Frame::pack_adaptive`: Caiff payloadau byr a phayloadau anghywasgadwy eu dychwelyd fel y maent; caiff payloadau craidd sy'n dechrau â rhif hud y ffrâm eu fframio bob amser, gan sicrhau y gellir gwahaniaethu rhwng y ddau ffurf.
- `Frame::pack_adaptive_into`: Ysgrifennir i byffer y galwr ac aildefnyddir y byffer cywasgu drwy `scratch` ar wahân; wrth gywasgu'r un maint droeon, nid yw'n ailsero'r byffer mwyach.
- `Frame::unpack`: Caiff mewnbwn heb ei fframio ei fenthyg yn uniongyrchol; caiff mewnbwn wedi'i fframio ei ddatgloi a'i ddychwelyd fel baidau perthynol.
