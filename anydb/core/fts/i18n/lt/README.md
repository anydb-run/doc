# anydb_fts_core

Daugiakalbis viso teksto skaidymo ir užklausų branduolys, nepriklausomas nuo konkretaus SQL dialektas ar duomenų saugyklos variklio. Pagrindinis lygis naudoja [mcut](https://crates.io/crates/mcut) kinų ir mišrių kalbų tekstams skaidyti į žodžius, o kartu su [lexf](https://crates.io/crates/lexf) – žodžių formų normalizacijai; tai bendruoju naudojimu teikiama moduliams `core/expr`, `engine/fts` ir Valkey viso teksto paieškai.

## Pagrindinės funkcijos

- Vieningas `TsConfig` (palaiko automatinę kalbos nustatymo funkciją, supaprastintą ir tradicinę kinų kalbą, anglų, prancūzų, vokiečių, ispanų, rusų, arabų, hebrajų, japonų ir korėjų kalbas)
- `TsVector` kūrimas ir serializavimas (išsaugomos žodžių pozicijos, pradedant nuo 1, kad būtų galima atlikti `<->` ir `<N>` frazių kaimynystės paiešką)
- `TsQuery` analizavimas ir vertinimas (priešdėlių atitikimas, filtravimas pagal svorius, loginiai ir frazių operatoriai bei `ts_rank` reikšmingumo balas)
