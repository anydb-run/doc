# anydb_fts_core

Daugiakalbis visapusiško teksto žodžių skaidymo ir paieškos branduolys, atjungtas nuo konkrečių SQL dialektų ir saugyklų variklių. Jo pagrindas – [mcut](https://crates.io/crates/mcut), skirtas kinų bei mišriam tekstui skaidyti, kartu su [lexf](https://crates.io/crates/lexf), atliekančiu žodžių formų normalizavimą. Jį taip pat naudoja `core/expr`, `engine/fts` ir Valkey visapusiško teksto paieškos modulis.

## Pagrindinės galimybės

- Vieninga `TsConfig` (palaiko automatinę kalbos nustatymo funkciją, supaprastintą ir tradicinę kinų kalbą, anglų, prancūzų, vokiečių, ispanų, rusų, arabų, hebrajų, japonų, korėjiečių ir kt.)
- `TsVector` kūrimas ir serializavimas (išsaugoma 1-based žodžių pozicijų informacija, kad būtų galima atlikti `<->` ir `<N>` frazių atstumo paiešką)
- `TsQuery` analizavimas ir vertinimas (priešdėlio atitikimas, svorio filtravimas, loginiai ir frazių operatoriai, `ts_rank` susijungumo įvertinimas)
