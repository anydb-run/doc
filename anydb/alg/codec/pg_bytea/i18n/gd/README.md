# Deachdadh is dhis-ghluasad teacsa raon dà-ghar

Leugh teacsa dheiche-sheachd agus teacsa tuath na seann dòigh airson raon dàta-dhùthain PostgreSQL. Airson ion-chur àbhaisteach, cuir an ghearradh tùsail an chead; airson ion-chur tuath, cur buifear an tè a ghairm gu bhith air a chleachdadh a-rithist. Nuair a dh'fhaodar luach pròtacail dàta-dhùthain a chur, faodar na bithean tùsail a chur gu dìreach.

## Dòigh-cleachdaidh

```rust
use pg_bytea::{decode, encode};

fn main() {
  let mut scratch = Vec::new();
  let text = encode(&[0, 92, 255]);
  assert_eq!(text, r"\x005cff");
  assert_eq!(decode(text.as_bytes(), &mut scratch).unwrap(), [0, 92, 255]);
  assert_eq!(decode(br"cat\000", &mut scratch).unwrap(), b"cat\0");
}
```

`write` cuir ris a' bhuifear a tha ann mu thràth teacsa dheiche-sheachd beag le ro-mharc `\x`. `encode` a' till sreang ùr. Nuair nach eil ro-mharc a dhìth, faodaidh `write_hex` no `encode_hex` a bhith air an cleachdadh. Nuair a chuirear àireamhan gun ro-mharc ris an t-sreang a tha ann mu thràth, cleachd `append_hex`.

`decode` a' gabhail ro-mharc `\x` no `\X`, a' feàrrnach gu bheil gach byte a' freagairt ri dà àireamh dheiche-sheachd leanail, gun a bhith a' leum seach blàthan. Gun ro-mharc, thathar a' cur dà chroiseag chòmhaig an àite aon chroiseag chòmhaig, agus chan eil tuath oidhcheach trì dhà-ghar ach eadar `\000` agus `\377`. Air mearachd, falamhaich an susbaint eadar-ama agus gleidh an comas.

Nuair a dh'fheumas toradh a bhith air a ghleidheadh gu neoni, cleachd `decode_owned`. Airson dhis-ghluasad àireamhan dheiche-sheachd gun ro-mharc gu h-eadar-dhealaichte, cleachd `decode_hex`. Faodaidh raointean agus faidhlichean a chaidh a luchdachadh a bhith air an tuath a-muigh mu thràth; bu chuideachd bu chòir don tè a ghairm an t-ùrlar deachdaidh a th' ann a dhearbhadh an toiseach.

Nuair a chuirear teacsa dheiche-sheachd gun ro-mharc a-mach gu faidhle no teirminal, `write_hex_to` a' deachdadh ann am bloighean air an t-stac, a' sgrìobhadh 512 byte as motha gach tur, agus a' tilleadh sa bhad nuair a bhios mearachd ann an sgrìobhadh. Nuair nach eil ach tuath a leigeas aon no dà àireamh dheiche-sheachd, leugh caractar singilte le `hex_digit`, ann an litrichean mòra no bheaga.
