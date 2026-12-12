# anydb_fts_core

Plilingva kerno de plena-teksta segmentado kaj demando, sendependa de specifaj SQL-dialektoj kaj konserviloj; la suba tavolo uzas [mcut](https://crates.io/crates/mcut) por segmenti ĉinan kaj miksitan tekston, kaj kombinas [lexf](https://crates.io/crates/lexf) por leksika formnormaligo, samtempe disponebla por reuzo de `core/expr`, `engine/fts` kaj la Valkey-plena-teksta-serĉmodulo.

## Ĉefaj kapabloj

- Unuigita `TsConfig` (subtenanta aŭtomatan lingvodektekon, simpligitan kaj tradician ĉinan, kaj la lingvojn angla, franca, germana, hispana, rusa, araba, hebrea, japana, korea ktp.)
- Konstruado kaj seriigo de `TsVector` (konservante 1-bazajn vortopoziciojn por subteni `<->` kaj `<N>` frazajn distancajn serĉojn)
- Parsado kaj taksado de `TsQuery` (antaŭmetaĉa kongruo, peza filtrado, buleaj kaj frazaj operatoroj, kongrueca poentado per `ts_rank`)
