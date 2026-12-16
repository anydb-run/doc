# anydb_frame

Adaptivaj kunpremaj kadroj, kiuj provizas LZ4-kodadon kun CRC32-integrecaj kontroloj por registroj, paĝoj kaj elverŝaj dosieroj.

Malpezaj kaj nekunpremeblaj ŝarĝoj estas konservitaj senŝanĝe; kadro estas aldonita nur kiam kunpremo efektive donas avantaĝon. La kadrakapo registras la originalan longon kaj IEEE CRC-32. Dum malkomprimado, la magia nombro, versio, longo kaj kontrolsumo estas ĉiuj kontrolataj, tiel detektante trankutadon kaj difekton. La defaŭlta maksimumo por malkomprimita eligo estas 64 MiB.

## Uzado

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

Por alvokoj kun alta frekvenco, reuzu la saman buferon:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Interfaco

- `Frame::pack_adaptive`: Malpezaj kaj nekunpremeblaj ŝarĝoj estas redonitaj senŝanĝe; krudaj ŝarĝoj komenciĝantaj per la magia nombro de la kadro estas ĉiam enkadrigitaj, certigante ke la du formoj povas esti distingitaj.
- `Frame::pack_adaptive_into`: Skribas en la buferon de la alvokanto kaj reuzas la kunpreman buferon per aparta `scratch`; kiam la sama grandeco estas plurfoje kunpremata, ĝi ne plu nuligas la buferon.
- `Frame::unpack`: Senkadra enigaĵo estas rekte pruntata; enkadrigita enigaĵo estas malkomprimata kaj redonata kiel posedataj bajtoj.
