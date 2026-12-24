# anydb_fts_core

Një bërthamë shumëgjuhëshe për ndarjen e tekstit në fjalë dhe për kërkimin me tekst të plotë, e pavarur nga dialektet e caktuara SQL dhe nga motorët e ruajtjes të dhënave. Në shtresën bazore përdor [mcut](https://crates.io/crates/mcut) për të ndarë në fjalë tekstin kinez dhe atë të gjuhëve të përziera, dhe [lexf](https://crates.io/crates/lexf) për normalizimin morfologjik, që të ndahet si bashkëpërdorim me `core/expr`, `engine/fts` dhe modulët e kërkimit me tekst të plotë të Valkey.

## Funksionet kryesore

- `TsConfig` e unifikuar (mbështet zbulimin automatik të gjuhës, kinezishten e thjeshtuar dhe atë tradicionale, si edhe anglishten, frëngjishten, gjermanishten, spanjishten, rusishten, arabishten, hebraishten, japonishten dhe koreanishten)
- Ndërtimi dhe serializimi i `TsVector` (ruan të dhënat e pozicioneve të termave që fillojnë nga 1, për të mbështetur kërkimin e afërsisë së frazave me `<->` dhe `<N>`)
- Analiza dhe vlerësimi i `TsQuery` (përputhja me parashtesë, filtrimi sipas peshës, operatorët boolean dhe të frazave, si edhe pikëzimi i përputhshmërisë me `ts_rank`)
