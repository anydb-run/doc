## Calitatea hășurării

Conform tuturor 20 de suite de calitate din [smhasher3](https://crates.io/crates/smhasher3) implementat în Rust pur, toate cele 4 lățimi de ieșire au fost parcurse cu zero eșecuri (acoperind `Sanity`, `Avalanche`, `BIC`, `Sparse` cu 22.370.049 de chei sparse de 512 biți, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` și `BadSeeds`):

| Algoritm | Lățime de bituri | Suite reușite | Subitemi reușiți | Număr de eșecuri |
| -------- | ---: | -------: | --------: | -----: |
| ihash32  |               32 |       20 / 20 |        188 / 188 |                0 |
| ihash64  |               64 |       20 / 20 |        189 / 189 |                0 |
| ihash128 |              128 |       20 / 20 |        189 / 189 |                0 |
| ihash256 |              256 |       20 / 20 |        187 / 187 |                0 |
