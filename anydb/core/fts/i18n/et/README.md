# anydb_fts_core

Mitmekeelne täistekstipõhine sõnastamise ja päringute tuum, mis on eraldatud konkreetsetest SQL-i dialektidest ja salvestusmootoritest. Selle aluses kasutatakse [mcut](https://crates.io/crates/mcut) hiina- ja segakeelsete tekstide sõnastamiseks ning [lexf](https://crates.io/crates/lexf) sõnavormide normaliseerimiseks, et `core/expr`, `engine/fts` ja Valkey täistekstiotsingu moodul saaksid seda ühiselt kasutada.

## Põhifunktsioonid

- Ühtne `TsConfig` (toetab automaatset keeletuvastust, lihtsustatud ja traditsioonilist hiina keelt ning inglise, prantsuse, saksa, hispaania, vene, araabia, heebrea, jaapani ja korea keelt)
- `TsVector` loomine ja serialiseerimine (säilitab 1-st positsioonist algavate sõnasekventsioonide asukohaandmed, et toetada `<->` ja `<N>` fraaside lähedusotsingut)
- `TsQuery` analüüsimine ja hindamine (eesliitega sobitamine, kaalupõhine filtreerimine, boole'i- ja fraasioperaatorid ning `ts_rank` asjakohasuse skoor)
