# anydb_fts_core

Višeznačni jezgreni modul za segmentaciju i pretraživanje punog teksta, neovisan o konkretnom SQL dijalektu i mehanizmu pohrane; na podnoj razini koristi [mcut](https://crates.io/crates/mcut) za segmentaciju kineskog i miješanog teksta te [lexf](https://crates.io/crates/lexf) za normalizaciju oblika riječi, a istovremeno ga mogu ponovno koristiti `core/expr`, `engine/fts` i modul za punotekstnu pretragu Valkeyja.

## Glavne mogućnosti

- Ujednačeni `TsConfig` (podržava automatsku detekciju jezika te kineski (pojednostavljeni i tradicionalni), engleski, francuski, njemački, španjolski, ruski, arapski, hebrejski, japanski, korejski i druge jezike)
- Izgradnja i serializacija `TsVector` (zadržava informacije o pozicijama riječi s početkom od 1 kako bi se omogućila pretraga udaljenosti fraza pomoću `<->` i `<N>`)
- Analiza i evaluacija `TsQuery` (podudaranje prefiksa, filtriranje po težini, booleovski i operateri za fraze te izračun relevantnosti pomoću `ts_rank`)
