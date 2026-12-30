# Scansione dei confini di record tra blocchi

Localizza record completi all'interno di un flusso di byte arbitrariamente suddiviso. Lo scanner mantiene lo stato di inizio campo, citazione ed escape senza conservare l'input né allocare memoria. Ideale per la lettura frammentata di testi a campi separati o per l'invio di record codificati riga per riga.

## Utilizzo

```rust
use record_boundary::Scanner;

fn main() {
  let mut scan = Scanner::csv(b',', b'"', b'"');
  assert_eq!(scan.feed(b"1,\"two\n"), None);
  assert_eq!(scan.feed(b"lines\"\nnext"), Some(7));
  let mut row = scan.split(b"a,b\r\nc,d");
  assert_eq!(row.next(), Some(&b"a,b\r\n"[..]));
  assert_eq!(row.next(), Some(&b"c,d"[..]));
}
```

`Scanner::csv` accetta in sequenza separatore, delimitatore di citazione e carattere di escape. Solo la citazione all'inizio di un campo attiva la modalità citazione. Se il delimitatore di citazione coincide con il carattere di escape, due citazioni consecutive rappresentano una citazione letterale. L'interpretazione è corretta anche se i due byte appartengono a blocchi di dati diversi. `Scanner::text` salta il byte successivo al carattere di escape.

`feed` accetta solo la parte non ancora scansionata. La lunghezza restituita è calcolata a partire dall'inizio dello slice corrente e include il newline terminale. Al raggiungimento di un confine, lo stato viene automaticamente azzerato e lo slice rimanente può essere nuovamente passato in input. `None` indica che il blocco corrente è esaurito; lo stato viene mantenuto per il blocco successivo. Per abbandonare il record corrente, chiamare `reset`.

`split` prende in prestito direttamente i record dal buffer completo, conservando il terminale di riga e l'ultimo segmento privo di newline. Si limita a individuare i confini. A fine input, la decisione su come gestire citazioni incomplete e su come segnalare gli errori nei campi spetta al parser di livello superiore.
