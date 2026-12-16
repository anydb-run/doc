# anydb_frame

Eremu-konpresio adaptiboak, erregistroetarako, orrietarako eta spill fitxategietarako LZ4 kodetzea CRC32 osotasun-egiaztapenekin eskaintzen dutenak.

Zama laburrak eta konprimaezinak diren zama-eremuak berez gordetzen dira; eremu bat gehitzen da konpresioak benetako abantaila ematen duenean soilik. Eremuaren kabuak jatorrizko luzera eta IEEE CRC-32 erregistratzen ditu. Deskonprimatzean, zenbaki magikoa, bertsioa, luzera eta kontrol-suma egiaztatzen dira, mozketa eta usteltzea detektatzeko. Deskonprimatutako irteerarako gehieneko balio lehenetsia 64 MiB da.

## Erabilera

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pack");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("unpack") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("konprimagarri diren zama-eremuak markatuta daude"),
}
```

Maiztasun handiko deietarako, berrerabili buferra bera:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Interfazea

- `Frame::pack_adaptive`: Zama laburrak eta konprimaezinak diren zama-eremuak berez itzultzen dira; eremu magikoarekin hasten diren zama-eremu zuzenak beti markatzen dira eremuetan, bi formatu bereizteko aukera izan dadin.
- `Frame::pack_adaptive_into`: Deitzailearen buferran idazten du eta konpresio-buferra berrerabiltzen du `scratch` berezi baten bidez; tamaina bera behin eta berriz konprimatzean, ez du buferra berriro zeroztatzen.
- `Frame::unpack`: Markatu gabeko sarrera zuzenean maileguan hartzen da; markatutako sarrera deskonprimatzen da eta jabetzako byte gisa itzultzen da.
