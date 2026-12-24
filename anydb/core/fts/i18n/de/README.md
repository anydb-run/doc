# anydb_fts_core

Ein mehrsprachiger Volltext-Segmentierungs- und Abfragekern, der von bestimmten SQL-Dialekten und Speicher-Engines entkoppelt ist. Im Hintergrund wird [mcut](https://crates.io/crates/mcut) zur Segmentierung chinesischer und gemischtsprachiger Texte verwendet, ergänzt um [lexf](https://crates.io/crates/lexf) für die Lemmatisierung, gemeinsam genutzt von `core/expr`, `engine/fts` und dem Valkey-Volltextsuchmodul.

## Kernfunktionen

- Einheitlicher `TsConfig` (unterstützt automatische Spracherkennung, vereinfachtes und traditionelles Chinesisch sowie Englisch, Französisch, Deutsch, Spanisch, Russisch, Arabisch, Hebräisch, Japanisch und Koreanisch)
- Erstellung und Serialisierung von `TsVector` (beibehält die Positionsangaben der Begriffe ab Index 1, um phrasennahe Suchen mit `<->` und `<N>` zu ermöglichen)
- Analyse und Auswertung von `TsQuery` (Präfixabgleich, gewichtsbasierte Filterung, boolesche und Phrasenoperatoren sowie der `ts_rank`-Relevanz-Score)
