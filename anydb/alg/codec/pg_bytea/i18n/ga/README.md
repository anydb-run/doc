# Comhcheangal agus díchomhcheangal téacs réimsí bhinéadacha

Léigh téacs heicseadach agus téacs eascaipeach seanmhoideach réimsí bhinéadacha PostgreSQL. Iolraíonn an tionsrán ghinearálta an gearán bunaidh go díreach; athúsáideann an tionsrán eascaipeach buafaire an ghlaomha. Nuair a sheoltar luach comhchodla bhinéadach, is féidir na bití bunaidh a chur ar aghaidh go díreach.

## Úsáid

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

Iolraíonn `write` téacs heicseadach íochtarach le réamhír `\x` chun buafaire atá ann cheana. Iníonn `encode` sreang nua. Mura bhfuil réamhír ag teastáil, is féidir `write_hex` nó `encode_hex` a úsáid. Chun uimhreacha heicseadacha gan réamhír a chur ar shreang atá ann cheana, úsáid `append_hex`.

Glacann `decode` le réamhír `\x` nó `\X`; éileann sé go gcomhfreagráidh dhá uimhir heicseadacha leanúnacha le gach bit, gan spásán a shcaoileadh. Gan réamhír, seasann dhá chlarshaolas do chlarshaolas amháin, agus ní féidir éascú octaigéil trí uimhir ach idir `\000` agus `\377`. Ar earráid, glanann sé an ábhar sealadach agus coinníonn sé an toilleacht.

Úsáid `decode_owned` nuair atá gá le toradh a bhrú le féin. Úsáid `decode_hex` chun uimhreacha heicseadacha gan réamhír a láimhseáil aonair. B'fhéidir go bhfuil eascaipeacht sheachtrach déanta ag eagartha agus comhaidh ionchuir cheana; ba chóir don ghlaomh an t-anchéimh chomhcheangail a bhfuil an réimse ann a shainiú ar dtús.

Nuair a chuirtear téacs heicseadach gan réamhír amach le comhad nó le teirminéil, comhcheangaílann `write_hex_to` i mbréaga ar an stuap, ag scriobhadh go háirde 512 bheart gach uair; má thagann earráid le scriobhadh, fill láithreach. Nuair a bhreithníonn tú éascú a nglacann uimhir heicseadach amháin nó dhá uimhir, úsáid `hex_digit` chun carachtar amháin a léamh; glactar le litreacha móra nó bheaga.
