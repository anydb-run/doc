# anydb_frame

Mga adaptive compression frame na nagbibigay ng LZ4 encoding na may CRC32 integrity checks para sa mga record, page, at spill file.

Ang mga maikling payload at hindi ma-compress na payload ay iniimbak nang walang pagbabago; idadaragdag lamang ang isang frame kapag mayroon talagang pakinabang mula sa compression. Itinatala ng frame header ang orihinal na haba at IEEE CRC-32. Sa pag-unpack, sinusuri ang magic number, bersyon, haba, at checksum, na nakakatukoy ng pagkakaikli at pagkasira. Ang default na maximum para sa decompressed output ay 64 MiB.

## Paggamit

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

Para sa mga madalas na tawag, muling gamitin ang parehong buffer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Interfeys

- `Frame::pack_adaptive`: Ang mga maikling payload at hindi ma-compress na payload ay ibinabalik nang walang pagbabago; ang mga raw payload na nagsisimula sa frame magic number ay palaging binabalot sa frame, na tinitiyak na mapag-iiba ang dalawang anyo.
- `Frame::pack_adaptive_into`: Nagsusulat sa buffer ng tumatawag at muling ginagamit ang compression buffer sa pamamagitan ng hiwalay na `scratch`; kapag paulit-ulit na nagko-compress ng parehong sukat, hindi na nito ini-zero muli ang buffer.
- `Frame::unpack`: Ang hindi naka-frame na input ay direktang hinuhiram; ang naka-frame na input ay dina-decompress at ibinabalik bilang owned bytes.
