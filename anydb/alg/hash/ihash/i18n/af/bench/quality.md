## Hash-kwaliteit

Gebaseer op die volledige 20-item-kwaliteitssuite van [smhasher3](https://crates.io/crates/smhasher3), geïmplementeer in pure Rust, slaan alle 4 uitset-bitsbrektes sonder enige mislukking deur (bedek `Sanity`, `Avalanche`, `BIC`, `Sparse` (insluitend 512 bits, 22,370,049 sparsisleutels), `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` en `BadSeeds`):

| Algoritme | Bietbreedte | Geslaagde toetskits | Geslaagde sub-items | Mislukkinge |
| -------- | ---: | -------: | --------: | -----: |
| ihash32   |          32 |             20 / 20 |           188 / 188 |           0 |
| ihash64   |          64 |             20 / 20 |           189 / 189 |           0 |
| ihash128  |         128 |             20 / 20 |           189 / 189 |           0 |
| ihash256  |         256 |             20 / 20 |           187 / 187 |           0 |
