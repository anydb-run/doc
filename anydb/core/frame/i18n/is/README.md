# anydb_frame

Aðlögunarrammar með þjöppun veita LZ4-númerun með CRC32-heildarvottun fyrir skráningar, síður og yfirtapsskrár.

Stuttir og óþjöppanlegir áhöfnir eru vistaðir óbreyttir; rammi er bætt við aðeins þegar þjöppun skilar raunverulegum ávinningi. Rammahausið skráir upprunalega lengd og IEEE CRC-32; við uppakningu er stöðugt athugað hvort töframynstrið, útgáfan, lengdin og athugunarsumman séu rétt, sem greinir skörun og skemmdir. Sjálfgefin hámarksmörk fyrir útpakkaða niðurstöðu eru 64 MiB.

## Notkun

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Pökkun");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Uppakning") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Þjöppanlegur áhöfnur fær ramma bætt við"),
}
```

Við tíðar köll má endurnýta sama buffur:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Pökkun");
```

## Viðmót

- `Frame::pack_adaptive`: Stuttir og óþjöppanlegir áhöfnir eru skilaðir óbreyttir; upprunaleg áhöfn sem byrjar á rammavörpunum fær alltaf ramma bætt við, svo unnt sé að greina á milli formanna tveggja.
- `Frame::pack_adaptive_into`: Skrifar í buffur kallarans og endurnýtir þjöppunarbuffur með sjálfstæðu `scratch`; þegar sama stærð er þjöppuð aftur er buffurinn ekki aftur hreinsaður.
- `Frame::unpack`: Inntak án ramma er lánað beint; inntak með ramma er útpakkað og skilar síðan eigin bætum.
