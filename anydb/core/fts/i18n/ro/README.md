# anydb_fts_core

Un nucleu multilingv de tokenizare și interogare full-text, decuplat de dialectele SQL și de motoarele de stocare; la nivel de bază, folosește [mcut](https://crates.io/crates/mcut) pentru segmentarea textului chinezesc și mixt, combinat cu [lexf](https://crates.io/crates/lexf) pentru lematizarea cuvintelor, fiind reutilizat de `core/expr`, `engine/fts` și modulul de căutare full-text Valkey.

## Funcționalități principale

- Unificare `TsConfig` (detectare automată a limbii, chineză simplificată/tradițională, engleză, franceză, germană, spaniolă, rusă, arabă, ebraică, japoneză, coreeană etc.)
- Construirea și serializarea `TsVector` (păstrează informația de poziție 1-based a cuvintelor pentru a susține interogări de proximitate a frazelor cu `<->` și `<N>`)
- Analiza și evaluarea `TsQuery` (potrivire cu prefix, filtrare după pondere, operatori booleeni și de frază, scor de relevanță `ts_rank`)
