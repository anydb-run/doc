# Ordnet nøglehistogram

`ord_histogram` behandler nøgler, der kan sorteres. Ved én sortering beregnes frekvensen, den oprindelige position og korrelationskoefficienten mellem hver nøgle og dens rangorden, og histogrammet kan oprettes med et varierende antal bins. Metoden egner sig til bytestrømme, heltal og sammensatte nøgler.

## Brug

Identiske nøgler placeres altid i samme bin. Selv hvis en hot spot spænder over en målbins grænse, bevares dens samlede frekvens fuldt ud.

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

- `Ranked::new` sorterer efter nøgler og beregner den gennemsnitlige rang for nøgler med samme værdi. Frekvenserne komprimeres i den samme buffer, og kovariansen akkumuleres gruppevist. For tomme stikprøver og konstante værdier sættes korrelationskoefficienten som standard til ét.
- `histogram` justerer målet ud fra antallet af resterende rækker og antallet af bins, således at hver bin bevarer mindst én unik nøgle. For hver bin registreres nøglerne og frekvenserne ved begge ender samt det kumulerede antal rækker og antallet af unikke værdier i bingen.
- `selectivity_eq` lokaliserer bins ved hjælp af binær søgning. Frekvenserne ved binernes ender bestemmes præcist, mens mellemrummene mellem bins returneres som nul. For øvrige nøgler i bingen anvendes den gennemsnitlige frekvens efter fjernelse af de to endeværdier, hvilket kan overvurdere nøgler, der ikke findes.
- `selectivity_range` skelner mellem lukkede og åbne intervaller ved hjælp af `Bound` og kan beregnes med to binære søgninger. Fuldstændige bins og kendte endepunkter beregnes ud fra det faktiske antal rækker. Når nøgler kun har en rangorden, kan afstanden inden for en bin ikke udledes. Hvis én grænse er ukendt, anvendes den midterste rang internt; hvis to forskellige grænser befinder sig i samme bin, estimeres den forventede spændvidde ud fra en jævn fordeling. Skæve eller smalle intervaller bør behandles med flere bins eller med præcise tællinger.

## Huskeforbrug og kompleksitet

Sortering af stikprøven tager O(n log n), hvorefter bins oprettes lineært i forhold til antallet af forskellige nøgler. Histogrammet kopierer kun endenøglerne, og forespørgsler tager O(log b), hvor b er antallet af bins. `into_counts` overdrager sorteringsbufferen. `retain_frequent` vælger først og sorterer derefter og bevarer præfikset i faldende frekvens og, ved samme frekvens, i stigende rækkefølge. Begge metoder bevarer den oprindelige kapacitet, men kan skaleres ned efter behov, når små resultater opbevares længerevarende.

## Aggregerede frekvenser

Når der allerede foreligger frekvenser for strengt stigende heltalsnøgler, kan histogrammet oprettes direkte med `Histogram::from_counts`. Tidsforbruget vokser lineært med antallet af forskellige nøgler, uden at data udvides efter vægt. Usorterede eller duplikerede nøgler, nulvægte eller et totalt beløb, der overskrider grænsen, returneres som `None`.

`compact_counts` slår lokalt sammen vægtene for tilstødende nøgler med den største nøgle i gruppen, hvilket er velegnet til at begrænse lagerforbruget ved intervalbaserede statistikker. Når kapaciteten er større end ét, bevares den mindste og største nøgle, mens den samlede vægt forbliver uændret. Returneringsværdien er den største kumulerede fejl i rækkeantallet, som denne sammenføjningsrunde medfører. Ved gentagen komprimering skal den øvre grænse for fejlen akkumuleres. De komprimerede vægte kan ikke anvendes som præcise frekvenser for enkelte nøgler.
