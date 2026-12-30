## Kakovost haševanja

Kot standard služi celoten nabor 20 kakovostnih testov [smhasher3](https://crates.io/crates/smhasher3), implementiranih v čistem Rustu, pri čemer so vse 4 izstopne širine bita prešle brez napak (zajema `Sanity`, `Avalanche`, `BIC`, `Sparse` s 22,370,049 redkih ključev 512-bitne širine, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` in `BadSeeds`):

| Algoritem | Širina bitov | Uspešne skupine | Uspešne podpikice | Št. neuspehov |
| -------- | ---: | -------: | --------: | -----: |
| ihash32   |           32 |         20 / 20 |         188 / 188 |             0 |
| ihash64   |           64 |         20 / 20 |         189 / 189 |             0 |
| ihash128  |          128 |         20 / 20 |         189 / 189 |             0 |
| ihash256  |          256 |         20 / 20 |         187 / 187 |             0 |
