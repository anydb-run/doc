# Conteggio con deduplicazione in streaming

`sampled_ndv` riceve hash a 64 bit distribuiti uniformemente e conserva i campioni fino a un limite di capacità. È adatto per statistiche su visitatori, chiavi di indice o tipi di eventi suddivisi in shard.

## Utilizzo

I due shard contengono alcune chiavi in comune. Dopo la fusione, ogni hash viene contato una sola volta.

```rust
use sampled_ndv::Sketch;

fn main() {
  let mut left = Sketch::<1024>::default();
  let mut right = Sketch::<1024>::default();
  for key in 0_u64..500 {
    left.insert(ihash::hash64(&key.to_le_bytes()));
  }
  for key in 250_u64..750 {
    right.insert(ihash::hash64(&key.to_le_bytes()));
  }
  left.merge(&right);
  assert_eq!(left.ndv(), 750);
}
```

## Precisione e fusione

Prima del primo superamento della capacità, il risultato corrisponde al numero di hash distinti. Le collisioni di hash uniscono chiavi diverse. Superato il limite, la condizione sugli zeri consecutivi a bit meno significativi viene gradualmente rafforzata; la cardinalità viene stimata moltiplicando il numero di campioni conservati per l'inverso del tasso di campionamento. Con una capacità molto ridotta, il campione potrebbe risultare vuoto e il risultato potrebbe essere zero. Non inserire direttamente numeri progressivi.

Gli shard condividono la stessa capacità, la stessa codifica delle chiavi, lo stesso algoritmo di hash e lo stesso seed. `merge` applica condizioni di campionamento più restrittive prima di deduplicare. La fusione ripetuta dello stesso campione non comporta un conteggio duplicato.

Utilizzare `mask()` e `sample()` per salvare lo stato; l'ordine di iterazione non è fisso. `Sketch::restore` rifiuta maschere a bit meno significativi non consecutive, hash duplicati, hash che non soddisfano le condizioni di campionamento e snapshot che superano la capacità. La parte chiamante è responsabile della registrazione dell'algoritmo, del seed e della capacità.
