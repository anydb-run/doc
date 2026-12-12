# anydb_fts_core

Daudzvalodu pilnteksta vārdu dalīšanas un vaicājumu kodols, kas nav saistīts ar konkrētiem SQL dialektiem un datu glabāšanas dzinējiem; pamatā izmanto [mcut](https://crates.io/crates/mcut) ķīniešu un jauktu tekstu vārdu sadalīšanai, apvienojot to ar [lexf](https://crates.io/crates/lexf) vārdu formu normalizācijai, un to var atkārtoti izmantot modulī `core/expr`, `engine/fts` un Valkey pilnteksta meklēšanas modulī.

## Galvenās iespējas

- Vienots `TsConfig` (atbalsta automātisku valodas noteikšanu, vienkāršā un tradicionālā ķīniešu, angļu, franču, vācu, spāņu, krievu, arābu, ebreju, japāņu un korejiešu valodas)
- `TsVector` izveide un serializācija (saglabā 1-bāzes vārdu pozīciju informāciju, lai atbalstītu `<->` un `<N>` frāžu attāluma meklēšanu)
- `TsQuery` parsēšana un izvērtēšana (prefiksu atbilstība, svara filtrēšana, Boolea un frāžu operatori, `ts_rank` saistītības punktu piešķiršana)
