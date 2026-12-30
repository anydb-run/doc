## Hashkvalitet

Baseret på de fulde 20 kvalitetsuites fra [smhasher3](https://crates.io/crates/smhasher3) implementeret i ren Rust er alle 4 output-bitbredder bestået med nul fejl (dækkende `Sanity`, `Avalanche`, `BIC`, `Sparse` med 512-bit og 22.370.049 spredte nøgler, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` og `BadSeeds`):

| Algoritme | Bitbredde | Beståede suite | Beståede underpunkter | Antal fejl |
| -------- | ---: | -------: | --------: | -----: |
| ihash32   |        32 |        20 / 20 |             188 / 188 |          0 |
| ihash64   |        64 |        20 / 20 |             189 / 189 |          0 |
| ihash128  |       128 |        20 / 20 |             189 / 189 |          0 |
| ihash256  |       256 |        20 / 20 |             187 / 187 |          0 |
