## Cilësi e kahash

Sipas suite-ve të plotë të cilësisë me 20 elementë, të implementuar në Rust të pastë për [smhasher3](https://crates.io/crates/smhasher3), të gjitha 4 gjerësitë e daljes janë përbushur me zero dështime (duke mbuluar `Sanity`, `Avalanche`, `BIC`, `Sparse` që përfshin 22,370,049 çelësa të holluar me 512 bit, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` dhe `BadSeeds`）：

| Algoritme | Gjerësia e bitëve | Suitat e kaluara | Nën-elementet e kaluara | Numri i dështimeve |
| -------- | ---: | -------: | --------: | -----: |
| ihash32   |                32 |          20 / 20 |               188 / 188 |                  0 |
| ihash64   |                64 |          20 / 20 |               189 / 189 |                  0 |
| ihash128  |               128 |          20 / 20 |               189 / 189 |                  0 |
| ihash256  |               256 |          20 / 20 |               187 / 187 |                  0 |
