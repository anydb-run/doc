## Hashkwaliteit

Met de volledige 20-item-kwaliteitssuite van [smhasher3](https://crates.io/crates/smhasher3) (in puur Rust geïmplementeerd) als norm, slagen alle vier uitvoerbitsbreedte met nul mislukkingen (dekt `Sanity`, `Avalanche`, `BIC`, `Sparse` (inclusief 512 bits, 22.370.049 verdikte sleutels), `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` en `BadSeeds`):

| Algoritme | Bitbreedte | Geslaagde suites | Geslaagde subitems | Aantal mislukkingen |
| -------- | ---: | -------: | --------: | -----: |
| ihash32   |         32 |          20 / 20 |          188 / 188 |                   0 |
| ihash64   |         64 |          20 / 20 |          189 / 189 |                   0 |
| ihash128  |        128 |          20 / 20 |          189 / 189 |                   0 |
| ihash256  |        256 |          20 / 20 |          187 / 187 |                   0 |
