# anydb_fts_core

Višejezična jezgra za tokenizaciju i upite punog teksta, odvojena od konkretnih SQL dijalekata i mehanizama pohrane. U pozadini koristi [mcut](https://crates.io/crates/mcut) za tokenizaciju kineskog i miješanog teksta, u kombinaciji s [lexf](https://crates.io/crates/lexf) za morfološku normalizaciju, a dijele je komponente `core/expr`, `engine/fts` i modul za pretraživanje punog teksta u Valkeyju.

## Ključne mogućnosti

- Jedinstveni `TsConfig` (podržava automatsko prepoznavanje jezika, pojednostavljeni i tradicionalni kineski te jezike poput engleskog, francuskog, njemačkog, španjolskog, ruskog, arapskog, hebrejskog, japanskog i korejskog)
- Izrada i serializacija `TsVector` (zadržava pozicije termina počevši od 1 kako bi se podržalo pronalaženje blizine fraza pomoću `<->` i `<N>`)
- Analiza i evaluacija `TsQuery` (podudaranje prefiksa, filtriranje prema težini, Booleovi i operatori fraza te ocjenjivanje relevantnosti pomoću `ts_rank`)
