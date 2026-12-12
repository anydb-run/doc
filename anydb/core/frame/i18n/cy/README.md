# anydb_frame

Ffrâm cywasgu addasol, yn darparu codi LZ4 gyda gwirio cyfanrwydd CRC32 ar gyfer cofnodion, tudalennau a ffeiliau gormod.

Cadwyd llwythi byrion a llwythi anghywasgadwy fel y maent; dim ond pan fo cywasgu'n sicr yn buddiol ychwanegir ffrâm. Mae pen y ffrâm yn cofnodi'r hyd gwreiddiol a IEEE CRC-32; ar ddatgloi, gwirir y nifer magig, y fersiwn, yr hyd a'r swm wirio'n unedig, gan ganfod torgofnodi a difrod. Uchafswm rhagosodedig ar gyfer canlyniadau datgwasgu yw 64 MiB.

## Defnydd

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Pacio");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Datgloi") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Mae llwyth cywasgadwy yn cael ffrâm"),
}
```

Gall galwadau aml-dro aildefnyddio'r un byffer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Pacio");
```

## Rhyngwyneb

- `Frame::pack_adaptive`: Dychwylyddir llwythi byrion a llwythi anghywasgadwy fel y maent; ychwanegir ffrâm bob amser i lwth gwreiddiol sy'n dechrau â nifer magig y ffrâm, gan sicrhau bod y ddau ffurf yn wahaniaethadwy.
- `Frame::pack_adaptive_into`: Ysgrifennir i byffer y galwr, defnyddir `scratch` ar wahân i aildefnyddio byffer y cywasgu; wrth gywasgu maint yr un fath droeon, nid oes angen ailosod i sero.
- `Frame::unpack`: Caiff mewnbwn heb ffrâm ei fenthygu'n uniongyrchol; caiff mewnbwn â ffrâm ei ddatgwasgu a'i dychwelyd fel baid ei hun.
