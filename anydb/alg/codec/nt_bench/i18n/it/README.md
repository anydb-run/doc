# nt_bench

Quando si valutano un parser e una libreria di serializzazione, misurare solo i tempi non riflette la pressione in memoria causata dalle allocazioni in heap.

`nt_bench` fornisce un benchmark di confronto per [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) e [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Utilizzando [`nested-text`](https://docs.rs/nested-text) come baseline, si misurano simultaneamente i tempi medi e il numero di allocazioni in heap per operazione.

Prima della fine del benchmark, viene eseguita una verifica incrociata dei risultati di de-serializzazione e del round-trip di serializzazione, per garantire la coerenza semantica tra le due parti confrontate.

## Utilizzo

```bash
cargo run --profile bench -p nt_bench
```

I campioni vengono generati in memoria: 200 dizionari annidati, ciascuno contenente due stringhe, un elenco di tre elementi e un dizionario figlio a due chiavi (dove `desc` è un valore multi-riga su tre righe).

Ogni operazione viene prima riscaldata per 10 iterazioni, poi cronometrata per 200 round, stampando i tempi medi e il numero di allocazioni per singola operazione.

## Confronto delle prestazioni

Misurazioni su `aarch64`, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operazione                    | Implementazione attuale        | [`nested-text`](https://docs.rs/nested-text) | Allocazioni     |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Validazione sintassi          | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849     |
| Parsing in albero di valori   | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849   |
| Deserializzazione (ownership) | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682 |
| Deserializzazione (borrow)    | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682   |
| Serializzazione               | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415     |

I tempi assoluti variano in base all'hardware e ai parametri di compilazione; il confronto in termini di rapporto è più significativo.

## Descrizione

- Il baseline utilizza `loads`, `from_str` e `to_string` di `nested-text`, con la stessa configurazione di build ottimizzata del presente repository.
- Il numero di allocazioni viene conteggiato tramite un wrapper `GlobalAlloc`, con `alloc` e `realloc` conteggiati ciascuno come una chiamata.
- I campioni vengono generati in memoria, senza letture o scritture su disco, per escludere le interferenze da I/O file.
- Prima della fine si verifica che i risultati di de-serializzazione delle due implementazioni siano identici, che le versioni borrowed e owned coincidano campo per campo e che l'output di serializzazione sia analizzabile in round-trip.
