# anydb_fts_core

Daudzvalodu pilnteksta tokenizācijas un vaicājumu kodols, kas nav piesaistīts konkrētam SQL dialektam vai datu bāzes dzinējam. Tā pamatā tiek izmantots [mcut](https://crates.io/crates/mcut), lai tokenizētu ķīniešu un jauktu valodu tekstus, un kopā ar [lexf](https://crates.io/crates/lexf) tiek nodrošināta vārdu formas normalizācija; to var kopīgi izmantot moduļos `core/expr`, `engine/fts` un Valkey pilnteksta meklēšanas modulī.

## Galvenās funkcijas

- Vienots `TsConfig` (atbalsta automātisku valodas noteikšanu, vienkāršoto un tradicionālo ķīniešu valodu, kā arī angļu, franču, vācu, spāņu, krievu, arābu, ebreju, japāņu un korejiešu valodu)
- `TsVector` izveide un serializācija (saglabā vārdu pozīcijas, sākot ar 1, lai nodrošinātu tuvības meklēšanu ar `<->` un `<N>` frāžu operatoriem)
- `TsQuery` parsēšana un izpilde (prefiksu atbilstība, filtrēšana pēc svara, Boolea un frāžu operatori, kā arī `ts_rank` saistītības vērtējums)
