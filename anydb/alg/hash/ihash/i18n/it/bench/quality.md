## Qualità dell'hash

In riferimento alla batteria completa di 20 suite di qualità di [smhasher3](https://crates.io/crates/smhasher3), implementata in puro Rust, tutte e 4 le larghezze a bit in output hanno superato il test con zero esiti negativi (coprendo `Sanity`, `Avalanche`, `BIC`, `Sparse` — incluso il caso da 512 bit con 22.370.049 chiavi sparse —, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` e `BadSeeds`):

| Algoritmo | Larghezza | Suite superate | Sottoelementi superati | N° fallimenti |
| -------- | ---: | -------: | --------: | -----: |
| ihash32   |        32 |        20 / 20 |              188 / 188 |             0 |
| ihash64   |        64 |        20 / 20 |              189 / 189 |             0 |
| ihash128  |       128 |        20 / 20 |              189 / 189 |             0 |
| ihash256  |       256 |        20 / 20 |              187 / 187 |             0 |
