# anydb_fts_core

SQL dialekto eta biltegiratze-motor jakin batzuetatik deslotutako, hizkuntza anitzetako testu osoaren tokenizazio- eta bilaketa-nukleo bat. Bere oinarrian [mcut](https://crates.io/crates/mcut) erabiltzen du txinerazko eta hizkuntza mistoko testuak tokenizatzeko, eta [lexf](https://crates.io/crates/lexf) hitz-formen normalizaziorako; `core/expr`, `engine/fts` eta Valkeyren testu osoaren bilaketa-moduluek partekatu dezakete.

## Oinarrizko funtzionalitateak

- `TsConfig` bateratua (hizkuntza-detekzio automatikoa, txinera sinplifikatua eta tradizionala, baita ingelesea, frantsesa, alemana, gaztelania, errusiera, arabea, hebreera, japoniera eta korea ere onartzen du)
- `TsVector`-ren eraikuntza eta serializazioa (1etik hasitako terminoen posizio-informazioa gordetzen du, `<->` eta `<N>` esaldi-hurbilketa-bilaketak ahalbidetzeko)
- `TsQuery`-ren analisia eta ebaluazioa (prefixo-bateratzea, pisuetan oinarritutako iragazketa, boolear eta esaldi-operadoreak, baita `ts_rank` gertutasun-puntuazioa ere)
