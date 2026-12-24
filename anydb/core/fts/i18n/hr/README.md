# anydb_fts_core

Višejezično jezgro za segmentaciju i pretraživanje punog teksta, neovisno o konkretnom SQL dijalektu i mehanizmu pohrane. U pozadini koristi [mcut](https://crates.io/crates/mcut) za segmentaciju kineskih i miješanih tekstova te [lexf](https://crates.io/crates/lexf) za normalizaciju oblika riječi; namijenjeno je zajedničkoj uporabi u modulima `core/expr`, `engine/fts` i Valkeyjevu modulu za pretraživanje punog teksta.

## Glavne funkcionalnosti

- Jedinstveni `TsConfig` (podržava automatsko prepoznavanje jezika, pojednostavljenu i tradicionalnu kinesku te engleski, francuski, njemački, španjolski, ruski, arapski, hebrejski, japanski i korejski)
- Izgradnja i serializacija `TsVector` (zadržava informacije o položaju pojmova počevši od 1 radi pretrage bliskosti fraza s `<->` i `<N>`)
- Analiza i evaluacija `TsQuery` (podudaranje s prefiksom, filtriranje na temelju težina, Booleovi i operateri fraza te ocjena relevantnosti `ts_rank`)
