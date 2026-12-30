# Istogramma a chiavi ordinate

`ord_histogram` gestisce chiavi ordinabili. Un'unica ordinazione restituisce per ciascuna chiave la frequenza, le posizioni originali e il coefficiente di correlazione con l'ordine delle chiavi, e consente di costruire istogrammi con un diverso numero di bucket. Adatto a stringhe di byte, interi e chiavi composte.

## Utilizzo

La stessa chiave resta sempre nello stesso bucket. Anche quando un punto caldo attraversa la posizione di partizionamento target, la sua frequenza viene preservata integralmente.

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

## Metodo di stima

- `Ranked::new` ordina per chiave; le chiavi a parità assumono il rango medio. La compressione delle frequenze avviene nello stesso buffer e la covarianza viene accumulata per gruppo. Il coefficiente di correlazione per campioni vuoti e costanti è per convenzione pari a uno.
- `histogram` regola l'obiettivo in base alle righe residue e al numero di bucket; ogni bucket conserva almeno una chiave distinta. Ciascun bucket registra le chiavi e le frequenze a entrambe le estremità, il conteggio cumulativo di righe e il numero di valori distinti nel bucket.
- `selectivity_eq` localizza il bucket tramite ricerca binaria. Le frequenze agli estremi del bucket sono esatte; gli intervalli tra i bucket restituiscono zero. Le altre chiavi all'interno del bucket usano la frequenza media esclusi i due estremi, il che può sovrastimare chiavi inesistenti.
- `selectivity_range` distingue intervalli aperti e chiusi tramite `Bound`; due ricerche binarie bastano per risolvere. Bucket interi ed estremi noti vengono calcolati sulle righe effettive. Quando le chiavi hanno solo un ordine, non è possibile inferire distanze intra-bucket: un singolo confine ignoto assume il rango medio interno, e due confini diversi nello stesso bucket sono stimati con la span attesa di posizione uniforme. Per distribuzioni asimmetriche o intervalli stretti, aumentare il numero di bucket o conservare contatori esatti.

## Memoria e complessità

L'ordinamento del campione costa O(n log n); dopo l'ordinamento, il partizionamento nei bucket è lineare rispetto al numero di chiavi distinte. L'istogramma replica solo le chiavi di confine e le query costano O(log b), dove b è il numero di bucket. `into_counts` trasferisce il buffer di ordinamento. `retain_frequent` seleziona prima e ordina dopo, conservando un prefisso in ordine decrescente di frequenza e, a parità di frequenza, in ordine crescente di chiave. Entrambi conservano la capacità originale; quando si trattengono a lungo risultati piccoli, è possibile ridimensionare on-demand.

## Frequenze già aggregate

Se si dispongono di frequenze a interi positivi in ordine strettamente crescente di chiave, `Histogram::from_counts` costruisce direttamente l'istogramma. Il costo cresce linearmente con il numero di chiavi distinte e non espande per peso. Ordine non crescente, chiavi duplicate, pesi nulli o overflow del totale restituiscono `None`.

`compact_counts` fonde in-place i pesi di chiavi adiacenti nella chiave massima del gruppo, utile per limitare l'occupazione di memoria per statistiche a intervallo. Quando la capacità è maggiore di uno, conserva la chiave minima e quella massima, mantenendo invariato il peso totale. Il valore restituito è l'errore massimo cumulato sulle righe introdotto dalla fusione corrente. Per compressioni multiple è necessario accumulare il limite superiore dell'errore. I pesi compressi non sono utilizzabili come frequenze esatte di una singola chiave.
