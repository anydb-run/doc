# Histogram van geordende sleutels

`ord_histogram` verwerkt sorteerbare sleutels. Een enkele sortering bepaalt de frequentie, de oorspronkelijke positie en de correlatiecoëfficiënt van de sleutelvolgorde voor elke sleutel en ondersteunt het opbouwen van histograms met verschillende aantallen buckets. Geschikt voor byte-strings, gehele getallen en samengestelde sleutels.

## Gebruik

Identieke sleutels vallen altijd in dezelfde bucket. Zelfs als een hotspot de doelpositie van de bucketverdeling overschrijdt, wordt de frequentie volledig behouden.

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

## Schattingmethode

- `Ranked::new` sorteert op sleutel; gelijke sleutels krijgen een gemiddelde rang. In dezelfde buffer wordt de frequentie gecomprimeerd en de covariantie per groep geaccumeerd. Voor een lege steekproef en constante waarden wordt de correlatiecoëfficiënt per definitie als één beschouwd.
- `histogram` past het doel aan op basis van het aantal resterende regels en het aantal buckets; elke bucket behoudt ten minste één unieke sleutel. Elke bucket registreert de sleutels en frequenties aan beide uiteinden, het cumulatieve aantal regels en het aantal unieke waarden binnen de bucket.
- `selectivity_eq` gebruikt bisectie om de bucket te lokaliseren. De frequenties van de bucketgrenzen zijn exact; de intervallen tussen buckets retourneren nul. Overige sleutels binnen de bucket gebruiken de gemiddelde frequentie na het verwijderen van beide uiteinden, wat niet-bestaande sleutels kan overschatten.
- `selectivity_range` maakt via `Bound` onderscheid tussen open en gesloten intervallen; twee bisecties volstaan voor de oplossing. Volledige buckets en bekende grenzen worden berekend op basis van het werkelijke aantal regels. Als sleutels alleen een volgorde hebben, kunnen afstanden binnen een bucket niet worden afgeleid: een onbekende grens krijgt de gemiddelde interne rang, en twee verschillende grenzen in dezelfde bucket worden geschat met de verwachtingsspreiding van een uniforme verdeling. Bij scheve of smalle intervallen moet het aantal buckets worden verhoogd of moeten exacte tellingen worden behouden.

## Geheugen en complexiteit

Het sorteren van steekproeven kost O(n log n); na sortering wordt lineair gebucket op basis van het aantal unieke sleutels. De histogram kopieert alleen de grenssleutels; een query kost O(log b), waarbij b het aantal buckets is. `into_counts` overhandigt de sorteerbuffer. `retain_frequent` selecteert eerst en sorteert daarna, en behoudt een prefix geordend op aflopende frequentie; bij gelijke frequentie op oplopende sleutelwaarde. Beide behouden de oorspronkelijke capaciteit; bij langdurig vasthouden van kleine resultaten kan de capaciteit indien nodig worden gereduceerd.

## Geaggregeerde frequenties

Wanneer reeds exact stijgende positieve gehele frequenties per sleutel beschikbaar zijn, construeer de histogram direct met `Histogram::from_counts`. De runtime groeit lineair met het aantal unieke sleutels; er wordt niet per gewicht uitgeschreven. Onjuiste volgorde, dubbele sleutels, nulgewichten of een overloop van de totale som leveren allen `None` op.

`compact_counts` voegt op de plaats de gewichten van aangrenzende sleutels samen in de grootste sleutel van de groep, geschikt voor het beperken van de opslagruimte voor bereikstatistieken. Wanneer de capaciteit groter is dan één, worden de kleinste en grootste sleutel behouden; het totale gewicht blijft ongewijzigd. De retourwaarde is de maximale cumulatieve rijenfout die door deze samenvoeging is ingebracht. Bij herhaalde comprimering moet de foutenbovengrens worden geaccumuleerd. Gecomprimeerde gewichten kunnen niet als exacte frequentie van een enkele sleutel worden gebruikt.
