# anydb_frame

Adaptive na frame ng compression, na naglalaan ng LZ4 encoding na may CRC32 integrity check para sa mga record, page, at spill file.

Ang maikling payload at hindi compressible na payload ay iniimbak nang walang pagbabago; nagdadagdag ng frame lamang kapag may tunay na pakinabang ang compression. Itinatala ng frame header ang orihinal na haba at ang IEEE CRC-32. Sa pag-decode, pare-parehong sinusuri ang magic number, bersyon, haba, at checksum, kaya matutukoy ang pagkaputol at pagkasira. Ang default na limitasyon ng resulta ng decompression ay 64 MiB.

## Paggamit

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("I-package");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("I-unpack") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("May frame ang compressible na payload"),
}
```

Para sa madalas na pagtawag, maaaring muling gamitin ang iisang buffer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("I-package");
```

## Mga interface

- `Frame::pack_adaptive`: ibinabalik nang walang pagbabago ang maikling payload at hindi compressible na payload; palaging dinaragdagan ng frame ang orihinal na payload na nagsisimula sa frame magic number, para matiyak na mapag-iiba ang dalawang format.
- `Frame::pack_adaptive_into`: nagsusulat sa buffer ng tumatawag at muling ginagamit ang compression buffer gamit ang hiwalay na `scratch`; hindi na ito muling i-zero kapag paulit-ulit na compressin ang parehong sukat.
- `Frame::unpack`: direktang inuutang ang input na walang frame; para sa input na may frame, ibinabalik ang sariling byte pagkatapos ng decompression.
