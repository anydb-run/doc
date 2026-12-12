# anydb_fts_core

Un nucleo multilingue per la segmentazione e la ricerca full-text, disaccoppiato da specifici dialetti SQL e motori di archiviazione. Il livello sottostante si basa su [mcut](https://crates.io/crates/mcut) per la segmentazione del testo cinese e misto, integrando [lexf](https://crates.io/crates/lexf) per la normalizzazione delle forme lessicali. È inoltre riutilizzabile da `core/expr`, `engine/fts` e dal modulo di ricerca full-text di Valkey.

## Funzionalità principali

- Configurazione unificata di `TsConfig` (supporta il rilevamento automatico della lingua, cinese semplificato e tradizionale, inglese, francese, tedesco, spagnolo, russo, arabo, ebraico, giapponese, coreano, ecc.)
- Costruzione e serializzazione di `TsVector` (conserva le informazioni sulla posizione 1-based per supportare la ricerca per vicinanza di frasi con `<->` e `<N>`)
- Analisi ed esecuzione di `TsQuery` (corrispondenza di prefissi, filtraggio per peso, operatori booleani e di frase, punteggio di rilevanza con `ts_rank`)
