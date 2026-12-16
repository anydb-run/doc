# anydb_fts_core

Un nucleo multilingue per la tokenizzazione e le query full-text, disaccoppiato da specifici dialetti SQL e motori di archiviazione. Internamente, utilizza [mcut](https://crates.io/crates/mcut) per tokenizzare testi in cinese e multilingue, combinato con [lexf](https://crates.io/crates/lexf) per la normalizzazione morfologica, ed è condiviso da `core/expr`, `engine/fts` e dal modulo di ricerca full-text di Valkey.

## Funzionalità principali

- `TsConfig` unificato (supporta il rilevamento automatico della lingua, il cinese semplificato/tradizionale e lingue come inglese, francese, tedesco, spagnolo, russo, arabo, ebraico, giapponese e coreano)
- Costruzione e serializzazione di `TsVector` (mantiene le posizioni dei termini a indice 1 per supportare il recupero di prossimità delle frasi tramite `<->` e `<N>`)
- Analisi ed esecuzione di `TsQuery` (corrispondenza di prefissi, filtraggio basato su peso, operatori booleani e di frase, e punteggio di rilevanza tramite `ts_rank`)
