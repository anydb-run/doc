# anydb_fts_core

Un nucleu multilingv de tokenizare și interogare full-text, decuplat de dialecte SQL și motoare de stocare specifice. La nivel de bază, utilizează [mcut](https://crates.io/crates/mcut) pentru tokenizarea textelor în chineză și texte mixte, combinând acest lucru cu [lexf](https://crates.io/crates/lexf) pentru normalizarea formelor lexicale, fiind partajat de `core/expr`, `engine/fts` și modulul de căutare full-text Valkey.

## Funcționalități principale

- `TsConfig` unificat (cu detectare automată a limbii, suport pentru chineză simplificată și tradițională, precum și pentru engleză, franceză, germană, spaniolă, rusă, arabă, ebraică, japoneză și coreeană)
- Construirea și serializarea `TsVector` (păstrând pozițiile termenilor, indexate de la 1, pentru a susține interogările de proximitate a frazelor cu `<->` și `<N>`)
- Analiza și evaluarea `TsQuery` (potrivire cu prefixe, filtrare ponderată, operatori booleeni și de frază, precum și scorul de relevanță `ts_rank`)
