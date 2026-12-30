# Stima della frequenza in streaming

`freq_sketch` stima la frequenza di occorrenza delle chiavi di byte in uno spazio fisso. Non richiede la conservazione delle chiavi originali, supporta la scrittura in un colpo solo del numero di ripetizioni e consente di unire frammenti diversi con la medesima configurazione.

## Uso

Esempio di conteggio delle occorrenze dello stesso prodotto in due frammenti.

```rust
use freq_sketch::Sketch;

fn main() {
  let mut left = Sketch::<2048, 4>::default();
  left.add(b"apple", 7);
  let mut right = Sketch::default();
  right.add(b"apple", 3);
  left.merge(&right);
  assert_eq!(left.total(), 10);
  assert_eq!(left.estimate(b"apple"), 10);
}
```

## Scelta dei parametri

- `Sketch<W, D>` è composto da D righe, ciascuna contenente W contatori senza segno, e occupa 4 × W × D byte di spazio di conteggio. La larghezza di riga deve essere una potenza di due maggiore di uno e il numero di righe deve essere positivo. La somma di tutti gli indici di riga utilizza al massimo 64 bit; le dimensioni vengono verificate in fase di compilazione.
- `add` ed `estimate` calcolano l'hash della chiave una sola volta. Ogni riga seleziona lo slot utilizzando segmenti di bit non sovrapposti; la query restituisce il conteggio minimo tra tutte le righe. Le collisioni di hash possono far risultare il valore eccessivamente alto. A parità di numero di righe, aumentare la larghezza di riga riduce in genere le collisioni.
- `add_hash` ed `estimate_hash` riutilizzano un hash uniforme già disponibile. I numeri consecutivi non possono essere usati direttamente come hash. Tutti i frammenti, le query e gli aggiornamenti devono impiegare la stessa codifica, lo stesso algoritmo di hash e lo stesso seed.
- `merge` somma per slot; il peso della stessa chiave nei diversi frammenti viene accorpato. Le unioni ripetute causano un conteggio duplicato. Quando uno slot raggiunge `u32::MAX`, smette di incrementarsi e le frequenze superiori a tale valore possono risultare sottostimate. `total` accumula in modo indipendente il peso complessivo e, una volta raggiunto `u64::MAX`, smette di crescere.

Aggiornamenti e query accedono ciascuno a D slot, mentre la fusione percorre l'intera tabella di conteggio.

## Salvataggio e ripristino

`write` aggiunge a un buffer di byte il peso totale, la larghezza del conteggio e i conteggi di gruppo. Ogni otto slot sono rappresentati da un byte che indica le posizioni non nulle; vengono scritti solo i valori diversi da zero. L'intera tabella viene codificata in little-endian con da uno a quattro byte, in base al valore massimo.

`read` legge uno snapshot completo e ne verifica la lunghezza e il peso di ciascuna riga. In caso di saturazione dei contatori, la somma delle righe può risultare inferiore al peso totale. La parte chiamante è responsabile della registrazione dei confini dello snapshot e della coerenza tra numero di righe, larghezza di riga, codifica delle chiavi e algoritmo di hash. Dopo il ripristino è possibile continuare ad aggiornare e a unire.
