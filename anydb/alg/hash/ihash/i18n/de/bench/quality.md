## Hashqualität

Ausgehend von der vollständigen 20-teiligen Qualitätssuite von [smhasher3](https://crates.io/crates/smhasher3), implementiert in reinem Rust, haben alle vier Ausgabe-Bitbreiten sämtliche Prüfungen mit null Fehlern bestanden (abgedeckt: `Sanity`, `Avalanche`, `BIC`, `Sparse` inkl. 512 Bit mit 22.370.049 sparsamen Schlüsseln, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` und `BadSeeds`):

| Algorithmus | Bitbreite | Bestandene Testsuiten | Bestandene Teilprüfungen | Anzahl der Fehlschläge |
| -------- | ---: | -------: | --------: | -----: |
| ihash32     |        32 |               20 / 20 |                188 / 188 |                      0 |
| ihash64     |        64 |               20 / 20 |                189 / 189 |                      0 |
| ihash128    |       128 |               20 / 20 |                189 / 189 |                      0 |
| ihash256    |       256 |               20 / 20 |                187 / 187 |                      0 |
