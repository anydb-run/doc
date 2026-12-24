# anydb_fts_core

Večjezično jedro za razčlenjevanje in iskanje polnega besedila, ki je odkrito od določenega dialekta SQL in shrambenega mehanizma. Njegova spodnja plast uporablja [mcut](https://crates.io/crates/mcut) za razčlenjevanje kitajskih in mešanih jezikovnih besedil ter [lexf](https://crates.io/crates/lexf) za normalizacijo oblik besed, skupno za `core/expr`, `engine/fts` in modul za iskanje polnega besedila v Valkeyju.

## Ključne funkcije

- Enoten `TsConfig` (podpira samodejno zaznavanje jezika, poenostavljeno in tradicionalno kitajščino ter angleščino, francoščino, nemščino, španščino, ruščino, arabščino, hebrejščino, japonščino in korejščino)
- Izgradnja in serializacija `TsVector` (ohranja položaje besednih enot, ki se začnejo pri 1, za podporo iskanju bližine fraz z `<->` in `<N>`)
- Analiza in ovrednotenje `TsQuery` (ujemanje predpon, filtriranje na podlagi uteži, boolovski in frazni operaterji ter ocena sorodnosti `ts_rank`)
