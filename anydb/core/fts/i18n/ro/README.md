# anydb_fts_core

Un nucleu multilingv de tokenizare a textului integral și de interogare, decuplat de dialectele SQL specifice și de motoarele de stocare. În spatele scenei, utilizează [mcut](https://crates.io/crates/mcut) pentru tokenizarea textului chinezesc și a textului mixt, combinat cu [lexf](https://crates.io/crates/lexf) pentru normalizarea morfologică, și este partajat de `core/expr`, `engine/fts` și modulul de căutare text integral Valkey.

## Funcționalități principale

- `TsConfig` unificat (suportă detectarea automată a limbii, chineza simplificată/tradițională și limbi precum engleza, franceza, germana, spaniola, rusa, araba, ebraica, japoneza și coreeana)
- Construirea și serializarea `TsVector` (păstrează pozițiile termenilor pornind de la 1, pentru a permite recuperarea proximității frazelor prin `<->` și `<N>`)
- Analiza și evaluarea `TsQuery` (potrivire prefixală, filtrare bazată pe pondere, operatori booleeni și de frază, precum și calculul relevanței prin `ts_rank`)
