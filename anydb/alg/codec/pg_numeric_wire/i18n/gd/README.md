# Co-dhàimh bhinnar is fuasgladh àireamhan deicheach

Tionndaidh e eadar cruth àireamhach bhinnar PostgreSQL agus co-èifeachdan deicheach. Leugh is sgrìobh e susbaint an raoin a-mhàin; bidh an neach-gairmidh a' làimhseachadh ro-rèiteachadh fha-dhail. Cruinnichidh e co-èifeachdan slàn-àireamh cumanta gu dìreach air an stac; gilleidh an fuasgladh an t-ion-chur, agus chan eil sreang deicheach ga chruthachadh ach nuair a bhios an raon a' dol thar slàn-àireamhan.

Bidh an pacaid seo a' làimhseachadh `NUMERIC`. Bidh dàtaichean, ùinean, agus eadar-amannan air an làimhseachadh le [pg_temporal_wire](../../../pg_temporal_wire) anns an aon raon-obrachaidh. Tha tionndadh seòrsaichean an dàta-bhasa agus mapaidh mearainn pròtocal ann an `db/pg/proto`.

## Cleachdadh

```rust
use pg_numeric_wire::Numeric;

fn main() {
  let mut buf = Vec::new();
  Numeric::write_i128(&mut buf, -12345, 2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(-12345, 2));
  buf.clear();
  Numeric::write_coefficient(&mut buf, "123", -2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(12300, 0));
}
```

Gheibhear an luach fìor le bhith a' iomadachadh na co-èifeachd le deich gu cumhachd àicheil na sgèile. Gabhaidh `write_i128` sgèil nach eil àicheil, gabhaidh `write_coefficient` teacsa slàn-àireamh deichean le comharra roghainneil, agus thathar a' cur taic ris an sgèil àicheil cuideachd. Sgrìobhaidh `Special::write` chan-e-àireamh no neo-chrìochnach deimhinneach no àicheil. Bidh sgrìobhadh a' cur ris a' bhufair current; nuair a tha paramadair mì-dhlighe, cumaidh an susbaint thùsail.

Dearbhaichidh `Numeric::decode` na dàta slàn, agus nochdaidh e co-èifeachd shlàn agus sgèil, teacsa deicheach mionaideach, no luach sònraichte. Chan eil sgèil taisbeanaidh nas àirde na 16383; tha cuideam na àireamh goirid le comharra, agus tha àireamh nan grùpa na àireamh goirid gun chomharra. Gheibhear mearachd airson baidhsgearran a bharr, grùpa mì-dhlighe, no figearan neo-nul thairis air mionaideachd taisbeanaidh.
