# anydb_frame

Frámaí comhbhrúite adhartacha, a sholáthraíonn códú LZ4 le seiceálacha sláintíochta CRC32 do thaifid, leathanaigh agus comhaid spill.

Stóráiltear luchtanna gearra agus luchtanna neamhchomhbhrúite mar atá; cuirtear fráma leis ach nuair a thugann an comhbhrú tairbhe dáiríre. Taifeadaíonn ceann an fhráma an fad bunaidh agus IEEE CRC-32. Ag díphacáil, deimhnítear an uimhir mhaighnéadach, an leagan, an fad agus an seiceáil-chomhcheangail go léir, rud a aithníonn gearrú agus damáiste. Is é 64 MiB an uasteorainn réamhshocraithe don aschur díphacáilte.

## Úsáid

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

Le haghaidh glaoigh ardminicíochta, athúsáid an bhufar céanna:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Comhéadan

- `Frame::pack_adaptive`: Filleann sé luchtanna gearra agus luchtanna neamhchomhbhrúite mar atá; cuirtear fráma i gcónaí ar luchtanna bunaidh a thosaíonn le huimhir mhaighnéadach an fhráma, rud a chinntíonn gur féidir an dá fhoirm a idirdhealú.
- `Frame::pack_adaptive_into`: Scríobhann sé isteach i mbufar an ghlaoigh agus athúsáideann sé an bufar comhbhrúite trí `scratch` ar leith; nuair a chomhbhrúitear an méid céanna arís agus arís eile, ní dhéanann sé nialasú ar an mbufar arís.
- `Frame::unpack`: Glactar go díreach le hionchur gan fráma; déantar an t-ionchur le fráma a dhíphacáil agus a thabhairt ar ais mar bhaitheanna seolta.
