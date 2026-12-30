# Tvíundarkóðun og afturkóðun tugtölunna

Umreikningur milli tvíundarmynstri talmagns í PostgreSQL og tugtölustuðla. Aðeins er lesið og skrifað innihald reita; lengdarforskeyti er afgreitt af kallanda. Algengir heiltalsstuðlar eru beint flokkaðir á staknum; afkóðunin aðlitar inntakið og strengur tugtölustreng aðeins þegar gildið er út fyrir heiltalsbil.

Þessi pakki útfærir `NUMERIC`. Dagsetningar, tímar og bil eru afgreidd af [pg_temporal_wire](../../../pg_temporal_wire) í sama vinnusvæði. Umbreyting gagnagrunnstegunda og vörpun samskiptaregluvilla er skilin eftir í `db/pg/proto`.

## Notkun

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

Stuðullinn margfaldaður með tíu um neikvæðan veldisvís gefur raunverulegt gildi. `write_i128` tekur við ekki-neikvæðum veldisvísi, `write_coefficient` tekur við tugtölustreng heiltals með valfrjálsu frumstafi og styður einnig neikvæða veldisvís. `Special::write` skrifar ótölu eða jákvæðan og neikvæðan óendanleika. Skrif leggjast í núverandi buffert; við ógilda stillingar er upphaflegt innihald óskert.

`Numeric::decode` sannreynir allt gagnasafnið og skilar heiltalsstuðli með veldisvísi, nákvæmum tugtölutexta eða sérstöku gildi. Sýndarveldisvísinn er að hámarki 16383, þyngd er merkt stuttheiltala og hópa-fjöldi er ómerk stuttheiltala. Aukahleifar, ólöglegir hópar og ekki-núll tölustafir sem fara yfir sýndarnákvæmni valda villum.
