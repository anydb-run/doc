# anydb_fts_core

Un nucleo multilingue per la segmentazione e la ricerca full-text, disaccoppiato da specifici dialetti SQL e motori di archiviazione. A livello inferiore utilizza [mcut](https://crates.io/crates/mcut) per la segmentazione del testo in cinese e in lingue miste, e combina [lexf](https://crates.io/crates/lexf) per la normalizzazione delle forme lessicali, condiviso da `core/expr`, `engine/fts` e dal modulo di ricerca full-text di Valkey.

## Funzionalità principali

- `TsConfig` unificato (supporta il rilevamento automatico della lingua, il cinese semplificato e tradizionale, nonché inglese, francese, tedesco, spagnolo, russo, arabo, ebraico, giapponese e coreano)
- Costruzione e serializzazione di `TsVector` (conserva le informazioni sulla posizione delle voci a partire da 1, per supportare le ricerche di prossimità di frasi tramite `<->` e `<N>`)
- Analisi ed esecuzione di `TsQuery` (corrispondenza di prefissi, filtraggio basato su pesi, operatori booleani e di frase, nonché punteggio di rilevanza tramite `ts_rank`)
