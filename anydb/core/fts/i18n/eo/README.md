# anydb_fts_core

Multilingva kerno por vortodivido kaj serĉado de plena teksto, sendependa de specifa SQL-dialekto kaj stokmaŝino. Ĝia suba tavolo uzas [mcut](https://crates.io/crates/mcut) por vortodividi ĉinlingvan kaj mikslingvan tekston, kaj kombinas tion kun [lexf](https://crates.io/crates/lexf) por vortforma normaligo, por ke `core/expr`, `engine/fts` kaj la modulo de plena-teksta serĉado de Valkey povu kune uzi ĝin.

## Ĉefaj funkcioj

- Unuigita `TsConfig` (subtenanta aŭtomatan lingvokapton, simpligitan kaj tradician ĉinan, kaj la anglan, francan, germanan, hispanan, rusan, araban, hebrean, japanan kaj korean)
- Konstruado kaj serializado de `TsVector` (konservante la pozicioinformojn de la vorteroj, kiuj komenciĝas per 1, por subteni frazan proksimec-serĉadon per `<->` kaj `<N>`)
- Parsado kaj taksado de `TsQuery` (antaŭprefiksa kongruo, filtrado bazita sur pezado, buleaj kaj frazaj operatoroj, kaj la kongruec-poentado `ts_rank`)
