# anydb_fts_core

Mitmekeelne täistekstide segmenteerimise ja päringute tuum, eraldatud konkreetsetest SQL-i dialektidest ja salvestusmootoritest. Aluskiht põhineb [mcut](https://crates.io/crates/mcut) hiina- ja segatekstide sõnadeks lõhestamisel ning [lexf](https://crates.io/crates/lexf) sõnavormide normaliseerimisel. Seda taaskasutavad `core/expr`, `engine/fts` ja Valkey täistekstotsingu moodul.

## Peamised võimalused

- Ühtne `TsConfig` (toetab automaatset keeletuvastust, lihtsustatud ja traditsioonilist hiina kirja ning inglise, prantsuse, saksa, hispaania, vene, araabia, heebrea, jaapani ja korea keelt)
- `TsVector` koostamine ja serialeerimine (säilitab sõnapositsioonide 1-põhise teabe, et toetada `<->` ja `<N>` fraaside kauguse otsingut)
- `TsQuery` analüüsimine ja hindamine (eesliite sobitamine, kaalutud filtreerimine, boole'i- ja fraasideoperaatorid ning `ts_rank` asjakohasuse hinneandmine)
