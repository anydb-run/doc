# anydb_fts_core

Razkopljano od konkretnih SQL-dialektov in shranjevalnih mehanizmov, večjezično jedro za razčlenjevanje in iskanje polnega besedila. V ozadju uporablja [mcut](https://crates.io/crates/mcut) za razčlenjevanje kitajščine in mešanega besedila ter [lexf](https://crates.io/crates/lexf) za združevanje oblik besed; ponujeno je za ponovno uporabo modulom `core/expr`, `engine/fts` ter Valkeyjevim modulu za iskanje polnega besedila.

## Glavne zmogljivosti

- Enoten `TsConfig` (podpira samodejno zaznavanje jezika, poenostavljeno in tradicionalno kitajščino ter angleščino, francoščino, nemščino, španščino, ruščino, arabščino, hebrejščino, japonščino, korejščino in druge jezike)
- Izgradnja in serializacija `TsVector` (ohrani informacije o položaju besed s 1-temi indeksi za podporo iskanju fraz po razdalji z operatorjema `<->` in `<N>`)
- Parsiranje in ovrednotenje `TsQuery` (ujemanje predpon, filtriranje po teži, logični in frazni operatorji ter ocenjevanje sorodnosti z `ts_rank`)
