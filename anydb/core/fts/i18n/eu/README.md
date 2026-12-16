# anydb_fts_core

SQL dialekto eta biltegiratze-motor jakin batzuetatik bereizitako testu osoaren tokenizazio-eta kontsultarako nukleo multilingue bat. Bere barnean, [mcut](https://crates.io/crates/mcut) erabiltzen du txinerakoa eta hizkuntza mistoko testuak tokenizatzeko, [lexf](https://crates.io/crates/lexf) tresnarekin konbinatuta, morfologia-normalizaziorako; gainera, `core/expr`, `engine/fts` eta Valkeyren testu-osoko bilaketa-moduluak partekatzen dute.

## Gaitasun nagusiak

- `TsConfig` bateratua (hizkuntza automatikoki hautematea, Txinerako bertsio sinplifikatua eta tradizionala, eta ingelesa, frantsesa, alemana, gaztelania, errusiera, arabiera, hebreera, japoniera eta koreera barneko hizkuntzak onartzen ditu)
- `TsVector`-aren eraikuntza eta serializazioa (1etik hasitako termino-posizioak mantentzen ditu `<->` eta `<N>` bidezko esaldietako proximitate-bilaketak egin ahal izateko)
- `TsQuery`-aren analisia eta ebaluazioa (prefixoen batuketa, pisuaren arabeko iragazketa, operadore boolearrak eta esaldiko operadoreak, eta `ts_rank` bidezko garrantzi-puntuazioa)
