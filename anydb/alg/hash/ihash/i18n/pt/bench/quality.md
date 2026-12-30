## Qualidade de hash

Com base na suíte completa de 20 itens de qualidade do [smhasher3](https://crates.io/crates/smhasher3), implementado em Rust puro, as 4 larguras de bits de saída passaram todas com zero falhas (abrangendo `Sanity`, `Avalanche`, `BIC`, `Sparse` — incluindo 512 bits e 22.370.049 chaves esparsas —, `Permutation`, `Cyclic`, `TwoBytes`, `PerlinNoise`, `Bitflip`, `Seed*` e `BadSeeds`):

| Algoritmo | Largura de bits | Suítes aprovadas | Sub-itens aprovados | Número de falhas |
| -------- | ---: | -------: | --------: | -----: |
| ihash32   |              32 |          20 / 20 |           188 / 188 |                0 |
| ihash64   |              64 |          20 / 20 |           189 / 189 |                0 |
| ihash128  |             128 |          20 / 20 |           189 / 189 |                0 |
| ihash256  |             256 |          20 / 20 |           187 / 187 |                0 |
