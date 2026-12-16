# anydb_fts_core

Ein mehrsprachiger Volltext-Tokenisierungs- und Abfragekernel, der von spezifischen SQL-Dialekten und Speicherengines entkoppelt ist. Intern nutzt er [mcut](https://crates.io/crates/mcut) zur Tokenisierung chinesischer und gemischt-sprachiger Texte in Kombination mit [lexf](https://crates.io/crates/lexf) für die morphologische Normalisierung und wird von `core/expr`, `engine/fts` und dem Valkey-Volltextsuchmodul gemeinsam verwendet.

## Wichtige Funktionen

- Einheitlicher `TsConfig` (unterstützt automatische Spracherkennung, vereinfachtes und traditionelles Chinesisch sowie Sprachen wie Englisch, Französisch, Deutsch, Spanisch, Russisch, Arabisch, Hebräisch, Japanisch und Koreanisch)
- Erstellung und Serialisierung von `TsVector` (erhält 1-basierte Termpositionen für Phrasennäheabfragen mit `<->` und `<N>`)
- Parsing und Auswertung von `TsQuery` (Präfixabgleich, gewichtsbasierte Filterung, boolesche und Phrasenoperatoren sowie Relevanzbewertung mit `ts_rank`)
