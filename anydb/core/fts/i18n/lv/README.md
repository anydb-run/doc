# anydb_fts_core

Daudzvalodu pilnteksta tokenizācijas un vaicājumu kodols, kas ir atdalīts no konkrētiem SQL dialektiem un datu glabāšanas dzinējiem. Iekšējā līmenī tas izmanto [mcut](https://crates.io/crates/mcut) ķīniešu un jauktas valodas teksta tokenizēšanai, savukārt morfoloģiskai normalizācijai — [lexf](https://crates.io/crates/lexf). To lieto `core/expr`, `engine/fts` un Valkey pilnteksta meklēšanas modulis.

## Galvenās iespējas

- Vienots `TsConfig` (atbalsta automātisku valodas noteikšanu, vienkāršoto un tradicionālo ķīniešu valodu, kā arī angļu, franču, vācu, spāņu, krievu, arābu, ivritu, japāņu un korejiešu valodas)
- `TsVector` veidošana un serializācija (saglabā terminu pozīcijas, sākumā no 1, lai atbalstītu `<->` un `<N>` frāžu tuvības meklēšanu)
- `TsQuery` parsēšana un izvērtēšana (prefiksu atbilstība, filtrēšana pēc svara, Boolea un frāžu operatori, kā arī `ts_rank` atbilstības novērtējums)
