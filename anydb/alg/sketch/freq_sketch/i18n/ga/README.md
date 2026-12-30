# Meastachán ar Mhinicíocht Sreabháin

Úsáideann `freq_sketch` spás seasta chun líon na bhfilleadh a mheastachán do chluavacha baitéad. Ní gá na bun-chluavacha a shábháil; is féidir líon na bhfilleadh a scríobh uair amháin, agus is féidir leatháin éagsúla faoin gcumraíocht chéanna a chomhcheangal.

## Úsáid

Sampla chun líon na bhfilleadh an táirge chéanna i dhá leathán a ríomh.

```rust
use freq_sketch::Sketch;

fn main() {
  let mut left = Sketch::<2048, 4>::default();
  left.add(b"apple", 7);
  let mut right = Sketch::default();
  right.add(b"apple", 3);
  left.merge(&right);
  assert_eq!(left.total(), 10);
  assert_eq!(left.estimate(b"apple"), 10);
}
```

## Roghnú Paraiméadar

- Tá `Sketch<W, D>` comhdhéanta de D shraith, agus W chuntóir gan comhartha i ngach sraith; glacann sé 4 × W × D bhaitéad de spás chuntóraí. Ní mór leithead na sraithe a bheith ina chumhacht de dhá, níos mó ná a haon, agus ní mór líon na sraitheanna a bheith dheimhneach. Ní mór suim na n-innéacsanna sraithe go léir a bheith 64 bhits ar a mhéad; déantar an méid a sheiceáil ag an am compaillithe.
- `add` agus `estimate` ríomhann hash amháin don chluavach. Úsáideann gach sraith rannáin bithe neamhchomhthagmacha chun sliotán a roghnú; le linn cuardaigh, glactar leis an gcomhaire is lú i ngach sraith. D'fhéadfadh imbhuailtí hash an toradh a ardú. Le líon sraitheanna seasta, is gnách go laghdaíonn méadú ar leithead na sraithe na imbhuailtí.
- `add_hash` agus `estimate_hash` athúsáideann hash chothrom atá ann cheana féin. Ní féidir uimhreacha leanúnacha a úsáid go díreach mar hash. Ní mór an encódú céanna, an t-algartam hash céanna agus an t-úirbheag céanna a úsáid sna leatháin, sna cuardaigh agus sna nuashonruithe go léir.
- Suimíonn `merge` de réir na sliotáin; suimítear meáchain an chluavach chéanna sna leatháin le chéile. D'fhéadfadh comhcheangal athchleachta líonadh dúbailte a chruthú. Nuair a shroicheann sliotán amháin `u32::MAX`, stopann sé ag fás; d'fhéadfaí minicíochtaí os cionn an luacha sin a mheas níos lú ná mar atá siad i ndáiríre. Cuirtear `total` an meáchan iomlán le chéile go neamhspleách; nuair a shroicheann sé `u64::MAX`, stopann sé ag fás.

Roghnaíonn gach nuashonrú agus gach cuardach D shliotán; scanann an comhcheangal an tábla chuntóraí ar fad.

## Sábháil agus Aisghabháil

Cuireann `write` an meáchan iomlán, leithead an chuntóra agus líon na ngrúpaí leis an mbuafair bhaitéad. Gach ocht sliotán, úsáidtear baitéad amháin chun na suíomhanna neamh-nialasacha a chomharthaíocht; ní scríobhtar ach na luachanna neamh-nialasacha, agus déantar an tábla ar fad a encóideáil i stíl an-deiridh bheag le haon bhaitéad go ceithre bhaitéad, ag brath ar an luach is mó.

Léiteann `read` snip iomlán agus baireoidh sí an fhad agus meácha gach líne. I ndiaidh síothrú an chomhairim, d'fhéadfadh suim na n-lín a bheith níos ísle ná an meáchan iomlán. Tá sé ar an nglaovhaí teorainneacha an snip a thaifead agus líon na n-lín, leithid na líne, codáil eochrach agus an algartum heashe a choinneáil comhsheasmhach. Tar éis áiseachta, is féidir nuashonrú agus comhcheangal a leanúint.
