# Histogram for ordnede nøkler

`ord_histogram` behandler nøkler som kan sorteres. Én sortering gir frekvensen, den opprinnelige posisjonen og korrelasjonskoeffisienten mellom nøkkel og rang for hver nøkkel, og støtter opprettelse av histogrammer med ulike antall intervaller. Egner seg for bytestrenger, heltall og sammensatte nøkler.

## Bruk

Samme nøkler havner alltid i samme intervall. Selv om en populær nøkkel krysser grensen til et bestemt intervall, bevares frekvensen fullt ut.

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

## Estimeringsmetoder

- `Ranked::new` sorterer nøklene og beregner gjennomsnittsranget for nøkler med samme verdi. Frekvensene komprimeres i samme buffer, og kovariansen summeres per gruppe. For tomme utvalg og konstante verdier settes korrelasjonskoeffisienten til én i henhold til konvensjonen.
- `histogram` justerer målet ut fra antall gjenværende rader og antall intervaller, slik at hvert intervall inneholder minst én unik nøkkel. For hvert intervall registreres nøklene og frekvensene ved begge ender, det kumulerte antallet rader og antallet unike verdier i intervallet.
- `selectivity_eq` lokaliserer intervallene med binærsøk. Frekvensene ved intervallendene er nøyaktige, mens mellomrommene mellom intervallene returneres som null. For andre nøkler innenfor et intervall brukes gjennomsnittsfrekvensen etter at de to endene er fjernet, noe som kan gi en overvurdering for nøkler som ikke finnes.
- `selectivity_range` skiller mellom åpne og lukkede intervaller ved hjelp av `Bound`, og kan beregnes med to binærsøk. Hele intervaller og kjente endepunkter beregnes ut fra det faktiske antallet rader. Når nøklene bare har en rangrekkefølge, kan avstanden innenfor intervallet ikke utledes. Ved én ukjent grense brukes den interne midt-rangen, og når to ulike grenser ligger i samme intervall, estimeres den forventede spenningen ut fra en jevn fordeling. Skjeve eller smale intervaller bør ha flere intervaller, eller så bør nøyaktige tallinger bevares.

## Minne og kompleksitet

Sortering av utvalget tar O(n log n) tid, og etter sorteringen fordeles nøklene lineært mellom intervallene ut fra antallet unike nøkler. Histogrammet kopierer bare nøklene ved grensene, og et oppslag tar O(log b) tid, der b er antallet intervaller. `into_counts` overfører sorteringsbufferen. `retain_frequent` velger først og sorterer deretter, og beholder prefikset i synkende frekvensrekkefølge, med nøkler med samme frekvens i stigende rekkefølge. Begge beholder den opprinnelige kapasiteten, men kan reduseres etter behov når små resultater skal beholdes over tid.

## Aggregerte frekvenser

Når frekvensene allerede er gitt som strengt voksende positive heltall per nøkkel, kan histogrammet konstrueres direkte med `Histogram::from_counts`. Tiden øker lineært med antallet unike nøkler, og dataene utvides ikke ut fra vektene. Usorterte eller dupliserte nøkler, nullvekter eller et totalt antall som går over kapasiteten, returneres som `None`.

`compact_counts` slår sammen vektene til nabonøkler in-place med den største nøkkelen i gruppen, noe som er velegnet for lagring med begrenset omfang for statistikk. Når kapasiteten er større enn én, beholdes den minste og største nøkkelen, mens totalvekten er uendret. Returnert verdi er den største kumulative feilen i antall rader som denne sammenføyningen medfører. Ved flere komprimeringer må den øvre feilgrensen summeres. Vektene etter komprimering kan ikke brukes som nøyaktige frekvenser for enkeltstående nøkler.
