# anydb_fts_core

SQL dialekto eta biltegiratze-motor jakin batzuetatik desakoplatutako hizkuntza anitzetako testu-osoko hitz-sakabanatze eta -kontsulta nukleoa; beheko geruzan [mcut](https://crates.io/crates/mcut) erabiltzen da txinerako eta testu mistorako hitzak zatitzeko, eta [lexf](https://crates.io/crates/lexf) tresnarekin batera hitz-formak normalizatzeko; gainera, `core/expr`, `engine/fts` eta Valkeyren testu-osoko bilaketa-moduluak baliatzeko eskaintzen da.

## Ahalmen nagusiak

- `TsConfig` bateratua (hizkuntza automatikoki detektatzeko, txineraren forma sinplifikatu eta tradizionalentzat, eta ingelesez, frantsesez, alemanez, gaztelaniaz, errusieraz, arabieraz, hebreeraz, japonieraz eta koreerazko testuentzat)
- `TsVector` eraikitzea eta serializatzea (1-etik hasitako hitz-posizioen informazioa gordetzen du, `<->` eta `<N>` bidezko esaldi-distantziako bilaketak ahalbidetzeko)
- `TsQuery` analisatzea eta ebaluatzea (prefixoen bidezko parekatzea, pisuaren arabeko iragazketa, boolear eta esaldi-operadoreak, eta `ts_rank` bidezko erlazio-puntuazioa)
