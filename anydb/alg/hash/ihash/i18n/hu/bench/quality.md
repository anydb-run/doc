## Hashminőség

A tiszta Rustban megvalósított [smhasher3](https://crates.io/crates/smhasher3) teljes, 20 tesztből álló minőségi csomagja alapján mind a 4 kimeneti bitméret null hibával teljesít (lefedi a `Sanity`, `Avalanche`, `BIC`, `Sparse` – 512 bites, 22 370 049 ritka kulcs –, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` és `BadSeeds` elemeket):

| Algoritmus | Bitszélesség | Sikerült tesztcsomag | Sikerült alteszt | Sikertelenek száma |
| -------- | ---: | -------: | --------: | -----: |
| ihash32    |           32 |              20 / 20 |        188 / 188 |                  0 |
| ihash64    |           64 |              20 / 20 |        189 / 189 |                  0 |
| ihash128   |          128 |              20 / 20 |        189 / 189 |                  0 |
| ihash256   |          256 |              20 / 20 |        187 / 187 |                  0 |
