# anydb_fts_core

Daugiatauris visiško teksto žodžių skaidymo ir užklausų branduolys, atskirtas nuo konkrečių SQL dialektų ir saugojimo variklių. Veikiant viduje, jis naudoja [mcut](https://crates.io/crates/mcut) kiniškam ir mišriakalbiui tekstui skaidyti žodžiais, kartu su [lexf](https://crates.io/crates/lexf) morfologiniam normalizavimui, ir yra bendrasis `core/expr`, `engine/fts` bei „Valkey“ visiško teksto paieškos modulio.

## Pagrindinės galimybės

- Vieninga `TsConfig` (palaiko automatinį kalbos nustatymą, supaprastintą ir tradicinę kinų kalbas bei kalbas, įskaitant anglų, prancūzų, vokiečių, ispanų, rusų, arabų, hebrajų, japonų ir korėjiečių)
- `TsVector` kūrimas ir serializavimas (išsaugoja nuo 1 pradedamas terminų pozicijas, kad palaikytų `<->` ir `<N>` frazių artumo paiešką)
- `TsQuery` analizė ir vertinimas (priešdėlių atitikimas, filtravimas pagal svorį, loginiai ir frazių operatoriai bei `ts_rank` aktualumo įvertinimas)
