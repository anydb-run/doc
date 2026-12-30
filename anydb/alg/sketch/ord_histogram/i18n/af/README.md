# Geordende-sleutel-histogram

`ord_histogram` werk met sorteerbare sleutels. Een sortering lewer die frekwensie, oorspronklike posisie en korrelasiekoëffisiënt tussen sleutel en rangorde, en ondersteun histogramme met verskillende bakgetalle. Geskik vir byt-strings, heelgetalle en saamgestelde sleutels.

## Gebruik

Identiese sleutels beland altyd in dieselfde bak. Selfs wanneer 'n hotspot die beoogde bakgrens oorskry, word die frekwensie volledig behou.

```rust
use std::{
  num::NonZeroUsize,
  ops::Bound::{Included, Unbounded},
};

use ord_histogram::Ranked;

fn main() {
  let data = Ranked::new(vec![3, 1, 2, 2, 2]);
  let hist = data.histogram(NonZeroUsize::new(2).unwrap());
  assert_eq!(hist.selectivity_eq(&2), 0.6);
  assert_eq!(hist.selectivity_range(Included(&2), Unbounded), 0.8);
  assert_eq!(data.into_counts(), [(1, 1), (2, 3), (3, 1)]);
}
```

## Skattingsmetodes

- `Ranked::new` sorteer volgens sleutels en neem die gemiddelde rangorde vir gelyke sleutels. Frekwensies word in dieselfde buffer saamgepers; kovariansies word per groep opgetel. Die korrelasiekoëffisiënt vir 'n leë steekproef of konstante word per konvensie op een gestel.
- `histogram` pas die teiken aan volgens oorblywende rygetal en bakgetal, met ten minste een unieke sleutel per bak. Elke bak registreer die sleutels en frekwensies aan albei rande, die kumulatiewe rygetal en die aantal unieke waardes binne die bak.
- `selectivity_eq` lokaliseer bakke met binêre soek. Frekwensies by bakrande is akkuraat; die ruimtes tussen bakke gee nul terug. Ander sleutels binne 'n bak gebruik die gemiddelde frekwensie nadat die twee rande uitgeskakel is, wat afwesige sleutels kan oorskat.
- `selectivity_range` onderskei oop en geslote intervalle met `Bound` en vereis slegs twee binêre soeke. Volle bakke en bekende rande word volgens werklike rygetalle bereken. Wanneer sleutels slegs 'n rangorde het, kan die afstand binne 'n bak nie afgelei word nie; een onbekende grens gebruik die middelste rangorde binne die bak, en twee verskillende grense in dieselfde bak word geskat as die verwagte oorspanning by 'n uniforme posisie. Skewe of noue intervalle vereis 'n hoër bakgetal of behoud van akkurate tellings.

## Geheue en kompleksiteit

Die steekproefsortering neem O(n log n) tyd; daarna is die bakverdeling lineêr in die aantal verskillende sleutels. Die histogram kopieer slegs die rand-sleutels; navraagtye is O(log b), waar b die bakgetal is. `into_counts` dra die sorteerbuffer oor. `retain_frequent` kies eers en sorteer daarna, en behou die voorvoegsel per dalende frekwensie en, vir gelyke frekwensies, stygende sleutelordening. Albei behou die oorspronklike kapasiteit; vir langtermynberging van klein resultate kan die kapasiteit na behoefte verklein word.

## Reeds saamgevoegde frekwensies

Wanneer frekwensies reeds as streng stygende positiewe heelgetalle per sleutel beskikbaar is, kan `Histogram::from_counts` gebruik word om die histogram direk te konstrueer. Die tyd neem lineêr toe met die aantal verskillende sleutels en word nie per gewig uitgebrei nie. Ongeordende volgorde, herhalende sleutels, nulgewigte of 'n oorstroom van die totale telling gee almal `None` terug.

`compact_counts` voeg ter plekke die gewigte van aangrensende sleutels saam met die grootste sleutel in die groep, wat geskik is om die bergingsomvang van beperkte-reikwye-statistieke te beheer. Wanneer die kapasiteit groter as een is, word die kleinste en grootste sleutels behou en bly die totale gewig ongewysig. Die teruggeei waarde is die grootste kumulatiewe rygetal-fout wat deur hierdie saamvoegingsronde ingevoer is. By herhaalde saamperging moet die boonste foutgrens opgetel word. Saamgeperste gewigte kan nie as akkurate frekwensies vir individuele sleutels gebruik word nie.
