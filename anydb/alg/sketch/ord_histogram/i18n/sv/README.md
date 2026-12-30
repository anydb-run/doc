# Histogram för ordnade nycklar

`ord_histogram` hanterar sorterbara nycklar. En enda sortering ger varje nyckels frekvens, ursprungliga position och korrelationskoefficienten mellan nyckelordning, och histogram kan byggas med olika antal intervall. Lämpligt för bytesträngar, heltal och sammansatta nycklar.

## Användning

Samma nycklar hamnar alltid i samma intervall. Även om en het nyckel sträcker sig över en gräns för det avsedda intervallet bevaras dess frekvens fullständigt.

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

## Uppskattningsmetoder

- `Ranked::new` sorterar nycklarna och tar medelrangordningen för nycklar med samma värde. Frekvenserna komprimeras i samma buffert, och kovariansen ackumuleras per grupp. För tomma stickprov och konstanter sätts korrelationskoefficienten enligt konvention till ett.
- `histogram` anpassar målet utifrån antalet återstående rader och antalet intervall, så att varje intervall behåller minst en unik nyckel. För varje intervall registreras nycklarna och frekvenserna vid båda ändarna, det ackumulerade antalet rader samt antalet unika värden i intervallet.
- `selectivity_eq` lokaliserar intervallet med binärsökning. Frekvenserna vid intervallens ändpunkter är exakta, medan luckorna mellan intervallen returneras som noll. För andra nycklar inom ett intervall används medelfrekvensen efter att de två ändpunkterna tagits bort, vilket kan överskatta nycklar som inte existerar.
- `selectivity_range` skiljer mellan öppna och slutna intervall med hjälp av `Bound` och kan lösas med två binärsökningar. Hela intervall och kända ändpunkter beräknas utifrån det faktiska antalet rader. När nycklar endast har en ordning kan avståndet inom ett intervall inte härledas; för en okänd gräns används den mellersta rangordningen internt, och när två olika gränser hamnar i samma intervall uppskattas den förväntade spännvidden utifrån en jämn fördelning. Vid snedfördelning eller smala intervall bör antalet intervall ökas, eller så bör exakta räkningar bevaras.

## Minne och komplexitet

Sortering av stickprovet tar O(n log n) tid, varefter intervallindelningen sker linjärt i förhållande till antalet unika nycklar. Histogrammet kopierar endast nycklar vid gränserna, och en sökning tar O(log b) tid, där b är antalet intervall. `into_counts` överför sorteringsbufferten. `retain_frequent` väljer först ut och sorterar därefter, och behåller prefixet i fallande frekvensordning med stigande ordning för nycklar med samma frekvens. Båda behåller den ursprungliga kapaciteten, men kan vid långvarigt innehav av små resultat skalas ner vid behov.

## Aggregerade frekvenser

När frekvenser för nycklar redan finns i strikt stigande ordning som positiva heltal kan ett histogram konstrueras direkt med `Histogram::from_counts`. Tidsåtgången växer linjärt med antalet unika nycklar och expanderas inte efter vikter. Osorterad ordning, duplicerade nycklar, nollvikt eller överskridet totalt antal returnerar `None`.

`compact_counts` slår samman vikter för närliggande nycklar till den största nyckeln i gruppen på plats, vilket är lämpligt för att begränsa lagringsmängden vid intervallbaserad statistik. När kapaciteten är större än ett behålls den minsta och största nyckeln, och den totala vikten förblir oförändrad. Returvärdet är det maximala ackumulerade felet i antal rader som introducerats under denna sammanföring. Vid flera komprimeringar måste den övre gränsen för felet ackumuleras. De komprimerade vikterna kan inte användas som exakta frekvenser för enskilda nycklar.
