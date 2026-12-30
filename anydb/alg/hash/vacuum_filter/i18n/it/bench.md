## Valutazione delle prestazioni

L'ambiente di valutazione è Apple M2 Max; test effettuati con il file di configurazione `bench` (ottimizzato per il link completo attivato) a un tasso di carico di 0,9042, con tutte le operazioni di inserimento e cancellazione completate senza perdite e risultati vettoriali e scalari coerenti.

- `Vf8` – Spazio occupato: 1,106 B/key (circa 8,85 bit/key)
- `Vf8` – Throughput di inserimento: 57,27 M op/s; throughput di cancellazione: 99,28 M op/s
- `Vf8` – Query puntuale: vettoriale 533,10 M op/s; scalare 186,83 M op/s (accelerazione ×2,85)
- `Vf8` – Query in batch: vettoriale 593,25 M op/s; scalare 209,03 M op/s (accelerazione ×2,84)
- `Vf16` – Spazio occupato: 2,212 B/key
- `Vf16` – Throughput di inserimento: 55,94 M op/s; throughput di cancellazione: 99,08 M op/s
- `Vf16` – Query puntuale: vettoriale 488,95 M op/s; scalare 144,43 M op/s (accelerazione ×3,39)
- `Vf16` – Query in batch: vettoriale 530,92 M op/s; scalare 171,24 M op/s (accelerazione ×3,10)
