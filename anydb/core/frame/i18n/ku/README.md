# anydb_frame

Çarçoveyên kompresyona adaptev, ku ji bo tomaran, rûpelan û pelên spillê şîfrekirina LZ4 bi kontrolên yekgirtina CRC32 pêşkêş dikin.

Barên kurt û barên ku nayên kompreskirin wek xwe tên hilanîn; tenê dema ku kompresyon bi rastî feydeyek peyda dike, çarçoveyek tê zêdekirin. Sernavê çarçoveyê dirêjahiya orîjînal û IEEE CRC-32 tomar dike. Di dema vekirina çarçoveyê de, hejmara efsanewî, guhertoyê, dirêjahî û checksum hemû tên piştrastkirin, bi vî awayî kurtbûn û xerabûn tên tespîtkirin. Herî zêdeya standard ji bo derana vekirî 64 MiB e.

## Bikaranîn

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

Ji bo bangkirinên bi frekansa bilind, heman bufferê ji nû ve bi kar bînin:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Navrû

- `Frame::pack_adaptive`: Barên kurt û barên ku nayên kompreskirin wek xwe tên vegerandin; barên raw ên ku bi hejmara efsanewî ya çarçoveyê dest pê dikin her tim tên çarçovekirin, da ku her du form ji hev bên veqetandin.
- `Frame::pack_adaptive_into`: Di buffera bangker de dinivîse û buffera kompresyonê bi rêya `scratch`eke cuda ji nû ve bi kar tîne; dema ku heman mezinahî bi berdewamî tê kompreskirin, êdî bufferê ji nû ve sifir nake.
- `Frame::unpack`: Daneyên bêçarçove rasterast tên deynkirin; daneyên çarçovekirî tên dekompreskirin û wek byteyên xwedî tên vegerandin.
