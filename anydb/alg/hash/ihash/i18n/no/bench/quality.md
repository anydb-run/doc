## Hasjkvalitet

Med de fullstendige 20 kvalitetsstestene fra [smhasher3](https://crates.io/crates/smhasher3) implementert i ren Rust som referanse, besto alle fire utdata-bredder uten noen feil (dekket `Sanity`, `Avalanche`, `BIC`, `Sparse` med 512-bit 22 370 049 sparsomme nøkler, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` og `BadSeeds`):

| Algoritme | Bitbredde | Bestått testsett | Bestått deler | Antall feil |
| -------- | ---: | -------: | --------: | -----: |
| ihash32   |        32 |          20 / 20 |     188 / 188 |           0 |
| ihash64   |        64 |          20 / 20 |     189 / 189 |           0 |
| ihash128  |       128 |          20 / 20 |     189 / 189 |           0 |
| ihash256  |       256 |          20 / 20 |     187 / 187 |           0 |
