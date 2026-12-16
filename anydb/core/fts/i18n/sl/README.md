# anydb_fts_core

Večjezično jedro za tokenizacijo polnega besedila in iskanje, neodvisno od določenih dialektov SQL in shrambnih mehanizmov. V ozadju uporablja [mcut](https://crates.io/crates/mcut) za tokenizacijo kitajskega in mešanih jezikovnih besedil, v kombinaciji z [lexf](https://crates.io/crates/lexf) za morfološko normalizacijo, ter ga skupaj uporabljajo `core/expr`, `engine/fts` in modul za iskanje polnega besedila Valkey.

## Ključne zmogljivosti

- Enoten `TsConfig` (podpira samodejno zaznavanje jezika, poenostavljeno in tradicionalno kitajščino ter jezike, kot so angleščina, francoščina, nemščina, španščina, ruščina, arabščina, hebrejščina, japonščina in korejščina)
- Izgradnja in serializacija `TsVector` (ohranja pozicije izrazov, začenši z 1, da podpira iskanje bližine fraz z `<->` in `<N>`)
- Analiza in evalvacija `TsQuery` (ujemanje predpon, filtriranje glede na težo, boolovske in frazne operaterje ter merjenje ustreznosti z `ts_rank`)
