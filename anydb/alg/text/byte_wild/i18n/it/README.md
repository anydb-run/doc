# Corrispondenza con jolly a livello di byte

Corrisponde direttamente a qualsiasi sequenza di byte, inclusi byte nulli e UTF-8 non valido, senza necessità di decodifica dei caratteri. Adatto per il filtraggio di chiavi, le regole per gli host e le clausole `LIKE` in SQL. La corrispondenza copre l'intero input senza allocare memoria durante l'elaborazione.

## Jolly a livello di byte

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` è case-sensitive. `*` corrisponde a una lunghezza arbitraria, `?` corrisponde a un singolo byte. `[a-z]` e `[z-a]` indicano lo stesso intervallo; l'`^` iniziale nega l'insieme. Il backslash mette in evidenzia il byte successivo; una parentesi quadra sinistra non chiusa viene interpretata letteralmente.

## LIKE in SQL

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % corrisponde a un numero qualsiasi di caratteri, _ corrisponde a un singolo carattere e non a un singolo byte.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // La conversione a maiuscolo/minuscolo riguarda solo le lettere latine.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' trasforma il segno di percentuale che lo segue in un carattere letterale.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Il pattern non può terminare con un carattere di escape.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: case-sensitive, utilizza di default il backslash come carattere di escape.
- `like_match_ci`: non distingue tra maiuscole e minuscole per le lettere latine, utilizza di default il backslash come carattere di escape.
- `like_match_with`: consente di personalizzare il carattere di escape; passando `None` si disattiva l'escaping, mentre con `Fold::Ascii` si convertono le lettere latine.

`_` conta in base ai punti Unicode: un carattere cinese o un'emoji occupano ciascuno un `_`. La gestione degli escape precede quella dei jolly, quindi `ESCAPE '%'` può corrispondere a un segno di percentuale letterale. Per una conversione completa di maiuscole/minuscole secondo Unicode, convertire prima entrambi i lati in minuscolo e poi utilizzare `like_match`.

## Scelte progettuali

`LIKE` conserva solo la posizione di backtracking dell'ultimo `%`, e il backtracking procede sempre in avanti. Quando il pattern è fisso, il tempo di esecuzione cresce linearmente con la lunghezza del testo, senza superare nel caso peggiore il prodotto tra la lunghezza del testo e quella del pattern. I prefissi letterali vengono confrontati una sola volta tramite slicing; dopo un `%`, le sequenze consecutive di caratteri letterali, con distinzione maiuscole/minuscole, vengono localizzate con una singola ricerca di caratteri.

Anche i jolly a livello di byte registrano solo la posizione dell'ultimo jolly a lunghezza variabile, ma il backtracking può comportare confronti ripetuti del suffisso del pattern; pattern lunghi e input ripetuti aumentano il tempo di esecuzione.

Entrambi i metodi sono pensati per pattern e testi brevi. Se lo stesso pattern deve essere applicato ripetutamente su testi molto lunghi, è preferibile ricorrere a indici invertiti o a espressioni regolari precompilate.
