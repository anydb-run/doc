# ec_simd

Codice di correzione degli errori Reed–Solomon sistemico per lo storage orientato agli oggetti. In fase di scrittura, i frammenti di dati originali vengono conservati e vengono generati i frammenti di parità. Quando una richiesta di lettura incontra un disco offline, è possibile ripristinare solo l'intervallo di byte necessario. La riparazione in background può reintegrare tutti i frammenti mancanti in un'unica operazione.

## Utilizzo

Passare i frammenti nell'ordine: prima i frammenti di dati, poi quelli di parità. Nell'esempio, i frammenti di dati `b` e di parità `q` non sono disponibili.

```rust
use ec_simd::{Codec, Result};

fn main() -> Result<()> {
  let codec = Codec::new(3, 2)?;
  let mut a = [0x11; 4096];
  let b = [0x22; 4096];
  let mut c = [0x44; 4096];
  let mut p = [0; 4096];
  let mut q = [0; 4096];
  codec.encode(&[&a, &b, &c], &mut [&mut p, &mut q])?;

  // La lettura degradata ripristina solo l'intervallo richiesto, saltando i frammenti di parità mancanti.
  let mut out = [0; 512];
  let present = [true, false, true, true, false];
  codec.reconstruct_data(
    &mut [
      &mut a[512..1024],
      &mut out,
      &mut c[512..1024],
      &mut p[512..1024],
      &mut [],
    ],
    &present,
  )?;
  assert_eq!(out, b[512..1024]);

  // La riparazione in background reintegra entrambi i frammenti.
  let mut data = [0; 4096];
  let mut parity = [0; 4096];
  codec.reconstruct(
    &mut [&mut a, &mut data, &mut c, &mut p, &mut parity],
    &present,
  )?;
  assert_eq!(data, b);
  assert_eq!(parity, q);
  Ok(())
}
```

## Scrittura e lettura

- `Codec::new(k, p)` specifica il numero di frammenti di dati e di parità; entrambi devono essere positivi e la loro somma non deve superare 255. Le istanze possono essere riutilizzate tra più stripe.
- `encode` richiede che tutti i frammenti abbiano la stessa lunghezza. Se alla fine manca un intero stripe, il chiamante deve eseguire il padding e registrare la lunghezza originale.
- `reconstruct_data` è utilizzato per la lettura degradata. Tutti i frammenti disponibili e il buffer di destinazione devono coprire lo stesso intervallo all'interno dei frammenti. Indicare come `false` i frammenti non letti o con checksum non valida. Per i frammenti mancanti che non necessitano di ripristino, passare uno slice vuoto; i frammenti di parità rimangono invariati.
- `reconstruct` è utilizzato per la riparazione: per ogni frammento mancante è necessario fornire un buffer scrivibile della stessa lunghezza. Se il numero totale di frammenti mancanti supera `p`, entrambe le interfacce di ripristino restituiscono `TooManyMissing`.

Il codice di correzione degli errori non è in grado di riconoscere i frammenti danneggiati erroneamente contrassegnati come disponibili. Durante la lettura, verificare prima la checksum del frammento; le letture per intervallo devono coprire le corrispondenti unità di parità.

## Formato di archiviazione

Si utilizza GF(2⁸), con polinomio primitivo `0x11d`. La coordinata della colonna di dati `j` è `z = p + j`; il coefficiente della riga di parità `i` è `z / (i XOR z)`, dove la divisione avviene nel campo finito. Righe e colonne sono indicizzate a partire da zero.

Il primo frammento di parità è l'OR esclusivo di tutti i frammenti di dati. Questo formato non è compatibile con i vecchi frammenti di parità non normalizzati. I metadati dell'oggetto devono registrare il formato di codifica, la disposizione dei frammenti e la dimensione dello stripe. Durante la migrazione, è necessario rigenerare i frammenti di parità utilizzando i dati completi.

## Overhead computazionale

La costruzione, la codifica e il ripristino non effettuano allocazioni sull'heap. Il percorso di ripristino generico utilizza un array di stack di dimensioni fisse per memorizzare coordinate e pesi, calcolando direttamente i coefficienti di ripristino in base alla posizione dei frammenti mancanti.

Ciascun frammento elabora `L` byte; mancano `d` frammenti di dati e vengono prodotti `r` frammenti.

- La codifica richiede un tempo O(k + p + kpL).
- Il ripristino richiede un tempo O(k + p + kd + krL). Se manca un solo frammento di dati e il primo frammento di parità è disponibile, per ripristinarlo è sufficiente un OR esclusivo.
- [fearless_simd](https://crates.io/crates/fearless_simd) fornisce operazioni vettoriali. Le interfacce di basso livello `mul_slice`, `mul_add_slice` e `xor_slice` elaborano solo il prefisso nella lunghezza di sovrapposizione tra input e output.
