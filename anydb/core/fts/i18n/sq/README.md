# anydb_fts_core

Një bërthamë shumëgjuhëshe e shkëputur nga dialektet konkrete SQL dhe motorët e ruajtjes, për ndarjen e tekstit në fjalë dhe kërkimin me tekst të plotë; në nivelin bazë bazohet në [mcut](https://crates.io/crates/mcut) për ndarjen e tekstit kinez dhe të përzier, ndërsa përdor [lexf](https://crates.io/crates/lexf) për bashkimin e formave të fjalëve; ofrohet gjithashtu për përdorim të përbashkët nga `core/expr`, `engine/fts` dhe moduli i kërkimit me tekst të plotë i Valkey.

## Aftësitë kryesore

- Unifikon `TsConfig` (mbështet zbulimin automatik të gjuhës, kinezishten e thjeshtuar dhe tradicionale, si edhe anglishten, frëngjishten, gjermanishten, spanjishten, rusishten, arabishten, hebraishten, japonishten, koreanishten etj.)
- Ndërtimin dhe serializimin e `TsVector` (ruan informacionin e pozicioneve të fjalëve me indeksim 1-based për të mbështetur kërkimet me distancë frazash `<->` dhe `<N>`)
- Analizimin dhe vlerësimin e `TsQuery` (përshtatja me parashtesa, filtrimi sipas peshës, operatorët Boolean dhe të frazave, si dhe vlerësimi i përputhshmërisë me `ts_rank`)
