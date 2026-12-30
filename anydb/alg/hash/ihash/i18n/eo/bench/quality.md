## Haŝa kvalito

Laŭ la plena 20-eca kvalit-aro de [smhasher3](https://crates.io/crates/smhasher3), realigita en pura Rusto, ĉiuj 4 eldonaj bit-ampleksoj pasis kun nula fiako (kovante `Sanity`, `Avalanche`, `BIC`, `Sparse` kun 512-bitaj 22,370,049 maldensaj ŝlosiloj, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` kaj `BadSeeds`):

| Algoritmo | Bitlarĝo | Sukcesaj testaroj | Sukcesaj subelementoj | Nombro de fiaskoj |
| -------- | ---: | -------: | --------: | -----: |
| ihash32   |       32 |           20 / 20 |             188 / 188 |                 0 |
| ihash64   |       64 |           20 / 20 |             189 / 189 |                 0 |
| ihash128  |      128 |           20 / 20 |             189 / 189 |                 0 |
| ihash256  |      256 |           20 / 20 |             187 / 187 |                 0 |
