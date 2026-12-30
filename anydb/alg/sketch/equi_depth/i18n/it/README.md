# Istogramma a profondità equa

`equi_depth` comprime i campioni numerici in bucket ordinati, per stimare la densità di un singolo punto, la percentuale di un intervallo e le statistiche di fusione delle partizioni. Ogni bucket registra il limite superiore e il conteggio; l'istogramma conserva separatamente il valore minimo.

## Fusione delle partizioni

```rust
use core::num::NonZeroUsize;
use equi_depth::{Error, Histogram};

fn main() -> Result<(), Error> {
  let limit = NonZeroUsize::new(4).unwrap();
  let a = Histogram::from_sorted(&[1.0, 2.0, 3.0], limit);
  let b = Histogram::build(vec![4.0, 2.0, 2.0], limit);
  let hist = a.merge(&b, limit)?;
  assert_eq!(hist.total(), 6);
  assert_eq!(hist.lower(), Some(1.0));
  Ok(())
}
```

## Interfacce selezionate

- `build` accetta campioni non ordinati, rimuove i valori non finiti e li ordina in loco. `from_sorted` utilizza campioni finiti già disposti in ordine crescente. I bucket con lo stesso limite superiore vengono uniti; il numero effettivo di bucket può risultare inferiore al limite massimo.
- `merge` avanza progressivamente secondo i limiti superiori tramite due cursori. All'interno di ciascun bucket stima il conteggio cumulativo assumendo una distribuzione uniforme, quindi calcola le differenze tra valori adiacenti. Il tempo di fusione cresce linearmente con il numero di bucket di input; viene allocato solo lo spazio per il risultato. Il totale rimane invariato, ma una nuova suddivisione in bucket comporta una perdita di precisione; l'ordine di fusione può influenzare la distribuzione.
- `selectivity_eq` individua tramite ricerca binaria il bucket in cui ricade il valore. Per un bucket a singolo punto, la corrispondenza avviene solo per quel punto; per valori oltre il range, si adotta la densità del bucket marginale. `selectivity_range` stima la percentuale coperta da un intervallo chiuso; l'estremo assente indica un limite illimitato.
- `lower()` e `bucket_li()` leggono rispettivamente il valore minimo e i bucket. Un istogramma vuoto si crea con `Histogram::default()`. Al ripristino di un istogramma non vuoto, `restore` verifica che i limiti superiori siano strettamente crescenti, che i conteggi siano positivi e che il totale non vada in overflow.
