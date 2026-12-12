# anydb_fts_core

Von konkreten SQL-Dialekten und Speicher-Engines entkoppelter, sprachübergreifender Volltext-Tokenisierungs- und Abfragekern, der auf [mcut](https://crates.io/crates/mcut) (Tokenisierung chinesischer und gemischter Texte) und [lexf](https://crates.io/crates/lexf) (Lemmatisierung) aufbaut und von `core/expr`, `engine/fts` sowie dem Valkey-Volltextsuchmodul wiederverwendet wird.

## Hauptfunktionen

- Einheitlicher `TsConfig` (unterstützt automatische Spracherkennung sowie vereinfachtes und traditionelles Chinesisch, Englisch, Französisch, Deutsch, Spanisch, Russisch, Arabisch, Hebräisch, Japanisch, Koreanisch u. a.)
- Erstellung und Serialisierung von `TsVector` (behalten die 1-basierten Positionsangaben bei, um Phrasensuchen mit `<->` und `<N>` zu ermöglichen)
- Analyse und Auswertung von `TsQuery` (Präfixmatch, Gewichtungsfilter, boolesche und Phrasenoperatoren sowie Relevanzbewertung per `ts_rank`)
