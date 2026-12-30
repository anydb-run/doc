## Räsi kvaliteet

Lähtudes puhtast Rustist kirjutatud [smhasher3](https://crates.io/crates/smhasher3) kogu 20 kvaliteedisviti järgi läbisid kõik neli väljundi bitilaiust testi nulli vigaga (kattes `Sanity`, `Avalanche`, `BIC`, `Sparse` (seas 512-bitsiste 22 370 049 harske), `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` ja `BadSeeds`):

| Algoritm | Bitilaius | Läbitud komplektid | Läbitud alamtestid | Ebaõnnestumiste arv |
| -------- | ---: | -------: | --------: | -----: |
| ihash32  |        32 |            20 / 20 |          188 / 188 |                   0 |
| ihash64  |        64 |            20 / 20 |          189 / 189 |                   0 |
| ihash128 |       128 |            20 / 20 |          189 / 189 |                   0 |
| ihash256 |       256 |            20 / 20 |          187 / 187 |                   0 |
