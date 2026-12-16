# anydb_frame

Frèamaichean comharrachaidh atharrachail, a’ toirt seachad còdachadh LZ4 le sgrùdaidhean slàinteachais CRC32 airson clàran, duilleagan agus faidhlean spill.

Tha luchdan goirid agus luchdan nach gabh an comharrachadh air an stòradh mar a tha iad; chan eilear frèam a’ cur ris ach nuair a bheir an comharrachadh buannachd dha-rìribh. Tha ceann an fhràim a’ clàradh an fhaid thùsail agus IEEE CRC-32. Nuair a thèid mì-chruinneachadh, thèid an àireamh shìobhalta, an tionndadh, am fad agus an sgrùdadh-cinneasachaidh uile a dhearbhadh, a’ lorg gearradh agus millidh. Is e 64 MiB an àrd-ìre àbhaisteach airson toradh mì-chruinnichte.

## Cleachdadh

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

Airson gairmean àrd-achainn, ath-chleachd an aon bhufair:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Eadar-aghaidh

- `Frame::pack_adaptive`: Thèid luchdan goirid agus luchdan nach gabh an comharrachadh a thilleadh mar a tha iad; thèid luchdan tùsail a thòisicheas leis an àireamh shìobhalta frèam a chur ann am frèam an-còmhnaidh, a’ dèanamh cinnteach gun gabh an dà chruth aithneachadh bho chèile.
- `Frame::pack_adaptive_into`: Sgrìobhaidh e a-steach do bhufair an gairmiche agus ath-chleachdas e am bufair chomharrachaidh tro `scratch` fa leth; nuair a thèid an aon mheud a chomharrachadh a-rithist is a-rithist, cha tèid am bufair a neoniachadh a-rithist.
- `Frame::unpack`: Thèid a-steach gun fhrèam a ghabhail os làimh gu dìreach; thèid a-steach le frèam a mhì-chruinneachadh agus a thilleadh mar bhaithean seilbhe.
