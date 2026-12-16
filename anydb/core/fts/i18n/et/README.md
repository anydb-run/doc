# anydb_fts_core

Mitmekeelne täisteksti tokeniseerimise ja päringute tuum, mis on eraldatud konkreetsetest SQL-dialektidest ja salvestusmootoritest. Sisemiselt kasutab see [mcut](https://crates.io/crates/mcut) hiina ja segakeelse teksti tokeniseerimiseks, kombineerituna [lexf](https://crates.io/crates/lexf) morfoloogilise normaliseerimisega, ning seda jagavad `core/expr`, `engine/fts` ja Valkey täistekstiotsingu moodul.

## Peamised võimalused

- Ühendatud `TsConfig` (toetab automaatset keeletuvastust, lihtsustatud ja traditsioonilist hiina keelt ning keeli, nagu inglise, prantsuse, saksa, hispaania, vene, araabia, heebrea, jaapani ja korea keel)
- `TsVector` loomine ja serialiseerimine (säilitab 1-põhised termini positsioonid, et toetada `<->` ja `<N>` fraaside läheduse otsingut)
- `TsQuery` analüüsimine ja hindamine (prefiksi sobitamine, kaalupõhine filtreerimine, boolelised ja fraasioperaatorid ning `ts_rank` asjakohasuse skoorimine)
