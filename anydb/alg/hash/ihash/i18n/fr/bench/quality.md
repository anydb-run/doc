## Qualité de hachage

En se basant sur la suite complète de 20 tests de qualité de [smhasher3](https://crates.io/crates/smhasher3) implémentée en Rust pur, les 4 largeurs de bits en sortie ont toutes été validées sans aucun échec (couvrant `Sanity`, `Avalanche`, `BIC`, `Sparse` avec 22 370 049 clés creuses de 512 bits, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` et `BadSeeds`) :

| Algorithme | Largeur de mot | Suites réussies | Sous-éléments réussis | Nombre d'échecs |
| -------- | ---: | -------: | --------: | -----: |
| ihash32    |             32 |         20 / 20 |             188 / 188 |               0 |
| ihash64    |             64 |         20 / 20 |             189 / 189 |               0 |
| ihash128   |            128 |         20 / 20 |             189 / 189 |               0 |
| ihash256   |            256 |         20 / 20 |             187 / 187 |               0 |
