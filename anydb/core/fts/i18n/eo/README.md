# anydb_fts_core

Plurlingva kerno por tokenizado kaj serĉkvetoj de plena teksto, sendependa de specifaj SQL-dialektoj kaj konservaj motoroj. En la fono, ĝi uzas [mcut](https://crates.io/crates/mcut) por tokenizi ĉinan kaj mikslingvan tekston, kune kun [lexf](https://crates.io/crates/lexf) por morfologia normaligo, kaj estas komune uzata de `core/expr`, `engine/fts`, kaj la modulo de Valkey por plena-teksta serĉo.

## Ĉefaj Kapabloj

- Unuigita `TsConfig` (subtenas aŭtomatan lingvokapton, Simpligitan/Tradician ĉinan, kaj lingvojn inkluzive de angla, franca, germana, hispana, rusa, araba, hebrea, japana kaj korea)
- Konstruado kaj serializado de `TsVector` (konservas unu-bazajn poziciojn de terminoj por subteni `<->` kaj `<N>` frazproksiman serĉon)
- Parsado kaj taksado de `TsQuery` (antaŭprefiksa kongruo, filtrado laŭ pezo, Booleaj kaj frazaj operatoroj, kaj `ts_rank` releva poentado)
