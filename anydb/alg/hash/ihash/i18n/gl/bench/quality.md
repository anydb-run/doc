## Calidade do hash

Tomando como referencia a suite completa de 20 probas de calidade de [smhasher3](https://crates.io/crates/smhasher3) implementada en Rust puro, as 4 anchuras de saída superaron todas sen ningún fallo (cubren `Sanity`, `Avalanche`, `BIC`, `Sparse` con 22,370,049 claves dispersas de 512 bits, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` e `BadSeeds`):

| Algoritmo | Ancho de bits | Suites superados | Subítems superados | Número de fallos |
| -------- | ---: | -------: | --------: | -----: |
| ihash32   |            32 |          20 / 20 |          188 / 188 |                0 |
| ihash64   |            64 |          20 / 20 |          189 / 189 |                0 |
| ihash128  |           128 |          20 / 20 |          189 / 189 |                0 |
| ihash256  |           256 |          20 / 20 |          187 / 187 |                0 |
