# Ordna histogram over nøklar

`ord_histogram` handsamar nøklar som kan sorterast. Med éi sortering får ein frekvensen, den opphavlege posisjonen og korrelasjonskoeffisienten mellom nøkkelen og rekkjefølgja for kvar nøkkel, og ein kan dessutan opprette histogram med ulike tal på intervall. Metoden eignar seg for bytestraumar, heiltal og sammansette nøklar.

## Bruk

Dei same nøklane hamnar alltid i same intervall. Sjølv om ein populær nøkkel strekkjer seg over grensa til eit målintervall, blir frekvensen halden heil.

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

## Estimeringsmetodar

- `Ranked::new` sorterer nøklane og tek gjennomsnittsranke for nøklar med same verdi. Frekvensane blir komprimerte i same buffer, og kovariansen blir summera per gruppe. For tomme utval og konstantar blir korrelasjonskoeffisienten sett til éin etter avtale.
- `histogram` tilpassar målet ut frå talet på attverande rekker og intervall, slik at kvart intervall inneheld minst éin unik nøkkel. Kvart intervall registrerer nøklane og frekvensane i begge endar, det kumulative talet på rekker og talet på unike verdiar i intervallet.
- `selectivity_eq` lokaliserer intervalla med binærsøking. Frekvensane ved intervallenda er presise, medan mellomromma mellom intervalla gjev null. For andre nøklar i intervallet blir den gjennomsnittlege frekvensen brukt etter at dei to endane er fjerna, noko som kan overestimere frekvensen til nøklar som ikkje finst.
- `selectivity_range` skil mellom opne og lukka intervall ved hjelp av `Bound`, og kan reknast ut med to binærsøk. Heile intervall og kjende endepunkt blir rekna ut ut frå det faktiske talet på rekker. Når nøklane berre har ei rekkjefølgje, kan ein ikkje utleie avstandane innanfor intervallet. Dersom éi grense er ukjend, blir den indre middelsrangen brukt. Dersom to ulike grenser ligg i same intervall, blir spenninga estimert ut frå den forventa spenninga ved jamn fordeling. Skjeve eller smale intervall bør delast inn i fleire intervall, eller så bør dei presise teljingane haldast.

## Minne og kompleksitet

Sorteringa av utvalet tek O(n log n) tid, og etter sorteringa blir intervalla fordelte lineært ut frå talet på ulike nøklar. Histogrammet kopierer berre nøklane ved grensene, og eit oppslag tek O(log b) tid, der b er talet på intervall. `into_counts` overfører sorteringsbufferen. `retain_frequent` vel først ut nøklane og sorterer deretter; prefiksen blir halden med nøklar sorterte i fallande frekvens og, ved lik frekvens, i stigande rekkjefølgje. Begge metodane beheld den opphavlege kapasiteten, men kan ved behov reduserast dersom små resultat skal lagrast over tid.

## Allereie aggregerte frekvensar

Når ein allereie har frekvensar for nøklar som er strengt stigande heiltal, kan ein konstruere histogrammet direkte med `Histogram::from_counts`. Tidsbruken aukar lineært med talet på ulike nøklar, utan at dataa blir breidde ut etter vekta. Usorterte nøklar, dupliserte nøklar, vekt null eller eit totaltall som går over kapasiteten, gjev alle `None`.

`compact_counts` slår saman vekta til nabonøklar til den største nøkkelen i gruppa, noko som eignar seg for å avgrense lagringsbehovet ved statistikkutrekning. Når kapasiteten er større enn éin, blir den minste og den største nøkkelen haldne, medan den samla vekta er uendra. Tilbakeverdien er den største feilen i kumulert radtal som denne samanslåinga fører med seg. Ved fleire komprimeringar må den øvre feilgrensa summerast. Vektane etter komprimering kan ikkje brukast som presise frekvensar for einskildnøklar.
