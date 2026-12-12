# anydb_frame

Fhrèam còmhragh inbheach, a' toirt seachad còdachd LZ4 le dearbhachadh slànachd CRC32 airson clàran, duilleagan is faidhlichean thar-sgrìobhaidh.

Glèidhidh luchdan giorra is luchdan nach fhaighear a chomhrachadh mar iad; chan eilear a' cur fhrèam ris ach nuair a bheir còmhrachadh buannachd dha-rìribh. Clàraichear fad tùsail is IEEE CRC-32 ann am ceann na fhrèam; rè frèamadh, thathar a' dearbhadh an àireamh-mo, an tionndadh, an fhad is an suim-sgrùdaidh gu aon-ghnàthach, gus gearradh is cron a lorg. Is e 64 MiB an uachdar àbhaisteach airson toradh an fhriothachaidh.

## Cleachdadh

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Pacaidh");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Frasad") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Chuirear fhrèam ri luchdan comhrachail"),
}
```

Airson gairmean tric, faodar an aon bhacadh a ath-chleachdadh:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Pacaidh");
```

## Eadar-aghaidh

- `Frame::pack_adaptive`: tilleadh luchdan giorra is luchdan nach fhaighear a chomhrachadh mar iad; chuirear fhrèam an-còmhnaidh ris an luchd tùsail a thòisicheas le àireamh-mo fhrèam, gus dèanamh cinnteach gun gabh an dà chruth a dhealachadh.
- `Frame::pack_adaptive_into`: sgrìobhaidh e don bhacadh aig an neach-gairm, a' cleachdadh `scratch` fa leth airson an t-susbaint-comhrachaidh a ath-chleachdadh; nuair a chomhrraichear an aon mheud a-rithist, chan eil e a' glanadh a-rithist.
- `Frame::unpack`: ghabhail an ionnaird gun fhrèam a-steach gu dìreach, agus tilleadh bytean fhèin an dèidh friothachadh nan ionnairdean le fhrèam.
