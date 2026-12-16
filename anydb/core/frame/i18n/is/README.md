# anydb_frame

Sniðbærar þjöppunarrammar sem bjóða upp á LZ4-námun með CRC32-heildarprófun fyrir skrár, síður og úthellisskrár.

Stuttar og óþjöppunarhæfar gögn eru geymdar óbreytt; rammi er bætt við aðeins þegar þjöppun skilar raunverulegum ávinningi. Rammahausið skráir upprunalega lengdina og IEEE CRC-32. Við uppakningu eru töfratalan, útgáfan, lengdin og athugunarsumman allar sannreymdar, sem greinir styttingu og skemmd. Sjálfgefin hámarksmörk fyrir afþjöppað úttak eru 64 MiB.

## Notkun

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pökkun");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("uppakning") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("þjöppunargreinanlegar gögn eru rammaðar"),
}
```

Fyrir háfrekenskuköll, endurnýtaðu sama buffra:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pökkun");
```

## Viðmót

- `Frame::pack_adaptive`: Stuttar og óþjöppunarhæfar gögn eru skilaðar óbreyttar; hráar gögn sem byrja á töfratölu rammans eru alltaf rammað, sem tryggir að hægt sé að greina muninn á formunum tveimur.
- `Frame::pack_adaptive_into`: Skrifar í buffra hringjandans og endurnýtar þjöppunarbuffra með aðskildum `scratch`; þegar sömu stærð er þjappað ítrekað er buffrið ekki lengur stillt aftur á núll.
- `Frame::unpack`: Órammað inntak er lánað beint; rammað inntak er afþjappað og skilað sem eignuð bíta.
