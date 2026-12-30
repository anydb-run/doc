## Calidad del hash

Basado en los 20 suites de calidad completos de [smhasher3](https://crates.io/crates/smhasher3), implementado en Rust puro, los 4 anchos de salida de bits pasaron con cero fallos (cubriendo `Sanity`, `Avalanche`, `BIC`, `Sparse` (incluye 22.370.049 claves dispersas de 512 bits), `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` y `BadSeeds`):

| Algoritmo | Ancho de bits | Suites superados | Subelementos superados | Nº de fallos |
| -------- | ---: | -------: | --------: | -----: |
| ihash32   |            32 |          20 / 20 |              188 / 188 |            0 |
| ihash64   |            64 |          20 / 20 |              189 / 189 |            0 |
| ihash128  |           128 |          20 / 20 |              189 / 189 |            0 |
| ihash256  |           256 |          20 / 20 |              187 / 187 |            0 |
