# Códú agus díchódú uimhreacha deiciméadacha i bhfoirm dhétha

Comhshó idir formáid uimhriúil dhétha PostgreSQL agus comhéifeachtaí deiciméadacha. Ní léitear ná scríobhtar ach ábhar na réimsí; déanann an ghlaoiteoir an réamhshloinn fad a láimhseáil. Grúpáiltear comhéifeachtaí slánuimhreacha coitianta go díreach ar an stac; bíonn an díchódú ag iasachaint an ionchuir, agus ní thógtar sreang deiciméadach ach nuair a sháraítear raon na slánuimhreacha.

Próiseálann an pacáiste seo `NUMERIC`. Déantar dátaí, taimh, agus idirthréimhsí a láimhseáil ag [pg_temporal_wire](../../../pg_temporal_wire) sa spás oibre céanna. Fágtar tiontuithe cineáil bunachair sonraí agus mapáil earráidí prótacail in `db/pg/proto`.

## Úsáid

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

Faightear an fírluach trí an comhéifeacht a iolrú ag 10 arna ardú go dtí -scála. Glacann `write_i128` le scála neamhdhiúltach; glacann `write_coefficient` le sreang shlánuimhreach deiciméadaigh le comhartha roghnach, agus tacaíonn sé le scálaí diúltacha. Scríobhann `Special::write` luachanna nach uimhreacha iad nó neamhchríochtaí dearfacha nó diúltacha. Cuirtear an t-ábhar scríofa leis an mbuffar atá ann cheana; má bhíonn na paraiméadair neamhbhailí, fanann an t-ábhar bunaidh slán.

Seiceálann `Numeric::decode` an t-idirbheart iomlán agus filleann sé ar chomhéifeacht shlánuimhreach agus ar an scála, ar theideal deiciméadach beacht, nó ar luach speisialta. Ní fhéadfaidh an scála taispeántais 16383 a shárú; is slánuimhir ghaird shínithe é an meáchan, agus is slánuimhir ghaird neamhdhiúltach é líon na ngrúpaí. Cuirtear earráid i gcás aon bhaitheanna breise, grúpaí neamhbhailí, nó digití neamh-nialasacha a sháraíonn an dochtúlacht taispeántais.
