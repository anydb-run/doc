## Qualitat del hash

Segons el conjunt complet de 20 suïtes de qualitat de [smhasher3](https://crates.io/crates/smhasher3) implementat en Rust pur, les 4 amplades de sortida superen amb zero fracassos (cobreixen `Sanity`, `Avalanche`, `BIC`, `Sparse` (amb 512 bits i 22.370.049 claus disperses), `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` i `BadSeeds`):

| Algoritme | Amplada en bits | Suites superades | Subítems superats | Nombre de fallos |
| -------- | ---: | -------: | --------: | -----: |
| ihash32   |              32 |          20 / 20 |         188 / 188 |                0 |
| ihash64   |              64 |          20 / 20 |         189 / 189 |                0 |
| ihash128  |             128 |          20 / 20 |         189 / 189 |                0 |
| ihash256  |             256 |          20 / 20 |         187 / 187 |                0 |
