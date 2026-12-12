# anydb_frame

Fhrámaí comhbhrú adacmhain, a sholáthraíonn códú LZ4 le fíorú sláinteachta CRC32 do thaifeadtaí, leathanacha agus comhaid sáraíochta.

Coinnítear lucht gearr agus lucht neamhchomhbhrúite mar atá, agus ní chuirtear fhráma leis ach nuair a thugann an comhbhrú tairbhe i ndáiríre. Taifeadaítear an fhad bhunaidh agus IEEE CRC-32 i gceann an fhráma; agus é á dhíphacáil, fíoraítear go haonfhoirmeach an uimhir mágach, an leagan, an fhad agus an suim sheiceála, rud a cheadaíonn ghearradh nó damáiste a aithint. Is é 64 MiB uasteorainn réamhshocraithe toradh na ndíphacála.

## Úsáid

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Pacáil");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Díphacáil") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Cuirtear fráma le lucht inbhainte"),
}
```

Le haghaidh glaoite minice, féadfar an bhafar céanna a athúsáid:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Pacáil");
```

## Comhéadan

- `Frame::pack_adaptive`: Fillear lucht gearr agus lucht neamhchomhbhrúite mar atá; cuirtear fráma leis i gcónaí do lucht bunaidh a thosaíonn le huimhir mágach an fhráma, rud a chinntíonn gur féidir an dá fhoirm a idirdhealú.
- `Frame::pack_adaptive_into`: Scríobhann sé isteach i mbafar an ghlaoiteora agus úsáideann sé `scratch` neamhspleách chun an bhafar comhbhrúite a athúsáid; nuair a dhéantar an méid céanna a chomhbhrú arís, ní dhéantar é a athshocrú.
- `Frame::unpack`: I gcás ionchur gan fráma, déantar é a iasacht go díreach; i gcás ionchur le fráma, filleann sé ar bhaitheanna féinsealbhaithe tar éis an díphacála.
